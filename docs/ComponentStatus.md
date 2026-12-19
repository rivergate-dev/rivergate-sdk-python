# ComponentStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**status** | **str** |  | 

## Example

```python
from rivergate_sdk.models.component_status import ComponentStatus

# TODO update the JSON string below
json = "{}"
# create an instance of ComponentStatus from a JSON string
component_status_instance = ComponentStatus.from_json(json)
# print the JSON string representation of the object
print(ComponentStatus.to_json())

# convert the object into a dict
component_status_dict = component_status_instance.to_dict()
# create an instance of ComponentStatus from a dict
component_status_from_dict = ComponentStatus.from_dict(component_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


