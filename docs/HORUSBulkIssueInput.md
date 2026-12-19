# HORUSBulkIssueInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests** | [**List[HORUSIssueInput]**](HORUSIssueInput.md) |  | 

## Example

```python
from rivergate_sdk.models.horus_bulk_issue_input import HORUSBulkIssueInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSBulkIssueInput from a JSON string
horus_bulk_issue_input_instance = HORUSBulkIssueInput.from_json(json)
# print the JSON string representation of the object
print(HORUSBulkIssueInput.to_json())

# convert the object into a dict
horus_bulk_issue_input_dict = horus_bulk_issue_input_instance.to_dict()
# create an instance of HORUSBulkIssueInput from a dict
horus_bulk_issue_input_from_dict = HORUSBulkIssueInput.from_dict(horus_bulk_issue_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


