# LoginLocalAdministratorRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**username** | **str** | Initial administrator email address; legacy bootstrap installations may use admin. | 
**password** | **str** |  | 

## Example

```python
from rivergate_sdk.models.login_local_administrator_request import LoginLocalAdministratorRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LoginLocalAdministratorRequest from a JSON string
login_local_administrator_request_instance = LoginLocalAdministratorRequest.from_json(json)
# print the JSON string representation of the object
print(LoginLocalAdministratorRequest.to_json())

# convert the object into a dict
login_local_administrator_request_dict = login_local_administrator_request_instance.to_dict()
# create an instance of LoginLocalAdministratorRequest from a dict
login_local_administrator_request_from_dict = LoginLocalAdministratorRequest.from_dict(login_local_administrator_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


