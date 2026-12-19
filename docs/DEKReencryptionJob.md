# DEKReencryptionJob


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**status** | **str** |  | 
**processed_count** | **int** |  | 
**total_count** | **int** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**completed_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.dek_reencryption_job import DEKReencryptionJob

# TODO update the JSON string below
json = "{}"
# create an instance of DEKReencryptionJob from a JSON string
dek_reencryption_job_instance = DEKReencryptionJob.from_json(json)
# print the JSON string representation of the object
print(DEKReencryptionJob.to_json())

# convert the object into a dict
dek_reencryption_job_dict = dek_reencryption_job_instance.to_dict()
# create an instance of DEKReencryptionJob from a dict
dek_reencryption_job_from_dict = DEKReencryptionJob.from_dict(dek_reencryption_job_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


