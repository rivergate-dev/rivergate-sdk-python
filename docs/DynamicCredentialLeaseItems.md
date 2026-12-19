# DynamicCredentialLeaseItems


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[DynamicCredentialLease]**](DynamicCredentialLease.md) |  | 

## Example

```python
from rivergate_sdk.models.dynamic_credential_lease_items import DynamicCredentialLeaseItems

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicCredentialLeaseItems from a JSON string
dynamic_credential_lease_items_instance = DynamicCredentialLeaseItems.from_json(json)
# print the JSON string representation of the object
print(DynamicCredentialLeaseItems.to_json())

# convert the object into a dict
dynamic_credential_lease_items_dict = dynamic_credential_lease_items_instance.to_dict()
# create an instance of DynamicCredentialLeaseItems from a dict
dynamic_credential_lease_items_from_dict = DynamicCredentialLeaseItems.from_dict(dynamic_credential_lease_items_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


