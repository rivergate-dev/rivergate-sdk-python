# ChangeLocalAdministratorPasswordRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_password** | **str** |  | 
**new_password** | **str** |  | 

## Example

```python
from rivergate_sdk.models.change_local_administrator_password_request import ChangeLocalAdministratorPasswordRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeLocalAdministratorPasswordRequest from a JSON string
change_local_administrator_password_request_instance = ChangeLocalAdministratorPasswordRequest.from_json(json)
# print the JSON string representation of the object
print(ChangeLocalAdministratorPasswordRequest.to_json())

# convert the object into a dict
change_local_administrator_password_request_dict = change_local_administrator_password_request_instance.to_dict()
# create an instance of ChangeLocalAdministratorPasswordRequest from a dict
change_local_administrator_password_request_from_dict = ChangeLocalAdministratorPasswordRequest.from_dict(change_local_administrator_password_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


