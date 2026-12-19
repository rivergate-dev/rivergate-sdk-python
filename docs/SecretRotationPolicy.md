# SecretRotationPolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**environment_id** | **str** |  | 
**secret_id** | **str** |  | 
**interval_seconds** | **int** |  | 
**next_rotation_at** | **datetime** |  | 
**enabled** | **bool** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.secret_rotation_policy import SecretRotationPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of SecretRotationPolicy from a JSON string
secret_rotation_policy_instance = SecretRotationPolicy.from_json(json)
# print the JSON string representation of the object
print(SecretRotationPolicy.to_json())

# convert the object into a dict
secret_rotation_policy_dict = secret_rotation_policy_instance.to_dict()
# create an instance of SecretRotationPolicy from a dict
secret_rotation_policy_from_dict = SecretRotationPolicy.from_dict(secret_rotation_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


