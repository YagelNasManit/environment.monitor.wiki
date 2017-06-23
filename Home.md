## environment monitor base structure


[[/images/monitor_structure_highlevel.png|]]


On very basic level environment monitor consists of 3 main components: 

* ### Environment Monitor WAR 
Environment Monitor WAR is the "core" of environment monitor. 
It provides root functions like: scheduled jobs pool for contiguous environment state tracking, results persistence  logic, [WEB UI](https://github.com/YagelNasManit/environment.monitor/wiki/Dashboards)  and [RESTful WEB Services](https://github.com/YagelNasManit/environment.monitor/wiki/Environment-Monitor-REST-API) for representation and tracking of environment health over time.  
Environment Monitor WAR relies on Status check JAR, where logic responsible for definition of resources & status checks should be defined.

REST API docs: [RESTful WEB Services](https://github.com/YagelNasManit/environment.monitor/wiki/Environment-Monitor-REST-API)

* ### Status check JAR 
Status check JAR can be considered as a "plugin" that each monitor consumer should implement in order to provide environment monitor with resources & logic for evaluation of their state.
Status check plugin enables monitor to be customizable for any project needs including resource types, count, etc.
  
Implementation of status check extension for environment monitor: [Status Extension Implementation](https://github.com/YagelNasManit/environment.monitor/wiki/Status-Extension-Implementation)  
  
* ### Database 
Storage that Monitor WAR uses for persistence of resource checks results over time. 



