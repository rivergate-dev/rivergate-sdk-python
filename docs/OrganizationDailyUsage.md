# OrganizationDailyUsage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **datetime** |  | 
**component** | **str** |  | 
**requests** | **int** |  | 

## Example

```python
from rivergate_sdk.models.organization_daily_usage import OrganizationDailyUsage

# TODO update the JSON string below
json = "{}"
# create an instance of OrganizationDailyUsage from a JSON string
organization_daily_usage_instance = OrganizationDailyUsage.from_json(json)
# print the JSON string representation of the object
print(OrganizationDailyUsage.to_json())

# convert the object into a dict
organization_daily_usage_dict = organization_daily_usage_instance.to_dict()
# create an instance of OrganizationDailyUsage from a dict
organization_daily_usage_from_dict = OrganizationDailyUsage.from_dict(organization_daily_usage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


