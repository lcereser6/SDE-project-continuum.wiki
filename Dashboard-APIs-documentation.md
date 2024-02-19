#### Trigger action
* URL : `<url_for_dashboard>/trigger_action`
* METHOD : `POST`
* REQUEST PARAMETERS : 

| Parameter |Type|Description|
|-------|-------|-------|
|repo_name|string|Name of the repo to perform the action on|
|action_type|string|Type of action to perform|

* RESPONSE: status (e.g. 200)


#### Get logs
* URL : `<url_for_dashboard>/logs`
* METHOD : `GET`
* PARAMETERS : 

| Parameter |Type|Description|
|-------|-------|-------|
|action_uid|string|Unique identifier of the logs to get|
|service|string|Type of service of the log|

* RESPONSE:
```
[{"time":string, "log_text":string}]
````



