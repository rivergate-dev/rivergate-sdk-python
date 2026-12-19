# rivergate_sdk.ANUBISSecretsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_secret**](ANUBISSecretsApi.md#create_secret) | **POST** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets | Create secret
[**delete_secret**](ANUBISSecretsApi.md#delete_secret) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Delete secret
[**delete_secret_rotation_policy**](ANUBISSecretsApi.md#delete_secret_rotation_policy) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Delete secret rotation policy
[**get_secret_metadata**](ANUBISSecretsApi.md#get_secret_metadata) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Get secret metadata
[**get_secret_rotation_policy**](ANUBISSecretsApi.md#get_secret_rotation_policy) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Get secret rotation policy
[**list_secret_rotation_requests**](ANUBISSecretsApi.md#list_secret_rotation_requests) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-requests | List secret rotation requests
[**list_secret_versions**](ANUBISSecretsApi.md#list_secret_versions) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/versions | List secret versions
[**list_secrets**](ANUBISSecretsApi.md#list_secrets) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets | List secrets
[**read_current_secret_value**](ANUBISSecretsApi.md#read_current_secret_value) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/value | Read current secret value
[**read_secret_version**](ANUBISSecretsApi.md#read_secret_version) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/versions/{version} | Read secret version
[**rollback_secret**](ANUBISSecretsApi.md#rollback_secret) | **POST** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rollback | Rollback secret
[**set_secret_rotation_policy**](ANUBISSecretsApi.md#set_secret_rotation_policy) | **PUT** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Set secret rotation policy
[**update_secret**](ANUBISSecretsApi.md#update_secret) | **PUT** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Update secret


# **create_secret**
> Dict[str, object] create_secret(organization, project, environment, create_secret_request, x_csrf_token=x_csrf_token)

Create secret

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.create_secret_request import CreateSecretRequest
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    create_secret_request = rivergate_sdk.CreateSecretRequest() # CreateSecretRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create secret
        api_response = api_instance.create_secret(organization, project, environment, create_secret_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISSecretsApi->create_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->create_secret: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **create_secret_request** | [**CreateSecretRequest**](CreateSecretRequest.md)|  | 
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

# **delete_secret**
> delete_secret(organization, project, environment, secret, x_csrf_token=x_csrf_token)

Delete secret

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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Delete secret
        api_instance.delete_secret(organization, project, environment, secret, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->delete_secret: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 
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
**204** | Secret soft-deleted |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_secret_rotation_policy**
> delete_secret_rotation_policy(organization, project, environment, secret, x_csrf_token=x_csrf_token)

Delete secret rotation policy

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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Delete secret rotation policy
        api_instance.delete_secret_rotation_policy(organization, project, environment, secret, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->delete_secret_rotation_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 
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
**204** | Rotation schedule removed and pending request cancelled |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_secret_metadata**
> Dict[str, object] get_secret_metadata(organization, project, environment, secret)

Get secret metadata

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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 

    try:
        # Get secret metadata
        api_response = api_instance.get_secret_metadata(organization, project, environment, secret)
        print("The response of ANUBISSecretsApi->get_secret_metadata:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->get_secret_metadata: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 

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

# **get_secret_rotation_policy**
> SecretRotationPolicy get_secret_rotation_policy(organization, project, environment, secret)

Get secret rotation policy

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.secret_rotation_policy import SecretRotationPolicy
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 

    try:
        # Get secret rotation policy
        api_response = api_instance.get_secret_rotation_policy(organization, project, environment, secret)
        print("The response of ANUBISSecretsApi->get_secret_rotation_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->get_secret_rotation_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 

### Return type

[**SecretRotationPolicy**](SecretRotationPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Rotation schedule |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_secret_rotation_requests**
> ListSecretRotationRequests200Response list_secret_rotation_requests(organization, project, environment, secret)

List secret rotation requests

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_secret_rotation_requests200_response import ListSecretRotationRequests200Response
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 

    try:
        # List secret rotation requests
        api_response = api_instance.list_secret_rotation_requests(organization, project, environment, secret)
        print("The response of ANUBISSecretsApi->list_secret_rotation_requests:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->list_secret_rotation_requests: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 

### Return type

[**ListSecretRotationRequests200Response**](ListSecretRotationRequests200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recent rotation requests for this secret |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_secret_versions**
> InlineObject list_secret_versions(organization, project, environment, secret, before=before, limit=limit)

List secret versions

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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 
    before = 56 # int |  (optional)
    limit = 56 # int |  (optional)

    try:
        # List secret versions
        api_response = api_instance.list_secret_versions(organization, project, environment, secret, before=before, limit=limit)
        print("The response of ANUBISSecretsApi->list_secret_versions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->list_secret_versions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 
 **before** | **int**|  | [optional] 
 **limit** | **int**|  | [optional] 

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

# **list_secrets**
> InlineObject list_secrets(organization, project, environment, cursor=cursor, limit=limit)

List secrets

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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    cursor = 'cursor_example' # str |  (optional)
    limit = 56 # int |  (optional)

    try:
        # List secrets
        api_response = api_instance.list_secrets(organization, project, environment, cursor=cursor, limit=limit)
        print("The response of ANUBISSecretsApi->list_secrets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->list_secrets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **cursor** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] 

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

# **read_current_secret_value**
> SecretValue read_current_secret_value(organization, project, environment, secret)

Read current secret value

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.secret_value import SecretValue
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 

    try:
        # Read current secret value
        api_response = api_instance.read_current_secret_value(organization, project, environment, secret)
        print("The response of ANUBISSecretsApi->read_current_secret_value:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->read_current_secret_value: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 

### Return type

[**SecretValue**](SecretValue.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current secret value after the durable read audit commits |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **read_secret_version**
> SecretValue read_secret_version(organization, project, environment, secret, version)

Read secret version

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.secret_value import SecretValue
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 
    version = 56 # int | 

    try:
        # Read secret version
        api_response = api_instance.read_secret_version(organization, project, environment, secret, version)
        print("The response of ANUBISSecretsApi->read_secret_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->read_secret_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 
 **version** | **int**|  | 

### Return type

[**SecretValue**](SecretValue.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Secret value after the durable read audit commits |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rollback_secret**
> Dict[str, object] rollback_secret(organization, project, environment, secret, rollback_secret_request, x_csrf_token=x_csrf_token)

Rollback secret

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.rollback_secret_request import RollbackSecretRequest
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 
    rollback_secret_request = rivergate_sdk.RollbackSecretRequest() # RollbackSecretRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Rollback secret
        api_response = api_instance.rollback_secret(organization, project, environment, secret, rollback_secret_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISSecretsApi->rollback_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->rollback_secret: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 
 **rollback_secret_request** | [**RollbackSecretRequest**](RollbackSecretRequest.md)|  | 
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
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_secret_rotation_policy**
> SecretRotationPolicy set_secret_rotation_policy(organization, project, environment, secret, set_secret_rotation_policy_request, x_csrf_token=x_csrf_token)

Set secret rotation policy

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.secret_rotation_policy import SecretRotationPolicy
from rivergate_sdk.models.set_secret_rotation_policy_request import SetSecretRotationPolicyRequest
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 
    set_secret_rotation_policy_request = rivergate_sdk.SetSecretRotationPolicyRequest() # SetSecretRotationPolicyRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Set secret rotation policy
        api_response = api_instance.set_secret_rotation_policy(organization, project, environment, secret, set_secret_rotation_policy_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISSecretsApi->set_secret_rotation_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->set_secret_rotation_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 
 **set_secret_rotation_policy_request** | [**SetSecretRotationPolicyRequest**](SetSecretRotationPolicyRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**SecretRotationPolicy**](SecretRotationPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Rotation schedule saved |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_secret**
> Dict[str, object] update_secret(organization, project, environment, secret, create_secret_request, x_csrf_token=x_csrf_token)

Update secret

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.create_secret_request import CreateSecretRequest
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
    api_instance = rivergate_sdk.ANUBISSecretsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    environment = 'environment_example' # str | 
    secret = 'secret_example' # str | 
    create_secret_request = rivergate_sdk.CreateSecretRequest() # CreateSecretRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Update secret
        api_response = api_instance.update_secret(organization, project, environment, secret, create_secret_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISSecretsApi->update_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISSecretsApi->update_secret: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **environment** | **str**|  | 
 **secret** | **str**|  | 
 **create_secret_request** | [**CreateSecretRequest**](CreateSecretRequest.md)|  | 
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

