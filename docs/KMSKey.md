# KMSKey


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**name** | **str** |  | 
**status** | **str** |  | 
**active_version** | **int** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**destruction_request** | [**KMSDestructionRequest**](KMSDestructionRequest.md) |  | [optional] 

## Example

```python
from rivergate_sdk.models.kms_key import KMSKey

# TODO update the JSON string below
json = "{}"
# create an instance of KMSKey from a JSON string
kms_key_instance = KMSKey.from_json(json)
# print the JSON string representation of the object
print(KMSKey.to_json())

# convert the object into a dict
kms_key_dict = kms_key_instance.to_dict()
# create an instance of KMSKey from a dict
kms_key_from_dict = KMSKey.from_dict(kms_key_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


