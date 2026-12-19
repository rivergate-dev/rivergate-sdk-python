# HORUSCertificateDiscoveryTarget


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**host** | **str** |  | 
**port** | **int** |  | 
**server_name** | **str** |  | 
**scan_status** | **str** |  | 
**certificate_status** | **str** |  | [optional] 
**certificate_fingerprint** | **str** |  | [optional] 
**certificate_pem** | **str** |  | [optional] 
**certificate_chain_pem** | **str** |  | [optional] 
**not_after** | **datetime** |  | [optional] 
**last_scan_at** | **datetime** |  | [optional] 
**last_error** | **str** |  | [optional] 
**created_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.horus_certificate_discovery_target import HORUSCertificateDiscoveryTarget

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSCertificateDiscoveryTarget from a JSON string
horus_certificate_discovery_target_instance = HORUSCertificateDiscoveryTarget.from_json(json)
# print the JSON string representation of the object
print(HORUSCertificateDiscoveryTarget.to_json())

# convert the object into a dict
horus_certificate_discovery_target_dict = horus_certificate_discovery_target_instance.to_dict()
# create an instance of HORUSCertificateDiscoveryTarget from a dict
horus_certificate_discovery_target_from_dict = HORUSCertificateDiscoveryTarget.from_dict(horus_certificate_discovery_target_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


