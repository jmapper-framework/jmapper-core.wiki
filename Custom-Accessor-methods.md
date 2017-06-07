It is not always possible to comply with the get and set prefixes, for this reason we have introduced this new important feature.<br>We can do this in:
* Annotation with `@JMapAccessor`,
* XML with `get` and `set` attributes in the `attribute` and `value` nodes,
* API with `customGet` and `customSet` methods that belong to the `TargetAttribute` and `LocalAttribute` classes.

## Annotation

It's possible to use `@JMapAccessor` on field and on class.<br>
It containts three parameters:

<ul><li><b>name</b>: (Optional) the name of the field that has custom accessor methods, if you not define it, JMapper assumes that the custom methods refer to the field itself
</li><li><b>get</b>: (Optional) Permits to define a custom get method
</li><li><b>set</b>: (Optional) Permits to define a custom set method
</li><li><b>classes</b>: (Optional) allows to limit the configuration to a range of classes
</li></ul>

```java
Class Bean {

   @JMapAccessor(get="SpecialGetField",set="SpecialSetField")
   @JMap("targetField")
   String field;

   public String SpecialGetField(){
      return field;
   }

   public void SpecialSetField(String field){
      this.field = field;
   }

}
```

As you can see custom accessor methods are easy to use, in this case we want to define get/set methods for that field (for this reason the name is optional), by default Jmapper associates custom methods to the field that declares it.<br>You can use `@JMapAccessor` to define custom methods for the opposite field, follow an example:

```java
Class DestBean {

   @JMapAccessor(name="srcField",get="SpecialGetField",set="SpecialSetField")
   @JMap("srcField")
   String destField;

}

Class SrcBean {

   String srcField;

   public String SpecialGetField(){
      return srcField;
   }
   public void SpecialSetField(String field){
      this.srcField= field;
   }
}
```

You can do the two operations together, with `@JMapAccessors`:

```java
Class DestBean {

   @JMapAccessors({
      @JMapAccessor(name="srcField",get="SpecialGetField",set="SpecialSetField")
      @JMapAccessor(get="SpecialGetField",set="SpecialSetField")
   })
   @JMap("srcField")
   String destField;
   
   public String SpecialGetField(){
      return destField;
   }

   public void SpecialSetField(String field){
      this.destField= field;
   }
}

Class SrcBean {

   String srcField;

   public String SpecialGetField(){
      return srcField;
   }

   public void SpecialSetField(String field){
      this.srcField= field;
   }
}
```

<b>IMPORTANT!</b>   <i>The definition of custom accessor methods for the opposite field has less visibility of the same definition on the field itself.</i>

Example:

```java
Class DestBean {

   @JMapAccessors({
      @JMapAccessor(name="srcField",get="UNREAD",set="SpecialSetField")
      @JMapAccessor(get="SpecialGetField",set="SpecialSetField")
   })
   @JMap("srcField")
   String destField;
   
   public String SpecialGetField(){
      return destField;
   }

   public void SpecialSetField(String field){
      this.destField= field;
   }
}

Class SrcBean {

   @JMapAccessor(get="SpecialGetField")
   String srcField;

   public String SpecialGetField(){
      return srcField;
   }

   public void SpecialSetField(String field){
      this.srcField= field;
   }
}
```
You can do the same things on class:

```java
@JMapAccessors({
      @JMapAccessor(name="srcField",get="UNREAD",set="SpecialSetField")
      @JMapAccessor(name="destField",get="SpecialGetField",set="SpecialSetField")
   })
   Class DestBean {

   @JMap("srcField")
   String destField;
   
   public String SpecialGetField(){
      return destField;
   }

   public void SpecialSetField(String field){
      this.destField= field;
   }
}

Class SrcBean {

   @JMapAccessor(get="SpecialGetField")
   String srcField;

   public String SpecialGetField(){
      return srcField;
   }

   public void SpecialSetField(String field){
      this.srcField= field;
   }
}
```

<b>classes</b> parameter permits to avoid cases where target and mapped fields have the same name for example:

```java
public class Destination{
        
   @JMapAccessors({
     @JMapAccessor(name="field",get="get",set="set", classes={Source.class}),
     @JMapAccessor(name="field",get="get",set="set", classes={Destination.class})
   })
   private String field;
}
```
<b>IMPORTANT!</b>   <i>@JMapAccessor on class has major visibility of @JMapAccessor on field.</i>

## XML

In xml configuration you can add the get/set custom methods in the attribute node, both in the current attribute and in the target attribute:

```xml
...
<class  name="destBean">
   <attribute name="dField" get="getDestField" set="setDestField">
      <value name="sField" get="UNREAD" set="setSrcField"/>
   </attribute>
</class>
<class  name="srcBean">
   <attribute name="sField" get="getsField" />
</class>
...
```

<b>IMPORTANT!</b>   <i>The definition of custom accessor methods for the opposite field has less visibility of the same definition on the field itself.</i>

You can do the same work with global node:

```xml
...
<class  name="DestBean">
   <global>
      <value name="sField" get="getSrcField" />
      <attributes>
         <attribute name="dField" get="getDestField" set="setDestField"/>
      </attributes>
   </global>
   <attribute name="dField" get="UNREAD" set="UNREAD"/>
</class>
...
```

<b>IMPORTANT!</b>   <i>The custom methods definition on global node has major visibility of it on attribute node.</i>

## API
The methods that permit to define custom get/set methods are `customGet` and `customSet` that belong to `Attribute`, `LocalAttribute` and `TargetAttribute` classes.<br>
An example:
```java
...
import static com.googlecode.jmapper.api.JMapperAPI.*;
...

JMapperAPI jmapperAPI = new JMapperAPI()
    .add(mappedClass(MyClass.class)
             .add(global()
                  .excludedAttributes(
                        localAttribute("localField")
                              .customGet("customGetMethod")
                              .customSet("customSetMethod")))                      
             .add(attribute("sField1")
                   .customSet("customSetMethod")
                   .customGet(""customGetMethod")
                   .value(targetAttribute("targetField")
                             .customGet("customGetMethod")
                             .customSet("customSetMethod"))
```
the methods that permit to use customGet and customSet are `attribute`, `localAttribute` and `targetAttribute`.
<br>It's possibile to use a signature with the three parameters: name and the custom get/set methods, as shown below:
```java
.attribute("attribute", "customGetMethod", "customSetMethod) 
.localAttribute("attribute", "customGetMethod", "customSetMethod) 
.targetAttribute("attribute", "customGetMethod", "customSetMethod)
```