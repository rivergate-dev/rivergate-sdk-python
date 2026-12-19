# OrganizationTelemetryEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**occurred_at** | **datetime** |  | 
**component** | **str** |  | 
**action** | **str** |  | 
**outcome** | **str** |  | 
**route** | **str** |  | [optional] 
**duration_ms** | **float** |  | [optional] 
**trace_id** | **str** |  | [optional] 

## Example

```python
from rivergate_sdk.models.organization_telemetry_event import OrganizationTelemetryEvent

# TODO update the JSON string below
json = "{}"
# create an instance of OrganizationTelemetryEvent from a JSON string
organization_telemetry_event_instance = OrganizationTelemetryEvent.from_json(json)
# print the JSON string representation of the object
print(OrganizationTelemetryEvent.to_json())

# convert the object into a dict
organization_telemetry_event_dict = organization_telemetry_event_instance.to_dict()
# create an instance of OrganizationTelemetryEvent from a dict
organization_telemetry_event_from_dict = OrganizationTelemetryEvent.from_dict(organization_telemetry_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


