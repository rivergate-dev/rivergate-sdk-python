# ListOrganizationKeyMetadata200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[ListOrganizationKeyMetadata200ResponseItemsInner]**](ListOrganizationKeyMetadata200ResponseItemsInner.md) |  | [optional] 

## Example

```python
from rivergate_sdk.models.list_organization_key_metadata200_response import ListOrganizationKeyMetadata200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrganizationKeyMetadata200Response from a JSON string
list_organization_key_metadata200_response_instance = ListOrganizationKeyMetadata200Response.from_json(json)
# print the JSON string representation of the object
print(ListOrganizationKeyMetadata200Response.to_json())

# convert the object into a dict
list_organization_key_metadata200_response_dict = list_organization_key_metadata200_response_instance.to_dict()
# create an instance of ListOrganizationKeyMetadata200Response from a dict
list_organization_key_metadata200_response_from_dict = ListOrganizationKeyMetadata200Response.from_dict(list_organization_key_metadata200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


