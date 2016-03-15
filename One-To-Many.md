> In this section will be discussed in detail the oneToMany signature, to understand how it works please visit [explicit relations](https://github.com/jmapper-framework/jmapper-core/wiki/Explicit-Relations) wiki page.

The method oneToMany belongs to `RelationalJMapper` class and it has several signatures that use the `NullPointerControl` and `MappingType` enumerations and always return the destination instance.
These signatures allow both creation and enrichment of the destination instance.

## Creation signatures

The methods described here, allow the creation of the destination instance.<br/>
It is necessary to declare the target class for the use of these methods.

```java
relationalJMapper.oneToMany(Class1.class, source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`SOURCE`|
|Destination `MappingType`|`ALL_FIELDS`|
|Source `MappingType`|`ALL_FIELDS`|

```java
relationalJMapper.oneToManyWithoutControl(Class1.class, source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`NOT_ANY`|
|Destination `MappingType`|`ALL_FIELDS`|
|Source `MappingType`|`ALL_FIELDS`|

```java
relationalJMapper.oneToMany(Class1.class, source, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`SOURCE`|
|Destination `MappingType`|`ALL_FIELDS`|
|Source `MappingType`|`mtSource`|

```java
relationalJMapper.oneToMany(Class1.class, source, nullPointerControl, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`nullPointerControl`|
|Destination `MappingType`|`ALL_FIELDS`|
|Source `MappingType`|`mtSource`|

## Enrichment signatures

The methods described here, allow the enrichment of the destination instance.

**Do not need to declare the destination class**, because it's retrieved from the instance passed in input.

**IMPORTANT!** _the destination instance is directly manipulated, its return is just a convenience_

```java
relationalJMapper.oneToMany(destination, source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`ALL`|
|Destination `MappingType`|`ALL_FIELDS`|
|Source `MappingType`|`ALL_FIELDS`|

```java
relationalJMapper.oneToManyWithoutControl(destination, source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`NOT_ANY`|
|Destination `MappingType`|`ALL_FIELDS`|
|Source `MappingType`|`ALL_FIELDS`|

```java
relationalJMapper.oneToMany(destination, source, mtDestination, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`ALL`|
|Destination `MappingType`|`mtDestination`|
|Source `MappingType`|`mtSource`|

```java
relationalJMapper.oneToMany(destination, source, nullPointerControl, mtDestination, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`nullPointerControl`|
|Destination `MappingType`|`mtDestination`|
|Source `MappingType`|`mtSource`|