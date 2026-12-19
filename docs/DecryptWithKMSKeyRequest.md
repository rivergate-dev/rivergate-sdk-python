# DecryptWithKMSKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**envelope** | [**KMSEnvelope**](KMSEnvelope.md) |  | 

## Example

```python
from rivergate_sdk.models.decrypt_with_kms_key_request import DecryptWithKMSKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DecryptWithKMSKeyRequest from a JSON string
decrypt_with_kms_key_request_instance = DecryptWithKMSKeyRequest.from_json(json)
# print the JSON string representation of the object
print(DecryptWithKMSKeyRequest.to_json())

# convert the object into a dict
decrypt_with_kms_key_request_dict = decrypt_with_kms_key_request_instance.to_dict()
# create an instance of DecryptWithKMSKeyRequest from a dict
decrypt_with_kms_key_request_from_dict = DecryptWithKMSKeyRequest.from_dict(decrypt_with_kms_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


