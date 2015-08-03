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
Destination destination = new Destination("empty", null, "Google");
Source source = new Source("Alessandro", 27, null);

Destination result = mapper.getDestination(destination, source, MappingType.ALL_FIELDS, MappingType.ONLY_VALUED_FIELDS);
```
result:
```java
Destination[ name="Alessandro", age=27, company="Google"]
```
If you want just fill null fields of Destination:
```java
Destination destination = new Destination("empty", null, "Google");
Source source = new Source("Alessandro", 27, null);

Destination result = mapper.getDestination(destination, source, MappingType.ONLY_NULL_FIELDS, MappingType.ALL_FIELDS);
```
result:
```java
Destination[ name="empty", age=27, company="Google"]
```
the possible combinations of mapping are many, try yourself to explore the other combinations.<br>
For more information see the <a href='Enumerations.md'>enumerations</a> section.<br>
<br>
<h2>NullPointerControl</h2>

You can check the source using NullPointerControl enumeration.<br>
This enumeration avoids an explicit control, as shows by the following example:<br>
<pre><code>Source source = null;<br>
<br>
Destination destination = mapper.getDestination(source, NullPointerControl.SOURCE, MappingType.ALL_FIELDS);<br>
<br>
assertNull(destination);<br>
</code></pre>
No error is launched, the mapping isn't executed, a null is returned instead.<br>
For more information see the <a href='Enumerations.md'>enumerations</a> section.