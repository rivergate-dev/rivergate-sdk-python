# ListAPITokens200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[APIToken]**](APIToken.md) |  | [optional] 

## Example

```python
from rivergate_sdk.models.list_api_tokens200_response import ListAPITokens200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListAPITokens200Response from a JSON string
list_api_tokens200_response_instance = ListAPITokens200Response.from_json(json)
# print the JSON string representation of the object
print(ListAPITokens200Response.to_json())

# convert the object into a dict
list_api_tokens200_response_dict = list_api_tokens200_response_instance.to_dict()
# create an instance of ListAPITokens200Response from a dict
list_api_tokens200_response_from_dict = ListAPITokens200Response.from_dict(list_api_tokens200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


