# HierarchyRotationJob


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**scope** | **str** |  | 
**organization_id** | **str** |  | [optional] 
**from_key_id** | **str** |  | [optional] 
**from_key_version** | **int** |  | [optional] 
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
from rivergate_sdk.models.hierarchy_rotation_job import HierarchyRotationJob

# TODO update the JSON string below
json = "{}"
# create an instance of HierarchyRotationJob from a JSON string
hierarchy_rotation_job_instance = HierarchyRotationJob.from_json(json)
# print the JSON string representation of the object
print(HierarchyRotationJob.to_json())

# convert the object into a dict
hierarchy_rotation_job_dict = hierarchy_rotation_job_instance.to_dict()
# create an instance of HierarchyRotationJob from a dict
hierarchy_rotation_job_from_dict = HierarchyRotationJob.from_dict(hierarchy_rotation_job_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


