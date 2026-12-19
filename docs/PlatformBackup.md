# PlatformBackup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**manifest** | **Dict[str, object]** |  | [optional] 
**encrypted_bytes** | **int** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**verified_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.platform_backup import PlatformBackup

# TODO update the JSON string below
json = "{}"
# create an instance of PlatformBackup from a JSON string
platform_backup_instance = PlatformBackup.from_json(json)
# print the JSON string representation of the object
print(PlatformBackup.to_json())

# convert the object into a dict
platform_backup_dict = platform_backup_instance.to_dict()
# create an instance of PlatformBackup from a dict
platform_backup_from_dict = PlatformBackup.from_dict(platform_backup_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


