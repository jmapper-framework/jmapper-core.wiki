## 1.6.1.RC2-SNAPSHOT 18 November 2016
 * issue [#60](https://github.com/jmapper-framework/jmapper-core/issues/60) closed: CannotCompileException on reinstantiation
 * issue [#59](https://github.com/jmapper-framework/jmapper-core/issues/59) closed: convert primitiv to enum class
 * issue [#56](https://github.com/jmapper-framework/jmapper-core/issues/56) closed: MappingType lost in recursive
 * issue [#54](https://github.com/jmapper-framework/jmapper-core/issues/54) closed: adjustment of the targetClasses method of Global to that of the Attribute mapping
 

## 1.6.1.RC1 - 5 October 2016
 * Added support for immutable objects!
 * The destination Collections will be created with the size of those sources
 * JMapperCache utility, permits to handle multiple instance of JMapper and RelationalJMapper
 * Added conversion String <-> StringBuilder
 * Added conversion String <-> StringBuffer
 * Added conversion String <-> Enum
 * Added conversion Date <-> Calendar
 * Added conversion Enum <-> Enum, when Enum classes are differents
 * issue [#39](https://github.com/jmapper-framework/jmapper-core/issues/39) closed: System.out.println in code
 * issue [#50](https://github.com/jmapper-framework/jmapper-core/issues/50) closed: API conversion for multiple fields doesn't work
 * issue [#36](https://github.com/jmapper-framework/jmapper-core/issues/36) closed: CTclass defrost in finally block


## 1.6.0.1 - 19 April 2016
 * issue [#27](https://github.com/jmapper-framework/jmapper-core/issues/27) closed:  it's possible use the API configuration with RelationalJMapper too
 * issue [#29](https://github.com/jmapper-framework/jmapper-core/issues/29) closed: multithreading work is safe now
 * issue [#30](https://github.com/jmapper-framework/jmapper-core/issues/30) closed: is applied a cast from source to target when source is of Object type and the target primitive/wrapper

## 1.6.0 - 22 March 2016
 * Configuration via API
 * switched location for the XSD file from [google code](http://jmapper-framework.googlecode.com/svn/jmapper-1.3.1.xsd) to  [github](http://jmapper-framework.github.io/jmapper-core/jmapper-1.6.0.xsd) hosting, 
revised just a few names, we didn't do structural changes.

## 1.5.0 - 1 February 2016
 * [Nested Mapping](https://github.com/jmapper-framework/jmapper-core/wiki/Nested-Mapping) implemented!
 * copyright updated

## 1.4.2 - 2 September 2015
fixed:
  * issue [#18](https://github.com/jmapper-framework/jmapper-core/issues/18) closed: now is possible to use the inherited mapping with RelationalJMapper

## 1.4.1 - 12 August 2015
some bug fixed:
  * issue [#14](https://github.com/jmapper-framework/jmapper-core/issues/14) closed: special characters (as $) are handled in basic mapping
  * issue [#15](https://github.com/jmapper-framework/jmapper-core/issues/15) closed: synthetic and serialVersionUID fields are ignored by the mapping. 

## 1.4.0 - 31 July 2015
In this release:
  * [xml configuration as String](https://github.com/jmapper-framework/jmapper-core/wiki/Costructors#xml-configuration-as-string)
  * [bytecode generation strategy](https://github.com/jmapper-framework/jmapper-core/wiki/Bytecode-Generator)
  * issue [#8](https://github.com/jmapper-framework/jmapper-core/issues/8) closed: XML conversion configuration leads to IllegalArgumentException

## 1.3.3.1 - 21 July 2015
some bug fixed:
  * issue [#6](https://github.com/jmapper-framework/jmapper-core/issues/6) closed: NPE when XML path is wrong
  * issue [#5](https://github.com/jmapper-framework/jmapper-core/issues/5) closed: recursive mapping Object/List/List doesn't work
  * issue [#4](https://github.com/jmapper-framework/jmapper-core/issues/4) closed: bug in getGenericString method of ClassesManager class

## 1.3.3 - 31 May 2015
**regex function added**

Now it's possible use regex to identify fields.
## 1.3.2 - 13 May 2015
**added the get and set placeholder**

With this relase it's possible to use, in dynamic methods, the get and set placeholder.<br>
For destination are: `${destination.get}`, `${destination.set}`<br>
and for source are: `${source.get}`, `${source.set}`.

This placeholder permits to implement the flatten and projection functions easily.
## 1.3.1 - 17 April 2015
**class parameter in JMapAccessor**

Added class parameter in JMapAccessor to avoid cases where target and mapped fields have the same name for example:
```java
public class Destination{
	
   @JMapAccessors({
     @JMapAccessor(name="field",get="get",set="set", classes={Source.class}),
     @JMapAccessor(name="field",get="get",set="set", classes={Destination.class})
   })
   private String field;
}
```

**avoid set method in explicit conversions**

Now you can avoid the use of set method for the destination instance.
In Annotation:
```java
@JMapConversion(avoidSet=true)
```
In XML:
```xml
<conversion name="conversion" avoidSet="true">
   conversion body
</conversion>
```
This is usefull when destination fields are obtainable only by the get method

**JMapAccessor handled in XMlHandler**

The methods from and to XML are updated to work with JMapAccessor too.

## 1.3.0 - 27 March 2015

**XSD for XML configuration**

Added the XML Schema relative to xml configuration.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jmapper xmlns="https://jmapper-framework.googlecode.com"
	xmlns:xsi="https://jmapper-framework.googlecode.com/svn"
	xsi:noNamespaceSchemaLocation="https://jmapper-framework.googlecode.com/svn/jmapper.xsd">
</jmapper>
```

**JMapAccessor**

Now you can define get/set custom methods! With @JMapAccessor and get and set attribute.<br />For more information see the [wiki](https://github.com/jmapper-framework/jmapper-core/wiki/Custom-Accessor-methods) page.

**XmlHandler**

Added xsd declaration in generated xml.

**Exception rethrown**

The internal exceptions are wrapped as RuntimeException and relaunched.

## 1.2.2 - 15 December 2014

**merge optimized of two arrays**.

the actual operation is:
```java
String[] newArray = new String[firstArray.length + secondArray.length];
int index = 0;
for(int i = 0; i < firstArray.length: i++){
   newArray[index++] = firstArray[i];
}
 
for(int i = 0; i < secondArray.length: i++){
   newArray[index++] = secondArray[i];
}
```
This code is simple but slow, the best way to do this is to use system methods, as follow:
```java
String[] newArray = Arrays.copyOf(firstArray, firstArray.length + secondArray.length);
System.arraycopy(secondArray, 0, newArray, firstArray.length, secondArray.length);  
```
This algorithm is three times faster and short.

**Errors management of Dynamic Methods**.

errors managed: methods poorly written and null variables as input.

**Added management of primitive types in complex mappings**.

the dynamic mappings between primitive types and complex types as Map,Collection etc.. now are permitted.

**Dependencies update**.

XStream, slf4j and javassist and added JMapper API.

**Added printStackTrace**.

To avoid log management a printStackTrace will be added.

**Mapping between collections**.

The order of the destination will be the same of source.

**get method for boolean**.

For boolean types: will be permitted have a "get" method in addition to "is" method.

**OSGI compatible**.

Will be published an artifact with only interfaces to be compliant to OSGI specification.

## 1.2.0 - 16 February 2013

**[Global Mapping](https://github.com/jmapper-framework/jmapper-core/wiki/Global-Mapping)** added.<br />This feature permits to apply a global mapping avoiding configuration redundancy.

**Packaging renamed**.<br />
The package names will be changed from it.avutils.`*` to com.googlecode.`*`

**Maven pom adjustment**.<br />
Some dependencies will be deleted as redundant.

## 1.1.1 - 9 January 2013

With this released the features added are:

**[Inherited configuration](https://github.com/jmapper-framework/jmapper-core/wiki/Advanced-Inheritance-Examples)**<br />
Now we can define a common configuration/conversions in the superclass, less code, less redundance and less maintenance.

**[Implicit conversion between arrays and collections](https://github.com/jmapper-framework/jmapper-core/wiki/Implicit-Conversions)**<br />
With this features we can configure arrays with collections and vice versa, with any type of items (primitive, wrapper and mapped).

**[OneToMany method changed](https://github.com/jmapper-framework/jmapper-core/wiki/One-To-Many)**<br />
To prevent unexpected behavior in case of singleton pattern usage in multi-threaded environment, the definition of the target class will be done through the passage of the class as input to the method.

## 1.1.0 - 8 December 2012

**[Explicit conversions](https://github.com/jmapper-framework/jmapper-core/wiki/Explicit-Conversions)** added.<br />This feature permits to apply a specific logic as a simple conversion or to insert a condition, both in XML that in java.

## 1.0.0 - 12 September 2012

First release of JMapper Framework.<br />
This release contains basic features as:
  * create and enrich target objects
  * apply a specific logic to the mapping (only valued fields, only null fields, etc..)
  * automated management of the XML file
  * possibility of implementing the 1 to N and N to 1 relationships