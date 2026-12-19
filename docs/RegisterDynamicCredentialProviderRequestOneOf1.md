# RegisterDynamicCredentialProviderRequestOneOf1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **str** |  | 
**address** | **str** | Redis host and port. Must match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. | 
**username** | **str** | Redis administrative ACL username. | 
**password** | **str** | Redis administrative ACL password; encrypted at rest and never returned. | 
**database** | **int** |  | [optional] [default to 0]
**tls** | **bool** |  | [optional] [default to True]
**key_prefix** | **str** | Every issued Redis ACL user is restricted to keys beginning with this prefix. | 
**commands** | **List[str]** |  | [optional] 

## Example

```python
from rivergate_sdk.models.register_dynamic_credential_provider_request_one_of1 import RegisterDynamicCredentialProviderRequestOneOf1

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterDynamicCredentialProviderRequestOneOf1 from a JSON string
register_dynamic_credential_provider_request_one_of1_instance = RegisterDynamicCredentialProviderRequestOneOf1.from_json(json)
# print the JSON string representation of the object
print(RegisterDynamicCredentialProviderRequestOneOf1.to_json())

# convert the object into a dict
register_dynamic_credential_provider_request_one_of1_dict = register_dynamic_credential_provider_request_one_of1_instance.to_dict()
# create an instance of RegisterDynamicCredentialProviderRequestOneOf1 from a dict
register_dynamic_credential_provider_request_one_of1_from_dict = RegisterDynamicCredentialProviderRequestOneOf1.from_dict(register_dynamic_credential_provider_request_one_of1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


