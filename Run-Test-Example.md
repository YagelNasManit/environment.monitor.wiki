## Running Environment Monitor Test

#### 1. Download & install MongoDB
#### 2. Download last version of Environment monitor  [Link](https://github.com/YagelNasManit/environment.monitor/raw/mvn-repo/org/yagel/environment.monitor.server/2.0.0/environment.monitor.server-2.0.0.jar)
#### 3. Download test monitor collector plugin [Link](https://github.com/YagelNasManit/environment.monitor/blob/mvn-repo/org/yagel/environment.monitor.test.extension/2.0.0/environment.monitor.test.extension-2.0.0.jar?raw=true)

#### 4. Start mongodb before running monitor application

``` shell
 mongod -dbpath {path_where_mongo_db_will_be stored}
 ```
#### 5. Run war as common java application using:  
``` shell
java -Dplugin.jar.location="{path_to_plugin_jar}/{plugin_jar_name}.jar" 
-jar  {path_to_monitor_server_jar}/environment.monitor.server-{x.x.x}.jar
```




#### 6. Go to localhost:8080. Environment monitor is up and running.
