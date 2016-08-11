The method getDestination belongs to JMapper class and it has several signatures that use the `NullPointerControl` and `MappingType` enumerations and always return the destination instance.
These signatures allow both creation and enrichment of the destination instance.

## Creation signatures

The methods described here, allow the creation of the destination instance.
```java
jmapper.getDestination(source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`SOURCE`|
|`MappingType` Destination|`ALL_FIELDS`|
|`MappingType` Source|`ALL_FIELDS`|



```java
jmapper.getDestinationWithoutControl(source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`NOT_ANY`|
|`MappingType` Destination|`ALL_FIELDS`|
|`MappingType` Source|`ALL_FIELDS`|



```java
jmapper.getDestination(source, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`SOURCE`|
|`MappingType` Destination|`ALL_FIELDS`|
|`MappingType` Source|`mtSource`|



```java
jmapper.getDestination(source, nullPointerControl, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`nullPointerControl`|
|`MappingType` Destination|`ALL_FIELDS`|
|`MappingType` Source|`mtSource`|

## Enrichment signatures

The methods described here, allow the enrichment of the destination instance.

**IMPORTANT!** _the destination instance is directly manipulated, its return is just a convenience_

```java
jmapper.getDestination(destination, source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`ALL`|
|`MappingType` Destination|`ALL_FIELDS`|
|`MappingType` Source|`ALL_FIELDS`|



```java
jmapper.getDestinationWithoutControl(destination, source);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`NOT_ANY`|
|`MappingType` Destination|`ALL_FIELDS`|
|`MappingType` Source|`ALL_FIELDS`|



```java
jmapper.getDestination(destination, source, mtDestination, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`ALL`|
|`MappingType` Destination|`mtDestination`|
|`MappingType` Source|`mtSource`|



```java
jmapper.getDestination(destination, source, nullPointerControl, mtDestination, mtSource);
```
Default parameters:

|Enumeration|value|
|:-------------|:----------|
|`NullPointerControl`|`nullPointerControl`|
|`MappingType` Destination|`mtDestination`|
|`MappingType` Source|`mtSource`|