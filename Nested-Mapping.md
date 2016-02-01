In some cases you need to map fields located on different levels.
<br>**Since the 1.5.0 version** is possible define the nested mapping following a syntax equal to expression language and placeholders currently used to define static/dynamic conversions: ```${field.nestedField}```.<br>
This allows to distinguish it from the normal mapping and from regex usage.

### example
```java
public class Flatten {

	@JMap("${nested2.nested3.nested4}")
	private String field;

        //get and set..
}

public class Nested {

	private Nested2 nested2;

        // get and set..

}
public class Nested {

	private Nested3 nested3;

        // get and set..

}

public class Nested3 {

	private String nested4;

        // get and set..

}
```