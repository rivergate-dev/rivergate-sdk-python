# rivergate_sdk.ANUBISDynamicCredentialsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_dynamic_credential_leases**](ANUBISDynamicCredentialsApi.md#list_dynamic_credential_leases) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases | List recent project dynamic credential leases


# **list_dynamic_credential_leases**
> DynamicCredentialLeaseItems list_dynamic_credential_leases(organization, project, limit=limit)

List recent project dynamic credential leases

Requires project metadata access. Returns lease lifecycle metadata only; credential passwords are never stored or returned by this operation.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.dynamic_credential_lease_items import DynamicCredentialLeaseItems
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
    api_instance = rivergate_sdk.ANUBISDynamicCredentialsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    limit = 100 # int |  (optional) (default to 100)

    try:
        # List recent project dynamic credential leases
        api_response = api_instance.list_dynamic_credential_leases(organization, project, limit=limit)
        print("The response of ANUBISDynamicCredentialsApi->list_dynamic_credential_leases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISDynamicCredentialsApi->list_dynamic_credential_leases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **limit** | **int**|  | [optional] [default to 100]

### Return type

[**DynamicCredentialLeaseItems**](DynamicCredentialLeaseItems.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recent lease metadata |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

