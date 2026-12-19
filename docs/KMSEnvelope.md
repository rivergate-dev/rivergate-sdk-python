# KMSEnvelope


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format_version** | **int** |  | 
**algorithm** | **str** |  | 
**key_id** | **str** |  | 
**key_version** | **int** |  | 
**nonce** | **bytes** |  | 
**ciphertext** | **bytes** |  | 
**context** | **str** |  | [optional] 

## Example

```python
from rivergate_sdk.models.kms_envelope import KMSEnvelope

# TODO update the JSON string below
json = "{}"
# create an instance of KMSEnvelope from a JSON string
kms_envelope_instance = KMSEnvelope.from_json(json)
# print the JSON string representation of the object
print(KMSEnvelope.to_json())

# convert the object into a dict
kms_envelope_dict = kms_envelope_instance.to_dict()
# create an instance of KMSEnvelope from a dict
kms_envelope_from_dict = KMSEnvelope.from_dict(kms_envelope_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


