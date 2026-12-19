# PostgresPoolSnapshot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  | 
**total** | **int** |  | 
**acquired** | **int** |  | 
**idle** | **int** |  | 
**max** | **int** |  | 
**acquire_count** | **int** |  | 
**acquire_wait_seconds** | **float** |  | 
**empty_acquire_count** | **int** |  | 
**cancelled_acquire_count** | **int** |  | 
**new_connections** | **int** |  | [optional] 

## Example

```python
from rivergate_sdk.models.postgres_pool_snapshot import PostgresPoolSnapshot

# TODO update the JSON string below
json = "{}"
# create an instance of PostgresPoolSnapshot from a JSON string
postgres_pool_snapshot_instance = PostgresPoolSnapshot.from_json(json)
# print the JSON string representation of the object
print(PostgresPoolSnapshot.to_json())

# convert the object into a dict
postgres_pool_snapshot_dict = postgres_pool_snapshot_instance.to_dict()
# create an instance of PostgresPoolSnapshot from a dict
postgres_pool_snapshot_from_dict = PostgresPoolSnapshot.from_dict(postgres_pool_snapshot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


