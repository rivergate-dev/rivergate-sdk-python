# HORUSCAInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**common_name** | **str** |  | 
**key_algorithm** | **str** | Signing algorithm for the new CA key. ML-DSA certificates require compatible clients. | [optional] [default to 'ECDSA_P256']
**validity_days** | **int** |  | 
**path_length** | **int** |  | [optional] 
**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  | 

## Example

```python
from rivergate_sdk.models.horusca_input import HORUSCAInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSCAInput from a JSON string
horusca_input_instance = HORUSCAInput.from_json(json)
# print the JSON string representation of the object
print(HORUSCAInput.to_json())

# convert the object into a dict
horusca_input_dict = horusca_input_instance.to_dict()
# create an instance of HORUSCAInput from a dict
horusca_input_from_dict = HORUSCAInput.from_dict(horusca_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


