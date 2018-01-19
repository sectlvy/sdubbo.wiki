# 1 dubbo-config-api
## 1.1 核心类
### 1.1.1 ApplicationConfig
```java
   // application name
    private String name;
    // module version
    private String version;
    // application owner
    private String owner;
    // application's organization (BU)
    private String organization;
    // architecture layer
    private String architecture;
    // environment, e.g. dev, test or production
    private String environment;
    // Java compiler
    private String compiler;
```
对应标签
```xml
<dubbo:application name="trade"/>
```
该标签可以对应多个注册中心，在用户使用手册里有
### 1.1.2 ConsumerConfig
```xml
<dubbo:consumer/>缺省值，当
<dubbo:reference/>没配置属性时，采用consumer的
```
### 1.1.2 MethodConfig
远程调用方法配置，主要作为子元素使用
### 1.1.3 ProviderConfig
### 1.1.3 ReferenceConfig
```java
    private List<MethodConfig> methods;//各个方法独有配置
    // default config
    private ConsumerConfig consumer; //默认配置
    private String protocol;
    // interface proxy reference
    private transient volatile T ref;
    private transient volatile Invoker<?> invoker;
    private transient volatile boolean initialized;
    private transient volatile boolean destroyed;
```
该对象作为一个远程服务的伪装对象，封装RPC能力等<br/>
初始化
```java
    private void checkDefault() {
        if (consumer == null) {
            consumer = new ConsumerConfig();
        }
        appendProperties(consumer);//会将ConsumerConfig 所有set get 属性全部从 
                                   //value = System.getProperty(pn); 
                                   //ConfigUtils.getProperty(prefix + property) properties配置文件 取一遍然后set
    } 
    appendProperties(this);      //将该reference的配置添加到bean中，比如dubbo.reference.protocol properties的，xml的直接                  protocol 属性
    checkApplication(); //添加application属性 名称
    checkStubAndMock(interfaceClass);//对mock stub支持
```
```java
            String[] methods = Wrapper.getWrapper(interfaceClass).getMethodNames();
            if (methods.length == 0) {
                logger.warn("NO method found in service interface " + interfaceClass.getName());
                map.put("methods", Constants.ANY_VALUE);
            } else {
                map.put("methods", StringUtils.join(new HashSet<String>(Arrays.asList(methods)), ","));
            }//加入map methods {side=consumer, methods=getSpUser, dubbo=2.5.8, pid=30692, timestamp=1516194004746}
        appendParameters(map, application);
        appendParameters(map, module);
        appendParameters(map, consumer, Constants.DEFAULT_KEY);
        appendParameters(map, this);
```

```java

ref = createProxy(map);//创建invoker
                List<URL> us = loadRegistries(false);//加载注册中心
                if (urls.size() == 1) {
                    invoker = refprotocol.refer(interfaceClass, urls.get(0));//开启protocol的远程调用
                }
 return (T) proxyFactory.getProxy(invoker);//创建一个代理

```
protocol创建invoker
```java
   public <T> Invoker<T> refer(Class<T> serviceType, URL url) throws RpcException {
        // create rpc invoker.
        DubboInvoker<T> invoker = new DubboInvoker<T>(serviceType, url, getClients(url), invokers);
        invokers.add(invoker);
        return invoker;
    }
```
添加默认属性
### 1.1.4 RegistryConfig
注册中心对象
### 1.1.4 ServiceConfig
服务提供者对象
# 2 dubbo-config-spring
主要基于annotation的实现
## 2.1 ReferenceBean
继承ReferenceConfig
## 2.2 ServiceBean
继承ServiceConfig
# 3 protocol
## 3.1 DubboInvoker
每个referenceBean都会持有一个invoker
```java
@Override
    protected Result doInvoke(final Invocation invocation) throws Throwable {
        RpcInvocation inv = (RpcInvocation) invocation;//包含被调用方法、参数等的实体
        final String methodName = RpcUtils.getMethodName(invocation);
        inv.setAttachment(Constants.PATH_KEY, getUrl().getPath());
        inv.setAttachment(Constants.VERSION_KEY, version);

        ExchangeClient currentClient;//exchange层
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
                boolean isSent = getUrl().getMethodParameter(methodName, Constants.SENT_KEY, false);
                currentClient.send(inv, isSent);
                RpcContext.getContext().setFuture(null);
                return new RpcResult();
            } else if (isAsync) {//异步 future处理逻辑，将发送future添加到线程上下文中，上层调用可以获取
                ResponseFuture future = currentClient.request(inv, timeout);
                RpcContext.getContext().setFuture(new FutureAdapter<Object>(future));
                return new RpcResult();
            } else {
                RpcContext.getContext().setFuture(null);
                return (Result) currentClient.request(inv, timeout).get();
            }
        } catch (TimeoutException e) {
           ...
        } catch (RemotingException e) {
           ...
        }
    }
```
