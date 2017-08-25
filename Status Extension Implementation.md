# Implementation of environment monitor status extension

Existing environment tracking tools provide various approaches for definition of resources to be evaluated and evaluation process itself starting from web interfaces finishing with tool specific DSL.   
environment.monitor promotes another philosophy, and implies doing stuff in familiar manner for technical people.
 
Therefore status collector extension is implemented in a form of regular JAR file.


### 1. Create project using any IDE of your choice. 
### 2. Add Environment Monitor Maven Repository and include plugins dependency.

Maven configuration:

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
```

```xml
 <dependency>
       <groupId>org.yagel</groupId>
       <artifactId>environment.monitor.plugins</artifactId>
       <version>${env.monitor.version}</version>
 </dependency>
```

Gradle configuration:

```groovy
repositories {
    maven {
        url "https://raw.github.com/YagelNasManit/environment.monitor/mvn-repo"
    }
}
```

```groovy
compile group: 'org.yagel', name: 'environment.monitor.plugins', version: '${env.monitor.version}'
```

### 3. Implement status check mechanism

environment.monitor provides simple interface to pull in, and structure status checks performed for each environment.
Signature is represented below:

```java
public interface MonitorStatusCollectorLoader {
  MonitorStatusCollector loadCollector(EnvironmentConfig config);
}
```

MonitorStatusCollectorLoader contains single method -  loadCollector that takes EnvironmentConfiguration - (description of environment to be checked) as the input, and returns MonitorStatusCollector instance - basically "resources checker". 
loadCollector method will be called for each environment defined in configuration file which will be discussed further, and should return corresponding resource checker instance.

EnvironmentConfig will be populated by monitor server itself, so here is nothing to worry about, but MonitorStatusCollector needs a deeper look. 

Signature of MonitorStatusCollector:
```java
public interface MonitorStatusCollector {
  Set<ResourceStatus> updateStatus();
}
``` 

As we can see it also contains single method, that returns collection of resource status checks. This method will be called on regular basis to acknowledge latest resources statuses. 

### 4. Define EnvMonitor.xml 

environment.monitor configuration is stored in file named EnMonitor.xml, that should be stored in root resources folder of status extension jar.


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
