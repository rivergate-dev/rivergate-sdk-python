# IssuedDynamicCredential


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lease** | [**DynamicCredentialLease**](DynamicCredentialLease.md) |  | 
**target** | [**IssuedDynamicCredentialTarget**](IssuedDynamicCredentialTarget.md) |  | 
**username** | **str** |  | 
**password** | **str** | Returned once only after durable audit commit; Rivergate does not store it. | 
**expires_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.issued_dynamic_credential import IssuedDynamicCredential

# TODO update the JSON string below
json = "{}"
# create an instance of IssuedDynamicCredential from a JSON string
issued_dynamic_credential_instance = IssuedDynamicCredential.from_json(json)
# print the JSON string representation of the object
print(IssuedDynamicCredential.to_json())

# convert the object into a dict
issued_dynamic_credential_dict = issued_dynamic_credential_instance.to_dict()
# create an instance of IssuedDynamicCredential from a dict
issued_dynamic_credential_from_dict = IssuedDynamicCredential.from_dict(issued_dynamic_credential_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


