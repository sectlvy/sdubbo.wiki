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

