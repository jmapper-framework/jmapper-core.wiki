> under construction

The annotations are useful generally to write least possible, this type of configuration is base on **DRY principle**.

> DRY = [Don't Repeat Yourself](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

This means that the existing code is used as much possible to avoid a repetition in the configuration.<br>
This type of configuration is very useful in case of hierarchy of classes.<br>
For understand the power under this feature will be proposed a possible real case.<br>

We will go to analyze this hierarchy:
```java
                                     ________
                                     |      |
                                     | Role |
                                     |______|
                        ________________|_________________
                    ____|____        ___|____        ____|_____
                    |       |        |      |        |        |
                    | Admin |        | User |        | Viewer |  
                    |______ |        |______|        |________|
               ________|_________           
         ______|_____    _______|_____
         |          |    |           |
         | DB Admin |    | Web Admin |
         |__________|    |___________|
```