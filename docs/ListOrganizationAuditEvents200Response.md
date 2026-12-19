# ListOrganizationAuditEvents200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[ListOrganizationAuditEvents200ResponseItemsInner]**](ListOrganizationAuditEvents200ResponseItemsInner.md) |  | [optional] 
**next_before** | **int** |  | [optional] 

## Example

```python
from rivergate_sdk.models.list_organization_audit_events200_response import ListOrganizationAuditEvents200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrganizationAuditEvents200Response from a JSON string
list_organization_audit_events200_response_instance = ListOrganizationAuditEvents200Response.from_json(json)
# print the JSON string representation of the object
print(ListOrganizationAuditEvents200Response.to_json())

# convert the object into a dict
list_organization_audit_events200_response_dict = list_organization_audit_events200_response_instance.to_dict()
# create an instance of ListOrganizationAuditEvents200Response from a dict
list_organization_audit_events200_response_from_dict = ListOrganizationAuditEvents200Response.from_dict(list_organization_audit_events200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


