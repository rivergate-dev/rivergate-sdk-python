# HORUSDNSProvider


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**type** | **str** |  | 
**zone_name** | **str** |  | 
**status** | **str** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.horusdns_provider import HORUSDNSProvider

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSDNSProvider from a JSON string
horusdns_provider_instance = HORUSDNSProvider.from_json(json)
# print the JSON string representation of the object
print(HORUSDNSProvider.to_json())

# convert the object into a dict
horusdns_provider_dict = horusdns_provider_instance.to_dict()
# create an instance of HORUSDNSProvider from a dict
horusdns_provider_from_dict = HORUSDNSProvider.from_dict(horusdns_provider_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


