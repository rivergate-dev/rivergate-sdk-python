# HORUSCASigningRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**parent_ca_id** | **str** |  | 
**name** | **str** |  | 
**common_name** | **str** |  | 
**key_algorithm** | **str** |  | 
**csr_pem** | **str** | PKCS#10 CSR; it contains the public key only. | 
**path_length** | **int** |  | [optional] 
**validity_days** | **int** |  | 
**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  | 
**status** | **str** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from rivergate_sdk.models.horusca_signing_request import HORUSCASigningRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSCASigningRequest from a JSON string
horusca_signing_request_instance = HORUSCASigningRequest.from_json(json)
# print the JSON string representation of the object
print(HORUSCASigningRequest.to_json())

# convert the object into a dict
horusca_signing_request_dict = horusca_signing_request_instance.to_dict()
# create an instance of HORUSCASigningRequest from a dict
horusca_signing_request_from_dict = HORUSCASigningRequest.from_dict(horusca_signing_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


