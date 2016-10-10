JMapperCache is a class that keeps track of all the mapper keeping only one for each pair of classes.<br>
It has only two methods: `getMapper` and `getRelationalMapper`.<br>
Inside it there are two static `Map`, one that manages instances of JMapper the other RelationalJMapper.
For more details see the [source code](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/cache/JMapperCache.java).