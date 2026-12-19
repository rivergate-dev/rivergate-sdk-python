# SecretValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | Sensitive plaintext; returned only after authorization and durable audit commit. | 

## Example

```python
from rivergate_sdk.models.secret_value import SecretValue

# TODO update the JSON string below
json = "{}"
# create an instance of SecretValue from a JSON string
secret_value_instance = SecretValue.from_json(json)
# print the JSON string representation of the object
print(SecretValue.to_json())

# convert the object into a dict
secret_value_dict = secret_value_instance.to_dict()
# create an instance of SecretValue from a dict
secret_value_from_dict = SecretValue.from_dict(secret_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


