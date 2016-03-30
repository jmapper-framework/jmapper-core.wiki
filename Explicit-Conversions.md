#under construction
> this page is in update phase, excuse us for the inconvenience

Explicit conversion allows you to define your own control logic and / or processing data belonging to the source fields and assign them to the destination fields.<br>
You can define conversions through the use of methods and you can do it in java, using the `@JMapConversion` annotation, in XML using the `<conversion>` node and in API through the `Conversion` class.<br>
These give the same possibility and use the same parameters but in different format.
<br><br>
<b>IMPORTANT!</b>
* The XML and API conversions has greater visibility of the equivalent annotated. For a specific relation is found first in the XML/API conversion method, if not found, will be done a search of the annotated conversion method if exist.
* The conversion, once satisfied the relationship, replaces the basis mapping of the framework.
* If there are more conversion methods satisfying the relationship, the first found will be considered.
* The code must be written according the [javassist specifications](http://jboss-javassist.github.io/javassist/tutorial/tutorial2.html#limit) (if you are using the default bytecode generator).

**The position of the conversion is independent from the configuration location**<br>
the conversions can be written in the Destination or Source, regardless the configuration location.<br>
**different combinations of configuration are permitted**<br>
You can also do a combination with all configuration format, for example: configuration with annotations and conversions in xml or vice versa.<br><br>
The conversion between two fields is applied only when there is a relationship between them, follows an example of **not applied** conversion:

```java
class Destination{                  class Source{
    @JMap
    private String id;                  private String id;
    @JMap("sourceField")
    private String destinationField;    private String sourceField;
    private String other;               private String other;

                                        @JMapConversion(from={"id"}, to={"other"})
                                        public String conversion(String str){
                                            return str;
                                        }
    // getters and setters... 	        // getters and setters...
}                                   }
```
Assuming to initialize the JMapper class in the following way:
```java
JMapper jmapper = new JMapper<>(Destination.class, Source.class);
```
relations expressed:
<ul><li>Source.id <code>-></code> Destination.id<br>
</li><li>Source.sourceField <code>-></code> Destination.destinationField</li></ul>

The conversion instead is defined for the relation:<br>
<ul><li>Source.id <code>-></code> Destination.other</li></ul>

So in this case the conversion will never be applied, the same happens also for the configuration in XML and API format.

## Configuration Parameters
After a short overview, we will see what are the configuration parameters common to all types of mapping.<br>We discuss them at a logical level, for use in detail see the relative section.<br>
The following is a summary table:

|Configuration parameter|Description               |Default Value  |
|:---------------|:-------------------------|:--------------|
|name _(required)_ |name of the method|Undefined|
|from _(optional)_ |names of the source fields|ALL|
|to _(optional)_|names of the destination fields|ALL|
|type _(optional)_|conversion type|STATIC|
|avoidSet _(optional)_|avoid set method usage|false|
The **name** is essential to distinguish the conversion methods between their.<br>
The parameters from and to indicate which fields will be part of the conversion.<br>
The **from** indicates the source, the **to** indicates the recipients, the default value for each is `ALL` which mean that the conversion will be applied to all related fields.<br>
The **Type** allows you to define the conversion modes and has only two values: `STATIC` and `DYNAMIC`, it will be explained later.<br>**avoidSet** avoids the call to the set method for the destination instance if it's set to `true`.<br>
These are the configuration parameters that can be used in all types of mapping, below we will see how to do for each type.
#### Annotation
This is an example of configuration in annotation style:
```java
@JMapConversion (from = {"srcField1","srcField2"}, to={"destinationField"}, avoidSet=false, type=Type.STATIC)
```
The name is not required because is used the conversion method name.
#### XML
An example in xml format:
```xml
<conversion name="conversion" from="srcField1,srcField2" to="destinationField" avoidSet="false" type="STATIC">
```
#### API
configuration in API:
```java
conversion("conversionName")
   .from("srcField1","srcField2")
   .to("destinationField")
   .avoidSet(false)
   .type(Type.STATIC)
```
## How conversion works
The generated code is surrounded by a _Try-Catch_ inserted with the aim of managing all the errors generated at runtime, such as `NullPointerException`.<br>
The conversion methods may have _ONE_ or _TWO_ input parameters, depends on the logic that must be applied.<br>
They can be of two types: _STATIC_ and _DYNAMIC_, static when is used for a specific relationship, dynamic when the method's body change according the relationship that must be satisfied.<br>
In other words, a static method it's a method shared by all relationships, example:
>Don't worry about syntax, it will be discussed in detail in the following paragraphs.

```java
@JMapConversion (from = {"s1","s2"}, to={"d1","d2"})
public String conversion(String source){
   String destination = s + "edited";
   return destination;
}
```
The generated code will look like this:
```java
destination.setD1(conversion(source.getS1()));
destination.setD2(conversion(source.getS2()));
```
This conversion method is called for each relationship.<br>

---

A dynamic method permits to define a code that adapts to any relationship, example:
```java
@JMapConversion(from={"s1","s2"}, to={"d1","d2"}, type=Type.DYNAMIC)
public static String conversion(){
   return "return \"${destination.name} ${source.name}\";";
}
```
The generated code will look like this:
```java
destination.setD1(fromS1toD1());
destination.setD2(fromS2toD2());
```
At runtime is created a method for each relationship, methods created:
```java
public String fromS1ToD1(){
   return "d1 s1";
}

public String fromS2toD2(){
   return "d2 s2";
}
```
After this introduction we are going to see in detail how it works for every type of configuration and how to set one or more parameters.
#### Annotation
A single input parameter indicates the source field, two parameters indicate the destination field and source field, this case comes in handy when you want to act on a destination field already defined.
<br>Example:
```java
@JMapConversion(from={"sourceField"}, to={"destinationField"})
public String conversion(String destinationField, String sourceField){
   return destinationField +" "+sourceField+" converted";
}
```
#### XML
> placeholder definition here

Example:
```xml
<jmapper>
  <class name="com.application.Source">
    <conversion name="conversion" from="sourceField" to="destinationField">
	return ${destination}+" "+${source}+" converted";
    </conversion>
  </class>
</jmapper>
```
#### API


<h2>Annotation's general instruction</h2>

The annotation that allows us to perform explicit conversion is the <b>@JMapConversion</b>.<br>
JMapConversion has three parameters: from, to and type.<br>
<table><thead><th>Field</th><th>Description</th><th>default value</th></thead><tbody>
<tr><td><code>String</code> from</td><td>names of the source fields</td><td>ALL          </td></tr>
<tr><td><code>String</code> to</td><td>names of the destination fields</td><td>ALL          </td></tr>
<tr><td><code>Type</code> type</td><td>conversion type</td><td>STATIC       </td></tr>
<tr><td><code>Boolean</code> avoidSet (since <b>1.3.1</b>)</td><td>avoid set method usage</td><td>false        </td></tr></tbody></table>

The parameters from and to indicate which fields will be part of the conversion.<br>
The **from** indicates the source, the **to** indicates the recipient, the default value for each is ALL.<br>
ALL indicates that the conversion is to be applied to all related fields.<br>
The **Type** is an enumeration of @JMapConversion that allows you to define the conversion modes and has only two values: STATIC and DYNAMIC, the default value of type is STATIC. **avoidSet** parameter set to true avoids the call to the set method.<br>
Conversion modes are detailed in the following paragraphs.<br>
<br>
<h2>XML's general instruction</h2>

In the xml definition the conversion is defined using the <b><</b><b>conversion</b><b>></b> node, whose attributes are: name, from, to and type.<br>
<table><thead><th>Attribute</th><th>Description</th><th>default value</th></thead><tbody>
<tr><td>name     </td><td>method name</td><td>undefined    </td></tr>
<tr><td>from     </td><td>names of the source fields<br>(separated by commas:<code>field,field2</code>)</td><td>ALL          </td></tr>
<tr><td>to       </td><td>names of the destination fields<br>(separated by commas:<code>field,field2</code>)</td><td>ALL          </td></tr>
<tr><td>type     </td><td>conversion type</td><td>STATIC       </td></tr>
<tr><td>avoidSet (since <b>1.3.1</b>)</td><td>avoid set method usage</td><td>false        </td></tr></tbody></table>

The <b>name</b> attribute permits to define a name to the current conversion method, this attribute is <b>mandatory</b>.<br>
<br>
<b>IMPORTANT!</b> <i>make sure the name is unique for proper operation.</i>

The parameters from and to indicate which fields will be part of the conversion, the <b>from</b> indicates the source, the <b>to</b> indicates the recipient, the default value for each is ALL, ALL indicates that the conversion is to be applied to all related fields.<br>
the <b>Type</b> is an attribute that allows you to define the conversion modes, and has only two values: STATIC and DYNAMIC, the default value of type is STATIC.<br>
Conversion modes are detailed in the following paragraphs. <b>avoidSet</b> attribute set to true avoids the call to the set method.<br>
<br>

<h2>Static conversion</h2>

A conversion is called static when its body does not change with the defined relations.<br>
Suppose we have two classes: Destination and Source, both with 3 fields of type String: d1, d2 and d3 for Destination and s1, s2, and s3 for Source and that you have configured s1 with d1, d2 with s2 and d3 with s3.<br>
We want to define a conversion to be applied to all relationships, then the method will be defined (eg in annotation):
```java
// you can obtain the same result writing @JMapConversion without parameters
@JMapConversion(from={"s1,s2,s3"}, to={"d1,d2,d3"}, type=Type.STATIC)
public String conversion(String source){
   return source + " converted";
}
```
Assuming that the method is defined in the Destination, the mapping generated at runtime will be as follows:
```java
destination.setD1(destination.conversion(source.getS1()));
destination.setD2(destination.conversion(source.getS2()));
destination.setD3(destination.conversion(source.getS3()));
```
This conversion is the most common and also the most useful, allows to pool a manipulation that can affect more data.<br>
In case there are any static methods with the same name, will be considered only the first one that meets the requirements.<br>
<h3>In annotation</h3>

Consists in the definition of the conversion method using the following conventions:<br>
<ul><li>the input field to the method must be the same type of the source fields<br>
</li><li>the output field to the method must be the same type of destination fields</li></ul>

Example:
```java
@JMapConversion(from={"anInteger"}, to={"aString"}, type=Type.STATIC)
public String conversion(Integer anInteger){
   return anInteger.toString();
}
```
Assuming that the method is defined in the Destination, JMapper generate the following mapping:
```java
destination.setAString(destination.conversion(source.getAnInteger()));
```
If you want act even on the present value of the destination field, just add an input parameter, keeping in mind that the first field on the left is the destination and the second is the source:
```java
@JMapConversion(from={"anInteger"}, to={"aString"}, type=Type.STATIC)
public String conversion(String aString, Integer anInteger){
   if(aString == null) aString = "initialized";
   return aString + anInteger;
}
```
The generated mapping will be as follows:
```java
destination.setAString(destination.conversion(destination.getAString(),source.getAnInteger()));
```
<h3>In XML</h3>

Consists in the definition of the conversion node, whose value is the body of the method to create.<br>To refer to the source field and destination field you must use the following placeholders:<br>
<ul><li>${source} to refer to the source field<br>
</li><li>${destination} to refer to the destination field</li></ul>

Example:
```xml
<conversion name="conversion" from="anInteger" to="aString" type="STATIC">
   return ${source}.toString();
</conversion>
```
Method created at runtime:
```java
public String conversion(Integer source){
   return source.toString();
}
```
Mapping generated:
```java
destination.setAString(conversion(source.getAnInteger()));<br>
```
If you want to act even on the destination, just use the placeholder: `${destination}`.
```xml
<conversion name="conversion" from="sourceField" to="destinationField">
   return ${destination}+" "+${source}+" converted";
</conversion>
```
Method created at runtime:
```java
public String conversion(String destination, Integer source){
   return destination +" "+ source +" converted";
}
```
Mapping generated:
```java
destination.setAString(conversion(destination.getAString(),source.getAnInteger()));
```
<h2>Dynamic conversion</h2>

For dynamic conversion we means a method whose body is adapted to every relationship.<br>
The conversion method defined, both in java that in xml, is always one, but at runtime will be created a number of conversions equal to the number of relations.<br>
**The dynamic conversion allows to pool the basic logic varying only some values.**<br>The placeholders that can be used both in java that in xml are as follows:<br>
<br>
<table><thead><th>Placeholder</th><th>Description</th></thead><tbody>
<tr><td>${source}  </td><td>source reference</td></tr>
<tr><td>${destination}</td><td>destination reference</td></tr>
<tr><td>${source.type}</td><td>source type</td></tr>
<tr><td>${destination.type}</td><td>destination type</td></tr>
<tr><td>${source.name}</td><td>source name</td></tr>
<tr><td>${destination.name}</td><td>destination name</td></tr></tbody></table>

<b>These placeholders were introduced with 1.3.2 version</b>

<table><tr><td>${destination.get}</td><td>destination get method name</td></tr>
<tr><td>${destination.set}</td><td>destination set method name</td></tr>
<tr><td>${source.get}     </td><td>source get method name     </td></tr>
<tr><td>${source.set}     </td><td>source set method name     </td></tr></table>

annotation example:
```java
@JMapConversion(from={"s1,s2,s3"}, to={"d1,d2,d3"}, type=Type.DYNAMIC)
public static String conversion(){
   return "return \"${destination.name} ${source.name}\";";
}
```
Method created at runtime:
```java
public String FROMs1TOd1(){
   return "d1 s1";
}

public String FROMs2TOd2(){
   return "d2 s2";
}

public String FROMs3TOd3(){
   return "d3 s3";
}
```
As you can see, the methods do not take input data because there is no reference to variables using the placeholder `${source}` and `${destination}`.<br>
JMapper generate the following mapping:
```java
destination.setD1(fromS1toD1());
destination.setD2(fromS2toD2());
destination.setD3(fromS3toD3());
```
<h3>In annotation</h3>

Consists in the definition of the conversion method using the following conventions:<br>
<ul><li>the method must be: public static<br>
</li><li>should not receive input parameters<br>
</li><li>must return a string containing the dynamic mapping</li></ul>

Example:
```java
@JMapConversion(from={"anInteger"}, to={"aString"}, type=Type.DYNAMIC)
Public static String conversion(){
 return "${destination.type} result = ${source} == 2?\"${source.name}\":\"${destination.name}\";"
     +  "return result + ${destination};";
}
```
Method created at runtime:
```java
public String FROManIntegerTOaString(String destination,Integer source){
   String result = source == 2? "anInteger":"aString";
   return result + destination;
}
```
JMapper generate the following mapping:
```java
dest.setAString(fromAnIntegertoAString(dest.getAString(),source.getAnInteger()));
```
<h3>In XML</h3>

The placeholders can also be used in xml, the above example is repeated in xml format:<br>
```xml
<conversion name="conversion" from="anInteger" to="aString" type="DYNAMIC">
   ${destination.type} result = ${source} == 2?"${source.name}":"${destination.name}";
   return result + ${destination};
</conversion>
```
Method created at runtime:
```java
public String FROManIntegerTOaString(String destination,Integer source){
   String result = source == 2? "anInteger":"aString";
   return result + destination;
}
```
Mapping generated:
```java
dest.setAString(fromAnIntegertoAString(dest.getAString(),source.getAnInteger()));
```