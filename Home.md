# This wiki is under construction

The mapping is a mechanical operation almost 100%, in medium-large applications, between development, testing and bug fixing, it reaches a weight that is certainly not negligible.

As the rule may seem elementary, enclose in a single framework a potentially unlimited number of combinations, recursive mapping, addition of logic and other features, makes its implementation very complex with questionable compromises, such as poor performance, covering a limited features, etc... .

JMapper aims not only to coverage all requirements but also to make it as easy as possible to use, that's all with performance equivalent or higher to handwritten code.<br>
<br>
JMapper allows:<br>
* to create and enrich target objects
* to apply a [specific logic](https://github.com/jmapper-framework/jmapper-core/wiki/Enumerations) to the mapping
* to perform complex mapping (Collection, Map, Array, inner classes, etc...)
* to perform recursive mapping (mapped objects into other objects)
* to manage [implicit](https://github.com/jmapper-framework/jmapper-core/wiki/Implicit-Relations) and [explicit](https://github.com/jmapper-framework/jmapper-core/wiki/Explicit-Relations) relationships of various types:<br>
<ul><li>one to one<br>
</li><li>one to many<br>
</li><li>many to one<br>
</li>
</ul></li><li>to implement [explicit conversions](https://github.com/jmapper-framework/jmapper-core/wiki/Explicit-Conversions)
</li><li>to configure the mapping using the annotation and / or xml<br>
</li><li>to apply [inherited configurations](https://github.com/jmapper-framework/jmapper-core/wiki/Advanced-Inheritance-Examples)
</li><li>to write quick and simple xml configuration file, through a series of [utility methods](https://github.com/jmapper-framework/jmapper-core/wiki/Xml-Hander)</li></ul>

<h1>Preface</h1>

Before describing the features of the framework is good to do a little introduction: the <b>Destination</b> is the instance that captures the data, the <b>Source</b> is the instance that contains the data, the goal is to get the Destination starting from the Source.<br>
The configurations are associated with the instance variables and may be present in the Destination and Source, then we will call <b>target field</b> the target field of the configuration and <b>mapped field</b> the field that contains the configuration.<br>
As a prerequisite classes used for mapping must comply with the <a href='http://en.wikipedia.org/wiki/JavaBean'>Javabean conventions</a>.

> Since <b>1.3.0</b> version it's possible define get and set custom methods.<br> For more info go to [wiki](https://github.com/jmapper-framework/jmapper-core/wiki/Custom-Accessor-methods) page.

Below shows the classes that will be used in the following examples:<br>
```java
class Destination{                      class Source{

    private String id;                      private String id;
    private String destinationField;        private String sourceField;
    private String other;                   private String other;

    // getters and setters...               // getters and setters...
}                                       }
```
As mentioned in the introduction, JMapper allows you to configure the mapping using both annotations and XML. In the next chapter we will learn to configure classes with annotation and especially with <code>@JMap</code>.<br>
<br>
<b>IMPORTANT!</b> <i>the XML configuration has greater visibility of the equivalent annotation</i>

<h1>Annotated configuration</h1>

The annotation used to configure the single field is <code>@JMap</code>, it has several parameters, including: value.<br>
Value is the default parameter of the annotations and therefore isn't necessary to explain it if used individually.<br>
```java
class Destination{                      
    
    /* implicit mapping when mapped field name and target field name match */
    @JMap 
    private String id;                      
    /* explicit mapping when mapped field name and target field name don't match */
    @JMap("sourceField") 
    private String destinationField;       
    private String other;                  

    // getters and setters...                
}                                     
```

<h1>XML configuration</h1>

this is the xml configuration equivalent to the previous one written with annotation:<br>
```xml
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
```
For writing automated XML, read the [XML handling](https://github.com/jmapper-framework/jmapper-core/wiki/Xml-Hander) section.<br>
<br>
<h1>Example</h1>

Once set up, we go immediately to a practical example:<br>
```java
Source source = new Source("id", "sourceField", "other");

JMapper <Destination, Souce> jmapper = new JMapper <>(Destination.class, Source.class);

Destination destination = jmapper.getDestination(source);

System.out.println(destination);
```
The class to use is JMapper, takes as input two classes: the first from the left, belonging to the Destination and the second to Source, then just invoke the method [getDestination](https://github.com/jmapper-framework/jmapper-core/wiki/getDestination-method) passing an instance of Source to create an instance of Destination.<br>
The output below shows the fields of the destination bean.<br>
<pre><code>Destination [id="id", destinationField="source field", other=null]<br>
</code></pre>

<b>IMPORTANT!</b> <i>the configuration can be written in both classes, the result is the same</i>

<h1>JMapper constructors</h1>

If both classes are configured, the framework will consider the configuration of the Destination Class. If you want to define which configuration to be analyze, simply pass to the constructor the `ChooseConfig` enumeration.<br>
```java
new JMapper <Destination, Source>(Destination.class, Source.class, ChooseConfig.SOURCE);
```
<table><tr><td>ChooseConfig.SOURCE</td><td>it evaluates the configuration of Source</td></r>
<tr><td>ChooseConfig.DESTINATION</td><td>it evaluates the configuration of Destination</td></tr></table>

if you wrote the xml, you have to pass the path to the constructor, as below:<br>
```java
new JMapper <Destination, Source>(Destination.class, Source.class, "xml/jmapper.xml");
```
<b>Remember</b> <i>the xml file must be accessible from your classpath at runtime. If you want define an external path, you need to add this prefix:</i> `file:` <i>for example:</i><br><b>Windows</b> `"file:/C:/path/jmapper.xml"`<br><b>Unix</b> `"file:/Users/path/jmapper.xml"`

Below the constructor complete with all parameters:<br>
```java
new JMapper <Destination, Source>(Destination.class, Source.class, ChooseConfig.SOURCE, "xml/jmapper.xml");
```