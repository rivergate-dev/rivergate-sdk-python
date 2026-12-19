# PlatformRecoveryStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | [optional] 
**restore_enabled** | **bool** |  | [optional] 
**tool_ready** | **bool** |  | [optional] 
**backup_interval** | **str** |  | [optional] 
**backup_interval_seconds** | **float** |  | [optional] 
**retention_count** | **int** |  | [optional] 
**encryption** | **str** |  | [optional] 
**encryption_key_id** | **str** |  | [optional] 
**required_root_keys** | [**List[PlatformRecoveryStatusRequiredRootKeysInner]**](PlatformRecoveryStatusRequiredRootKeysInner.md) |  | [optional] 
**latest_backup_at** | **datetime** |  | [optional] 
**latest_verified_at** | **datetime** |  | [optional] 
**pending_jobs** | **int** |  | [optional] 
**recovery_notice** | **str** |  | [optional] 

## Example

```python
from rivergate_sdk.models.platform_recovery_status import PlatformRecoveryStatus

# TODO update the JSON string below
json = "{}"
# create an instance of PlatformRecoveryStatus from a JSON string
platform_recovery_status_instance = PlatformRecoveryStatus.from_json(json)
# print the JSON string representation of the object
print(PlatformRecoveryStatus.to_json())

# convert the object into a dict
platform_recovery_status_dict = platform_recovery_status_instance.to_dict()
# create an instance of PlatformRecoveryStatus from a dict
platform_recovery_status_from_dict = PlatformRecoveryStatus.from_dict(platform_recovery_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


