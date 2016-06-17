On this page are described in detail all the components of JMapperAPI.

#### General Tips
in order to improve readability and simplify the implementation it is strongly recommended to import static methods provided by JMapperAPI:
```java
...
import static com.googlecode.jmapper.api.JMapperAPI.*;
...
```
#### The root

The starting point is [JMapperAPI](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/JMapperAPI.java), you need to create it to define a configuration:
```java
JMapperAPI api = new JMapperAPI();
```
An instance of api permits to do two actions: add mapped classes and print the XML as String format:<br>
 * `add(..)` takes as input an instance of `MappedClass`.<br>
 * `toXStream()` returns the bean xstream annotated, to print the xml just call the method `toString()` on it.

#### Mapped Classes
To define a mapped Class what you need is create an instance of [`MappedClass`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/api/MappedClass.java) passing the class or a the literal name of that:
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

#### Attributes

#### Global

#### Conversion
> under construction