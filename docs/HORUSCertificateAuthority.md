# HORUSCertificateAuthority


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**parent_ca_id** | **str** |  | [optional] 
**replaces_ca_id** | **str** | Previous intermediate authority replaced by this rollover. | [optional] 
**name** | **str** |  | 
**type** | **str** |  | 
**key_algorithm** | **str** |  | [optional] 
**key_provider** | **str** | Provider holding the CA signing key. | [optional] 
**est_enabled** | **bool** | External CA has an active EST simpleenroll configuration. | 
**certificate_pem** | **str** |  | 
**certificate_chain_pem** | **str** | PEM certificates ordered from this CA certificate through its parent chain. | [optional] 
**path_length** | **int** |  | [optional] 
**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  | 
**status** | **str** |  | 
**not_after** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.horus_certificate_authority import HORUSCertificateAuthority

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSCertificateAuthority from a JSON string
horus_certificate_authority_instance = HORUSCertificateAuthority.from_json(json)
# print the JSON string representation of the object
print(HORUSCertificateAuthority.to_json())

# convert the object into a dict
horus_certificate_authority_dict = horus_certificate_authority_instance.to_dict()
# create an instance of HORUSCertificateAuthority from a dict
horus_certificate_authority_from_dict = HORUSCertificateAuthority.from_dict(horus_certificate_authority_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


