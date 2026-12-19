# rivergate_sdk.ANUBISKMSApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirm_kms_key_destruction**](ANUBISKMSApi.md#confirm_kms_key_destruction) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/destroy | Confirm delayed key destruction
[**create_kms_key**](ANUBISKMSApi.md#create_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys | Create a customer managed AES-256-GCM key
[**decrypt_with_kms_key**](ANUBISKMSApi.md#decrypt_with_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/decrypt | Decrypt data using a retained or active key version
[**destroy_kms_key**](ANUBISKMSApi.md#destroy_kms_key) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key} | Request delayed destruction of a disabled KMS key
[**encrypt_with_kms_key**](ANUBISKMSApi.md#encrypt_with_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/encrypt | Encrypt data using the active KMS key version
[**generate_kms_data_key**](ANUBISKMSApi.md#generate_kms_data_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/data-keys | Generate a DEK and return plaintext and wrapped copies
[**list_kms_keys**](ANUBISKMSApi.md#list_kms_keys) | **GET** /api/v1/organizations/{organization}/projects/{project}/kms/keys | List project KMS key metadata
[**rotate_kms_key**](ANUBISKMSApi.md#rotate_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/rotate | Create and activate a new key version
[**set_kms_key_status**](ANUBISKMSApi.md#set_kms_key_status) | **PUT** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key} | Enable or disable a KMS key
[**unwrap_kms_data_key**](ANUBISKMSApi.md#unwrap_kms_data_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/data-keys/decrypt | Unwrap a previously generated DEK


# **confirm_kms_key_destruction**
> KMSKey confirm_kms_key_destruction(organization, project, key, x_csrf_token=x_csrf_token)

Confirm delayed key destruction

Requires a different key manager from the requester and a completed 24-hour delay. Wrapped key material is then irreversibly cleared.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.kms_key import KMSKey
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Confirm delayed key destruction
        api_response = api_instance.confirm_kms_key_destruction(organization, project, key, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->confirm_kms_key_destruction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->confirm_kms_key_destruction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Destroyed key tombstone |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_kms_key**
> KMSKey create_kms_key(organization, project, create_kms_key_request, x_csrf_token=x_csrf_token)

Create a customer managed AES-256-GCM key

Requires project key-management permission. The generated key is wrapped by the project's active key before PostgreSQL storage.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.create_kms_key_request import CreateKMSKeyRequest
from rivergate_sdk.models.kms_key import KMSKey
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    create_kms_key_request = rivergate_sdk.CreateKMSKeyRequest() # CreateKMSKeyRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create a customer managed AES-256-GCM key
        api_response = api_instance.create_kms_key(organization, project, create_kms_key_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->create_kms_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->create_kms_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **create_kms_key_request** | [**CreateKMSKeyRequest**](CreateKMSKeyRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Key created |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **decrypt_with_kms_key**
> DecryptWithKMSKey200Response decrypt_with_kms_key(organization, project, key, decrypt_with_kms_key_request, x_csrf_token=x_csrf_token)

Decrypt data using a retained or active key version

Requires project key-use permission. Plaintext is returned only after the durable audit event commits.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.decrypt_with_kms_key200_response import DecryptWithKMSKey200Response
from rivergate_sdk.models.decrypt_with_kms_key_request import DecryptWithKMSKeyRequest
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    decrypt_with_kms_key_request = rivergate_sdk.DecryptWithKMSKeyRequest() # DecryptWithKMSKeyRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Decrypt data using a retained or active key version
        api_response = api_instance.decrypt_with_kms_key(organization, project, key, decrypt_with_kms_key_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->decrypt_with_kms_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->decrypt_with_kms_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **decrypt_with_kms_key_request** | [**DecryptWithKMSKeyRequest**](DecryptWithKMSKeyRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**DecryptWithKMSKey200Response**](DecryptWithKMSKey200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plaintext as base64 bytes |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **destroy_kms_key**
> KMSDestructionRequest destroy_kms_key(organization, project, key, x_csrf_token=x_csrf_token)

Request delayed destruction of a disabled KMS key

Starts a 24-hour destruction delay. A different project key manager must confirm after the delay. Re-enabling the key cancels the request. Requires project key-management permission.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.kms_destruction_request import KMSDestructionRequest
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Request delayed destruction of a disabled KMS key
        api_response = api_instance.destroy_kms_key(organization, project, key, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->destroy_kms_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->destroy_kms_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**KMSDestructionRequest**](KMSDestructionRequest.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Delayed destruction requested |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **encrypt_with_kms_key**
> KMSEnvelope encrypt_with_kms_key(organization, project, key, kms_encrypt_request, x_csrf_token=x_csrf_token)

Encrypt data using the active KMS key version

Requires project key-use permission. Plaintext is accepted only in the request body; returned envelope includes the authenticated encryption context.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.kms_encrypt_request import KMSEncryptRequest
from rivergate_sdk.models.kms_envelope import KMSEnvelope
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    kms_encrypt_request = rivergate_sdk.KMSEncryptRequest() # KMSEncryptRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Encrypt data using the active KMS key version
        api_response = api_instance.encrypt_with_kms_key(organization, project, key, kms_encrypt_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->encrypt_with_kms_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->encrypt_with_kms_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **kms_encrypt_request** | [**KMSEncryptRequest**](KMSEncryptRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**KMSEnvelope**](KMSEnvelope.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Authenticated ciphertext |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **generate_kms_data_key**
> KMSDataKey generate_kms_data_key(organization, project, key, x_csrf_token=x_csrf_token)

Generate a DEK and return plaintext and wrapped copies

Requires project key-use permission. The plaintext key is returned once; Rivergate does not persist it.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.kms_data_key import KMSDataKey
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Generate a DEK and return plaintext and wrapped copies
        api_response = api_instance.generate_kms_data_key(organization, project, key, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->generate_kms_data_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->generate_kms_data_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**KMSDataKey**](KMSDataKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Generated data key |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_kms_keys**
> InlineObject list_kms_keys(organization, project)

List project KMS key metadata

Requires project metadata access. Key material and wrapped key bytes are never returned.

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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # List project KMS key metadata
        api_response = api_instance.list_kms_keys(organization, project)
        print("The response of ANUBISKMSApi->list_kms_keys:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->list_kms_keys: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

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
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rotate_kms_key**
> KMSKey rotate_kms_key(organization, project, key, x_csrf_token=x_csrf_token)

Create and activate a new key version

The previous version remains available for decrypting existing ciphertext. Requires project key-management permission.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.kms_key import KMSKey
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create and activate a new key version
        api_response = api_instance.rotate_kms_key(organization, project, key, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->rotate_kms_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->rotate_kms_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | New active version |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_kms_key_status**
> KMSKey set_kms_key_status(organization, project, key, kms_key_status_request, x_csrf_token=x_csrf_token)

Enable or disable a KMS key

Disabling prevents new encryption and decryption operations. Requires project key-management permission.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.kms_key import KMSKey
from rivergate_sdk.models.kms_key_status_request import KMSKeyStatusRequest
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    kms_key_status_request = rivergate_sdk.KMSKeyStatusRequest() # KMSKeyStatusRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Enable or disable a KMS key
        api_response = api_instance.set_kms_key_status(organization, project, key, kms_key_status_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->set_kms_key_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->set_kms_key_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **kms_key_status_request** | [**KMSKeyStatusRequest**](KMSKeyStatusRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated metadata |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unwrap_kms_data_key**
> UnwrapKMSDataKey200Response unwrap_kms_data_key(organization, project, key, unwrap_kms_data_key_request, x_csrf_token=x_csrf_token)

Unwrap a previously generated DEK

Requires project key-use permission and returns plaintext only after the durable audit event commits.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.unwrap_kms_data_key200_response import UnwrapKMSDataKey200Response
from rivergate_sdk.models.unwrap_kms_data_key_request import UnwrapKMSDataKeyRequest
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
    api_instance = rivergate_sdk.ANUBISKMSApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    key = 'key_example' # str | 
    unwrap_kms_data_key_request = rivergate_sdk.UnwrapKMSDataKeyRequest() # UnwrapKMSDataKeyRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Unwrap a previously generated DEK
        api_response = api_instance.unwrap_kms_data_key(organization, project, key, unwrap_kms_data_key_request, x_csrf_token=x_csrf_token)
        print("The response of ANUBISKMSApi->unwrap_kms_data_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ANUBISKMSApi->unwrap_kms_data_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **key** | **str**|  | 
 **unwrap_kms_data_key_request** | [**UnwrapKMSDataKeyRequest**](UnwrapKMSDataKeyRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**UnwrapKMSDataKey200Response**](UnwrapKMSDataKey200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plaintext DEK as base64 bytes |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

