# DynamicCredentialProviderList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[DynamicCredentialProvider]**](DynamicCredentialProvider.md) |  | 

## Example

```python
from rivergate_sdk.models.dynamic_credential_provider_list import DynamicCredentialProviderList

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicCredentialProviderList from a JSON string
dynamic_credential_provider_list_instance = DynamicCredentialProviderList.from_json(json)
# print the JSON string representation of the object
print(DynamicCredentialProviderList.to_json())

# convert the object into a dict
dynamic_credential_provider_list_dict = dynamic_credential_provider_list_instance.to_dict()
# create an instance of DynamicCredentialProviderList from a dict
dynamic_credential_provider_list_from_dict = DynamicCredentialProviderList.from_dict(dynamic_credential_provider_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


