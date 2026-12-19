# ListACMEAccounts200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[HORUSACMEAccount]**](HORUSACMEAccount.md) |  | 

## Example

```python
from rivergate_sdk.models.list_acme_accounts200_response import ListACMEAccounts200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListACMEAccounts200Response from a JSON string
list_acme_accounts200_response_instance = ListACMEAccounts200Response.from_json(json)
# print the JSON string representation of the object
print(ListACMEAccounts200Response.to_json())

# convert the object into a dict
list_acme_accounts200_response_dict = list_acme_accounts200_response_instance.to_dict()
# create an instance of ListACMEAccounts200Response from a dict
list_acme_accounts200_response_from_dict = ListACMEAccounts200Response.from_dict(list_acme_accounts200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


