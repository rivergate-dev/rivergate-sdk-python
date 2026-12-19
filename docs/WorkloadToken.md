# WorkloadToken


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | **str** |  | [readonly] 
**token_type** | **str** |  | 
**expires_at** | **datetime** |  | 
**expires_in** | **int** |  | 

## Example

```python
from rivergate_sdk.models.workload_token import WorkloadToken

# TODO update the JSON string below
json = "{}"
# create an instance of WorkloadToken from a JSON string
workload_token_instance = WorkloadToken.from_json(json)
# print the JSON string representation of the object
print(WorkloadToken.to_json())

# convert the object into a dict
workload_token_dict = workload_token_instance.to_dict()
# create an instance of WorkloadToken from a dict
workload_token_from_dict = WorkloadToken.from_dict(workload_token_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


