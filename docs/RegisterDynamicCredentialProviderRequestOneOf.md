# RegisterDynamicCredentialProviderRequestOneOf


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **str** |  | 
**dsn** | **str** | Sensitive PostgreSQL connection string; never returned. | 

## Example

```python
from rivergate_sdk.models.register_dynamic_credential_provider_request_one_of import RegisterDynamicCredentialProviderRequestOneOf

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterDynamicCredentialProviderRequestOneOf from a JSON string
register_dynamic_credential_provider_request_one_of_instance = RegisterDynamicCredentialProviderRequestOneOf.from_json(json)
# print the JSON string representation of the object
print(RegisterDynamicCredentialProviderRequestOneOf.to_json())

# convert the object into a dict
register_dynamic_credential_provider_request_one_of_dict = register_dynamic_credential_provider_request_one_of_instance.to_dict()
# create an instance of RegisterDynamicCredentialProviderRequestOneOf from a dict
register_dynamic_credential_provider_request_one_of_from_dict = RegisterDynamicCredentialProviderRequestOneOf.from_dict(register_dynamic_credential_provider_request_one_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


