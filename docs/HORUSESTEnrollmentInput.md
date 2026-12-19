# HORUSESTEnrollmentInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**directory_url** | **str** | HTTPS origin allowlisted by HORUS_ACME_ALLOWED_HOSTS. | 
**environment_id** | **str** |  | 
**secret_id** | **str** | Secret stores the EST HTTP Basic password in ANUBIS. | 
**username** | **str** |  | 
**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  | 

## Example

```python
from rivergate_sdk.models.horusest_enrollment_input import HORUSESTEnrollmentInput

# TODO update the JSON string below
json = "{}"
# create an instance of HORUSESTEnrollmentInput from a JSON string
horusest_enrollment_input_instance = HORUSESTEnrollmentInput.from_json(json)
# print the JSON string representation of the object
print(HORUSESTEnrollmentInput.to_json())

# convert the object into a dict
horusest_enrollment_input_dict = horusest_enrollment_input_instance.to_dict()
# create an instance of HORUSESTEnrollmentInput from a dict
horusest_enrollment_input_from_dict = HORUSESTEnrollmentInput.from_dict(horusest_enrollment_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


