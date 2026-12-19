# RegisterDynamicCredentialProviderRequestOneOf2


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **str** |  | 
**uri** | **str** | MongoDB administrative connection URI for a deployment supporting createUser, updateUser and dropUser. Must use verified TLS and match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. Encrypted at rest and never returned. | 
**mongo_database** | **str** |  | 
**mongo_roles** | **List[str]** |  | 

## Example

```python
from rivergate_sdk.models.register_dynamic_credential_provider_request_one_of2 import RegisterDynamicCredentialProviderRequestOneOf2

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterDynamicCredentialProviderRequestOneOf2 from a JSON string
register_dynamic_credential_provider_request_one_of2_instance = RegisterDynamicCredentialProviderRequestOneOf2.from_json(json)
# print the JSON string representation of the object
print(RegisterDynamicCredentialProviderRequestOneOf2.to_json())

# convert the object into a dict
register_dynamic_credential_provider_request_one_of2_dict = register_dynamic_credential_provider_request_one_of2_instance.to_dict()
# create an instance of RegisterDynamicCredentialProviderRequestOneOf2 from a dict
register_dynamic_credential_provider_request_one_of2_from_dict = RegisterDynamicCredentialProviderRequestOneOf2.from_dict(register_dynamic_credential_provider_request_one_of2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


