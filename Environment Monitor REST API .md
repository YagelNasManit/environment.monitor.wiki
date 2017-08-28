# Environment monitor REST API

1. Monitor Configuration
2. Current environment status
3. Aggregated environment status
4. Resource status over time



## 1. Monitor Configuration

### Description

Service enables monitor users to retrieve information regarding active environment.monitor environments and resource that are checked. 

### Request

Supported operations: `GET`

### Headers
Accept: application/json

### Response

Returns list of current active environments along with resources checked for each particular environment.

### Available parameters

| Name  | Type | Obligation | Details |
| ------------- | ------------- |------------- | ------------- |


### Example
GET `http://{hostname}/config/environments`




### 2. Current environment status


### Description

Service returns results of latest environment checks for all active environments or single environment passed as path variable. 

### Request

Supported operations: `GET`

### Headers
Accept: application/json

### Response

Returns list of current active environments along with resources checked for each particular environment.

### Available parameters

| Name  | Type | Obligation | Details |
| ------------- | ------------- |------------- | ------------- |
|environmentName|String|optional|environmentName as defined in EnvMonitor.xml|


### Example
GET `http://{hostname}/environment/status/current`
GET `http://{hostname}/environment/status/current/{environmentName}`


## 3. Aggregated environment status






### environment status

| Endpoint  | Query params | Description | Example |
| ------------- | ------------- | ------------- | ------------- |
| GET `/environment/status/current`  | | Returns last updated status for all active environments  | http://{hostname}/environment/status/current |
| GET `/environment/status/current/{environmentName}`  | | Returns last updated status for particular environment  |http://{hostname}/status/current/dev |
| GET `/environment/status/aggregated/{environmentName}` | `resources` - comma separated list of resource id's to aggregate data , `startDate` - ISO formatted aggregation timeframe start ,`endDate` - ISO formatted aggregation timeframe end | Returns aggregated status for particular environment  | http://{hostname}/environment/status/aggregated/dev?startDate=2017-08-26T21:00:00.000Z&endDate=2017-08-27T19:56:03.834Z |




each environment status endpoint

### resource status

| Endpoint | Query Params | Description | Example |
| ------------- | ------------- | ------------- | ------------- |
| GET `/resource/status/{environmentName}/{resourceId}` | `startDate` - ISO formatted  timeframe start ,`endDate` - ISO formatted  timeframe end  | Returns resource status list for particular environment for particular time frame  | http://{hostname}/resource/status/dev/resource1?startDate=2017-08-26T21:00:00.000Z&endDate=2017-08-27T19:58:23.084Z|
