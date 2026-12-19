# SecretRotationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**secret_id** | **str** |  | 
**due_at** | **datetime** |  | 
**status** | **str** |  | 
**completed_version_number** | **int** |  | [optional] 
**created_at** | **datetime** |  | 
**completed_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.secret_rotation_request import SecretRotationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SecretRotationRequest from a JSON string
secret_rotation_request_instance = SecretRotationRequest.from_json(json)
# print the JSON string representation of the object
print(SecretRotationRequest.to_json())

# convert the object into a dict
secret_rotation_request_dict = secret_rotation_request_instance.to_dict()
# create an instance of SecretRotationRequest from a dict
secret_rotation_request_from_dict = SecretRotationRequest.from_dict(secret_rotation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


