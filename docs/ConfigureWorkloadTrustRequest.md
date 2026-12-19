# ConfigureWorkloadTrustRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issuer** | **str** |  | 
**jwks_url** | **str** |  | 
**audience** | **str** |  | 

## Example

```python
from rivergate_sdk.models.configure_workload_trust_request import ConfigureWorkloadTrustRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigureWorkloadTrustRequest from a JSON string
configure_workload_trust_request_instance = ConfigureWorkloadTrustRequest.from_json(json)
# print the JSON string representation of the object
print(ConfigureWorkloadTrustRequest.to_json())

# convert the object into a dict
configure_workload_trust_request_dict = configure_workload_trust_request_instance.to_dict()
# create an instance of ConfigureWorkloadTrustRequest from a dict
configure_workload_trust_request_from_dict = ConfigureWorkloadTrustRequest.from_dict(configure_workload_trust_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


