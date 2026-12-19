# HORUSBulkRenewRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**certificate_id** | **str** |  | 
**csr_pem** | **str** | Replacement PEM CSR. The caller retains its private key. | 
**acme_account_id** | **str** | Include for ACME certificates. | [optional] 
**dns_provider_id** | **str** | Required for DNS-01; omit for HTTP-01 and TLS-ALPN-01. | [optional] 
**challenge_type** | **str** |  | [optional] 

## Example

```python
from rivergate_sdk.models.horus_bulk_renew_request import HORUSBulkRenewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSBulkRenewRequest from a JSON string
horus_bulk_renew_request_instance = HORUSBulkRenewRequest.from_json(json)
# print the JSON string representation of the object
print(HORUSBulkRenewRequest.to_json())

# convert the object into a dict
horus_bulk_renew_request_dict = horus_bulk_renew_request_instance.to_dict()
# create an instance of HORUSBulkRenewRequest from a dict
horus_bulk_renew_request_from_dict = HORUSBulkRenewRequest.from_dict(horus_bulk_renew_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


