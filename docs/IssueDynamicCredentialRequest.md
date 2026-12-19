# IssueDynamicCredentialRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_seconds** | **int** | Zero or omission uses the one-hour default; minimum nonzero duration is 60 seconds. | [optional] [default to 3600]

## Example

```python
from rivergate_sdk.models.issue_dynamic_credential_request import IssueDynamicCredentialRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IssueDynamicCredentialRequest from a JSON string
issue_dynamic_credential_request_instance = IssueDynamicCredentialRequest.from_json(json)
# print the JSON string representation of the object
print(IssueDynamicCredentialRequest.to_json())

# convert the object into a dict
issue_dynamic_credential_request_dict = issue_dynamic_credential_request_instance.to_dict()
# create an instance of IssueDynamicCredentialRequest from a dict
issue_dynamic_credential_request_from_dict = IssueDynamicCredentialRequest.from_dict(issue_dynamic_credential_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


