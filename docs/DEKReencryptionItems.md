# DEKReencryptionItems


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[DEKReencryptionItem]**](DEKReencryptionItem.md) |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 

## Example

```python
from rivergate_sdk.models.dek_reencryption_items import DEKReencryptionItems

# TODO update the JSON string below
json = "{}"
# create an instance of DEKReencryptionItems from a JSON string
dek_reencryption_items_instance = DEKReencryptionItems.from_json(json)
# print the JSON string representation of the object
print(DEKReencryptionItems.to_json())

# convert the object into a dict
dek_reencryption_items_dict = dek_reencryption_items_instance.to_dict()
# create an instance of DEKReencryptionItems from a dict
dek_reencryption_items_from_dict = DEKReencryptionItems.from_dict(dek_reencryption_items_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


