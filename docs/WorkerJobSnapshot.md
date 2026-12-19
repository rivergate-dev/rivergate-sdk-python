# WorkerJobSnapshot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**runs** | **int** |  | 
**failures** | **int** |  | 
**worked_batches** | **int** |  | 
**average_duration_seconds** | **float** |  | 

## Example

```python
from rivergate_sdk.models.worker_job_snapshot import WorkerJobSnapshot

# TODO update the JSON string below
json = "{}"
# create an instance of WorkerJobSnapshot from a JSON string
worker_job_snapshot_instance = WorkerJobSnapshot.from_json(json)
# print the JSON string representation of the object
print(WorkerJobSnapshot.to_json())

# convert the object into a dict
worker_job_snapshot_dict = worker_job_snapshot_instance.to_dict()
# create an instance of WorkerJobSnapshot from a dict
worker_job_snapshot_from_dict = WorkerJobSnapshot.from_dict(worker_job_snapshot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


