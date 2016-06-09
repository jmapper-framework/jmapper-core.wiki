Example of JMapper configuration:
```xml
<bean id="jmapper" class="com.googlecode.jmapper.JMapper">
   <constructor-arg><value>package.Destination</value></constructor-arg>
   <constructor-arg><value>package.Source</value></constructor-arg>
   <constructor-arg><value>ChooseConfig.SOURCE</value></constructor-arg>
   <constructor-arg><value>com/myapplication/xml/jmapper.xml</value></constructor-arg>
</bean>
```
Example of RelationalJMapper configuration:
```xml
<bean id="relationalJmapper" class="com.googlecode.jmapper.RelationalJMapper">
   <constructor-arg><value>package.ConfiguredBean</value></constructor-arg>
   <constructor-arg><value>com/myapplication/xml/jmapper.xml</value></constructor-arg>
</bean>
```