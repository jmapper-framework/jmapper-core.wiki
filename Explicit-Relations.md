In this first part we have seen how JMapper will define relations one-to-many and many-to-one with a single configuration, this approach is useful when you are not aware of classes that may use them, but this way the developer is bound to instantiate whenever JMapper passing in input both classes.

To overcome this, the framework exposes the **RelationalJMapper** class.
To take advantage of it, you must define, for each mapped field, the target classes of the mapping, as shown below.
```java
class AnnotatedClass{                      
    
    @JMap(attributes = {"field1Class1", "field1Class2", "field1Class3"}
          classes    = {Class1.class, Class2.class, Class3.class})
    private String field1;                      
    @JMap(attributes = {"field2Class1", "field2Class2", "field2Class3"}
          classes    = {Class1.class, Class2.class, Class3.class})
    private String field2;       
    @JMap(attributes = {"field3Class1", "field3Class2", "field3Class3"}
          classes    = {Class1.class, Class2.class, Class3.class})
    private String field3;                  

    // getters and setters...                
}                                     
```
##RelationalJMapper Constructors

As for JMapper there are many signatures of the RelationalJMapper constructor, so as to allow the definition of only the necessary values.
#### Annotation configuration
```java
new RelationalJMapper<>(AnnotatedClass.class);
```
#### XML configuration
If you wrote the xml configuration file, you have to pass the path to the constructor, as below:
```java
new RelationalJMapper<>(AnnotatedClass.class,"xml/jmapper.xml");
```
If for a field or class there isn't a configuration, RelationalJMapper will search among the annotations if they exist.

<b>Remember</b> <i>the xml file must be accessible from your classpath at runtime. If you want define an external path, you need to add this prefix:</i> `file:` <i>for example:</i><br><b>Windows</b> `"file:/C:/path/jmapper.xml"`<br><b>Unix</b> `"file:/Users/path/jmapper.xml"`

#### XML configuration as String
```java
String xml = "<jmapper> ... </jmapper>";

new RelationalJMapper<>(AnnotatedClass.class, xml);
```
#### API configuration
```java
JMapperAPI api = new JMapperAPI().add( ... );

new RelationalJMapper<>(AnnotatedClass.class, api);
```
## Many to One
Using the manyToOne method will indicate to the framework that the configured class is the destination class, while target classes become the sources.
In `AnnotatedClass` eg the source classes are Class1, Class2 and Class3, then passing an instance belonging to one of them, the method returns an instance of `AnnotatedClass`.
```java
AnnotatedClass manyToOne = null;

Class1 class1 = new Class1("field1Class1","field2Class1","field3Class1");
Class2 class2 = new Class2("field1Class2","field2Class2","field3Class2");
Class3 class3 = new Class3("field1Class3","field2Class3","field3Class3");

RelationalJMapper<AnnotatedClass> rm = new RelationalJMapper<>(AnnotatedClass.class);

manyToOne = rm.manyToOne(class1);
manyToOne = rm.manyToOne(class2);
manyToOne = rm.manyToOne(class3);
```
Output:
```java
from class1 [field1="field1Class1", field2="field2Class1", field3="field3Class1"]
from class2 [field1="field1Class2", field2="field2Class2", field3="field3Class2"]
from class3 [field1="field1Class3", field2="field2Class3", field3="field3Class3"]
```
For more information go to [ManyToOne](https://github.com/jmapper-framework/jmapper-core/wiki/Many-To-One) wiki page.
## One to Many
The method oneToMany instead allows us to define the configured class as a source class and the target classes as destination classes.
`AnnotatedClass` in this example is the Source class and classes Class1, Class2 and Class3 are Destinations, it is still required, to explain the instance to be created, as follows:
```java
relationalJMapper.oneToMany(Class1.class, annotatedClass);
```
Sample code:
```java
RelationalJMapper<AnnotatedClass> rm = new RelationalJMapper<>(AnnotatedClass.class);

AnnotatedClass annotatedClass = new AnnotatedClass("field1", "field2", "field3");

Class1 class1 = rm.oneToMany(Class1.class, annotatedClass);
Class2 class2 = rm.oneToMany(Class2.class, annotatedClass);
Class3 class3 = rm.oneToMany(Class3.class, annotatedClass);
```
Output:
```java
Class1[field1Class1="field1", field2Class1="field2", field3Class1="field3"]
Class2[field1Class2="field1", field2Class2="field2", field3Class2="field3"]
Class3[field1Class3="field1", field2Class3="field2", field3Class3="field3"]
```
For more information go to [OneToMany](https://github.com/jmapper-framework/jmapper-core/wiki/One-To-Many) wiki page.

# Examples

To better understand its use go to the [relational mapping usage](https://github.com/jmapper-framework/jmapper-core/wiki/Relational-examples) wiki page.