On this page are described in detail all the components of JMapperAPI.

## General Tips
in order to improve readability and simplify the implementation it is strongly recommended to import static methods provided by JMapperAPI:
```java
...
import static com.googlecode.jmapper.api.JMapperAPI.*;
...
```
## The root

The starting point is [JMapperAPI](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/JMapperAPI.java), you need to create it to define a configuration:
```java
JMapperAPI api = new JMapperAPI();
```
An instance of api permits to do two actions: add mapped classes and print the XML as String format:<br>
 * `add(..)` takes as input an instance of `MappedClass`.<br>
 * `toXStream()` returns the bean xstream annotated, to print the xml just call the method `toString()` on it.

## Mapped Classes
To define a Mapped Class what you need is create an instance of [`MappedClass`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/MappedClass.java) passing the class or a the literal name of that:
```java
MappedClass clazz = new MappedClass(aClass.class);
//or
MappedClass clazz = new MappedClass("package.aClass");
```
and after add it in api instance:
```java
api.add(clazz);
```
for readability is recommended to use static methods provided by JMapperAPI (in this case `mappedClass` method):
```java
api.add(mappedClass(aClass.class));
//or
api.add(mappedClass("package.aClass"));
```
as JMapperAPI MappedClass has only two methods: <br>
 * `add(..)` method takes as input an instance of `Attribute`, `Global` or `Conversion`.<br>
 * `toXStream()` method returns the bean with xstream annotations, to print the xml just call the method `toString()` on it.

## Attributes
To define an Attribute what you need is create an instance of [`Attribute`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/Attribute.java) passing the literal name of that:
```java
Attribute attribute = new Attribute("attributeName");
//or name with custom methods
Attribute attribute = new Attribute("attributeName","customGet","customSet");
```
and after add it in `MappedClass` instance:
```java
mappedClass.add(attribute);
```
for readability is recommended to use static methods provided by JMapperAPI (in this case `attribute` method):
```java
mappedClass.add(attribute("attributeName"));
```
Attribute has methods: <br>
 * `value(..)` that takes as input an instance of `TargetAttribute` or the target name as String literal.<br>
 * `targetAttributes(..)` that takes as input one or more instance of `TargetAttribute` or one or more target names as String literal.<br>
 * `targetClasses(..)` that takes as input one or more classes, the defined classes are the classes of target fields, the relationship is defined by position.<br>
 * `customGet(..)` that takes as input the custom get method name.<br>
 * `customSet(..)` that takes as input the custom set method name.<br>
 * `toXStream()` method returns the bean with xstream annotations, to print the xml just call the method `toString()` on it.

## Target Attributes
To define a Target Attribute what you need is create an instance of [`TargetAttribute`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/TargetAttribute.java) passing the literal name of that:
```java
TargetAttribute targetAttribute = new TargetAttribute("targetAttributeName");
//or name with custom methods
TargetAttribute targetAttribute = new TargetAttribute("targetAttributeName","customGet","customSet");
```
and after add it in `Attribute` instance:
```java
attribute.value(targetAttribute);
```
for readability is recommended to use static methods provided by JMapperAPI (in this case `targetAttribute` method):
```java
attribute.add(targetAttribute("targetAttributeName"));
```
TargetAttribute has methods: <br>
 * `customGet(..)` that takes as input the custom get method name.<br>
 * `customSet(..)` that takes as input the custom set method name.<br>
 * `toXStream()` method returns the bean with xstream annotations, to print the xml just call the method `toString()` on it.

## Global
To define a Global what you need is create an instance of [`Global`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/Global.java) using the empty constructor:
```java
Global global = new Global();
```
and after add it in `MappedClass` instance:
```java
mappedClass.add(global);
```
for readability is recommended to use static methods provided by JMapperAPI (in this case `attribute` method):
```java
mappedClass.add(global());
```
Global has methods: <br>
 * `value(..)` that takes as input an instance of `TargetAttribute` or the target name as String literal.<br>
 * `includedAttributes(..)` that takes as input one or more instance of `LocalAttribute` or one or more target names as String literal.<br>
 * `excludedAttributes(..)` that takes as input one or more attributes names as String literal.<br>
 * `targetClasses(..)` that takes as input one or more classes, the defined classes are the classes of target fields, the relationship is defined by position.<br>
 * `toXStream()` method returns the bean with xstream annotations, to print the xml just call the method `toString()` on it.

## Local Attributes
To define a Local Attribute what you need is create an instance of [`LocalAttribute`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/LocalAttribute.java) passing the literal name of that:
```java
LocalAttribute localAttribute = new LocalAttribute ("localAttributeName");
//or name with custom methods
LocalAttribute localAttribute = new LocalAttribute ("localAttributeName","customGet","customSet");
```
and after add it in `includedAttributes` method:
```java
includedAttributes.value(localAttribute);
```
for readability is recommended to use static methods provided by JMapperAPI (in this case `localAttribute` method):
```java
includedAttributes.add(localAttribute("localAttributeName","customGet","customSet"));
```
LocalAttribute has methods: <br>
 * `customGet(..)` that takes as input the custom get method name.<br>
 * `customSet(..)` that takes as input the custom set method name.<br>
 * `toXStream()` method returns the bean with xstream annotations, to print the xml just call the method `toString()` on it.


## Conversion
To define a Conversion what you need is create an instance of [`Conversion`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/Conversion.java) passing the literal name of that:
```java
Conversion conversion = new Conversion("conversionName");
```
and after add it in `MappedClass` instance:
```java
mappedClass.add(conversion);
```
for readability is recommended to use static methods provided by JMapperAPI (in this case `conversion` method):
```java
mappedClass.add(conversion("conversionName"));
```
Conversion has methods: <br>
 * `type(..)` that takes as input the enumeration `Type` (that can be `STATIC` or '`DYNAMIC`).<br>
 * `from(..)` that takes as input one or more source fields.<br>
 * `to(..)` that takes as input one or more destination fields.<br>
 * `body(..)` that takes as input the body of the conversion.<br>
 * `avoidSet(..)` that takes as input a boolean.<br>
 * `toXStream()` method returns the bean with xstream annotations, to print the xml just call the method `toString()` on it.
