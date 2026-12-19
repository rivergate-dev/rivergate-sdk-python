# ListPendingCARequests200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[HORUSCASigningRequest]**](HORUSCASigningRequest.md) |  | 

## Example

```python
from rivergate_sdk.models.list_pending_ca_requests200_response import ListPendingCARequests200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListPendingCARequests200Response from a JSON string
list_pending_ca_requests200_response_instance = ListPendingCARequests200Response.from_json(json)
# print the JSON string representation of the object
print(ListPendingCARequests200Response.to_json())

# convert the object into a dict
list_pending_ca_requests200_response_dict = list_pending_ca_requests200_response_instance.to_dict()
# create an instance of ListPendingCARequests200Response from a dict
list_pending_ca_requests200_response_from_dict = ListPendingCARequests200Response.from_dict(list_pending_ca_requests200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


