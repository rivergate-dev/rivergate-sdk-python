# ProjectKeyRotationJob


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**from_key_id** | **str** |  | 
**from_key_version** | **int** |  | 
**to_key_id** | **str** |  | 
**to_key_version** | **int** |  | 
**status** | **str** |  | 
**processed** | **int** |  | 
**total** | **int** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**completed_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.project_key_rotation_job import ProjectKeyRotationJob

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectKeyRotationJob from a JSON string
project_key_rotation_job_instance = ProjectKeyRotationJob.from_json(json)
# print the JSON string representation of the object
print(ProjectKeyRotationJob.to_json())

# convert the object into a dict
project_key_rotation_job_dict = project_key_rotation_job_instance.to_dict()
# create an instance of ProjectKeyRotationJob from a dict
project_key_rotation_job_from_dict = ProjectKeyRotationJob.from_dict(project_key_rotation_job_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


