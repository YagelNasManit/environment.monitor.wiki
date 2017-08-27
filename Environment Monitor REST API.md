# Environment monitor REST API


### monitor configuration

| Endpoint  | Query params | Description | Example |
| ------------- | ------------- |------------- | ------------- |
| GET `/config/environments`  | | Returns current active environments configuration  | http://{hostname}/config/environments |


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
