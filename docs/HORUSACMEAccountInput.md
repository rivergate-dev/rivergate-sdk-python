# HORUSACMEAccountInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**directory_url** | **str** | HTTPS ACME directory. Custom directory hostnames must appear in HORUS_ACME_ALLOWED_HOSTS. | 
**contact_email** | **str** |  | 
**agree_to_terms** | **bool** | Must be true to accept the ACME terms of service. | 

## Example

```python
from rivergate_sdk.models.horusacme_account_input import HORUSACMEAccountInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSACMEAccountInput from a JSON string
horusacme_account_input_instance = HORUSACMEAccountInput.from_json(json)
# print the JSON string representation of the object
print(HORUSACMEAccountInput.to_json())

# convert the object into a dict
horusacme_account_input_dict = horusacme_account_input_instance.to_dict()
# create an instance of HORUSACMEAccountInput from a dict
horusacme_account_input_from_dict = HORUSACMEAccountInput.from_dict(horusacme_account_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


