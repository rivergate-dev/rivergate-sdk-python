# ExchangeWorkloadTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cluster_id** | **str** |  | 
**service_account_token** | **str** | Backward-compatible field for projected Kubernetes ServiceAccount JWTs. | [optional] 
**workload_token** | **str** | OIDC JWT from the explicitly configured issuer and audience. | [optional] 

## Example

```python
from rivergate_sdk.models.exchange_workload_token_request import ExchangeWorkloadTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeWorkloadTokenRequest from a JSON string
exchange_workload_token_request_instance = ExchangeWorkloadTokenRequest.from_json(json)
# print the JSON string representation of the object
print(ExchangeWorkloadTokenRequest.to_json())

# convert the object into a dict
exchange_workload_token_request_dict = exchange_workload_token_request_instance.to_dict()
# create an instance of ExchangeWorkloadTokenRequest from a dict
exchange_workload_token_request_from_dict = ExchangeWorkloadTokenRequest.from_dict(exchange_workload_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


