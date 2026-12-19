# OrganizationOperationSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operations_24_hours** | **int** |  | 
**failures_24_hours** | **int** |  | 

## Example

```python
from rivergate_sdk.models.organization_operation_summary import OrganizationOperationSummary

# TODO update the JSON string below
json = "{}"
# create an instance of OrganizationOperationSummary from a JSON string
organization_operation_summary_instance = OrganizationOperationSummary.from_json(json)
# print the JSON string representation of the object
print(OrganizationOperationSummary.to_json())

# convert the object into a dict
organization_operation_summary_dict = organization_operation_summary_instance.to_dict()
# create an instance of OrganizationOperationSummary from a dict
organization_operation_summary_from_dict = OrganizationOperationSummary.from_dict(organization_operation_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


