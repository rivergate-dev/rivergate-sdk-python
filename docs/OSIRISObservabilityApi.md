# rivergate_sdk.OSIRISObservabilityApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_organization_osiris_overview**](OSIRISObservabilityApi.md#get_organization_osiris_overview) | **GET** /api/v1/organizations/{organization}/osiris/overview | Read organization-scoped ANUBIS, HORUS and API telemetry


# **get_organization_osiris_overview**
> OrganizationOSIRISOverview get_organization_osiris_overview(organization)

Read organization-scoped ANUBIS, HORUS and API telemetry

Requires the observability.read organization action. The server authorizes the principal against the organization before querying tenant-filtered history. Secret values, actor IDs, resource IDs and credentials are never returned.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.organization_osiris_overview import OrganizationOSIRISOverview
from rivergate_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = rivergate_sdk.Configuration(
    host = "https://localhost:8080"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: BrowserSession
configuration.api_key['BrowserSession'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['BrowserSession'] = 'Bearer'

# Configure Bearer authorization (opaque): BearerToken
configuration = rivergate_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.OSIRISObservabilityApi(api_client)
    organization = 'organization_example' # str | 

    try:
        # Read organization-scoped ANUBIS, HORUS and API telemetry
        api_response = api_instance.get_organization_osiris_overview(organization)
        print("The response of OSIRISObservabilityApi->get_organization_osiris_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OSIRISObservabilityApi->get_organization_osiris_overview: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 

### Return type

[**OrganizationOSIRISOverview**](OrganizationOSIRISOverview.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Organization-scoped telemetry |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

