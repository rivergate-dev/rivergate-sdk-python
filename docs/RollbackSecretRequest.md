# RollbackSecretRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **int** |  | 

## Example

```python
from rivergate_sdk.models.rollback_secret_request import RollbackSecretRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RollbackSecretRequest from a JSON string
rollback_secret_request_instance = RollbackSecretRequest.from_json(json)
# print the JSON string representation of the object
print(RollbackSecretRequest.to_json())

# convert the object into a dict
rollback_secret_request_dict = rollback_secret_request_instance.to_dict()
# create an instance of RollbackSecretRequest from a dict
rollback_secret_request_from_dict = RollbackSecretRequest.from_dict(rollback_secret_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


