# ConfigureInitialAccessPolicyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_creation_policy** | **str** |  | 
**allowed_email_domains** | **List[str]** |  | [optional] 
**enabled_auth_methods** | **List[str]** |  | 
**edit** | **bool** |  | [optional] 

## Example

```python
from rivergate_sdk.models.configure_initial_access_policy_request import ConfigureInitialAccessPolicyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigureInitialAccessPolicyRequest from a JSON string
configure_initial_access_policy_request_instance = ConfigureInitialAccessPolicyRequest.from_json(json)
# print the JSON string representation of the object
print(ConfigureInitialAccessPolicyRequest.to_json())

# convert the object into a dict
configure_initial_access_policy_request_dict = configure_initial_access_policy_request_instance.to_dict()
# create an instance of ConfigureInitialAccessPolicyRequest from a dict
configure_initial_access_policy_request_from_dict = ConfigureInitialAccessPolicyRequest.from_dict(configure_initial_access_policy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


