# ListCertificateDiscoveryTargets200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[HORUSCertificateDiscoveryTarget]**](HORUSCertificateDiscoveryTarget.md) |  | 

## Example

```python
from rivergate_sdk.models.list_certificate_discovery_targets200_response import ListCertificateDiscoveryTargets200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListCertificateDiscoveryTargets200Response from a JSON string
list_certificate_discovery_targets200_response_instance = ListCertificateDiscoveryTargets200Response.from_json(json)
# print the JSON string representation of the object
print(ListCertificateDiscoveryTargets200Response.to_json())

# convert the object into a dict
list_certificate_discovery_targets200_response_dict = list_certificate_discovery_targets200_response_instance.to_dict()
# create an instance of ListCertificateDiscoveryTargets200Response from a dict
list_certificate_discovery_targets200_response_from_dict = ListCertificateDiscoveryTargets200Response.from_dict(list_certificate_discovery_targets200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


