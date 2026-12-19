# KMSKeyStatusRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 

## Example

```python
from rivergate_sdk.models.kms_key_status_request import KMSKeyStatusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KMSKeyStatusRequest from a JSON string
kms_key_status_request_instance = KMSKeyStatusRequest.from_json(json)
# print the JSON string representation of the object
print(KMSKeyStatusRequest.to_json())

# convert the object into a dict
kms_key_status_request_dict = kms_key_status_request_instance.to_dict()
# create an instance of KMSKeyStatusRequest from a dict
kms_key_status_request_from_dict = KMSKeyStatusRequest.from_dict(kms_key_status_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


