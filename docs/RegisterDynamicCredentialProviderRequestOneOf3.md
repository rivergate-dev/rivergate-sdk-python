# RegisterDynamicCredentialProviderRequestOneOf3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **str** |  | 
**mysql_dsn** | **str** | MySQL connection DSN using verified tls&#x3D;true and a DYNAMIC_CREDENTIAL_ALLOWED_TARGETS host; encrypted at rest and never returned. | 
**mysql_privileges** | **List[str]** |  | [optional] [default to ["SELECT"]]

## Example

```python
from rivergate_sdk.models.register_dynamic_credential_provider_request_one_of3 import RegisterDynamicCredentialProviderRequestOneOf3

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterDynamicCredentialProviderRequestOneOf3 from a JSON string
register_dynamic_credential_provider_request_one_of3_instance = RegisterDynamicCredentialProviderRequestOneOf3.from_json(json)
# print the JSON string representation of the object
print(RegisterDynamicCredentialProviderRequestOneOf3.to_json())

# convert the object into a dict
register_dynamic_credential_provider_request_one_of3_dict = register_dynamic_credential_provider_request_one_of3_instance.to_dict()
# create an instance of RegisterDynamicCredentialProviderRequestOneOf3 from a dict
register_dynamic_credential_provider_request_one_of3_from_dict = RegisterDynamicCredentialProviderRequestOneOf3.from_dict(register_dynamic_credential_provider_request_one_of3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


