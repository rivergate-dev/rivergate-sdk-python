# RegisterDynamicCredentialProviderRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **str** |  | 
**dsn** | **str** | Sensitive PostgreSQL connection string; never returned. | 
**address** | **str** | Redis host and port. Must match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. | 
**username** | **str** | Redis administrative ACL username. | 
**password** | **str** | Redis administrative ACL password; encrypted at rest and never returned. | 
**database** | **int** |  | [optional] [default to 0]
**tls** | **bool** |  | [optional] [default to True]
**key_prefix** | **str** | Every issued Redis ACL user is restricted to keys beginning with this prefix. | 
**commands** | **List[str]** |  | [optional] 
**uri** | **str** | MongoDB administrative connection URI for a deployment supporting createUser, updateUser and dropUser. Must use verified TLS and match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. Encrypted at rest and never returned. | 
**mongo_database** | **str** |  | 
**mongo_roles** | **List[str]** |  | 
**mysql_dsn** | **str** | MySQL connection DSN using verified tls&#x3D;true and a DYNAMIC_CREDENTIAL_ALLOWED_TARGETS host; encrypted at rest and never returned. | 
**mysql_privileges** | **List[str]** |  | [optional] [default to [SELECT]]

## Example

```python
from rivergate_sdk.models.register_dynamic_credential_provider_request import RegisterDynamicCredentialProviderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterDynamicCredentialProviderRequest from a JSON string
register_dynamic_credential_provider_request_instance = RegisterDynamicCredentialProviderRequest.from_json(json)
# print the JSON string representation of the object
print(RegisterDynamicCredentialProviderRequest.to_json())

# convert the object into a dict
register_dynamic_credential_provider_request_dict = register_dynamic_credential_provider_request_instance.to_dict()
# create an instance of RegisterDynamicCredentialProviderRequest from a dict
register_dynamic_credential_provider_request_from_dict = RegisterDynamicCredentialProviderRequest.from_dict(register_dynamic_credential_provider_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


