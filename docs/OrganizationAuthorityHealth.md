# OrganizationAuthorityHealth


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**status** | **str** |  | 
**count** | **int** |  | 

## Example

```python
from rivergate_sdk.models.organization_authority_health import OrganizationAuthorityHealth

# TODO update the JSON string below
json = "{}"
# create an instance of OrganizationAuthorityHealth from a JSON string
organization_authority_health_instance = OrganizationAuthorityHealth.from_json(json)
# print the JSON string representation of the object
print(OrganizationAuthorityHealth.to_json())

# convert the object into a dict
organization_authority_health_dict = organization_authority_health_instance.to_dict()
# create an instance of OrganizationAuthorityHealth from a dict
organization_authority_health_from_dict = OrganizationAuthorityHealth.from_dict(organization_authority_health_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


