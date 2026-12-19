# GrantPolicyBindingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**principal_id** | **str** |  | 
**scope_type** | **str** |  | 
**scope_id** | **str** |  | 
**role** | **str** |  | 

## Example

```python
from rivergate_sdk.models.grant_policy_binding_request import GrantPolicyBindingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GrantPolicyBindingRequest from a JSON string
grant_policy_binding_request_instance = GrantPolicyBindingRequest.from_json(json)
# print the JSON string representation of the object
print(GrantPolicyBindingRequest.to_json())

# convert the object into a dict
grant_policy_binding_request_dict = grant_policy_binding_request_instance.to_dict()
# create an instance of GrantPolicyBindingRequest from a dict
grant_policy_binding_request_from_dict = GrantPolicyBindingRequest.from_dict(grant_policy_binding_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


