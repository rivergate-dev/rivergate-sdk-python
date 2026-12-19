# SetSecretRotationPolicyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interval_seconds** | **int** | Time between requests to publish a replacement secret version. | 

## Example

```python
from rivergate_sdk.models.set_secret_rotation_policy_request import SetSecretRotationPolicyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetSecretRotationPolicyRequest from a JSON string
set_secret_rotation_policy_request_instance = SetSecretRotationPolicyRequest.from_json(json)
# print the JSON string representation of the object
print(SetSecretRotationPolicyRequest.to_json())

# convert the object into a dict
set_secret_rotation_policy_request_dict = set_secret_rotation_policy_request_instance.to_dict()
# create an instance of SetSecretRotationPolicyRequest from a dict
set_secret_rotation_policy_request_from_dict = SetSecretRotationPolicyRequest.from_dict(set_secret_rotation_policy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


