# KMSDataKey


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key_id** | **str** |  | 
**key_version** | **int** |  | 
**plaintext_key** | **bytes** | Returned once; keep in memory only. | 
**encrypted_key** | **bytes** |  | 
**data_key_id** | **str** |  | 

## Example

```python
from rivergate_sdk.models.kms_data_key import KMSDataKey

# TODO update the JSON string below
json = "{}"
# create an instance of KMSDataKey from a JSON string
kms_data_key_instance = KMSDataKey.from_json(json)
# print the JSON string representation of the object
print(KMSDataKey.to_json())

# convert the object into a dict
kms_data_key_dict = kms_data_key_instance.to_dict()
# create an instance of KMSDataKey from a dict
kms_data_key_from_dict = KMSDataKey.from_dict(kms_data_key_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


