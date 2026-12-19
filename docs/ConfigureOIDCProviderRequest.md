# ConfigureOIDCProviderRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issuer** | **str** |  | 
**client_id** | **str** |  | 
**client_secret** | **str** |  | 
**redirect_url** | **str** | Exact callback URL ending in /auth/oidc/callback | 

## Example

```python
from rivergate_sdk.models.configure_oidc_provider_request import ConfigureOIDCProviderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigureOIDCProviderRequest from a JSON string
configure_oidc_provider_request_instance = ConfigureOIDCProviderRequest.from_json(json)
# print the JSON string representation of the object
print(ConfigureOIDCProviderRequest.to_json())

# convert the object into a dict
configure_oidc_provider_request_dict = configure_oidc_provider_request_instance.to_dict()
# create an instance of ConfigureOIDCProviderRequest from a dict
configure_oidc_provider_request_from_dict = ConfigureOIDCProviderRequest.from_dict(configure_oidc_provider_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


