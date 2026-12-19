# ObservabilityOverview


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sampled_at** | **datetime** |  | 
**api** | [**ProcessTelemetry**](ProcessTelemetry.md) |  | 
**components** | [**List[ComponentStatus]**](ComponentStatus.md) |  | 
**pools** | [**PoolSnapshot**](PoolSnapshot.md) |  | 
**rotation** | [**RotationSnapshot**](RotationSnapshot.md) |  | 
**horus** | [**HORUSSnapshot**](HORUSSnapshot.md) |  | 
**worker_telemetry_available** | **bool** |  | 
**worker_telemetry** | [**WorkerTelemetry**](WorkerTelemetry.md) |  | [optional] 
**active_alerts** | **List[str]** |  | 

## Example

```python
from rivergate_sdk.models.observability_overview import ObservabilityOverview

# TODO update the JSON string below
json = "{}"
# create an instance of ObservabilityOverview from a JSON string
observability_overview_instance = ObservabilityOverview.from_json(json)
# print the JSON string representation of the object
print(ObservabilityOverview.to_json())

# convert the object into a dict
observability_overview_dict = observability_overview_instance.to_dict()
# create an instance of ObservabilityOverview from a dict
observability_overview_from_dict = ObservabilityOverview.from_dict(observability_overview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


