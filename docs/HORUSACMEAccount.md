# HORUSACMEAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**directory_url** | **str** |  | 
**account_url** | **str** |  | 
**contact** | **List[str]** |  | 
**status** | **str** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.horusacme_account import HORUSACMEAccount

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSACMEAccount from a JSON string
horusacme_account_instance = HORUSACMEAccount.from_json(json)
# print the JSON string representation of the object
print(HORUSACMEAccount.to_json())

# convert the object into a dict
horusacme_account_dict = horusacme_account_instance.to_dict()
# create an instance of HORUSACMEAccount from a dict
horusacme_account_from_dict = HORUSACMEAccount.from_dict(horusacme_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


