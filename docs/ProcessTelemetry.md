# ProcessTelemetry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **str** |  | 
**started_at** | **datetime** |  | 
**uptime_seconds** | **float** |  | 
**requests_since_start** | **int** |  | 
**server_errors_since_start** | **int** |  | 
**average_request_seconds** | **float** |  | 
**otlp_export_configured** | **bool** |  | 
**otlp_logs_configured** | **bool** |  | 
**otlp_metrics_configured** | **bool** |  | 
**otlp_traces_configured** | **bool** |  | 
**prometheus_scrape_configured** | **bool** |  | 
**secret_operations_since_start** | **int** |  | 
**secret_failures_since_start** | **int** |  | 
**key_operations_since_start** | **int** |  | 
**key_failures_since_start** | **int** |  | 
**horus_operations_since_start** | **int** |  | 
**horus_failures_since_start** | **int** |  | 

## Example

```python
from rivergate_sdk.models.process_telemetry import ProcessTelemetry

# TODO update the JSON string below
json = "{}"
# create an instance of ProcessTelemetry from a JSON string
process_telemetry_instance = ProcessTelemetry.from_json(json)
# print the JSON string representation of the object
print(ProcessTelemetry.to_json())

# convert the object into a dict
process_telemetry_dict = process_telemetry_instance.to_dict()
# create an instance of ProcessTelemetry from a dict
process_telemetry_from_dict = ProcessTelemetry.from_dict(process_telemetry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


