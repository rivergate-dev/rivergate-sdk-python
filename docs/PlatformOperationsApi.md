# rivergate_sdk.PlatformOperationsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_instance_access_policy**](PlatformOperationsApi.md#get_instance_access_policy) | **GET** /api/v1/system/access-policy | Read instance-wide account creation policy
[**get_system_observability_overview**](PlatformOperationsApi.md#get_system_observability_overview) | **GET** /api/v1/system/observability | Read deployment-wide Rivergate service health
[**update_instance_access_policy**](PlatformOperationsApi.md#update_instance_access_policy) | **PUT** /api/v1/system/access-policy | Update instance-wide account creation policy


# **get_instance_access_policy**
> get_instance_access_policy()

Read instance-wide account creation policy

Restricted to human system administrators. Reports provider availability but no credentials.

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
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

# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.PlatformOperationsApi(api_client)

    try:
        # Read instance-wide account creation policy
        api_instance.get_instance_access_policy()
    except Exception as e:
        print("Exception when calling PlatformOperationsApi->get_instance_access_policy: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Access policy and sanitized authentication method status |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_system_observability_overview**
> ObservabilityOverview get_system_observability_overview()

Read deployment-wide Rivergate service health

Restricted to Rivergate system administrators. This deployment-level view is separate from organization-scoped OSIRIS dashboards.

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.observability_overview import ObservabilityOverview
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

# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.PlatformOperationsApi(api_client)

    try:
        # Read deployment-wide Rivergate service health
        api_response = api_instance.get_system_observability_overview()
        print("The response of PlatformOperationsApi->get_system_observability_overview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlatformOperationsApi->get_system_observability_overview: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ObservabilityOverview**](ObservabilityOverview.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Live component health, API process counters, PostgreSQL and Redis pool snapshots, aggregate rotation state and worker job outcomes |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_instance_access_policy**
> update_instance_access_policy(update_instance_access_policy_request, x_csrf_token=x_csrf_token)

Update instance-wide account creation policy

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.update_instance_access_policy_request import UpdateInstanceAccessPolicyRequest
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

# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.PlatformOperationsApi(api_client)
    update_instance_access_policy_request = rivergate_sdk.UpdateInstanceAccessPolicyRequest() # UpdateInstanceAccessPolicyRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Update instance-wide account creation policy
        api_instance.update_instance_access_policy(update_instance_access_policy_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling PlatformOperationsApi->update_instance_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_instance_access_policy_request** | [**UpdateInstanceAccessPolicyRequest**](UpdateInstanceAccessPolicyRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

void (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Access policy updated and audited |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Provider configuration does not permit this selection |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

