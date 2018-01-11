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
在spring初始化时会通过dubbo-config-spring解析该reference为com.alibaba.dubbo.config.spring.ReferenceBean，并且实例化<br/>
## 2.3 proxy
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

获取到一个实现了该接口的proxy（com.alibaba.dubbo.rpc.proxy.InvokerInvocationHandler）