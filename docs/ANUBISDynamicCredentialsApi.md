# rivergate_sdk.ANUBISDynamicCredentialsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_dynamic_credential_lease**](ANUBISDynamicCredentialsApi.md#get_dynamic_credential_lease) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease} | Read lease metadata
[**issue_dynamic_credential**](ANUBISDynamicCredentialsApi.md#issue_dynamic_credential) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers/{provider}/leases | Issue a dynamic credential with a time-limited lease
[**list_dynamic_credential_providers**](ANUBISDynamicCredentialsApi.md#list_dynamic_credential_providers) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers | List dynamic credential providers
[**register_dynamic_credential_provider**](ANUBISDynamicCredentialsApi.md#register_dynamic_credential_provider) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers | Register a dynamic credential target
[**renew_dynamic_credential**](ANUBISDynamicCredentialsApi.md#renew_dynamic_credential) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease}/renew | Rotate the password and extend an active lease
[**revoke_dynamic_credential**](ANUBISDynamicCredentialsApi.md#revoke_dynamic_credential) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease} | Revoke a lease immediately


# **get_dynamic_credential_lease**
> DynamicCredentialLease get_dynamic_credential_lease(organization, project, lease)

Read lease metadata

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.dynamic_credential_lease import DynamicCredentialLease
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
    lease = 'lease_example' # str | 

    try:
        # Read lease metadata
        api_response = api_instance.get_dynamic_credential_lease(organization, project, lease)
        print("The response of ANUBISDynamicCredentialsApi->get_dynamic_credential_lease:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISDynamicCredentialsApi->get_dynamic_credential_lease: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **lease** | **str**|  | 

### Return type

[**DynamicCredentialLease**](DynamicCredentialLease.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Lease metadata without credential material |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **issue_dynamic_credential**
> IssuedDynamicCredential issue_dynamic_credential(idempotency_key, organization, project, provider, issue_dynamic_credential_request, x_csrf_token=x_csrf_token)

Issue a dynamic credential with a time-limited lease

Requires secret-write permission. The generated password is returned once and never stored by Rivergate. Default duration is 3600 seconds and the hard maximum is 86400 seconds. PostgreSQL login expiry is followed by asynchronous role revocation and session termination; Redis ACL users, MongoDB users and MySQL users are asynchronously removed by the worker.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.issue_dynamic_credential_request import IssueDynamicCredentialRequest
from rivergate_sdk.models.issued_dynamic_credential import IssuedDynamicCredential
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
    idempotency_key = 'idempotency_key_example' # str | Caller-generated key for safe operation retries; the same key cannot issue a second credential.
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    provider = 'provider_example' # str | 
    issue_dynamic_credential_request = rivergate_sdk.IssueDynamicCredentialRequest() # IssueDynamicCredentialRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Issue a dynamic credential with a time-limited lease
        api_response = api_instance.issue_dynamic_credential(idempotency_key, organization, project, provider, issue_dynamic_credential_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISDynamicCredentialsApi->issue_dynamic_credential:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISDynamicCredentialsApi->issue_dynamic_credential: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**| Caller-generated key for safe operation retries; the same key cannot issue a second credential. | 
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **provider** | **str**|  | 
 **issue_dynamic_credential_request** | [**IssueDynamicCredentialRequest**](IssueDynamicCredentialRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**IssuedDynamicCredential**](IssuedDynamicCredential.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Credential issued after its durable audit event committed |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_dynamic_credential_providers**
> DynamicCredentialProviderList list_dynamic_credential_providers(organization, project)

List dynamic credential providers

Requires project metadata access. Provider credentials are never returned.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.dynamic_credential_provider_list import DynamicCredentialProviderList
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

    try:
        # List dynamic credential providers
        api_response = api_instance.list_dynamic_credential_providers(organization, project)
        print("The response of ANUBISDynamicCredentialsApi->list_dynamic_credential_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISDynamicCredentialsApi->list_dynamic_credential_providers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**DynamicCredentialProviderList**](DynamicCredentialProviderList.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Dynamic credential provider metadata; target credentials are never returned. |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **register_dynamic_credential_provider**
> Dict[str, object] register_dynamic_credential_provider(organization, project, register_dynamic_credential_provider_request, x_csrf_token=x_csrf_token)

Register a dynamic credential target

Requires project key-management permission. Provider configuration is organization-KEK-wrapped and encrypted at rest. PostgreSQL targets are checked for verified TLS, safe parameter logging, and installed provider functions. Redis targets use ACL users restricted to a key prefix and command allowlist. MongoDB users receive database-scoped read or readWrite roles over verified TLS. MySQL users receive database-scoped SELECT, INSERT, UPDATE and DELETE privileges over verified TLS. Lease expiry and revocation require the Rivergate worker.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.register_dynamic_credential_provider_request import RegisterDynamicCredentialProviderRequest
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
    register_dynamic_credential_provider_request = rivergate_sdk.RegisterDynamicCredentialProviderRequest() # RegisterDynamicCredentialProviderRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Register a dynamic credential target
        api_response = api_instance.register_dynamic_credential_provider(organization, project, register_dynamic_credential_provider_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISDynamicCredentialsApi->register_dynamic_credential_provider:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISDynamicCredentialsApi->register_dynamic_credential_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **register_dynamic_credential_provider_request** | [**RegisterDynamicCredentialProviderRequest**](RegisterDynamicCredentialProviderRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

**Dict[str, object]**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Resource created |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **renew_dynamic_credential**
> IssuedDynamicCredential renew_dynamic_credential(idempotency_key, organization, project, lease, issue_dynamic_credential_request, x_csrf_token=x_csrf_token)

Rotate the password and extend an active lease

Requires secret-write permission from the lease owner. The replacement password is returned once and is never stored by Rivergate.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.issue_dynamic_credential_request import IssueDynamicCredentialRequest
from rivergate_sdk.models.issued_dynamic_credential import IssuedDynamicCredential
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
    idempotency_key = 'idempotency_key_example' # str | Caller-generated key for safe operation retries; the same key cannot issue a second credential.
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    lease = 'lease_example' # str | 
    issue_dynamic_credential_request = rivergate_sdk.IssueDynamicCredentialRequest() # IssueDynamicCredentialRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Rotate the password and extend an active lease
        api_response = api_instance.renew_dynamic_credential(idempotency_key, organization, project, lease, issue_dynamic_credential_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISDynamicCredentialsApi->renew_dynamic_credential:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISDynamicCredentialsApi->renew_dynamic_credential: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**| Caller-generated key for safe operation retries; the same key cannot issue a second credential. | 
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **lease** | **str**|  | 
 **issue_dynamic_credential_request** | [**IssueDynamicCredentialRequest**](IssueDynamicCredentialRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**IssuedDynamicCredential**](IssuedDynamicCredential.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Renewed credential after its durable audit event committed |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_dynamic_credential**
> DynamicCredentialLease revoke_dynamic_credential(idempotency_key, organization, project, lease, x_csrf_token=x_csrf_token)

Revoke a lease immediately

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.dynamic_credential_lease import DynamicCredentialLease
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
    idempotency_key = 'idempotency_key_example' # str | Caller-generated key for safe operation retries; the same key cannot issue a second credential.
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    lease = 'lease_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Revoke a lease immediately
        api_response = api_instance.revoke_dynamic_credential(idempotency_key, organization, project, lease, x_csrf_token=x_csrf_token)
        print("The response of ANUBISDynamicCredentialsApi->revoke_dynamic_credential:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISDynamicCredentialsApi->revoke_dynamic_credential: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**| Caller-generated key for safe operation retries; the same key cannot issue a second credential. | 
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **lease** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**DynamicCredentialLease**](DynamicCredentialLease.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Revoked lease metadata |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

