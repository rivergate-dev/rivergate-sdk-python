# HORUSBulkRenewInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests** | [**List[HORUSBulkRenewRequest]**](HORUSBulkRenewRequest.md) |  | 

## Example

```python
from rivergate_sdk.models.horus_bulk_renew_input import HORUSBulkRenewInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSBulkRenewInput from a JSON string
horus_bulk_renew_input_instance = HORUSBulkRenewInput.from_json(json)
# print the JSON string representation of the object
print(HORUSBulkRenewInput.to_json())

# convert the object into a dict
horus_bulk_renew_input_dict = horus_bulk_renew_input_instance.to_dict()
# create an instance of HORUSBulkRenewInput from a dict
horus_bulk_renew_input_from_dict = HORUSBulkRenewInput.from_dict(horus_bulk_renew_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


