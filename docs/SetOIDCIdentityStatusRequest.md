# SetOIDCIdentityStatusRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 

## Example

```python
from rivergate_sdk.models.set_oidc_identity_status_request import SetOIDCIdentityStatusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetOIDCIdentityStatusRequest from a JSON string
set_oidc_identity_status_request_instance = SetOIDCIdentityStatusRequest.from_json(json)
# print the JSON string representation of the object
print(SetOIDCIdentityStatusRequest.to_json())

# convert the object into a dict
set_oidc_identity_status_request_dict = set_oidc_identity_status_request_instance.to_dict()
# create an instance of SetOIDCIdentityStatusRequest from a dict
set_oidc_identity_status_request_from_dict = SetOIDCIdentityStatusRequest.from_dict(set_oidc_identity_status_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


