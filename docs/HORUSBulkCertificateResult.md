# HORUSBulkCertificateResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** | Zero-based index in the submitted batch. | 
**certificate** | [**HORUSCertificate**](HORUSCertificate.md) |  | [optional] 
**error_code** | **str** |  | [optional] 

## Example

```python
from rivergate_sdk.models.horus_bulk_certificate_result import HORUSBulkCertificateResult

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSBulkCertificateResult from a JSON string
horus_bulk_certificate_result_instance = HORUSBulkCertificateResult.from_json(json)
# print the JSON string representation of the object
print(HORUSBulkCertificateResult.to_json())

# convert the object into a dict
horus_bulk_certificate_result_dict = horus_bulk_certificate_result_instance.to_dict()
# create an instance of HORUSBulkCertificateResult from a dict
horus_bulk_certificate_result_from_dict = HORUSBulkCertificateResult.from_dict(horus_bulk_certificate_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


