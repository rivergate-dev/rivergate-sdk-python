# rivergate_sdk.FirstTimeSetupApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**activate_installation**](FirstTimeSetupApi.md#activate_installation) | **POST** /api/v1/setup/complete | Confirm reviewed setup and activate Rivergate
[**configure_initial_access_policy**](FirstTimeSetupApi.md#configure_initial_access_policy) | **POST** /api/v1/setup/access-policy | Configure account creation policy and enabled login methods
[**create_initial_organization**](FirstTimeSetupApi.md#create_initial_organization) | **POST** /api/v1/setup/organization | Create the initial organization and owner binding
[**create_initial_super_administrator**](FirstTimeSetupApi.md#create_initial_super_administrator) | **POST** /api/v1/setup/admin | Create the initial instance-level Super Admin
[**create_installation_setup_session**](FirstTimeSetupApi.md#create_installation_setup_session) | **POST** /api/v1/setup/session | Claim the single expiring setup owner session
[**get_initial_setup_review**](FirstTimeSetupApi.md#get_initial_setup_review) | **GET** /api/v1/setup/review | Read a sanitized review of setup settings
[**get_installation_setup_status**](FirstTimeSetupApi.md#get_installation_setup_status) | **GET** /api/v1/setup/status | Read public installation and onboarding state


# **activate_installation**
> activate_installation(activate_installation_request, x_csrf_token=x_csrf_token)

Confirm reviewed setup and activate Rivergate

### Example


```python
import rivergate_sdk
from rivergate_sdk.models.activate_installation_request import ActivateInstallationRequest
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
    api_instance = rivergate_sdk.FirstTimeSetupApi(api_client)
    activate_installation_request = rivergate_sdk.ActivateInstallationRequest() # ActivateInstallationRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Confirm reviewed setup and activate Rivergate
        api_instance.activate_installation(activate_installation_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling FirstTimeSetupApi->activate_installation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **activate_installation_request** | [**ActivateInstallationRequest**](ActivateInstallationRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**200** | Installation is active; initial setup mutations are permanently closed |  -  |
**400** | Request is invalid |  -  |
**409** | Mandatory setup steps are incomplete |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **configure_initial_access_policy**
> configure_initial_access_policy(configure_initial_access_policy_request, x_csrf_token=x_csrf_token)

Configure account creation policy and enabled login methods

### Example


```python
import rivergate_sdk
from rivergate_sdk.models.configure_initial_access_policy_request import ConfigureInitialAccessPolicyRequest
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
    api_instance = rivergate_sdk.FirstTimeSetupApi(api_client)
    configure_initial_access_policy_request = rivergate_sdk.ConfigureInitialAccessPolicyRequest() # ConfigureInitialAccessPolicyRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Configure account creation policy and enabled login methods
        api_instance.configure_initial_access_policy(configure_initial_access_policy_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling FirstTimeSetupApi->configure_initial_access_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **configure_initial_access_policy_request** | [**ConfigureInitialAccessPolicyRequest**](ConfigureInitialAccessPolicyRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**200** | Access policy saved |  -  |
**400** | Request is invalid |  -  |
**409** | Invalid setup transition or provider is not configured |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_initial_organization**
> create_initial_organization(create_initial_organization_request, x_csrf_token=x_csrf_token)

Create the initial organization and owner binding

### Example


```python
import rivergate_sdk
from rivergate_sdk.models.create_initial_organization_request import CreateInitialOrganizationRequest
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
    api_instance = rivergate_sdk.FirstTimeSetupApi(api_client)
    create_initial_organization_request = rivergate_sdk.CreateInitialOrganizationRequest() # CreateInitialOrganizationRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create the initial organization and owner binding
        api_instance.create_initial_organization(create_initial_organization_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling FirstTimeSetupApi->create_initial_organization: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_initial_organization_request** | [**CreateInitialOrganizationRequest**](CreateInitialOrganizationRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**201** | Initial organization created |  -  |
**200** | Initial organization updated before activation |  -  |
**400** | Request is invalid |  -  |
**409** | Invalid setup transition or organization slug is unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_initial_super_administrator**
> create_initial_super_administrator(create_initial_super_administrator_request, x_csrf_token=x_csrf_token)

Create the initial instance-level Super Admin

Requires the active setup cookie, CSRF verifier, an incomplete installation, and a server-side sequential state transition. Password hashes use Argon2id and are never returned.

### Example


```python
import rivergate_sdk
from rivergate_sdk.models.create_initial_super_administrator_request import CreateInitialSuperAdministratorRequest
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
    api_instance = rivergate_sdk.FirstTimeSetupApi(api_client)
    create_initial_super_administrator_request = rivergate_sdk.CreateInitialSuperAdministratorRequest() # CreateInitialSuperAdministratorRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create the initial instance-level Super Admin
        api_instance.create_initial_super_administrator(create_initial_super_administrator_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling FirstTimeSetupApi->create_initial_super_administrator: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_initial_super_administrator_request** | [**CreateInitialSuperAdministratorRequest**](CreateInitialSuperAdministratorRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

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
**201** | Initial administrator created |  -  |
**200** | Initial administrator updated before activation |  -  |
**400** | Request is invalid |  -  |
**409** | Invalid setup transition or administrator already exists |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_installation_setup_session**
> create_installation_setup_session()

Claim the single expiring setup owner session

Available only before activation. Sets an installation-scoped HttpOnly setup cookie and a separate CSRF verifier cookie.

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
    api_instance = rivergate_sdk.FirstTimeSetupApi(api_client)

    try:
        # Claim the single expiring setup owner session
        api_instance.create_installation_setup_session()
    except Exception as e:
        print("Exception when calling FirstTimeSetupApi->create_installation_setup_session: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Setup session established |  -  |
**409** | Setup is active, closed, or owned by another browser |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_initial_setup_review**
> get_initial_setup_review()

Read a sanitized review of setup settings

Requires the active setup session. Passwords, OAuth credentials, and key material are never included.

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
    api_instance = rivergate_sdk.FirstTimeSetupApi(api_client)

    try:
        # Read a sanitized review of setup settings
        api_instance.get_initial_setup_review()
    except Exception as e:
        print("Exception when calling FirstTimeSetupApi->get_initial_setup_review: %s\n" % e)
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
**200** | Sanitized administrator, organization, access, and provider status |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**409** | Setup review is not available at the current step |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_installation_setup_status**
> get_installation_setup_status()

Read public installation and onboarding state

Returns only sanitized lifecycle flags. PostgreSQL is authoritative; no setup credentials or provider secrets are returned.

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
    api_instance = rivergate_sdk.FirstTimeSetupApi(api_client)

    try:
        # Read public installation and onboarding state
        api_instance.get_installation_setup_status()
    except Exception as e:
        print("Exception when calling FirstTimeSetupApi->get_installation_setup_status: %s\n" % e)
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
**200** | Current infrastructure and onboarding state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

