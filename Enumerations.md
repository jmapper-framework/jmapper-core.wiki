There are two enumerations that help the developer to simplify the work and are: `NullPointerControl` and `MappingType`.
This enumerations allow to control the instances in input and apply a specific logical mapping.
They are passed as input to [getDestination](https://github.com/jmapper-framework/jmapper-core/wiki/getDestination-method), [manyToOne](https://github.com/jmapper-framework/jmapper-core/wiki/Many-To-One) and [oneToMany](https://github.com/jmapper-framework/jmapper-core/wiki/One-To-Many) methods.<br>

<h2>NullPointerControl</h2>
This enumeration verifies that the objects passed in input are valued, if not, a null will be returned.<br>This enumeration allows to handle cases in which a field not valorized represents an error and where you want to avoid more controls to optimize performance.<br>The values of `NullPointerControl` are:<br>
<table><tr><td>NullPointerControl.DESTINATION</td><td>only destination will be controlled</td></tr>
<tr><td>NullPointerControl.SOURCE     </td><td>only source will be controlled     </td></tr>
<tr><td>NullPointerControl.ALL        </td><td>both instances will be checked     </td></tr>
<tr><td>NullPointerControl.NOT_ANY    </td><td>neither                            </td></tr></tbody></table>

<h2>MappingType</h2>
This enumeration allows you to define which mode of mapping to apply.<br>This feature is useful when you want to enrich destination.<br>MappingType can be used for both instances.<br>
<br>
<b>IMPORTANT!</b> <i>JMapper not apply these mapping types to primitive variables, because they can not be null</i>

The values of `MappingType` are:

<table><tr><td>MappingType.ALL_FIELDS</td><td>all fields will be included in the mapping</td></tr>
<tr><td>MappingType.ONLY_VALUED_FIELDS</td><td>only valued fields will be included in the mapping</td></tr>
<tr><td>MappingType.ONLY_NULL_FIELDS</td><td>only null fields will be included in the mapping</td></tr></tbody></table>

the possible combinations are summarized in the following table:

```java
destinationField = "DESTINATION"
sourceField = "SOURCE"
```

<table><thead><th>Destination MappingType</th><th>Source MappingType</th><th>Destination field</th></thead><tbody>
<tr><td>ALL_FIELDS</td><td>ALL_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ALL_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ALL_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ALL_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ALL_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>"DESTINATION"</td></tr></tbody></table>

```java
destinationField = null
sourceField = "SOURCE"
```

<table><thead><th>Destination MappingType</th><th>Source MappingType</th><th>Destination field</th></thead><tbody>
<tr><td>ALL_FIELDS</td><td>ALL_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ALL_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ALL_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ALL_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"SOURCE"</td></tr>
<tr><td>ALL_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>null</td></tr></tbody></table>

```java
destinationField = "DESTINATION"
sourceField = null
```

<table><thead><th>Destination MappingType</th><th>Source MappingType</th><th>Destination field</th></thead><tbody>
<tr><td>ALL_FIELDS</td><td>ALL_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ALL_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ALL_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ALL_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ONLY_VALUED_FIELDS</td><td>"DESTINATION"</td></tr>
<tr><td>ALL_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_VALUED_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>null</td></tr>
<tr><td>ONLY_NULL_FIELDS</td><td>ONLY_NULL_FIELDS</td><td>"DESTINATION"</td></tr></tbody></table>

<h1>Examples</h1>

To better understand its use see the [enumeration usage](https://github.com/jmapper-framework/jmapper-core/wiki/Advanced-Enumeration-Examples) page.