> This page should be reviewed

Javassist has known [limits](http://jboss-javassist.github.io/javassist/tutorial/tutorial2.html#limit).<br>
With this feature you have the possibility to implement your own solution using the library that you prefer.

By default, the library used to generate the source is Javassist, but if you want to use a custom solution follow this step:
* create a package with name `com.googlecode.jmapper.generation.impl`
* create a generator class that implement the interface [`ICodeGenerator`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/generation/ICodeGenerator.java)
* the resulting class must implement the interface [`IMapper`](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/IMapper.java)

For more clarification, look at the [javassist](https://github.com/jmapper-framework/jmapper-core/blob/master/JMapper%20Framework/src/main/java/com/googlecode/jmapper/generation/JavassistGenerator.java) implementation.

_in short time will be released several implementations for the most known bytecode libraries_