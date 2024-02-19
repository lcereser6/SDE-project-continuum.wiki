## Trigger Deploy
* URL    : `<url_for_orchestrator>/api/v1/trigger-deploy`
* METHOD : `POST`
* REQUEST PARAMETERS :

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the previous step ['OK' or 'ERROR']      |
| action_uid    | string        | Unique identifier of the action to be performed      |
| image_tag     | string        | Name of the image to deploy      |

* RESPONSE PARAMETERS : 

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the step performed ['OK' or 'ERROR']      |
| image_tag     | string        | Name of the image deployed      |

