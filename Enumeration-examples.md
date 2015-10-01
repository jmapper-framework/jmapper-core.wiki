The following examples show the usage of the enumerations: NullPointerControl and MappingType.<br>
The classes used are:<br>
```java
class Destination {              class Source {

   @JMap String name;               String name;
   @JMap Integer age;               Integer age;
   @JMap String company;            String company;

   // getters and setters..         // getters and setters..

}                                }
```
And the mapper used is created as follows:
```java
JMapper<Destination, Source> mapper = new JMapper<>(Destination.class, Source.class);
```

<h2>MappingType</h2>

In this example you will see a case where you need to take only the valued fields of Source:
```java
Destination destination = new Destination("empty", null, "Anonymous");
Source source = new Source("Alessandro", 30, null);

Destination result = mapper.getDestination(destination, source, MappingType.ALL_FIELDS, MappingType.ONLY_VALUED_FIELDS);
```
result:
```java
Destination[ name="Alessandro", age=30, company="Anonymous"]
```
If you want just fill null fields of Destination:
```java
Destination destination = new Destination("empty", null, "Anonymous");
Source source = new Source("Alessandro", 30, null);

Destination result = mapper.getDestination(destination, source, MappingType.ONLY_NULL_FIELDS, MappingType.ALL_FIELDS);
```
result:
```java
Destination[ name="empty", age=30, company="Anonymous"]
```
the possible combinations of mapping are many, try yourself to explore the other combinations.
<br>
<h2>NullPointerControl</h2>

You can check the source using NullPointerControl enumeration.<br>
This enumeration avoids an explicit control, as shows by the following example:
```java
Source source = null;

Destination destination = mapper.getDestination(source, NullPointerControl.SOURCE, MappingType.ALL_FIELDS);

assertNull(destination);
```
No error is thrown, the mapping isn't executed, a null is returned instead.

For more information see the [enumerations](https://github.com/jmapper-framework/jmapper-core/wiki/Enumerations) wiki page.<br>