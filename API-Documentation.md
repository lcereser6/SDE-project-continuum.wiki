API documentation for Continuum project. Only the dashboard API are accessible, due to docker-compose configuration.

## Dashboard APIs

## Orchestrator APIs

## Database Proxy APIs
#### Read action
* URL    : `<url_for_db_proxy>/api/v1/trigger-build`
* METHOD : `POST`
* REQUEST PARAMETERS :

## Builder APIs
#### Trigger Build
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



## Scanner APIs
#### Trigger Scan
* URL    : `<url_for_orchestrator>/api/v1/trigger-scan`
* METHOD : `POST`
* REQUEST PARAMETERS :

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the previous step ['OK' or 'ERROR']      |
| action_uid    | string        | Unique identifier of the action to be performed      |
| image_tag     | string        | Name of the image to scan |

* RESPONSE PARAMETERS

| Parameter     | Type          | Description|
| ------------- |:-------------:| ----------:|
| status        | string        | Status of the step performed['OK' or 'ERROR']      |
| image_tag     | string        | Name of the image scanned |

## Deployer APIs
#### Trigger Deploy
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


## Tester APIs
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
