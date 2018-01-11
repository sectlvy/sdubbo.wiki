# 1. xsd文件

XSD即XML结构定义, XML Schemas Definition。其本身就是用xml描述的, 且遵循xml语法规则。一份XML schema文件描述了XML文档的结构.简而言之就是一个xml元素的规范，比如一个element开头、属性、属性的类型等<br>
举个例子，该示例是dubbo对<dubbo:application>标签以及属性的规范，首先定义一个复杂的type<br>
```xml
<xsd:complexType name="applicationType">
        <xsd:sequence minOccurs="0" maxOccurs="unbounded">
            <xsd:element ref="parameter" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
        <xsd:attribute name="id" type="xsd:ID">
            <xsd:annotation>
                <xsd:documentation><![CDATA[ The unique identifier for a bean. ]]></xsd:documentation>
            </xsd:annotation>
        </xsd:attribute>
        .....
 </xsd:complexType>
```
定义application，类型为applicationType
```xml
   <xsd:element name="application" type="applicationType">
        <xsd:annotation>
            <xsd:documentation><![CDATA[ The application config ]]></xsd:documentation>
        </xsd:annotation>
    </xsd:element>
```
# 2.spring标签解析机制
   spring读取classpath:META-INF spring.handlers和spring.schemas，读取相对应的NamespaceHandler，NamespaceHandler会将每个元素的解析器注册到spring xml解析机制中
# 3.dubbo namespace解析
dubbo源码工程构建以及下载请参照 http://dubbo.io/books/dubbo-dev-book/build.html</br>
dubbo-config-spring 工程下 </br>
spring.handlers【所有对应dubbo标签都由DubboNamespaceHandler执行】
```xml
http\://code.alibabatech.com/schema/dubbo=com.alibaba.dubbo.config.spring.schema.DubboNamespaceHandler
```
spring.schemas【dubbo.xsd指向本工程下classpath:META-INF/dubbo.xsd,无须远程URL】
```xml
http\://code.alibabatech.com/schema/dubbo/dubbo.xsd=META-INF/dubbo.xsd
```
# 4.dubbo dubbo-config-spring 工程
## 4.1 com.alibaba.dubbo.config.spring.schema 包
### 4.1.1 DubboNamespaceHandler类，继承spring NamespaceHandlerSupport</br>
```java
    public void init() {
        registerBeanDefinitionParser("application", new DubboBeanDefinitionParser(ApplicationConfig.class, true));
        registerBeanDefinitionParser("module", new DubboBeanDefinitionParser(ModuleConfig.class, true));
        registerBeanDefinitionParser("registry", new DubboBeanDefinitionParser(RegistryConfig.class, true));
        registerBeanDefinitionParser("monitor", new DubboBeanDefinitionParser(MonitorConfig.class, true));
        registerBeanDefinitionParser("provider", new DubboBeanDefinitionParser(ProviderConfig.class, true));
        registerBeanDefinitionParser("consumer", new DubboBeanDefinitionParser(ConsumerConfig.class, true));
        registerBeanDefinitionParser("protocol", new DubboBeanDefinitionParser(ProtocolConfig.class, true));
        registerBeanDefinitionParser("service", new DubboBeanDefinitionParser(ServiceBean.class, true));
        registerBeanDefinitionParser("reference", new DubboBeanDefinitionParser(ReferenceBean.class, false));
        registerBeanDefinitionParser("annotation", new DubboBeanDefinitionParser(AnnotationBean.class, true));
    }
```
主要指定<dubbo:application><dubbo:module><dubbo:registry>的解析类
### 4.1.2 DubboBeanDefinitionParser类，继承spring BeanDefinitionParser
构造函数
```java
new DubboBeanDefinitionParser(ApplicationConfig.class, true)
```
ApplicationConfig实现AbstractConfig，包含dubbo基本配置属性
```java
  static {
        legacyProperties.put("dubbo.protocol.name", "dubbo.service.protocol");
        legacyProperties.put("dubbo.protocol.host", "dubbo.service.server.host");
        legacyProperties.put("dubbo.protocol.port", "dubbo.service.server.port");
        legacyProperties.put("dubbo.protocol.threads", "dubbo.service.max.thread.pool.size");
        legacyProperties.put("dubbo.consumer.timeout", "dubbo.service.invoke.timeout");
        legacyProperties.put("dubbo.consumer.retries", "dubbo.service.max.retry.providers");
        legacyProperties.put("dubbo.consumer.check", "dubbo.service.allow.no.provider");
        legacyProperties.put("dubbo.service.url", "dubbo.service.address");
    }
```
核心方法
```java
 public BeanDefinition parse(Element element, ParserContext parserContext) {
        return parse(element, parserContext, beanClass, required);
    }
```
通过
```java
            parserContext.getRegistry().registerBeanDefinition(id, beanDefinition);//向spring容器注册beanDefinition 类似com.alibaba.dubbo.config.ApplicationConfig
            beanDefinition.getPropertyValues().addPropertyValue("id", id);//添加该beanDefinition的ID，默认添加name,有自己的算法
```
构建一个spring BeanDefinition ,私有方法parse就是对各个属性的解析
```java
beanDefinition.getPropertyValues().addPropertyValue(property, reference);
```
通过该段代码会将每个dubbo标签对应的值set到BeanDefinition，最终构建出一个可供spring使用的dubbo对象。