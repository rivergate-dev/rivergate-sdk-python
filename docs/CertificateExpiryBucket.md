# CertificateExpiryBucket


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **datetime** |  | 
**count** | **int** |  | 

## Example

```python
from rivergate_sdk.models.certificate_expiry_bucket import CertificateExpiryBucket

# TODO update the JSON string below
json = "{}"
# create an instance of CertificateExpiryBucket from a JSON string
certificate_expiry_bucket_instance = CertificateExpiryBucket.from_json(json)
# print the JSON string representation of the object
print(CertificateExpiryBucket.to_json())

# convert the object into a dict
certificate_expiry_bucket_dict = certificate_expiry_bucket_instance.to_dict()
# create an instance of CertificateExpiryBucket from a dict
certificate_expiry_bucket_from_dict = CertificateExpiryBucket.from_dict(certificate_expiry_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


