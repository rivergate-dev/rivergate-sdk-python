# DEKReencryptionItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**environment_id** | **str** |  | 
**secret_id** | **str** |  | 
**version_id** | **str** |  | 
**version_number** | **int** |  | 
**status** | **str** |  | 

## Example

```python
from rivergate_sdk.models.dek_reencryption_item import DEKReencryptionItem

# TODO update the JSON string below
json = "{}"
# create an instance of DEKReencryptionItem from a JSON string
dek_reencryption_item_instance = DEKReencryptionItem.from_json(json)
# print the JSON string representation of the object
print(DEKReencryptionItem.to_json())

# convert the object into a dict
dek_reencryption_item_dict = dek_reencryption_item_instance.to_dict()
# create an instance of DEKReencryptionItem from a dict
dek_reencryption_item_from_dict = DEKReencryptionItem.from_dict(dek_reencryption_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


