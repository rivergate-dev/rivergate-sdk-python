# SetCertificateAuthorityStatusRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 

## Example

```python
from rivergate_sdk.models.set_certificate_authority_status_request import SetCertificateAuthorityStatusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetCertificateAuthorityStatusRequest from a JSON string
set_certificate_authority_status_request_instance = SetCertificateAuthorityStatusRequest.from_json(json)
# print the JSON string representation of the object
print(SetCertificateAuthorityStatusRequest.to_json())

# convert the object into a dict
set_certificate_authority_status_request_dict = set_certificate_authority_status_request_instance.to_dict()
# create an instance of SetCertificateAuthorityStatusRequest from a dict
set_certificate_authority_status_request_from_dict = SetCertificateAuthorityStatusRequest.from_dict(set_certificate_authority_status_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


