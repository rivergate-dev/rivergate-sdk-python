# CreateInitialSuperAdministratorRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** |  | 
**last_name** | **str** |  | 
**email** | **str** |  | 
**password** | **str** |  | 
**edit** | **bool** | Explicitly edit the same initial administrator before activation. | [optional] 

## Example

```python
from rivergate_sdk.models.create_initial_super_administrator_request import CreateInitialSuperAdministratorRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInitialSuperAdministratorRequest from a JSON string
create_initial_super_administrator_request_instance = CreateInitialSuperAdministratorRequest.from_json(json)
# print the JSON string representation of the object
print(CreateInitialSuperAdministratorRequest.to_json())

# convert the object into a dict
create_initial_super_administrator_request_dict = create_initial_super_administrator_request_instance.to_dict()
# create an instance of CreateInitialSuperAdministratorRequest from a dict
create_initial_super_administrator_request_from_dict = CreateInitialSuperAdministratorRequest.from_dict(create_initial_super_administrator_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


