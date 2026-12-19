# ActivateInstallationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**confirmed** | **bool** | Must be true to complete the one-time installation. | 

## Example

```python
from rivergate_sdk.models.activate_installation_request import ActivateInstallationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ActivateInstallationRequest from a JSON string
activate_installation_request_instance = ActivateInstallationRequest.from_json(json)
# print the JSON string representation of the object
print(ActivateInstallationRequest.to_json())

# convert the object into a dict
activate_installation_request_dict = activate_installation_request_instance.to_dict()
# create an instance of ActivateInstallationRequest from a dict
activate_installation_request_from_dict = ActivateInstallationRequest.from_dict(activate_installation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


