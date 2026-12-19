# HORUSDNSProviderInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**environment_id** | **str** |  | 
**secret_id** | **str** |  | 
**zone_id** | **str** | Required for Cloudflare, Route 53 and Google Cloud DNS. Azure DNS uses zone_name. | [optional] 
**zone_name** | **str** |  | 

## Example

```python
from rivergate_sdk.models.horusdns_provider_input import HORUSDNSProviderInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSDNSProviderInput from a JSON string
horusdns_provider_input_instance = HORUSDNSProviderInput.from_json(json)
# print the JSON string representation of the object
print(HORUSDNSProviderInput.to_json())

# convert the object into a dict
horusdns_provider_input_dict = horusdns_provider_input_instance.to_dict()
# create an instance of HORUSDNSProviderInput from a dict
horusdns_provider_input_from_dict = HORUSDNSProviderInput.from_dict(horusdns_provider_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


