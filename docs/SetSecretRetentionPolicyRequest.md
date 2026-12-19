# SetSecretRetentionPolicyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_days** | **int** |  | 

## Example

```python
from rivergate_sdk.models.set_secret_retention_policy_request import SetSecretRetentionPolicyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetSecretRetentionPolicyRequest from a JSON string
set_secret_retention_policy_request_instance = SetSecretRetentionPolicyRequest.from_json(json)
# print the JSON string representation of the object
print(SetSecretRetentionPolicyRequest.to_json())

# convert the object into a dict
set_secret_retention_policy_request_dict = set_secret_retention_policy_request_instance.to_dict()
# create an instance of SetSecretRetentionPolicyRequest from a dict
set_secret_retention_policy_request_from_dict = SetSecretRetentionPolicyRequest.from_dict(set_secret_retention_policy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


