# KMSEncryptRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plaintext** | **bytes** | Plaintext bytes encoded as base64; maximum decoded length 1 MiB. | 
**context** | **str** | Optional authenticated context that must match during decryption. | [optional] 

## Example

```python
from rivergate_sdk.models.kms_encrypt_request import KMSEncryptRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KMSEncryptRequest from a JSON string
kms_encrypt_request_instance = KMSEncryptRequest.from_json(json)
# print the JSON string representation of the object
print(KMSEncryptRequest.to_json())

# convert the object into a dict
kms_encrypt_request_dict = kms_encrypt_request_instance.to_dict()
# create an instance of KMSEncryptRequest from a dict
kms_encrypt_request_from_dict = KMSEncryptRequest.from_dict(kms_encrypt_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


