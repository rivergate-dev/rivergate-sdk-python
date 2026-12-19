# GrantMemberRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**principal_id** | **str** |  | 
**role** | **str** |  | 

## Example

```python
from rivergate_sdk.models.grant_member_request import GrantMemberRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GrantMemberRequest from a JSON string
grant_member_request_instance = GrantMemberRequest.from_json(json)
# print the JSON string representation of the object
print(GrantMemberRequest.to_json())

# convert the object into a dict
grant_member_request_dict = grant_member_request_instance.to_dict()
# create an instance of GrantMemberRequest from a dict
grant_member_request_from_dict = GrantMemberRequest.from_dict(grant_member_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


