>under construction

What changes if you have a target object that is not instantiable? Nothing!<br>
Since _1.6.1.RC1 version_ you can pass the immutable object to the [getDestination](https://github.com/jmapper-framework/jmapper-core/wiki/getDestination-method#enrichment-signatures) method using the enrichment signature:
```java
ImmutableObj obj = ....
...
obj = mapper.getDestination(obj, source);
...
```
Nothing is changed from the developer's point of view, empty constructor is not longer mandatory.<br>
In addition to this, there is the possibility to delegate the management to JMapper through `destinationFactory` method:
