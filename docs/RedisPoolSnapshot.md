# RedisPoolSnapshot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  | 
**total** | **int** |  | 
**idle** | **int** |  | 
**pending** | **int** |  | 
**hits** | **int** |  | 
**misses** | **int** |  | 
**timeouts** | **int** |  | 
**wait_seconds** | **float** |  | 

## Example

```python
from rivergate_sdk.models.redis_pool_snapshot import RedisPoolSnapshot

# TODO update the JSON string below
json = "{}"
# create an instance of RedisPoolSnapshot from a JSON string
redis_pool_snapshot_instance = RedisPoolSnapshot.from_json(json)
# print the JSON string representation of the object
print(RedisPoolSnapshot.to_json())

# convert the object into a dict
redis_pool_snapshot_dict = redis_pool_snapshot_instance.to_dict()
# create an instance of RedisPoolSnapshot from a dict
redis_pool_snapshot_from_dict = RedisPoolSnapshot.from_dict(redis_pool_snapshot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


