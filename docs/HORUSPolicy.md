# HORUSPolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_validity_days** | **int** |  | 
**allowed_dns** | **List[str]** |  | 
**allowed_ip_cidrs** | **List[str]** |  | [optional] 
**allowed_email_domains** | **List[str]** |  | [optional] 
**allow_ip** | **bool** |  | [optional] [default to False]
**allow_email** | **bool** |  | [optional] [default to False]
**allowed_eku** | **List[str]** |  | 
**required_eku** | **List[str]** |  | [optional] 

## Example

```python
from rivergate_sdk.models.horus_policy import HORUSPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSPolicy from a JSON string
horus_policy_instance = HORUSPolicy.from_json(json)
# print the JSON string representation of the object
print(HORUSPolicy.to_json())

# convert the object into a dict
horus_policy_dict = horus_policy_instance.to_dict()
# create an instance of HORUSPolicy from a dict
horus_policy_from_dict = HORUSPolicy.from_dict(horus_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


