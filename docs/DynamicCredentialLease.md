# DynamicCredentialLease


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**provider_id** | **str** |  | 
**principal_id** | **str** |  | 
**status** | **str** |  | 
**expires_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**revoked_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.dynamic_credential_lease import DynamicCredentialLease

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicCredentialLease from a JSON string
dynamic_credential_lease_instance = DynamicCredentialLease.from_json(json)
# print the JSON string representation of the object
print(DynamicCredentialLease.to_json())

# convert the object into a dict
dynamic_credential_lease_dict = dynamic_credential_lease_instance.to_dict()
# create an instance of DynamicCredentialLease from a dict
dynamic_credential_lease_from_dict = DynamicCredentialLease.from_dict(dynamic_credential_lease_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


