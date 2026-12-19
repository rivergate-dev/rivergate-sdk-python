# GetBrowserSession200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**principal_id** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**expires_at** | **datetime** |  | [optional] 
**auth_method** | **str** |  | [optional] 
**password_change_required** | **bool** |  | [optional] 
**system_admin** | **bool** |  | [optional] 

## Example

```python
from rivergate_sdk.models.get_browser_session200_response import GetBrowserSession200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetBrowserSession200Response from a JSON string
get_browser_session200_response_instance = GetBrowserSession200Response.from_json(json)
# print the JSON string representation of the object
print(GetBrowserSession200Response.to_json())

# convert the object into a dict
get_browser_session200_response_dict = get_browser_session200_response_instance.to_dict()
# create an instance of GetBrowserSession200Response from a dict
get_browser_session200_response_from_dict = GetBrowserSession200Response.from_dict(get_browser_session200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


