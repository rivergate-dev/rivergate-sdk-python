# rivergate_sdk.SecretsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_secret_retention_policy**](SecretsApi.md#get_secret_retention_policy) | **GET** /api/v1/organizations/{organization}/projects/{project}/secret-retention | Read project secret retention policy
[**set_secret_retention_policy**](SecretsApi.md#set_secret_retention_policy) | **PUT** /api/v1/organizations/{organization}/projects/{project}/secret-retention | Configure project secret retention


# **get_secret_retention_policy**
> SecretRetentionPolicy get_secret_retention_policy(organization, project)

Read project secret retention policy

Requires project key-management permission. The default retention is 90 days when no project override is configured.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.secret_retention_policy import SecretRetentionPolicy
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
    api_instance = rivergate_sdk.SecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # Read project secret retention policy
        api_response = api_instance.get_secret_retention_policy(organization, project)
        print("The response of SecretsApi->get_secret_retention_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SecretsApi->get_secret_retention_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**SecretRetentionPolicy**](SecretRetentionPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Project retention policy |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_secret_retention_policy**
> SecretRetentionPolicy set_secret_retention_policy(organization, project, set_secret_retention_policy_request, x_csrf_token=x_csrf_token)

Configure project secret retention

Requires project key-management permission. Soft-deleted secret metadata and ciphertext become eligible for live-database purge after this many days. Purged data may still exist in database backups until their retention period expires.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.secret_retention_policy import SecretRetentionPolicy
from rivergate_sdk.models.set_secret_retention_policy_request import SetSecretRetentionPolicyRequest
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
    api_instance = rivergate_sdk.SecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    set_secret_retention_policy_request = rivergate_sdk.SetSecretRetentionPolicyRequest() # SetSecretRetentionPolicyRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Configure project secret retention
        api_response = api_instance.set_secret_retention_policy(organization, project, set_secret_retention_policy_request, x_csrf_token=x_csrf_token)
        print("The response of SecretsApi->set_secret_retention_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SecretsApi->set_secret_retention_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **set_secret_retention_policy_request** | [**SetSecretRetentionPolicyRequest**](SetSecretRetentionPolicyRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**SecretRetentionPolicy**](SecretRetentionPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated project retention policy |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

