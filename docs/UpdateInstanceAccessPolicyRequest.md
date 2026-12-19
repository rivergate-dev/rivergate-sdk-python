# UpdateInstanceAccessPolicyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_creation_policy** | **str** |  | 
**allowed_email_domains** | **List[str]** |  | [optional] 
**enabled_auth_methods** | **List[str]** |  | 

## Example

```python
from rivergate_sdk.models.update_instance_access_policy_request import UpdateInstanceAccessPolicyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateInstanceAccessPolicyRequest from a JSON string
update_instance_access_policy_request_instance = UpdateInstanceAccessPolicyRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateInstanceAccessPolicyRequest.to_json())

# convert the object into a dict
update_instance_access_policy_request_dict = update_instance_access_policy_request_instance.to_dict()
# create an instance of UpdateInstanceAccessPolicyRequest from a dict
update_instance_access_policy_request_from_dict = UpdateInstanceAccessPolicyRequest.from_dict(update_instance_access_policy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


