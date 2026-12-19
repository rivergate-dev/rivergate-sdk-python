# HORUSBulkCertificateResultSet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[HORUSBulkCertificateResult]**](HORUSBulkCertificateResult.md) |  | 
**created** | **int** |  | 
**failed** | **int** |  | 

## Example

```python
from rivergate_sdk.models.horus_bulk_certificate_result_set import HORUSBulkCertificateResultSet

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSBulkCertificateResultSet from a JSON string
horus_bulk_certificate_result_set_instance = HORUSBulkCertificateResultSet.from_json(json)
# print the JSON string representation of the object
print(HORUSBulkCertificateResultSet.to_json())

# convert the object into a dict
horus_bulk_certificate_result_set_dict = horus_bulk_certificate_result_set_instance.to_dict()
# create an instance of HORUSBulkCertificateResultSet from a dict
horus_bulk_certificate_result_set_from_dict = HORUSBulkCertificateResultSet.from_dict(horus_bulk_certificate_result_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


