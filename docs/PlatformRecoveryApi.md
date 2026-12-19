# rivergate_sdk.PlatformRecoveryApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_platform_backup**](PlatformRecoveryApi.md#create_platform_backup) | **POST** /api/v1/system/recovery/backups | Queue an encrypted PostgreSQL and configuration backup
[**get_platform_recovery_status**](PlatformRecoveryApi.md#get_platform_recovery_status) | **GET** /api/v1/system/recovery/ | Read encrypted platform backup and recovery status
[**list_platform_backups**](PlatformRecoveryApi.md#list_platform_backups) | **GET** /api/v1/system/recovery/backups | List encrypted recovery points
[**list_platform_recovery_jobs**](PlatformRecoveryApi.md#list_platform_recovery_jobs) | **GET** /api/v1/system/recovery/jobs | List backup, verification and restore-test jobs
[**run_platform_restore_exercise**](PlatformRecoveryApi.md#run_platform_restore_exercise) | **POST** /api/v1/system/recovery/backups/{backup}/restore-tests | Restore into the configured empty isolated recovery database and verify it
[**verify_platform_backup**](PlatformRecoveryApi.md#verify_platform_backup) | **POST** /api/v1/system/recovery/backups/{backup}/verify | Queue manifest, encryption and PostgreSQL archive verification


# **create_platform_backup**
> Dict[str, object] create_platform_backup(x_csrf_token=x_csrf_token)

Queue an encrypted PostgreSQL and configuration backup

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
    api_instance = rivergate_sdk.PlatformRecoveryApi(api_client)
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Queue an encrypted PostgreSQL and configuration backup
        api_response = api_instance.create_platform_backup(x_csrf_token=x_csrf_token)
        print("The response of PlatformRecoveryApi->create_platform_backup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlatformRecoveryApi->create_platform_backup: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

**Dict[str, object]**

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Resource created |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_platform_recovery_status**
> PlatformRecoveryStatus get_platform_recovery_status()

Read encrypted platform backup and recovery status

System-admin only. Reports key references and fingerprints, never key bytes.

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.platform_recovery_status import PlatformRecoveryStatus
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
    api_instance = rivergate_sdk.PlatformRecoveryApi(api_client)

    try:
        # Read encrypted platform backup and recovery status
        api_response = api_instance.get_platform_recovery_status()
        print("The response of PlatformRecoveryApi->get_platform_recovery_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlatformRecoveryApi->get_platform_recovery_status: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**PlatformRecoveryStatus**](PlatformRecoveryStatus.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recovery configuration and status |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_platform_backups**
> ListPlatformBackups200Response list_platform_backups()

List encrypted recovery points

### Example

* Api Key Authentication (BrowserSession):

```python
import rivergate_sdk
from rivergate_sdk.models.list_platform_backups200_response import ListPlatformBackups200Response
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
    api_instance = rivergate_sdk.PlatformRecoveryApi(api_client)

    try:
        # List encrypted recovery points
        api_response = api_instance.list_platform_backups()
        print("The response of PlatformRecoveryApi->list_platform_backups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlatformRecoveryApi->list_platform_backups: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ListPlatformBackups200Response**](ListPlatformBackups200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Recovery catalog |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_platform_recovery_jobs**
> list_platform_recovery_jobs()

List backup, verification and restore-test jobs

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
    api_instance = rivergate_sdk.PlatformRecoveryApi(api_client)

    try:
        # List backup, verification and restore-test jobs
        api_instance.list_platform_recovery_jobs()
    except Exception as e:
        print("Exception when calling PlatformRecoveryApi->list_platform_recovery_jobs: %s\n" % e)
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
**200** | Recent recovery jobs |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **run_platform_restore_exercise**
> Dict[str, object] run_platform_restore_exercise(backup, x_csrf_token=x_csrf_token)

Restore into the configured empty isolated recovery database and verify it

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
    api_instance = rivergate_sdk.PlatformRecoveryApi(api_client)
    backup = 'backup_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Restore into the configured empty isolated recovery database and verify it
        api_response = api_instance.run_platform_restore_exercise(backup, x_csrf_token=x_csrf_token)
        print("The response of PlatformRecoveryApi->run_platform_restore_exercise:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlatformRecoveryApi->run_platform_restore_exercise: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **backup** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

**Dict[str, object]**

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Resource created |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **verify_platform_backup**
> Dict[str, object] verify_platform_backup(backup, x_csrf_token=x_csrf_token)

Queue manifest, encryption and PostgreSQL archive verification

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
    api_instance = rivergate_sdk.PlatformRecoveryApi(api_client)
    backup = 'backup_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Queue manifest, encryption and PostgreSQL archive verification
        api_response = api_instance.verify_platform_backup(backup, x_csrf_token=x_csrf_token)
        print("The response of PlatformRecoveryApi->verify_platform_backup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlatformRecoveryApi->verify_platform_backup: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **backup** | **str**|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

**Dict[str, object]**

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Resource created |  -  |
**401** | Missing, expired, revoked, or invalid credentials |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

