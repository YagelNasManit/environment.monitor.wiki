#Running environment monitor as standalone application

Environment monitor can be run as standalone application (uber war, with no need to install and manage servlet containers). 
For this purpose [Jetty Console Plugin](https://github.com/eirbjo/jetty-console) is used. 

To run environment monitor as standalone application please follow next steps:

1. Download & install MongoDB
2. Download last version of Environment monitor self executable WAR [Link](https://github.com/YagelNasManit/environment.monitor/blob/mvn-repo/org/yagel/environment.monitor.ui/1.0-SNAPSHOT/environment.monitor.ui-1.0-20170613.124742-1-jetty-console.war?raw=true)
3. Start mongodb before running monitor application

```
 mongod -dbpath {path_where_mongo_db_will_be stored}
 ```
3. Run war as common java application using:  
```
java -Dplugin.jar.location="{path_to_plugin_jar}/{plugin_jar_name}.jar" -jar  {path_to_monitor_executable_war}/environment.monitor.ui-1.0-SNAPSHOT-jetty-console.war
```

As the result simple UI with be opened with options to select server port, start and stop server. 

[[/images/jetty_console_plugin_view.png|Jetty Console View]]

If you would not like to have many windows opened, --headless option can be used. 

```
java -Dplugin.jar.location="{path_to_plugin_jar}/{plugin_jar_name}.jar" -jar  {path_to_monitor_executable_war}/environment.monitor.ui-1.0-SNAPSHOT-jetty-console.war --headless
```

List of all available options can be extracted with: --help command.

```
java  -jar  {path_to_monitor_executable_war}/environment.monitor.ui-1.0-SNAPSHOT-jetty-console.war --help
```

More info on jetty console plugin & it`s API: [Jetty Console](https://github.com/eirbjo/jetty-console)

4. That`s it.


#Deploying environment monitor into servlet container

//TBD