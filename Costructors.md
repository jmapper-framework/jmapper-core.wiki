If both classes are configured, the framework will consider the configuration of the Destination Class. If you want to define which configuration to be analyze, simply pass to the constructor the `ChooseConfig` enumeration.

```java
new JMapper <Destination, Source>(Destination.class, Source.class, ChooseConfig.SOURCE);
```
<table><tr><td>ChooseConfig.SOURCE</td><td>it evaluates the configuration of Source</td></r>
<tr><td>ChooseConfig.DESTINATION</td><td>it evaluates the configuration of Destination</td></tr></table>

if you wrote the xml, you have to pass the path to the constructor, as below:

```java
new JMapper <Destination, Source>(Destination.class, Source.class, "xml/jmapper.xml");
```
<b>Remember</b> <i>the xml file must be accessible from your classpath at runtime. If you want define an external path, you need to add this prefix:</i> `file:` <i>for example:</i><br><b>Windows</b> `"file:/C:/path/jmapper.xml"`<br><b>Unix</b> `"file:/Users/path/jmapper.xml"`

Below the constructor complete with all parameters:<br>
```java
new JMapper <Destination, Source>(Destination.class, Source.class, ChooseConfig.SOURCE, "xml/jmapper.xml");
```