> **Important!** this is an example that shows how to apply a simple nested mapping without an explicit use of [nested mapping](https://github.com/jmapper-framework/jmapper-core/wiki/Nested-Mapping) configuration.

Since **1.3.2** release is possible to use get and set placeholders for destination and source, but what's the advantages of this new feature?<br>
The following is a quick example (this is a system to avoid an explicit nested mapping definition):<br>
```java
public class Encapsulate {

	private User user;
	
        public Encapsulate(){
           user = new User();
        }

        // getter and setter..

        public static class User {
		
           private String name;
           private String surname;
           private String address;
           private String number;
                
           // getter and setter..
        }
}
```
And
```java
public class Flatten {

        private String name;
        private String surname;
        private String address;
        private String number;

        //getter and setter..
}
```
My purpose is to map Flatten in Encapsulate and viceversa.<br>
With any mapper you are obliged to define every relationship, in this case:<br>
<br>
user.name = name<br>
user.surname = surname<br>
etc..<br>
<br>
With JMapper all you need are two methods that define a mapping for each direction:<br>
```java
@JGlobalMap("user")
public class Flatten {

	private String name;
	private String surname;
	private String address;
	private String number;

	@JMapConversion(to={"user"},type=Type.DYNAMIC,avoidSet=true)
	public static String fromDestConversion(){
		return "${destination}.${source.set}(${source});";
	}
	
	@JMapConversion(from={"user"},type=Type.DYNAMIC)
	public static String fromSourceConversion(){
		return "return ${source}.${destination.get}();";
	}

	//getter and setter..
}
```
or in XML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<jmapper xmlns="https://jmapper-framework.googlecode.com"
	xmlns:xsi="https://jmapper-framework.googlecode.com/svn"
	xsi:noNamespaceSchemaLocation="https://jmapper-framework.googlecode.com/svn/jmapper-1.3.1.xsd">

   <class name="package.Encapsulate">
      <global>
         <value name="user"/>
      </global>
      <attribute name="name" get="gName" set="sName"/>
      <conversion name="fromFlatten" from="name,surname,address,number" type="DYNAMIC" avoidSet="true">
         ${destination}.${source.set}(${source});
      </conversion>
      <conversion name="fromEncapsulate" from="user" type="DYNAMIC">
         return ${source}.${destination.get}();
      </conversion>
   </class>
</jmapper>
```
This mapping suppose that:<br>
* from Flatten to Encapsulate the set method name is the same for both<br>
* from Encapsulate to Flatten the get method name is the same for both</blockquote>

*with these precautions you can add new fields, on the classes used, without having to put hands to the configuration*.