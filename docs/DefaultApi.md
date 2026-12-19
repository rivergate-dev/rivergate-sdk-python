# rivergate_sdk.DefaultApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_open_api_specification**](DefaultApi.md#get_open_api_specification) | **GET** /openapi.yaml | Download this OpenAPI document
[**health_liveness**](DefaultApi.md#health_liveness) | **GET** /health/live | Check whether the API process is alive
[**health_readiness**](DefaultApi.md#health_readiness) | **GET** /health/ready | Check whether PostgreSQL and Redis are ready


# **get_open_api_specification**
> get_open_api_specification()

Download this OpenAPI document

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
    api_instance = rivergate_sdk.DefaultApi(api_client)

    try:
        # Download this OpenAPI document
        api_instance.get_open_api_specification()
    except Exception as e:
        print("Exception when calling DefaultApi->get_open_api_specification: %s\n" % e)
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
**200** | OpenAPI YAML |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **health_liveness**
> health_liveness()

Check whether the API process is alive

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
    api_instance = rivergate_sdk.DefaultApi(api_client)

    try:
        # Check whether the API process is alive
        api_instance.health_liveness()
    except Exception as e:
        print("Exception when calling DefaultApi->health_liveness: %s\n" % e)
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
**200** | Process is alive |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **health_readiness**
> health_readiness()

Check whether PostgreSQL and Redis are ready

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
    api_instance = rivergate_sdk.DefaultApi(api_client)

    try:
        # Check whether PostgreSQL and Redis are ready
        api_instance.health_readiness()
    except Exception as e:
        print("Exception when calling DefaultApi->health_readiness: %s\n" % e)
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
**200** | Required dependencies are ready |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

