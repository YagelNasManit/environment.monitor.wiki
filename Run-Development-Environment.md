## Requirements: 

#### environment monitor server: 
- MongoDB version 3+
- Maven 2 + 
- JDK 8+

#### environment monitor ui:
- Node.js v8.4.0 +
- NPM 5.3.0 +
- Angular CLI 1.3.1 +

## Pulling environment monitor to local environment:

```bash
 git clone https://github.com/YagelNasManit/environment.monitor.git
```

## Building and running environment monitor server:

By default  environment.monitor server is deployed to: http://localhost:8080

#### Build from commandline
```bash
mvn clean package
```
#### Run from command line:
```bash
java -Dplugin.jar.location=environment.monitor.test.extension/target/environment.monitor.test.extension-x.x.x.jar \
 -jar environment.monitor.server/target/environment.monitor.server-x.x.x.jar
```

#### Run from IDE: 
run org.yagel.monitor.api.Application, passing  plugin.jar.location system parameter


## Building and running environment monitor ui separatelly:

By default  environment.monitor UI is deployed to: http://localhost:8080: localhost:4200

#### Building from command line with angular cli:
```bash
cd environment.monitor.ui
ng build
``` 

#### Running from command line with angular cli: 
```bash
cd environment.monitor.ui
ng serve
```

#### Building from command line with npm:
```bash  
cd environment.monitor.ui
npm build
```

#### Running from command line with npm:
```bash 
cd environment.monitor.ui
npm start
```

## Building  and running environment monitor server with embedded ui:

By default  environment.monitor Server with embedded UI is deployed to: http://localhost:8080

#### Building environment monitor server with embedded ui
```bash
mvn clean package -P embed-amgular
```
#### Running environment monitor server with embedded ui
```bash
java -Dplugin.jar.location=environment.monitor.test.extension/target/environment.monitor.test.extension-x.x.x.jar \
-jar environment.monitor.server/target/environment.monitor.server-x.x.x.jar
```