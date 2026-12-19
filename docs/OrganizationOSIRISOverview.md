# OrganizationOSIRISOverview


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sampled_at** | **datetime** |  | 
**api** | [**Dict[str, OrganizationRequestSummary]**](OrganizationRequestSummary.md) |  | 
**usage_trend** | [**List[OrganizationDailyUsage]**](OrganizationDailyUsage.md) |  | 
**anubis** | [**Dict[str, OrganizationOperationSummary]**](OrganizationOperationSummary.md) |  | 
**horus** | [**Dict[str, OrganizationOperationSummary]**](OrganizationOperationSummary.md) |  | 
**authorities** | [**List[OrganizationAuthorityHealth]**](OrganizationAuthorityHealth.md) |  | 
**expiring_authorities** | **int** | Registered non-revoked CA certificates expiring within 30 days. | 
**expired_authorities** | **int** | Registered non-revoked CA certificates past their not-after date. | 
**certificate_status** | [**OrganizationCertificateStatusHealth**](OrganizationCertificateStatusHealth.md) |  | 
**expired_certificates** | **int** |  | 
**expiry_timeline** | [**List[CertificateExpiryBucket]**](CertificateExpiryBucket.md) |  | 
**events** | [**List[OrganizationTelemetryEvent]**](OrganizationTelemetryEvent.md) |  | 
**components** | [**List[ComponentStatus]**](ComponentStatus.md) |  | 
**alerts** | **List[str]** |  | 

## Example

```python
from rivergate_sdk.models.organization_osiris_overview import OrganizationOSIRISOverview

# TODO update the JSON string below
json = "{}"
# create an instance of OrganizationOSIRISOverview from a JSON string
organization_osiris_overview_instance = OrganizationOSIRISOverview.from_json(json)
# print the JSON string representation of the object
print(OrganizationOSIRISOverview.to_json())

# convert the object into a dict
organization_osiris_overview_dict = organization_osiris_overview_instance.to_dict()
# create an instance of OrganizationOSIRISOverview from a dict
organization_osiris_overview_from_dict = OrganizationOSIRISOverview.from_dict(organization_osiris_overview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


