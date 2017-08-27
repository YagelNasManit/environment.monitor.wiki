# Implementation of environment monitor status extension

Existing environment tracking tools provide various approaches for definition of resources to be evaluated and evaluation process itself starting from web interfaces finishing with tool specific DSL.   
environment.monitor promotes another philosophy, and implies doing stuff in familiar manner for technical people.
 
Therefore status collector extension is implemented in a form of regular JAR file.

Example of status check extension can be found here: 
[environment.monitor test extension](https://github.com/YagelNasManit/environment.monitor.test.extension/tree/master/src/main/java/org/yagel/environment/monitor/test/plugin/status/provider)
### 1. Create project 



To start implementation of status extension you need to create java project either using Maven, Gradle or any other build suitable tool.

### 2. Add Environment Monitor Maven Repository and include plugins dependency.

environment.monitor provides base classes skeleton for status extension. To make them available in your project include environmen.monitor maven repo and dependencies.  

#### Maven configuration:

```xml
    <repositories>
        <repository>
            <id>monitor-mvn-repo</id>
            <url>https://raw.github.com/YagelNasManit/environment.monitor/mvn-repo/</url>
            <snapshots>
                <enabled>true</enabled>
                <updatePolicy>always</updatePolicy>
            </snapshots>
        </repository>
    </repositories>
    
    ...
    
    <dependency>
           <groupId>org.yagel</groupId>
           <artifactId>environment.monitor.plugins</artifactId>
           <version>${env.monitor.version}</version>
     </dependency>
    
```

#### Gradle configuration:

```groovy
repositories {
    maven {
        url "https://raw.github.com/YagelNasManit/environment.monitor/mvn-repo"
    }
}

...

dependencies{
    compile group: 'org.yagel', name: 'environment.monitor.plugins', version: '${env.monitor.version}'
}

```

### 3. Implement status check mechanism

To implement status check mechanism you need to implement only several abstractions environment.monitor requires: 
 MonitorStatusCollector and MonitorStatusCollectorLoader.

- *MonitorStatusCollector* responsible for execution of status checks for particular environment and passing results to environment.monitor.
- *MonitorStatusCollectorLoader* is basically a factory responsible for manufacturing of correct MonitorStatusCollector for particular environment.



#### MonitorStatusCollector:
```java
public interface MonitorStatusCollector {
  Set<ResourceStatus> updateStatus();
}
``` 

*MonitorStatusCollector*  contains single method, that performs checks and returns collection of results. 
*updateStatus* is called by monitor server on regular basis to acknowledge latest resources statuses.

#### MonitorStatusCollectorLoader:

```java
public interface MonitorStatusCollectorLoader {
  MonitorStatusCollector loadCollector(EnvironmentConfig config);
}
```

*MonitorStatusCollectorLoader* also contains single method -  *loadCollector* that uses EnvironmentConfiguration (description of environment to be checked) to create proper MonitorStatusCollector.
*loadCollector* method is called for each environment defined in configuration file (which will be discussed further).
EnvironmentConfig is passed by monitor server itself. 
Monitor server uses *loadCollector* during initialization.


There are no particular requirement regarding where MonitorStatusCollectorLoader with corresponding MonitorStatusCollector (or multiple collectors) should be stored.
environment.monitor will lookup them in classpath.
 
### 4. Define EnvMonitor.xml 

environment.monitor is configured via file named EnMonitor.xml, that should be stored in root resources folder of status extension jar (i.e. *src/main/resources*).

General structure of EnMonitor.xml represented below:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<monitorConfig>
    <environments>
        <evnName>{Env name to be represented on UI}</evnName>
        <host>{environmnet host name}</host>
        <taskDelay>{task delay in seconds}</taskDelay>
        <appVersion>1</appVersion>
        <checkedResources>
            <resource>{Checked Resource ID#1}</resource>
            <resource>{Checked Resource ID#2}</resource>
            ...
        </checkedResources>
        <additionalProperties>
            <entry>
                <key>{PropName#1}</key>
                <value>{PropValue#1}</value>    
            </entry>
            <entry>
                <key>{PropName#2}</key>
                <value>{PropValue#2}</value>    
            </entry>
            ...
        </additionalProperties>
    </environments>
    ...
</monitorConfig>
```

### 5. Build Jar file.
