## Trigger Build
* URL    : `<url_for_orchestrator>/api/v1/trigger-build`
* METHOD : `POST`
* REQUEST PARAMETERS :

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the previous step ['OK' or 'ERROR']      |
| action_uid    | string        | Unique identifier of the action to be performed      |
| repo_url      | string        | Url of the repository containing the imageto build      |
| repo_name     | string        | Name of the repository     |
| oauth_token   | string        | Oauth token to get the repository|
 
* RESPONSE PARAMETERS

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the step performed['OK' or 'ERROR']      |
| image_tag     | string        | Name of the image |


