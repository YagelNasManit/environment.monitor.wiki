## Running Environment Monitor Test

### 1. Download & install MongoDB
### 2. Download last version of Environment monitor self executable WAR [Link](https://github.com/YagelNasManit/environment.monitor/blob/mvn-repo/org/yagel/environment.monitor.ui/1.0-SNAPSHOT/environment.monitor.ui-1.0-20170613.124742-1-jetty-console.war?raw=true)
### 3. Download test monitor collector plugin [Link](https://github.com/YagelNasManit/environment.monitor.test.extension/blob/mvn-repo/org/yagel/environment.monitor.test.extension/1.0-SNAPSHOT/environment.monitor.test.extension-1.0-20170621.165613-1.jar?raw=true)

### 4. Start mongodb before running monitor application

``` shell
 mongod -dbpath {path_where_mongo_db_will_be stored}
 ```
### 5. Run war as common java application using:  
``` shell
java -Dplugin.jar.location="{path_to_plugin_jar}/{plugin_jar_name}.jar" 
-jar  {path_to_monitor_executable_war}/environment.monitor.ui-1.0-SNAPSHOT-jetty-console.war
```

As the result simple UI with be opened with options to select server port, start and stop server. 

[[/images/jetty_console_plugin_view.png|width =300px]]


### 6. Start environment monitor by pressing "Start" button. Environment monitor is up and running.
