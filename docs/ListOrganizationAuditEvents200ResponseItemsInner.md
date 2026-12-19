# ListOrganizationAuditEvents200ResponseItemsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**sequence** | **int** |  | [optional] 
**actor_type** | **str** |  | [optional] 
**actor_id** | **str** |  | [optional] 
**action** | **str** |  | [optional] 
**resource_type** | **str** |  | [optional] 
**resource_id** | **str** |  | [optional] 
**outcome** | **str** |  | [optional] 
**request_id** | **str** |  | [optional] 
**occurred_at** | **datetime** |  | [optional] 
**event_hash** | **str** |  | [optional] 

## Example

```python
from rivergate_sdk.models.list_organization_audit_events200_response_items_inner import ListOrganizationAuditEvents200ResponseItemsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrganizationAuditEvents200ResponseItemsInner from a JSON string
list_organization_audit_events200_response_items_inner_instance = ListOrganizationAuditEvents200ResponseItemsInner.from_json(json)
# print the JSON string representation of the object
print(ListOrganizationAuditEvents200ResponseItemsInner.to_json())

# convert the object into a dict
list_organization_audit_events200_response_items_inner_dict = list_organization_audit_events200_response_items_inner_instance.to_dict()
# create an instance of ListOrganizationAuditEvents200ResponseItemsInner from a dict
list_organization_audit_events200_response_items_inner_from_dict = ListOrganizationAuditEvents200ResponseItemsInner.from_dict(list_organization_audit_events200_response_items_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


