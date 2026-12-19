# HORUSCertificate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**ca_id** | **str** |  | 
**serial_number** | **str** |  | 
**certificate_pem** | **str** |  | 
**certificate_chain_pem** | **str** | PEM certificates ordered from the issued certificate through its issuer chain. | [optional] 
**subject** | **object** |  | 
**dns_names** | **List[str]** |  | [optional] 
**ip_addresses** | **List[str]** |  | [optional] 
**email_addresses** | **List[str]** |  | [optional] 
**purpose** | **str** |  | 
**owner_principal_id** | **str** |  | [optional] 
**status** | **str** |  | 
**not_before** | **datetime** |  | 
**not_after** | **datetime** |  | 
**revoked_at** | **datetime** |  | [optional] 
**revocation_reason** | **int** |  | [optional] 
**supersedes_certificate_id** | **str** |  | [optional] 
**provenance** | **str** |  | [optional] 
**acme_account_id** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.horus_certificate import HORUSCertificate

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSCertificate from a JSON string
horus_certificate_instance = HORUSCertificate.from_json(json)
# print the JSON string representation of the object
print(HORUSCertificate.to_json())

# convert the object into a dict
horus_certificate_dict = horus_certificate_instance.to_dict()
# create an instance of HORUSCertificate from a dict
horus_certificate_from_dict = HORUSCertificate.from_dict(horus_certificate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


