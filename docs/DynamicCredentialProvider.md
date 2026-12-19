# DynamicCredentialProvider


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**type** | **str** |  | 
**host** | **str** |  | 
**port** | **int** |  | 
**database** | **str** |  | 
**status** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.dynamic_credential_provider import DynamicCredentialProvider

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicCredentialProvider from a JSON string
dynamic_credential_provider_instance = DynamicCredentialProvider.from_json(json)
# print the JSON string representation of the object
print(DynamicCredentialProvider.to_json())

# convert the object into a dict
dynamic_credential_provider_dict = dynamic_credential_provider_instance.to_dict()
# create an instance of DynamicCredentialProvider from a dict
dynamic_credential_provider_from_dict = DynamicCredentialProvider.from_dict(dynamic_credential_provider_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


