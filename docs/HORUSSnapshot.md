# HORUSSnapshot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  | 
**active_authorities** | **int** |  | 
**active_certificates** | **int** |  | 
**expiring_within_30_days** | **int** |  | 
**issued_last_24_hours** | **int** |  | 
**renewed_last_24_hours** | **int** |  | 
**revoked_last_24_hours** | **int** |  | 

## Example

```python
from rivergate_sdk.models.horus_snapshot import HORUSSnapshot

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSSnapshot from a JSON string
horus_snapshot_instance = HORUSSnapshot.from_json(json)
# print the JSON string representation of the object
print(HORUSSnapshot.to_json())

# convert the object into a dict
horus_snapshot_dict = horus_snapshot_instance.to_dict()
# create an instance of HORUSSnapshot from a dict
horus_snapshot_from_dict = HORUSSnapshot.from_dict(horus_snapshot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


