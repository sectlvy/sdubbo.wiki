# 1.注册中心扩展点定义
参考[官网](http://dubbo.io/books/dubbo-dev-book/impls/registry.html)，不在说明
# 2.注册中心依赖
![依赖关系](http://dubbo.io/books/dubbo-dev-book/sources/images/dubbo-relation.jpg)</br>
服务提供者向注册中心register服务</br>
服务消费者通过subscribe服务，注册中心会notify给注册者事件。以完成服务的发现以及消除</br>
# 3.注册中心初始化
## 3.1 服务初始化
```xml
    <dubbo:reference id="demoService" check="false" interface="com.alibaba.dubbo.demo.DemoService"/>
```
该段配置会触发，配置
com.alibaba.dubbo.config.spring.schema.DubboNamespaceHandler类的DubboBeanDefinitionParser解析器反射初始化ReferenceBean
```java
 invoker = refprotocol.refer(interfaceClass, urls.get(0));//urls = [registry://192.168.204.97:2181/dobbo]
```
 调用到<br>
 com.alibaba.dubbo.registry.support.AbstractRegistryFactory的
```java
 registry = createRegistry(url);

    public Registry createRegistry(URL url) {
        return new ZookeeperRegistry(url, zookeeperTransporter);
    }
```
创建出一个zkregistry
# 4 注册接口
com.alibaba.dubbo.registry.RegistryService
```java
注册方法，若dynamic=false则需要持久化注册内容，不会随消费者或者provider消亡而消失...
void register(URL url);
当指定URL的数据发生变化时，listener将被通知
void subscribe(URL url, NotifyListener listener);
```
所有注册中心都通过抽象类实现该接口
# 5 zookeeper注册中心
![zk结构](https://dubbo.gitbooks.io/dubbo-user-book/content/sources/images/zookeeper.jpg)
com.alibaba.dubbo.registry.zookeeper.ZookeeperRegistry
```java
    protected void doRegister(URL url) {
        try {
            zkClient.create(toUrlPath(url), url.getParameter(Constants.DYNAMIC_KEY, true));
        } catch (Throwable e) {
            throw new RpcException("Failed to register " + url + " to zookeeper " + getUrl() + ", cause: " + e.getMessage(), e);
        }
    }
```
注册一个临时节点在zookeeper上，若该服务与zk通信超过zk心跳时间无响应，则该节点会消失，这个是由ZK的机制决定
```java  
private final Set<String> anyServices = new ConcurrentHashSet<String>();
 
listeners.putIfAbsent(listener, new ChildListener() {
                        public void childChanged(String parentPath, List<String> currentChilds) {
                            for (String child : currentChilds) {
                                child = URL.decode(child);
                                if (!anyServices.contains(child)) {
                                    anyServices.add(child);
                                    subscribe(url.setPath(child).addParameters(Constants.INTERFACE_KEY, child,
                                            Constants.CHECK_KEY, String.valueOf(false)), listener);
                                }
                            }
                        }
                    });
```
用于存储zk节点服务名称<br>
添加对应zk的节点事件变化的处理逻辑

# 6 Dubbo Redis注册中心，继承FailbackRegistry
com.alibaba.dubbo.registry.redis.RedisRegistry
## 6.1  doRegister
```java
                Jedis jedis = jedisPool.getResource();//redis相关连接信息已经在初始化时完成
                try {
                    jedis.hset(key, value, expire);//使用expire机制，动态创建key
                    jedis.publish(key, Constants.REGISTER);
                    success = true;
                    if (!replicate) {
                        break; //  If the server side has synchronized data, just write a single machine
                    }
                } finally {
                    jedisPool.returnResource(jedis);
                }
```
## 6.2 doSubscribe
```java
doNotify(jedis, jedis.keys(service + Constants.PATH_SEPARATOR + Constants.ANY_VALUE), url, Arrays.asList(listener));
```
直接向redis注册相对应的事件
