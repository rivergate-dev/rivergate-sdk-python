# rivergate_sdk.AuthenticationApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**change_local_administrator_password**](AuthenticationApi.md#change_local_administrator_password) | **POST** /auth/local/password | Change local administrator password
[**complete_oidc_login**](AuthenticationApi.md#complete_oidc_login) | **GET** /auth/oidc/callback | OIDC provider callback
[**configure_oidc_provider**](AuthenticationApi.md#configure_oidc_provider) | **PUT** /auth/oidc/provider | Configure OIDC provider
[**configure_workload_trust**](AuthenticationApi.md#configure_workload_trust) | **PUT** /auth/workload/clusters/{cluster} | Configure explicit issuer and JWKS trust for a workload trust ID
[**create_api_token**](AuthenticationApi.md#create_api_token) | **POST** /auth/tokens | Create a personal API token; its value is returned once
[**disable_workload_identity_mapping**](AuthenticationApi.md#disable_workload_identity_mapping) | **DELETE** /auth/workload/clusters/{cluster}/mappings/{mapping} | Disable a workload mapping and revoke its active Rivergate tokens
[**disable_workload_trust**](AuthenticationApi.md#disable_workload_trust) | **DELETE** /auth/workload/clusters/{cluster} | Disable a workload trust ID and reject its token exchanges
[**exchange_workload_token**](AuthenticationApi.md#exchange_workload_token) | **POST** /auth/workload/token-exchange | Exchange a trusted workload OIDC JWT for a five-minute Rivergate token
[**get_browser_session**](AuthenticationApi.md#get_browser_session) | **GET** /auth/session | Get the current browser identity
[**get_oidc_provider_configuration**](AuthenticationApi.md#get_oidc_provider_configuration) | **GET** /auth/oidc/provider | Get OIDC provider configuration
[**get_oidc_sign_in_status**](AuthenticationApi.md#get_oidc_sign_in_status) | **GET** /auth/oidc/status | Check whether browser OIDC sign-in is configured
[**grant_oidc_system_administrator**](AuthenticationApi.md#grant_oidc_system_administrator) | **POST** /auth/identities/{principal}/system-admin | Grant OIDC system administrator
[**list_api_tokens**](AuthenticationApi.md#list_api_tokens) | **GET** /auth/tokens | List the current user&#39;s token metadata
[**list_rivergate_identities**](AuthenticationApi.md#list_rivergate_identities) | **GET** /auth/identities | List rivergate identities
[**list_workload_mappings**](AuthenticationApi.md#list_workload_mappings) | **GET** /auth/workload/clusters/{cluster}/mappings | List exact workload identity mappings
[**list_workload_trust**](AuthenticationApi.md#list_workload_trust) | **GET** /auth/workload/clusters | List configured workload issuer trust
[**login_local_administrator**](AuthenticationApi.md#login_local_administrator) | **POST** /auth/local/login | Sign in with the local bootstrap or explicitly activated recovery account
[**logout_browser_session**](AuthenticationApi.md#logout_browser_session) | **POST** /auth/logout | Logout browser session
[**map_workload_identity**](AuthenticationApi.md#map_workload_identity) | **POST** /auth/workload/clusters/{cluster}/mappings | Map an exact OIDC subject or Kubernetes ServiceAccount UID to a machine principal
[**revoke_api_token**](AuthenticationApi.md#revoke_api_token) | **DELETE** /auth/tokens/{token} | Revoke API token
[**set_oidc_identity_status**](AuthenticationApi.md#set_oidc_identity_status) | **PUT** /auth/identities/{principal}/status | Set OIDC identity status
[**start_oidc_login**](AuthenticationApi.md#start_oidc_login) | **GET** /auth/oidc/login | Start browser OIDC sign-in


# **change_local_administrator_password**
> change_local_administrator_password(change_local_administrator_password_request, x_csrf_token=x_csrf_token)

Change local administrator password

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.change_local_administrator_password_request import ChangeLocalAdministratorPasswordRequest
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    change_local_administrator_password_request = rivergate_sdk.ChangeLocalAdministratorPasswordRequest() # ChangeLocalAdministratorPasswordRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Change local administrator password
        api_instance.change_local_administrator_password(change_local_administrator_password_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->change_local_administrator_password: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **change_local_administrator_password_request** | [**ChangeLocalAdministratorPasswordRequest**](ChangeLocalAdministratorPasswordRequest.md)|  | 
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
**204** | Password changed; sign in again |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **complete_oidc_login**
> complete_oidc_login()

OIDC provider callback

### Example


```python
import rivergate_sdk
from rivergate_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = rivergate_sdk.Configuration(
    host = "https://localhost:8080"
)


# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # OIDC provider callback
        api_instance.complete_oidc_login()
    except Exception as e:
        print("Exception when calling AuthenticationApi->complete_oidc_login: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**303** | Browser session established; redirect to dashboard |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **configure_oidc_provider**
> configure_oidc_provider(configure_oidc_provider_request, x_csrf_token=x_csrf_token)

Configure OIDC provider

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.configure_oidc_provider_request import ConfigureOIDCProviderRequest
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    configure_oidc_provider_request = rivergate_sdk.ConfigureOIDCProviderRequest() # ConfigureOIDCProviderRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Configure OIDC provider
        api_instance.configure_oidc_provider(configure_oidc_provider_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->configure_oidc_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **configure_oidc_provider_request** | [**ConfigureOIDCProviderRequest**](ConfigureOIDCProviderRequest.md)|  | 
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
**200** | Provider configured; client secret is never returned |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **configure_workload_trust**
> configure_workload_trust(cluster, configure_workload_trust_request, x_csrf_token=x_csrf_token)

Configure explicit issuer and JWKS trust for a workload trust ID

HTTPS issuer and JWKS URLs only. Supports Kubernetes, cloud provider OIDC and other JWT workloads. Updating trust revokes previously issued workload tokens for that ID.

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.configure_workload_trust_request import ConfigureWorkloadTrustRequest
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    cluster = 'cluster_example' # str | 
    configure_workload_trust_request = rivergate_sdk.ConfigureWorkloadTrustRequest() # ConfigureWorkloadTrustRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Configure explicit issuer and JWKS trust for a workload trust ID
        api_instance.configure_workload_trust(cluster, configure_workload_trust_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->configure_workload_trust: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cluster** | **str**|  | 
 **configure_workload_trust_request** | [**ConfigureWorkloadTrustRequest**](ConfigureWorkloadTrustRequest.md)|  | 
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
**200** | Trust saved and audited |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_api_token**
> CreateAPIToken201Response create_api_token(create_api_token_request, x_csrf_token=x_csrf_token)

Create a personal API token; its value is returned once

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.create_api_token201_response import CreateAPIToken201Response
from rivergate_sdk.models.create_api_token_request import CreateAPITokenRequest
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    create_api_token_request = rivergate_sdk.CreateAPITokenRequest() # CreateAPITokenRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create a personal API token; its value is returned once
        api_response = api_instance.create_api_token(create_api_token_request, x_csrf_token=x_csrf_token)
        print("The response of AuthenticationApi->create_api_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->create_api_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_api_token_request** | [**CreateAPITokenRequest**](CreateAPITokenRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**CreateAPIToken201Response**](CreateAPIToken201Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Token issued after its audit record commits |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disable_workload_identity_mapping**
> disable_workload_identity_mapping(cluster, mapping, x_csrf_token=x_csrf_token)

Disable a workload mapping and revoke its active Rivergate tokens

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    cluster = 'cluster_example' # str | 
    mapping = 'mapping_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Disable a workload mapping and revoke its active Rivergate tokens
        api_instance.disable_workload_identity_mapping(cluster, mapping, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->disable_workload_identity_mapping: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cluster** | **str**|  | 
 **mapping** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**204** | Mapping disabled and tokens revoked |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disable_workload_trust**
> disable_workload_trust(cluster, x_csrf_token=x_csrf_token)

Disable a workload trust ID and reject its token exchanges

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    cluster = 'cluster_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Disable a workload trust ID and reject its token exchanges
        api_instance.disable_workload_trust(cluster, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->disable_workload_trust: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cluster** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**204** | Trust disabled and issued tokens revoked |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **exchange_workload_token**
> WorkloadToken exchange_workload_token(exchange_workload_token_request)

Exchange a trusted workload OIDC JWT for a five-minute Rivergate token

Rivergate validates the exact configured issuer, JWKS signature, audience and time bounds. Authorization requires an active exact OIDC subject mapping or a Kubernetes namespace, ServiceAccount name and UID mapping. The exchange is durably audited before the opaque token is returned. TokenReview is not used. The legacy service_account_token field remains supported for Kubernetes clients.

### Example


```python
import rivergate_sdk
from rivergate_sdk.models.exchange_workload_token_request import ExchangeWorkloadTokenRequest
from rivergate_sdk.models.workload_token import WorkloadToken
from rivergate_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = rivergate_sdk.Configuration(
    host = "https://localhost:8080"
)


# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    exchange_workload_token_request = rivergate_sdk.ExchangeWorkloadTokenRequest() # ExchangeWorkloadTokenRequest | 

    try:
        # Exchange a trusted workload OIDC JWT for a five-minute Rivergate token
        api_response = api_instance.exchange_workload_token(exchange_workload_token_request)
        print("The response of AuthenticationApi->exchange_workload_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->exchange_workload_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **exchange_workload_token_request** | [**ExchangeWorkloadTokenRequest**](ExchangeWorkloadTokenRequest.md)|  | 

### Return type

[**WorkloadToken**](WorkloadToken.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Opaque bearer token returned once; expires in five minutes |  -  |
**400** | Request is invalid |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_browser_session**
> GetBrowserSession200Response get_browser_session()

Get the current browser identity

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.get_browser_session200_response import GetBrowserSession200Response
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # Get the current browser identity
        api_response = api_instance.get_browser_session()
        print("The response of AuthenticationApi->get_browser_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->get_browser_session: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GetBrowserSession200Response**](GetBrowserSession200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Active session identity |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_oidc_provider_configuration**
> get_oidc_provider_configuration()

Get OIDC provider configuration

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # Get OIDC provider configuration
        api_instance.get_oidc_provider_configuration()
    except Exception as e:
        print("Exception when calling AuthenticationApi->get_oidc_provider_configuration: %s\n" % e)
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
**200** | OIDC metadata without the client secret |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_oidc_sign_in_status**
> GetOIDCSignInStatus200Response get_oidc_sign_in_status()

Check whether browser OIDC sign-in is configured

### Example


```python
import rivergate_sdk
from rivergate_sdk.models.get_oidc_sign_in_status200_response import GetOIDCSignInStatus200Response
from rivergate_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = rivergate_sdk.Configuration(
    host = "https://localhost:8080"
)


# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # Check whether browser OIDC sign-in is configured
        api_response = api_instance.get_oidc_sign_in_status()
        print("The response of AuthenticationApi->get_oidc_sign_in_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->get_oidc_sign_in_status: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GetOIDCSignInStatus200Response**](GetOIDCSignInStatus200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OIDC sign-in availability without provider credentials |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **grant_oidc_system_administrator**
> grant_oidc_system_administrator(principal, x_csrf_token=x_csrf_token)

Grant OIDC system administrator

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    principal = 'principal_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Grant OIDC system administrator
        api_instance.grant_oidc_system_administrator(principal, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->grant_oidc_system_administrator: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **principal** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**204** | Role granted and normal local login disabled |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Target identity is unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_api_tokens**
> ListAPITokens200Response list_api_tokens()

List the current user's token metadata

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.list_api_tokens200_response import ListAPITokens200Response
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # List the current user's token metadata
        api_response = api_instance.list_api_tokens()
        print("The response of AuthenticationApi->list_api_tokens:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->list_api_tokens: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ListAPITokens200Response**](ListAPITokens200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Token metadata; token values are never listed |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_rivergate_identities**
> list_rivergate_identities()

List rivergate identities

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # List rivergate identities
        api_instance.list_rivergate_identities()
    except Exception as e:
        print("Exception when calling AuthenticationApi->list_rivergate_identities: %s\n" % e)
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
**200** | Identity metadata including human or machine kind, exact subject and system administrator status |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_workload_mappings**
> list_workload_mappings(cluster)

List exact workload identity mappings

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    cluster = 'cluster_example' # str | 

    try:
        # List exact workload identity mappings
        api_instance.list_workload_mappings(cluster)
    except Exception as e:
        print("Exception when calling AuthenticationApi->list_workload_mappings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cluster** | **str**|  | 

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
**200** | Mappings and machine principal IDs; system administrator only |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_workload_trust**
> list_workload_trust()

List configured workload issuer trust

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # List configured workload issuer trust
        api_instance.list_workload_trust()
    except Exception as e:
        print("Exception when calling AuthenticationApi->list_workload_trust: %s\n" % e)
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
**200** | Explicit issuer, JWKS URL, audience and status; system administrator only |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **login_local_administrator**
> login_local_administrator(login_local_administrator_request)

Sign in with the local bootstrap or explicitly activated recovery account

The initial password must be changed before privileged requests. After OIDC administrator handoff, login is available only during an operator activated recovery window.

### Example


```python
import rivergate_sdk
from rivergate_sdk.models.login_local_administrator_request import LoginLocalAdministratorRequest
from rivergate_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = rivergate_sdk.Configuration(
    host = "https://localhost:8080"
)


# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    login_local_administrator_request = rivergate_sdk.LoginLocalAdministratorRequest() # LoginLocalAdministratorRequest | 

    try:
        # Sign in with the local bootstrap or explicitly activated recovery account
        api_instance.login_local_administrator(login_local_administrator_request)
    except Exception as e:
        print("Exception when calling AuthenticationApi->login_local_administrator: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **login_local_administrator_request** | [**LoginLocalAdministratorRequest**](LoginLocalAdministratorRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Browser session cookies set; includes password_change_required |  -  |
**400** | Request is invalid |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **logout_browser_session**
> logout_browser_session(x_csrf_token=x_csrf_token)

Logout browser session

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Logout browser session
        api_instance.logout_browser_session(x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->logout_browser_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**204** | Session revoked |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **map_workload_identity**
> map_workload_identity(cluster, map_workload_identity_request, x_csrf_token=x_csrf_token)

Map an exact OIDC subject or Kubernetes ServiceAccount UID to a machine principal

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.map_workload_identity_request import MapWorkloadIdentityRequest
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    cluster = 'cluster_example' # str | 
    map_workload_identity_request = rivergate_sdk.MapWorkloadIdentityRequest() # MapWorkloadIdentityRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Map an exact OIDC subject or Kubernetes ServiceAccount UID to a machine principal
        api_instance.map_workload_identity(cluster, map_workload_identity_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->map_workload_identity: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cluster** | **str**|  | 
 **map_workload_identity_request** | [**MapWorkloadIdentityRequest**](MapWorkloadIdentityRequest.md)|  | 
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
**201** | Mapping and non-human machine principal created; grant organization policy separately |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_api_token**
> revoke_api_token(token, x_csrf_token=x_csrf_token)

Revoke API token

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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    token = 'token_example' # str | Token identifier, not the token value
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Revoke API token
        api_instance.revoke_api_token(token, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->revoke_api_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| Token identifier, not the token value | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**204** | Token revoked |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_oidc_identity_status**
> set_oidc_identity_status(principal, set_oidc_identity_status_request, x_csrf_token=x_csrf_token)

Set OIDC identity status

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.set_oidc_identity_status_request import SetOIDCIdentityStatusRequest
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
    api_instance = rivergate_sdk.AuthenticationApi(api_client)
    principal = 'principal_example' # str | 
    set_oidc_identity_status_request = rivergate_sdk.SetOIDCIdentityStatusRequest() # SetOIDCIdentityStatusRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Set OIDC identity status
        api_instance.set_oidc_identity_status(principal, set_oidc_identity_status_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling AuthenticationApi->set_oidc_identity_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **principal** | **str**|  | 
 **set_oidc_identity_status_request** | [**SetOIDCIdentityStatusRequest**](SetOIDCIdentityStatusRequest.md)|  | 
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
**204** | Status updated; disabling revokes existing sessions and API tokens |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Identity is unavailable or is the last active OIDC system administrator |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_oidc_login**
> start_oidc_login()

Start browser OIDC sign-in

### Example


```python
import rivergate_sdk
from rivergate_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://localhost:8080
# See configuration.py for a list of all supported configuration parameters.
configuration = rivergate_sdk.Configuration(
    host = "https://localhost:8080"
)


# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.AuthenticationApi(api_client)

    try:
        # Start browser OIDC sign-in
        api_instance.start_oidc_login()
    except Exception as e:
        print("Exception when calling AuthenticationApi->start_oidc_login: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**302** | Redirect to configured OIDC provider |  -  |
**400** | Sign-in host does not match the configured callback host |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

