## Trigger test
* URL    : `<url_for_orchestrator>/api/v1/trigger-test`
* METHOD : `POST`
* REQUEST PARAMETERS :

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the previous step ['OK' or 'ERROR']      |
| action_uid    | string        | Unique identifier of the action to be performed      |

* RESPONSE PARAMETERS :

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the step ['OK' or 'ERROR']      |