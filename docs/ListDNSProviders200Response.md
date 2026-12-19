# ListDNSProviders200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[HORUSDNSProvider]**](HORUSDNSProvider.md) |  | 

## Example

```python
from rivergate_sdk.models.list_dns_providers200_response import ListDNSProviders200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListDNSProviders200Response from a JSON string
list_dns_providers200_response_instance = ListDNSProviders200Response.from_json(json)
# print the JSON string representation of the object
print(ListDNSProviders200Response.to_json())

# convert the object into a dict
list_dns_providers200_response_dict = list_dns_providers200_response_instance.to_dict()
# create an instance of ListDNSProviders200Response from a dict
list_dns_providers200_response_from_dict = ListDNSProviders200Response.from_dict(list_dns_providers200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


