# StartDEKReencryptionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version_ids** | **List[str]** |  | [optional] 
**dek_ids** | **List[str]** |  | [optional] 

## Example

```python
from rivergate_sdk.models.start_dek_reencryption_request import StartDEKReencryptionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StartDEKReencryptionRequest from a JSON string
start_dek_reencryption_request_instance = StartDEKReencryptionRequest.from_json(json)
# print the JSON string representation of the object
print(StartDEKReencryptionRequest.to_json())

# convert the object into a dict
start_dek_reencryption_request_dict = start_dek_reencryption_request_instance.to_dict()
# create an instance of StartDEKReencryptionRequest from a dict
start_dek_reencryption_request_from_dict = StartDEKReencryptionRequest.from_dict(start_dek_reencryption_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


