# 1 目的
![dubbo整体框架](http://dubbo.io/books/dubbo-dev-book/sources/images/dubbo-framework.jpg)
<br/>
对初学者来说，该图有些复杂，初步设想拆分成主流调用逻辑，分支流程
# 2 调用逻辑

## 2.1 服务消费者(service层)
```java
DemoService demoService = (DemoService) context.getBean("demoService"); // get remote service proxy
```
直接从spring容器获取demoService（interface） 
## 2.2 Config
```xml
<dubbo:reference id="demoService" check="false" interface="com.alibaba.dubbo.demo.DemoService"/>
```
<br/>
在spring初始化时会通过dubbo-config-spring解析该reference为com.alibaba.dubbo.config.spring.ReferenceBean，并且实例化

## 2.3 Proxy

spring FactoryBeanRegistrySupport 调用ReferenceBean的getObject()<br/>
ReferenceBean继承自ReferenceConfig,调用

```java
   public synchronized T get() {
        if (destroyed) {
            throw new IllegalStateException("Already destroyed!");
        }
        if (ref == null) {
            init();
        }
        return ref;
    }
```
获取到一个实现了DemoService接口的proxy（com.alibaba.dubbo.rpc.proxy.InvokerInvocationHandler）
## 2.4 cluster路由层,以invoker为中心
调用handler的invoke方法
```java
 return invoker.invoke(new RpcInvocation(method, args)).recreate();
```
其中handler持有一个对应invoker<br/>
invoker持有一个RegistryDirectory和FailoverClusterInvoker
### 2.4.1 RegistryDirectory
注册中心对象
### 2.4.2 FailoverClusterInvoker
执行invoke方法
```java
Invoker<T> invoker = select(loadbalance, invocation, copyinvokers, invoked);//根据loadbalance获取一个invoker
Result result = invoker.invoke(invocation);

public Result invoke(Invocation invocation) throws RpcException {
       return filter.invoke(next, invocation);
 }
```
进入protocol 远程调用层 filter（ConsumerContextFilter）层
### 2.5 protocol 远程调用层
ConsumerContextFilter
```java
 RpcContext.getContext()
                .setInvoker(invoker)
                .setInvocation(invocation)
                .setLocalAddress(NetUtils.getLocalHost(), 0)
                .setRemoteAddress(invoker.getUrl().getHost(),
                        invoker.getUrl().getPort());
        if (invocation instanceof RpcInvocation) {
            ((RpcInvocation) invocation).setInvoker(invoker);
        }
        try {
            return invoker.invoke(invocation);
        } finally {
            RpcContext.getContext().clearAttachments();
        }
```
DubboInvoker
```java
protected Result doInvoke(final Invocation invocation) throws Throwable {
        RpcInvocation inv = (RpcInvocation) invocation;
        final String methodName = RpcUtils.getMethodName(invocation);
        inv.setAttachment(Constants.PATH_KEY, getUrl().getPath());//{path=com.alibaba.dubbo.demo.DemoService, interface=com.alibaba.dubbo.demo.DemoService}
        inv.setAttachment(Constants.VERSION_KEY, version);//version=0.0.0

        ExchangeClient currentClient;
        //调用Client是一组，平均分配请求
        if (clients.length == 1) {
            currentClient = clients[0];
        } else {
            currentClient = clients[index.getAndIncrement() % clients.length];
        }
        try {
            boolean isAsync = RpcUtils.isAsync(getUrl(), invocation);
            boolean isOneway = RpcUtils.isOneway(getUrl(), invocation);
            int timeout = getUrl().getMethodParameter(methodName, Constants.TIMEOUT_KEY, Constants.DEFAULT_TIMEOUT);
            if (isOneway) {
                //只发送不获取回调值
                boolean isSent = getUrl().getMethodParameter(methodName, Constants.SENT_KEY, false);
                currentClient.send(inv, isSent);
                RpcContext.getContext().setFuture(null);
                return new RpcResult();
            } else if (isAsync) {
                //future 异步调用
                ResponseFuture future = currentClient.request(inv, timeout);
                RpcContext.getContext().setFuture(new FutureAdapter<Object>(future));
                return new RpcResult();
            } else {
                RpcContext.getContext().setFuture(null);
                return (Result) currentClient.request(inv, timeout).get();//ReferenceCountExchangeClient 发送请求
            }
        } catch (TimeoutException e) {
            ....
        } catch (RemotingException e) {
           ....
        }
    }
```
## 2.6 exchange 信息交换层
HeaderExchangeClient
```java
    public ResponseFuture request(Object request, int timeout) throws RemotingException {
        return channel.request(request, timeout);
    }
```
HeaderExchangeChannel
```java
 public ResponseFuture request(Object request, int timeout) throws RemotingException {
        if (closed) {
            ....
        }
        // create request.
        Request req = new Request();
        req.setVersion("2.0.0");
        req.setTwoWay(true);
        req.setData(request);
        DefaultFuture future = new DefaultFuture(channel, req, timeout);
        try {
            channel.send(req);//channel 为NettyClient [/192.168.204.84:62958 -> /192.168.204.84:20880]
        } catch (RemotingException e) {
            future.cancel();
            throw e;
        }
        return future;
    }
```
## 2.7 transport 网络传输层
NettyChannel 将信息通过jetty发送给服务提供者<br/>
信息为：<br/>
【Request [id=91, version=2.0.0, twoway=true, event=false, broken=false, data=RpcInvocation [methodName=sayHello, parameterTypes=[class java.lang.String], arguments=[world], attachments={path=com.alibaba.dubbo.demo.DemoService, interface=com.alibaba.dubbo.demo.DemoService, version=0.0.0}]]】
```java
public void send(Object message, boolean sent) throws RemotingException {
        super.send(message, sent);

        boolean success = true;
        int timeout = 0;
        try {
            ChannelFuture future = channel.write(message);
            if (sent) {
                timeout = getUrl().getPositiveParameter(Constants.TIMEOUT_KEY, Constants.DEFAULT_TIMEOUT);
                success = future.await(timeout);
            }
           ....
        } catch (Throwable e) {
           .....
        }

        if (!success) {
           ....
        }
    }
```