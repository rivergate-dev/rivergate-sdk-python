# CreateInitialOrganizationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | 
**display_name** | **str** |  | 
**edit** | **bool** | Explicitly edit the initial organization before activation. | [optional] 

## Example

```python
from rivergate_sdk.models.create_initial_organization_request import CreateInitialOrganizationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInitialOrganizationRequest from a JSON string
create_initial_organization_request_instance = CreateInitialOrganizationRequest.from_json(json)
# print the JSON string representation of the object
print(CreateInitialOrganizationRequest.to_json())

# convert the object into a dict
create_initial_organization_request_dict = create_initial_organization_request_instance.to_dict()
# create an instance of CreateInitialOrganizationRequest from a dict
create_initial_organization_request_from_dict = CreateInitialOrganizationRequest.from_dict(create_initial_organization_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


