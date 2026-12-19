# PoolSnapshot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**postgres** | [**PostgresPoolSnapshot**](PostgresPoolSnapshot.md) |  | 
**redis** | [**RedisPoolSnapshot**](RedisPoolSnapshot.md) |  | 

## Example

```python
from rivergate_sdk.models.pool_snapshot import PoolSnapshot

# TODO update the JSON string below
json = "{}"
# create an instance of PoolSnapshot from a JSON string
pool_snapshot_instance = PoolSnapshot.from_json(json)
# print the JSON string representation of the object
print(PoolSnapshot.to_json())

# convert the object into a dict
pool_snapshot_dict = pool_snapshot_instance.to_dict()
# create an instance of PoolSnapshot from a dict
pool_snapshot_from_dict = PoolSnapshot.from_dict(pool_snapshot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


