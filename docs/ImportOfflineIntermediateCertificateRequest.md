# ImportOfflineIntermediateCertificateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**certificate_pem** | **str** |  | 

## Example

```python
from rivergate_sdk.models.import_offline_intermediate_certificate_request import ImportOfflineIntermediateCertificateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ImportOfflineIntermediateCertificateRequest from a JSON string
import_offline_intermediate_certificate_request_instance = ImportOfflineIntermediateCertificateRequest.from_json(json)
# print the JSON string representation of the object
print(ImportOfflineIntermediateCertificateRequest.to_json())

# convert the object into a dict
import_offline_intermediate_certificate_request_dict = import_offline_intermediate_certificate_request_instance.to_dict()
# create an instance of ImportOfflineIntermediateCertificateRequest from a dict
import_offline_intermediate_certificate_request_from_dict = ImportOfflineIntermediateCertificateRequest.from_dict(import_offline_intermediate_certificate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


