# rivergate_sdk.OrganizationsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_organization**](OrganizationsApi.md#create_organization) | **POST** /api/v1/organizations | Create organization
[**get_organization**](OrganizationsApi.md#get_organization) | **GET** /api/v1/organizations/{organization} | Get organization
[**get_organization_key_rotation**](OrganizationsApi.md#get_organization_key_rotation) | **GET** /api/v1/organizations/{organization}/key-rotations/{job} | Read organization-key rotation status
[**grant_member**](OrganizationsApi.md#grant_member) | **POST** /api/v1/organizations/{organization}/members | Grant member
[**grant_policy_binding**](OrganizationsApi.md#grant_policy_binding) | **POST** /api/v1/organizations/{organization}/policies | Grant policy binding
[**list_members**](OrganizationsApi.md#list_members) | **GET** /api/v1/organizations/{organization}/members | List members
[**list_organization_audit_events**](OrganizationsApi.md#list_organization_audit_events) | **GET** /api/v1/organizations/{organization}/audit | List security audit events for an organization
[**list_organization_key_metadata**](OrganizationsApi.md#list_organization_key_metadata) | **GET** /api/v1/organizations/{organization}/keys | List non-secret key metadata for an organization
[**list_organizations**](OrganizationsApi.md#list_organizations) | **GET** /api/v1/organizations | List organizations
[**list_policy_bindings**](OrganizationsApi.md#list_policy_bindings) | **GET** /api/v1/organizations/{organization}/policies | List policy bindings
[**revoke_member**](OrganizationsApi.md#revoke_member) | **DELETE** /api/v1/organizations/{organization}/members/{principal} | Revoke member
[**revoke_policy_binding**](OrganizationsApi.md#revoke_policy_binding) | **DELETE** /api/v1/organizations/{organization}/policies/{binding} | Revoke policy binding
[**start_organization_key_rotation**](OrganizationsApi.md#start_organization_key_rotation) | **POST** /api/v1/organizations/{organization}/key-rotations | Start or resume organization KEK rewrapping
[**update_organization**](OrganizationsApi.md#update_organization) | **PUT** /api/v1/organizations/{organization} | Update organization


# **create_organization**
> Dict[str, object] create_organization(create_organization_request, x_csrf_token=x_csrf_token)

Create organization

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.create_organization_request import CreateOrganizationRequest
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    create_organization_request = rivergate_sdk.CreateOrganizationRequest() # CreateOrganizationRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create organization
        api_response = api_instance.create_organization(create_organization_request, x_csrf_token=x_csrf_token)
        print("The response of OrganizationsApi->create_organization:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->create_organization: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_organization_request** | [**CreateOrganizationRequest**](CreateOrganizationRequest.md)|  | 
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
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_organization**
> Dict[str, object] get_organization(organization)

Get organization

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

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

# Configure Bearer authorization (opaque): BearerToken
configuration = rivergate_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 

    try:
        # Get organization
        api_response = api_instance.get_organization(organization)
        print("The response of OrganizationsApi->get_organization:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->get_organization: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 

### Return type

**Dict[str, object]**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Resource metadata |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_organization_key_rotation**
> HierarchyRotationJob get_organization_key_rotation(organization, job)

Read organization-key rotation status

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.hierarchy_rotation_job import HierarchyRotationJob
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    job = 'job_example' # str | 

    try:
        # Read organization-key rotation status
        api_response = api_instance.get_organization_key_rotation(organization, job)
        print("The response of OrganizationsApi->get_organization_key_rotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->get_organization_key_rotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **job** | **str**|  | 

### Return type

[**HierarchyRotationJob**](HierarchyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current rotation progress |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **grant_member**
> grant_member(organization, grant_member_request, x_csrf_token=x_csrf_token)

Grant member

The machine role is membership-only and grants no actions. Machine identities must use this role and receive separate narrow scoped policies. Human identities cannot use the machine role.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.grant_member_request import GrantMemberRequest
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    grant_member_request = rivergate_sdk.GrantMemberRequest() # GrantMemberRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Grant member
        api_instance.grant_member(organization, grant_member_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling OrganizationsApi->grant_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **grant_member_request** | [**GrantMemberRequest**](GrantMemberRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

void (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Membership granted |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **grant_policy_binding**
> Dict[str, object] grant_policy_binding(organization, grant_policy_binding_request, x_csrf_token=x_csrf_token)

Grant policy binding

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.grant_policy_binding_request import GrantPolicyBindingRequest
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    grant_policy_binding_request = rivergate_sdk.GrantPolicyBindingRequest() # GrantPolicyBindingRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Grant policy binding
        api_response = api_instance.grant_policy_binding(organization, grant_policy_binding_request, x_csrf_token=x_csrf_token)
        print("The response of OrganizationsApi->grant_policy_binding:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->grant_policy_binding: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **grant_policy_binding_request** | [**GrantPolicyBindingRequest**](GrantPolicyBindingRequest.md)|  | 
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
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_members**
> InlineObject list_members(organization)

List members

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.inline_object import InlineObject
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 

    try:
        # List members
        api_response = api_instance.list_members(organization)
        print("The response of OrganizationsApi->list_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->list_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 

### Return type

[**InlineObject**](InlineObject.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Collection result |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_organization_audit_events**
> ListOrganizationAuditEvents200Response list_organization_audit_events(organization, before=before, limit=limit)

List security audit events for an organization

Requires organization audit-read permission. Each successful read is itself recorded in the system audit chain. No secret values are included.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_organization_audit_events200_response import ListOrganizationAuditEvents200Response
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    before = 56 # int | Return events with a lower sequence number than this cursor. (optional)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List security audit events for an organization
        api_response = api_instance.list_organization_audit_events(organization, before=before, limit=limit)
        print("The response of OrganizationsApi->list_organization_audit_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->list_organization_audit_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **before** | **int**| Return events with a lower sequence number than this cursor. | [optional] 
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**ListOrganizationAuditEvents200Response**](ListOrganizationAuditEvents200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Audit events ordered newest first |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_organization_key_metadata**
> ListOrganizationKeyMetadata200Response list_organization_key_metadata(organization)

List non-secret key metadata for an organization

Requires organization key-management permission. Wrapped key bytes and plaintext key material are never returned.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_organization_key_metadata200_response import ListOrganizationKeyMetadata200Response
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 

    try:
        # List non-secret key metadata for an organization
        api_response = api_instance.list_organization_key_metadata(organization)
        print("The response of OrganizationsApi->list_organization_key_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->list_organization_key_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 

### Return type

[**ListOrganizationKeyMetadata200Response**](ListOrganizationKeyMetadata200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Organization and project key metadata |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_organizations**
> InlineObject list_organizations()

List organizations

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.inline_object import InlineObject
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)

    try:
        # List organizations
        api_response = api_instance.list_organizations()
        print("The response of OrganizationsApi->list_organizations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->list_organizations: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**InlineObject**](InlineObject.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Collection result |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_policy_bindings**
> InlineObject list_policy_bindings(organization, scope_type=scope_type, scope_id=scope_id)

List policy bindings

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.inline_object import InlineObject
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    scope_type = 'scope_type_example' # str |  (optional)
    scope_id = 'scope_id_example' # str |  (optional)

    try:
        # List policy bindings
        api_response = api_instance.list_policy_bindings(organization, scope_type=scope_type, scope_id=scope_id)
        print("The response of OrganizationsApi->list_policy_bindings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->list_policy_bindings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **scope_type** | **str**|  | [optional] 
 **scope_id** | **str**|  | [optional] 

### Return type

[**InlineObject**](InlineObject.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Collection result |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_member**
> revoke_member(organization, principal, x_csrf_token=x_csrf_token)

Revoke member

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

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

# Configure Bearer authorization (opaque): BearerToken
configuration = rivergate_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    principal = 'principal_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Revoke member
        api_instance.revoke_member(organization, principal, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling OrganizationsApi->revoke_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **principal** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

void (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Membership suspended |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_policy_binding**
> revoke_policy_binding(organization, binding, x_csrf_token=x_csrf_token)

Revoke policy binding

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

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

# Configure Bearer authorization (opaque): BearerToken
configuration = rivergate_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with rivergate_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    binding = 'binding_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Revoke policy binding
        api_instance.revoke_policy_binding(organization, binding, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling OrganizationsApi->revoke_policy_binding: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **binding** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

void (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Policy binding revoked |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_organization_key_rotation**
> HierarchyRotationJob start_organization_key_rotation(organization, x_csrf_token=x_csrf_token)

Start or resume organization KEK rewrapping

Requires organization key-management permission. Activates a new organization KEK and asynchronously rewraps retained project keys and provider configuration keys. Secret ciphertext and plaintext are unchanged; previous KEKs remain retained.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.hierarchy_rotation_job import HierarchyRotationJob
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Start or resume organization KEK rewrapping
        api_response = api_instance.start_organization_key_rotation(organization, x_csrf_token=x_csrf_token)
        print("The response of OrganizationsApi->start_organization_key_rotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->start_organization_key_rotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HierarchyRotationJob**](HierarchyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Rotation job accepted |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_organization**
> Dict[str, object] update_organization(organization, update_organization_request, x_csrf_token=x_csrf_token)

Update organization

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.update_organization_request import UpdateOrganizationRequest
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
    api_instance = rivergate_sdk.OrganizationsApi(api_client)
    organization = 'organization_example' # str | 
    update_organization_request = rivergate_sdk.UpdateOrganizationRequest() # UpdateOrganizationRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Update organization
        api_response = api_instance.update_organization(organization, update_organization_request, x_csrf_token=x_csrf_token)
        print("The response of OrganizationsApi->update_organization:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrganizationsApi->update_organization: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **update_organization_request** | [**UpdateOrganizationRequest**](UpdateOrganizationRequest.md)|  | 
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
**200** | Resource metadata |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

