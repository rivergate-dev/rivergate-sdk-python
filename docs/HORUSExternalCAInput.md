# HORUSExternalCAInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**certificate_pem** | **str** |  | 
**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  | [optional] 

## Example

```python
from rivergate_sdk.models.horus_external_ca_input import HORUSExternalCAInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSExternalCAInput from a JSON string
horus_external_ca_input_instance = HORUSExternalCAInput.from_json(json)
# print the JSON string representation of the object
print(HORUSExternalCAInput.to_json())

# convert the object into a dict
horus_external_ca_input_dict = horus_external_ca_input_instance.to_dict()
# create an instance of HORUSExternalCAInput from a dict
horus_external_ca_input_from_dict = HORUSExternalCAInput.from_dict(horus_external_ca_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


