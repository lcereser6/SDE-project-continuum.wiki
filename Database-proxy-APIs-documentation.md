#### Read actions

* URL : `<url_for_db_proxy>/api/v1/read-action/<repo>`
* METHOD : `GET`
* PARAMETERS : 

| Parameter |Type| Description |
| ----------- | ----------- | ----------- |
| repo | string | repository name to list action for |

* RETURNS : 
list of actions 

```
[{
"action_uid": string,
"git_user_uid": string,
"time_action_start": string,
"git_repo_uid": string,
"git_commit_hash": string,
"git_branch_name": string,
"git_repo_name": string,
"current_status": string,
"builder_status": string,
"tester_status": string,
"deployer_status": string,
"builder_eta": string,
"tester_eta": string,
"deployer_eta": string,
"action_type": string,
"scanner_status": string,
"scanner_eta": string
}]
```

#### Write action

* URL : `<url_for_db_proxy>/api/v1/write-action`
* METHOD : `POST`
* PARAMETERS : 

| Parameter |Type| Description | 
| ----------- | ----------- | ----------- | 
action_uid| string | Unique identifer for the action |
git_user_uid| string | Unique identifier for the user |
time_action_start| string | Time when the action started |
git_repo_uid| string | Unique identifier for the repository |
git_commit_hash| string | Commit hash |
git_branch_name| string | Branch name |
git_repo_name| string | Repository name |
current_status| string | Current status of the action |
builder_status| string | Status of the builder |
tester_status| string | Status of the tester |
deployer_status| string | Status of the deployer |
builder_eta| string | Estimated time of arrival for the builder |
tester_eta| string | Estimated time of arrival for the tester |
deployer_eta| string | Estimated time of arrival for the deployer |
action_type| string | Type of the action |
scanner_status| string | Status of the scanner |
scanner_eta| string | Estimated time of arrival for the scanner |

* RETURNS : 
Status code (e.g. 200)

#### Update action

* URL : `<url_for_db_proxy>/api/v1/update-action`
* METHOD : `POST`
* PARAMETERS : 

| Parameter |Type| Description | 
| ----------- | ----------- | ----------- | 
| status_name | String |name of the status field of the service to update|
| eta_name | String |name of the eta field of the service to update |
| status | String | status value |
| eta | String | eta value|
| action_uid| String | Action to update

* RETURNS : 
Status code (e.g. 200)