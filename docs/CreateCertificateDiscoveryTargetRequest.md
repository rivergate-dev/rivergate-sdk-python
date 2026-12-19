# CreateCertificateDiscoveryTargetRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**host** | **str** | DNS name or IP address. | 
**port** | **int** |  | 
**server_name** | **str** | TLS SNI and certificate verification name; defaults to host. | [optional] 

## Example

```python
from rivergate_sdk.models.create_certificate_discovery_target_request import CreateCertificateDiscoveryTargetRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateCertificateDiscoveryTargetRequest from a JSON string
create_certificate_discovery_target_request_instance = CreateCertificateDiscoveryTargetRequest.from_json(json)
# print the JSON string representation of the object
print(CreateCertificateDiscoveryTargetRequest.to_json())

# convert the object into a dict
create_certificate_discovery_target_request_dict = create_certificate_discovery_target_request_instance.to_dict()
# create an instance of CreateCertificateDiscoveryTargetRequest from a dict
create_certificate_discovery_target_request_from_dict = CreateCertificateDiscoveryTargetRequest.from_dict(create_certificate_discovery_target_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


