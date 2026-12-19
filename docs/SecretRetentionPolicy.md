# SecretRetentionPolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization_id** | **str** |  | 
**project_id** | **str** |  | 
**retention_days** | **int** |  | 
**uses_default** | **bool** |  | 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from rivergate_sdk.models.secret_retention_policy import SecretRetentionPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of SecretRetentionPolicy from a JSON string
secret_retention_policy_instance = SecretRetentionPolicy.from_json(json)
# print the JSON string representation of the object
print(SecretRetentionPolicy.to_json())

# convert the object into a dict
secret_retention_policy_dict = secret_retention_policy_instance.to_dict()
# create an instance of SecretRetentionPolicy from a dict
secret_retention_policy_from_dict = SecretRetentionPolicy.from_dict(secret_retention_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


