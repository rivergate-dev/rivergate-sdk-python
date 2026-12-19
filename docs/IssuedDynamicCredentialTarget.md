# IssuedDynamicCredentialTarget


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**port** | **int** |  | 
**database** | **str** |  | 

## Example

```python
from rivergate_sdk.models.issued_dynamic_credential_target import IssuedDynamicCredentialTarget

# TODO update the JSON string below
json = "{}"
# create an instance of IssuedDynamicCredentialTarget from a JSON string
issued_dynamic_credential_target_instance = IssuedDynamicCredentialTarget.from_json(json)
# print the JSON string representation of the object
print(IssuedDynamicCredentialTarget.to_json())

# convert the object into a dict
issued_dynamic_credential_target_dict = issued_dynamic_credential_target_instance.to_dict()
# create an instance of IssuedDynamicCredentialTarget from a dict
issued_dynamic_credential_target_from_dict = IssuedDynamicCredentialTarget.from_dict(issued_dynamic_credential_target_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


