# WorkerTelemetry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **str** |  | 
**uptime_seconds** | **float** |  | 
**jobs** | [**List[WorkerJobSnapshot]**](WorkerJobSnapshot.md) |  | 

## Example

```python
from rivergate_sdk.models.worker_telemetry import WorkerTelemetry

# TODO update the JSON string below
json = "{}"
# create an instance of WorkerTelemetry from a JSON string
worker_telemetry_instance = WorkerTelemetry.from_json(json)
# print the JSON string representation of the object
print(WorkerTelemetry.to_json())

# convert the object into a dict
worker_telemetry_dict = worker_telemetry_instance.to_dict()
# create an instance of WorkerTelemetry from a dict
worker_telemetry_from_dict = WorkerTelemetry.from_dict(worker_telemetry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


