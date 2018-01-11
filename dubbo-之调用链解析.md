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