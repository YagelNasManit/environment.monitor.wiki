# Environment monitor REST API


### monitor configuration

| Endpoint  | Description |
| ------------- | ------------- |
| GET `/config/environments`  | Returns current active environments configuration  |


### environment status

| Endpoint  | Query params | Description |
| ------------- | ------------- | ------------- |
| GET `/environment/status/current`  | | Returns last updated status for all active environments  |
| GET `/environment/status/current/{environmentName}`  | | Returns last updated status for particular environment  |
| GET `/environment/status/aggregated/{environmentName}` | `resources` - comma separated list of resource id's to aggregate data , `startDate` - ISO formatted aggregation timeframe start ,`endDate` - ISO formatted aggregation timeframe end | Returns aggregated status for particular environment  |




each environment status endpoint

### resource status

| Endpoint | Query Params | Description |
| ------------- | ------------- | ------------- |
| GET `/resource/status/{environmentName}/{resourceId}` | `startDate` - ISO formatted  timeframe start ,`endDate` - ISO formatted  timeframe end  | Returns resource status list for particular environment for particular time frame  |
