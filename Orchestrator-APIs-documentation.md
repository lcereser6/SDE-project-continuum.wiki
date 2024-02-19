#### Trigger action
* URL : `<url_for_orchestrator>/api/v1/trigger-action>`
* METHOD : `POST`
* REQUEST DATA: 

| Parameter | Type | Description |
| ----------- | ----------- |----------- |
| repo_name | String | name of the repository to perform the action on|
| oauth_token | Dict | Token Oauth git|
| jwt_token | String | JWT token|
| action_type | String | type of action to be performed|




*RESPONSE:
status code (e.g. 200)