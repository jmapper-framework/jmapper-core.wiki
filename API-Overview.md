API are useful when you want to apply loose coupling using java code or if you need to generate the configuration dynamically at runtime.<br><br>
Take a look at this method:
```java
...
import static com.googlecode.jmapper.api.JMapperAPI.*;
...

public <D,S> IMapper<D, S> getMapper(Class<D> dClass, Class<S> sClass, boolean isDestMapped, Attribute... attributes){

   Class<?> clazz = isDestMapped ? dClass: sClass;

   MappedClass mappedClass = mappedClass(clazz);
   for(Attribute attribute: attributes)
       mappedClass.add(attribute);

   // or in java 8
   // Stream.of(attributes).each(attribute -> mappedClass.add(attribute));

   JMapperAPI api = new JMapperAPI().add(mappedClass);

   return new JMapper<D, S>(dClass, sClass, api);
}
```
This is just an example, the possible implementations are several.

####How API works

the API are not deliberately entirely fluent, in order to facilitate the composition of the configuration.<br>
What JMapperAPI do is to facilitate the creation of xml as string, In fact, to get the equivalent xml just write the following code:
```java
api.toXStream().toString();
```