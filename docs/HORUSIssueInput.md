# HORUSIssueInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**csr_pem** | **str** | PEM CSR. The CSR private key remains with the caller. | 
**purpose** | **str** |  | 
**challenge_type** | **str** | Defaults to dns-01 on the DNS-provider route and http-01 on the direct route. | [optional] 

## Example

```python
from rivergate_sdk.models.horus_issue_input import HORUSIssueInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSIssueInput from a JSON string
horus_issue_input_instance = HORUSIssueInput.from_json(json)
# print the JSON string representation of the object
print(HORUSIssueInput.to_json())

# convert the object into a dict
horus_issue_input_dict = horus_issue_input_instance.to_dict()
# create an instance of HORUSIssueInput from a dict
horus_issue_input_from_dict = HORUSIssueInput.from_dict(horus_issue_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


