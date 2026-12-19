# ListSecretRotationRequests200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[SecretRotationRequest]**](SecretRotationRequest.md) |  | 

## Example

```python
from rivergate_sdk.models.list_secret_rotation_requests200_response import ListSecretRotationRequests200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListSecretRotationRequests200Response from a JSON string
list_secret_rotation_requests200_response_instance = ListSecretRotationRequests200Response.from_json(json)
# print the JSON string representation of the object
print(ListSecretRotationRequests200Response.to_json())

# convert the object into a dict
list_secret_rotation_requests200_response_dict = list_secret_rotation_requests200_response_instance.to_dict()
# create an instance of ListSecretRotationRequests200Response from a dict
list_secret_rotation_requests200_response_from_dict = ListSecretRotationRequests200Response.from_dict(list_secret_rotation_requests200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


