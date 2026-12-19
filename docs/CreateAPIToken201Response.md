# CreateAPIToken201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **str** | Raw bearer token; shown only in this response. | 
**item** | [**APIToken**](APIToken.md) |  | 

## Example

```python
from rivergate_sdk.models.create_api_token201_response import CreateAPIToken201Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAPIToken201Response from a JSON string
create_api_token201_response_instance = CreateAPIToken201Response.from_json(json)
# print the JSON string representation of the object
print(CreateAPIToken201Response.to_json())

# convert the object into a dict
create_api_token201_response_dict = create_api_token201_response_instance.to_dict()
# create an instance of CreateAPIToken201Response from a dict
create_api_token201_response_from_dict = CreateAPIToken201Response.from_dict(create_api_token201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


