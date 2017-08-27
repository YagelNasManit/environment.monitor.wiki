# Environment monitor REST API


### monitor configuration

| Endpoint  | Description |
| ------------- | ------------- |
| GET /config/environments  | Returns current active environments configuration  |


### environment status

| Endpoint  | Description |
| ------------- | ------------- |
| GET /environment/status/current  | Returns last updated status for all active environments  |
| GET /environment/status/current/{environmentName}"  | Returns last updated status for particular environment  |
| GET /environment/status/aggregated/{environmentName}"  | Returns aggregated status for particular environment  |


### resource status

| Endpoint  | Description |
| ------------- | ------------- |
| GET /resource/status/{environmentName}/{resourceId}  | Returns resource status list for particular environment for particular time frame  |
