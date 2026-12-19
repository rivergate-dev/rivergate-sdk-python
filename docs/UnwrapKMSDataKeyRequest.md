# UnwrapKMSDataKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key_version** | **int** |  | 
**data_key_id** | **str** |  | 
**encrypted_key** | **bytes** |  | 

## Example

```python
from rivergate_sdk.models.unwrap_kms_data_key_request import UnwrapKMSDataKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UnwrapKMSDataKeyRequest from a JSON string
unwrap_kms_data_key_request_instance = UnwrapKMSDataKeyRequest.from_json(json)
# print the JSON string representation of the object
print(UnwrapKMSDataKeyRequest.to_json())

# convert the object into a dict
unwrap_kms_data_key_request_dict = unwrap_kms_data_key_request_instance.to_dict()
# create an instance of UnwrapKMSDataKeyRequest from a dict
unwrap_kms_data_key_request_from_dict = UnwrapKMSDataKeyRequest.from_dict(unwrap_kms_data_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


