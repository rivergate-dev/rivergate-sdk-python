# OrganizationRequestSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests_24_hours** | **int** | Successful authorized organization-scoped requests only. Client errors are excluded so cross-tenant probes cannot alter another organization&#39;s dashboard; operation failures are counted from tenant audit events. | 
**average_ms** | **float** |  | 
**p95_ms** | **float** |  | 

## Example

```python
from rivergate_sdk.models.organization_request_summary import OrganizationRequestSummary

# TODO update the JSON string below
json = "{}"
# create an instance of OrganizationRequestSummary from a JSON string
organization_request_summary_instance = OrganizationRequestSummary.from_json(json)
# print the JSON string representation of the object
print(OrganizationRequestSummary.to_json())

# convert the object into a dict
organization_request_summary_dict = organization_request_summary_instance.to_dict()
# create an instance of OrganizationRequestSummary from a dict
organization_request_summary_from_dict = OrganizationRequestSummary.from_dict(organization_request_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


