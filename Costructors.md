If both classes are configured, the framework will consider the configuration of the Destination Class. If you want to define which configuration to be analyze, simply pass to the constructor the `ChooseConfig` enumeration.

```java
new JMapper <>(Destination.class, Source.class, ChooseConfig.SOURCE);
```
<table><tr><td>ChooseConfig.SOURCE</td><td>it evaluates the configuration of Source</td></r>
<tr><td>ChooseConfig.DESTINATION</td><td>it evaluates the configuration of Destination</td></tr></table>

if you wrote the xml configuration file, you have to pass the path to the constructor, as below:

```java
new JMapper <>(Destination.class, Source.class, "xml/jmapper.xml");
```
<b>Remember</b> <i>the xml file must be accessible from your classpath at runtime. If you want define an external path, you need to add this prefix:</i> `file:` <i>for example:</i><br><b>Windows</b> `"file:/C:/path/jmapper.xml"`<br><b>Unix</b> `"file:/Users/path/jmapper.xml"`

#XML configuration as String
> since 1.4.0 version

if you have a xml in String format, you can pass it as input to the JMapper
```java
String xml =
"""
<jmapper>
  <class name="it.jmapper.bean.Destination">
    <attribute name="id">
      <value name="id"/>
    </attribute>
    <attribute name="destinationField">
      <value name="sourceField">
    </attribute>
  </class>
</jmapper>
""";

new JMapper <>(Destination.class, Source.class, xml);
```
Now you can use XML framework to generate the configuration at runtime, for example:
 * [dom4j](http://dom4j.sourceforge.net/dom4j-1.6.1/index.html)
 * [mycila](http://code.mycila.com/xmltool/)

Below an example of constructor complete with all parameters:
```java
new JMapper <>(Destination.class, Source.class, ChooseConfig.SOURCE, "xml/jmapper.xml");
```