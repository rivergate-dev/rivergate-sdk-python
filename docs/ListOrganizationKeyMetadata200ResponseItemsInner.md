# ListOrganizationKeyMetadata200ResponseItemsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**organization_id** | **str** |  | [optional] 
**project_id** | **str** |  | [optional] 
**type** | **str** |  | [optional] 
**version** | **int** |  | [optional] 
**status** | **str** |  | [optional] 
**parent_key_id** | **str** |  | [optional] 
**parent_key_version** | **int** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.list_organization_key_metadata200_response_items_inner import ListOrganizationKeyMetadata200ResponseItemsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrganizationKeyMetadata200ResponseItemsInner from a JSON string
list_organization_key_metadata200_response_items_inner_instance = ListOrganizationKeyMetadata200ResponseItemsInner.from_json(json)
# print the JSON string representation of the object
print(ListOrganizationKeyMetadata200ResponseItemsInner.to_json())

# convert the object into a dict
list_organization_key_metadata200_response_items_inner_dict = list_organization_key_metadata200_response_items_inner_instance.to_dict()
# create an instance of ListOrganizationKeyMetadata200ResponseItemsInner from a dict
list_organization_key_metadata200_response_items_inner_from_dict = ListOrganizationKeyMetadata200ResponseItemsInner.from_dict(list_organization_key_metadata200_response_items_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


