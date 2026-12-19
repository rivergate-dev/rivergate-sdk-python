# OrganizationCertificateStatusHealth


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stale_crls** | **int** | Managed authorities with revoked certificates and a missing or expired CRL. | 

## Example

```python
from rivergate_sdk.models.organization_certificate_status_health import OrganizationCertificateStatusHealth

# TODO update the JSON string below
json = "{}"
# create an instance of OrganizationCertificateStatusHealth from a JSON string
organization_certificate_status_health_instance = OrganizationCertificateStatusHealth.from_json(json)
# print the JSON string representation of the object
print(OrganizationCertificateStatusHealth.to_json())

# convert the object into a dict
organization_certificate_status_health_dict = organization_certificate_status_health_instance.to_dict()
# create an instance of OrganizationCertificateStatusHealth from a dict
organization_certificate_status_health_from_dict = OrganizationCertificateStatusHealth.from_dict(organization_certificate_status_health_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


