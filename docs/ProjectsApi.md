# rivergate_sdk.ProjectsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_project**](ProjectsApi.md#create_project) | **POST** /api/v1/organizations/{organization}/projects | Create project
[**delete_project**](ProjectsApi.md#delete_project) | **DELETE** /api/v1/organizations/{organization}/projects/{project} | Delete project
[**get_dek_reencryption**](ProjectsApi.md#get_dek_reencryption) | **GET** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions/{job} | Read DEK re-encryption progress
[**get_project**](ProjectsApi.md#get_project) | **GET** /api/v1/organizations/{organization}/projects/{project} | Get project
[**get_project_key_rotation**](ProjectsApi.md#get_project_key_rotation) | **GET** /api/v1/organizations/{organization}/projects/{project}/key-rotations/{job} | Read project-key rotation status
[**list_dek_reencryption_items**](ProjectsApi.md#list_dek_reencryption_items) | **GET** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions/{job}/items | List secret versions selected for re-encryption
[**list_projects**](ProjectsApi.md#list_projects) | **GET** /api/v1/organizations/{organization}/projects | List projects
[**start_dek_reencryption**](ProjectsApi.md#start_dek_reencryption) | **POST** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions | Start fresh-DEK re-encryption for a project
[**start_project_key_rotation**](ProjectsApi.md#start_project_key_rotation) | **POST** /api/v1/organizations/{organization}/projects/{project}/key-rotations | Start or resume the current project-key rewrap job
[**update_project**](ProjectsApi.md#update_project) | **PUT** /api/v1/organizations/{organization}/projects/{project} | Update project


# **create_project**
> Dict[str, object] create_project(organization, request_body, x_csrf_token=x_csrf_token)

Create project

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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    request_body = None # Dict[str, object] | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create project
        api_response = api_instance.create_project(organization, request_body, x_csrf_token=x_csrf_token)
        print("The response of ProjectsApi->create_project:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->create_project: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **request_body** | [**Dict[str, object]**](object.md)|  | 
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

# **delete_project**
> delete_project(organization, project, x_csrf_token=x_csrf_token)

Delete project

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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Delete project
        api_instance.delete_project(organization, project, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling ProjectsApi->delete_project: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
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
**204** | Project soft-deleted |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_dek_reencryption**
> DEKReencryptionJob get_dek_reencryption(organization, project, job)

Read DEK re-encryption progress

Requires project key-management permission. Returns job identifiers and progress counts only.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.dek_reencryption_job import DEKReencryptionJob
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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    job = 'job_example' # str | 

    try:
        # Read DEK re-encryption progress
        api_response = api_instance.get_dek_reencryption(organization, project, job)
        print("The response of ProjectsApi->get_dek_reencryption:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->get_dek_reencryption: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **job** | **str**|  | 

### Return type

[**DEKReencryptionJob**](DEKReencryptionJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current re-encryption progress |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_project**
> Dict[str, object] get_project(organization, project)

Get project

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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # Get project
        api_response = api_instance.get_project(organization, project)
        print("The response of ProjectsApi->get_project:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->get_project: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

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

# **get_project_key_rotation**
> ProjectKeyRotationJob get_project_key_rotation(organization, project, job)

Read project-key rotation status

Requires project key-management permission. Job state contains key references and progress counts only.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.project_key_rotation_job import ProjectKeyRotationJob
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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    job = 'job_example' # str | 

    try:
        # Read project-key rotation status
        api_response = api_instance.get_project_key_rotation(organization, project, job)
        print("The response of ProjectsApi->get_project_key_rotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->get_project_key_rotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **job** | **str**|  | 

### Return type

[**ProjectKeyRotationJob**](ProjectKeyRotationJob.md)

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

# **list_dek_reencryption_items**
> DEKReencryptionItems list_dek_reencryption_items(organization, project, job, limit=limit, offset=offset)

List secret versions selected for re-encryption

Requires project key-management permission. Returns secret and version identifiers with per-item progress only.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.dek_reencryption_items import DEKReencryptionItems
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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    job = 'job_example' # str | 
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List secret versions selected for re-encryption
        api_response = api_instance.list_dek_reencryption_items(organization, project, job, limit=limit, offset=offset)
        print("The response of ProjectsApi->list_dek_reencryption_items:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->list_dek_reencryption_items: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **job** | **str**|  | 
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**DEKReencryptionItems**](DEKReencryptionItems.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Snapshotted secret versions |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_projects**
> InlineObject list_projects(organization)

List projects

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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 

    try:
        # List projects
        api_response = api_instance.list_projects(organization)
        print("The response of ProjectsApi->list_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->list_projects: %s\n" % e)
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

# **start_dek_reencryption**
> DEKReencryptionJob start_dek_reencryption(organization, project, x_csrf_token=x_csrf_token, start_dek_reencryption_request=start_dek_reencryption_request)

Start fresh-DEK re-encryption for a project

Requires project key-management permission. With neither version_ids nor dek_ids, snapshots all stored project versions. Supply version_ids to select logical versions directly, or dek_ids to identify every stored version using a compromised DEK; the two selectors cannot be combined. The job items identify affected secrets and versions. Each envelope is replaced using a fresh DEK and the current crypto mode. Logical version IDs and numbers remain stable; plaintext and key material are never returned.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.dek_reencryption_job import DEKReencryptionJob
from rivergate_sdk.models.start_dek_reencryption_request import StartDEKReencryptionRequest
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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)
    start_dek_reencryption_request = rivergate_sdk.StartDEKReencryptionRequest() # StartDEKReencryptionRequest |  (optional)

    try:
        # Start fresh-DEK re-encryption for a project
        api_response = api_instance.start_dek_reencryption(organization, project, x_csrf_token=x_csrf_token, start_dek_reencryption_request=start_dek_reencryption_request)
        print("The response of ProjectsApi->start_dek_reencryption:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->start_dek_reencryption: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 
 **start_dek_reencryption_request** | [**StartDEKReencryptionRequest**](StartDEKReencryptionRequest.md)|  | [optional] 

### Return type

[**DEKReencryptionJob**](DEKReencryptionJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Re-encryption job accepted |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_project_key_rotation**
> ProjectKeyRotationJob start_project_key_rotation(organization, project, x_csrf_token=x_csrf_token)

Start or resume the current project-key rewrap job

Requires project key-management permission. Activates a new project key and asynchronously rewraps historical secret DEKs and customer-managed KMS key versions in durable PostgreSQL batches. Data ciphertext and plaintext are not changed or returned; previous keys are retained.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.project_key_rotation_job import ProjectKeyRotationJob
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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Start or resume the current project-key rewrap job
        api_response = api_instance.start_project_key_rotation(organization, project, x_csrf_token=x_csrf_token)
        print("The response of ProjectsApi->start_project_key_rotation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->start_project_key_rotation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**ProjectKeyRotationJob**](ProjectKeyRotationJob.md)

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

# **update_project**
> Dict[str, object] update_project(organization, project, request_body, x_csrf_token=x_csrf_token)

Update project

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
    api_instance = rivergate_sdk.ProjectsApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    request_body = None # Dict[str, object] | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Update project
        api_response = api_instance.update_project(organization, project, request_body, x_csrf_token=x_csrf_token)
        print("The response of ProjectsApi->update_project:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectsApi->update_project: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **request_body** | [**Dict[str, object]**](object.md)|  | 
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

