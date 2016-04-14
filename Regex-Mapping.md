> under construction


```java
class Service1I{

   List<String> customersIds;

   // getter and setter...
}

class Service2I{

   Set<Integer> companyIds;

   // getter and setter...
}

class Service3I{

   TreeSet<String> supplierIds;

   // getter and setter...
}
```

As you can see the fields have different structures, JMapper handles all implicitly.
```java
class CommonLogicI{

   List<Integer> ids;

   // getter and setter...
}
```