# CreateKMSKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 

## Example

```python
from rivergate_sdk.models.create_kms_key_request import CreateKMSKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateKMSKeyRequest from a JSON string
create_kms_key_request_instance = CreateKMSKeyRequest.from_json(json)
# print the JSON string representation of the object
print(CreateKMSKeyRequest.to_json())

# convert the object into a dict
create_kms_key_request_dict = create_kms_key_request_instance.to_dict()
# create an instance of CreateKMSKeyRequest from a dict
create_kms_key_request_from_dict = CreateKMSKeyRequest.from_dict(create_kms_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


