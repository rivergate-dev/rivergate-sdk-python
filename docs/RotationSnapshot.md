# RotationSnapshot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  | 
**active_project_key_jobs** | **int** |  | 
**active_hierarchy_key_jobs** | **int** |  | 
**active_dek_reencryption_jobs** | **int** |  | 
**pending_secret_replacements** | **int** |  | 
**due_secret_purges** | **int** |  | 
**blocked_secret_purges** | **int** |  | 
**pending_lease_revocations** | **int** |  | 
**failed_leases_last_day** | **int** |  | 

## Example

```python
from rivergate_sdk.models.rotation_snapshot import RotationSnapshot

# TODO update the JSON string below
json = "{}"
# create an instance of RotationSnapshot from a JSON string
rotation_snapshot_instance = RotationSnapshot.from_json(json)
# print the JSON string representation of the object
print(RotationSnapshot.to_json())

# convert the object into a dict
rotation_snapshot_dict = rotation_snapshot_instance.to_dict()
# create an instance of RotationSnapshot from a dict
rotation_snapshot_from_dict = RotationSnapshot.from_dict(rotation_snapshot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


