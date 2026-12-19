# RevokeCertificateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason_code** | **int** |  | 

## Example

```python
from rivergate_sdk.models.revoke_certificate_request import RevokeCertificateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RevokeCertificateRequest from a JSON string
revoke_certificate_request_instance = RevokeCertificateRequest.from_json(json)
# print the JSON string representation of the object
print(RevokeCertificateRequest.to_json())

# convert the object into a dict
revoke_certificate_request_dict = revoke_certificate_request_instance.to_dict()
# create an instance of RevokeCertificateRequest from a dict
revoke_certificate_request_from_dict = RevokeCertificateRequest.from_dict(revoke_certificate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


