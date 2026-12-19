# MapWorkloadIdentityRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subject** | **str** | Exact JWT sub claim for generic OIDC workloads. | [optional] 
**namespace** | **str** |  | [optional] 
**service_account_name** | **str** |  | [optional] 
**service_account_uid** | **str** |  | [optional] 

## Example

```python
from rivergate_sdk.models.map_workload_identity_request import MapWorkloadIdentityRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MapWorkloadIdentityRequest from a JSON string
map_workload_identity_request_instance = MapWorkloadIdentityRequest.from_json(json)
# print the JSON string representation of the object
print(MapWorkloadIdentityRequest.to_json())

# convert the object into a dict
map_workload_identity_request_dict = map_workload_identity_request_instance.to_dict()
# create an instance of MapWorkloadIdentityRequest from a dict
map_workload_identity_request_from_dict = MapWorkloadIdentityRequest.from_dict(map_workload_identity_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


