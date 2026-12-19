# KMSDestructionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**key_id** | **str** |  | 
**requested_by** | **str** |  | 
**requested_at** | **datetime** |  | 
**destroy_after** | **datetime** |  | 
**status** | **str** |  | 

## Example

```python
from rivergate_sdk.models.kms_destruction_request import KMSDestructionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KMSDestructionRequest from a JSON string
kms_destruction_request_instance = KMSDestructionRequest.from_json(json)
# print the JSON string representation of the object
print(KMSDestructionRequest.to_json())

# convert the object into a dict
kms_destruction_request_dict = kms_destruction_request_instance.to_dict()
# create an instance of KMSDestructionRequest from a dict
kms_destruction_request_from_dict = KMSDestructionRequest.from_dict(kms_destruction_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


