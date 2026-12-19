# rivergate_sdk.HORUSPKIApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_issue_certificates**](HORUSPKIApi.md#bulk_issue_certificates) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/certificates/bulk | Bulk issue certificates
[**bulk_renew_certificates**](HORUSPKIApi.md#bulk_renew_certificates) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/bulk-renew | Bulk renew certificates
[**check_certificate_ocsp_status**](HORUSPKIApi.md#check_certificate_ocsp_status) | **POST** /api/v1/public/certificate-authorities/{ca}/ocsp | Check certificate OCSP status
[**configure_dns_provider**](HORUSPKIApi.md#configure_dns_provider) | **POST** /api/v1/organizations/{organization}/projects/{project}/dns-providers/{providerType} | Configure DNS provider
[**configure_external_caest_enrollment**](HORUSPKIApi.md#configure_external_caest_enrollment) | **PUT** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/est | Configure external caest enrollment
[**create_acme_account**](HORUSPKIApi.md#create_acme_account) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts | Create ACME account
[**create_certificate_discovery_target**](HORUSPKIApi.md#create_certificate_discovery_target) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets | Create certificate discovery target
[**create_intermediate_certificate_authority**](HORUSPKIApi.md#create_intermediate_certificate_authority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/intermediates | Create intermediate certificate authority
[**create_offline_intermediate_request**](HORUSPKIApi.md#create_offline_intermediate_request) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/intermediate-requests | Create offline intermediate request
[**create_root_certificate_authority**](HORUSPKIApi.md#create_root_certificate_authority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities | Create root certificate authority
[**delete_certificate_discovery_target**](HORUSPKIApi.md#delete_certificate_discovery_target) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets/{target} | Delete certificate discovery target
[**destroy_certificate_authority_key**](HORUSPKIApi.md#destroy_certificate_authority_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/destroy | Destroy certificate authority key
[**get_acmehttp01_challenge**](HORUSPKIApi.md#get_acmehttp01_challenge) | **GET** /.well-known/acme-challenge/{token} | Get acmehttp 01 challenge
[**get_certificate**](HORUSPKIApi.md#get_certificate) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate} | Get certificate
[**get_certificate_revocation_list**](HORUSPKIApi.md#get_certificate_revocation_list) | **GET** /api/v1/public/certificate-authorities/{ca}/crl | Get certificate revocation list
[**get_public_ca_certificate**](HORUSPKIApi.md#get_public_ca_certificate) | **GET** /api/v1/public/certificate-authorities/{ca}/certificate | Get public CA certificate
[**import_external_certificate_authority**](HORUSPKIApi.md#import_external_certificate_authority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/external | Import external certificate authority
[**import_offline_intermediate_certificate**](HORUSPKIApi.md#import_offline_intermediate_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/ca-signing-requests/{request}/import | Import offline intermediate certificate
[**issue_acme_certificate**](HORUSPKIApi.md#issue_acme_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/dns-providers/{provider}/certificates | Issue ACME certificate
[**issue_acme_certificate_http01_or_tlsalpn01**](HORUSPKIApi.md#issue_acme_certificate_http01_or_tlsalpn01) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/certificates | Issue ACME certificate HTTP 01 or tlsalpn 01
[**issue_certificate**](HORUSPKIApi.md#issue_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/certificates | Issue certificate
[**list_acme_accounts**](HORUSPKIApi.md#list_acme_accounts) | **GET** /api/v1/organizations/{organization}/projects/{project}/acme/accounts | List ACME accounts
[**list_certificate_authorities**](HORUSPKIApi.md#list_certificate_authorities) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities | List certificate authorities
[**list_certificate_discovery_targets**](HORUSPKIApi.md#list_certificate_discovery_targets) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets | List certificate discovery targets
[**list_certificates**](HORUSPKIApi.md#list_certificates) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificates | List certificates
[**list_dns_providers**](HORUSPKIApi.md#list_dns_providers) | **GET** /api/v1/organizations/{organization}/projects/{project}/dns-providers | List DNS providers
[**list_pending_ca_requests**](HORUSPKIApi.md#list_pending_ca_requests) | **GET** /api/v1/organizations/{organization}/projects/{project}/ca-signing-requests | List pending CA requests
[**recover_compromised_ca**](HORUSPKIApi.md#recover_compromised_ca) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/compromise | Recover compromised CA
[**renew_acme_certificate**](HORUSPKIApi.md#renew_acme_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/dns-providers/{provider}/certificates/{certificate}/renew | Renew ACME certificate
[**renew_acme_certificate_http01_or_tlsalpn01**](HORUSPKIApi.md#renew_acme_certificate_http01_or_tlsalpn01) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/certificates/{certificate}/renew | Renew ACME certificate HTTP 01 or tlsalpn 01
[**renew_certificate**](HORUSPKIApi.md#renew_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate}/renew | Renew certificate
[**revoke_certificate**](HORUSPKIApi.md#revoke_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate}/revoke | Revoke certificate
[**rollover_acme_account_key**](HORUSPKIApi.md#rollover_acme_account_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/key-rollover | Rollover ACME account key
[**rollover_intermediate_ca**](HORUSPKIApi.md#rollover_intermediate_ca) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/rollover | Rollover intermediate CA
[**rollover_root_ca**](HORUSPKIApi.md#rollover_root_ca) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/rollover-root | Rollover root CA
[**set_certificate_authority_status**](HORUSPKIApi.md#set_certificate_authority_status) | **PUT** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/status | Set certificate authority status


# **bulk_issue_certificates**
> HORUSBulkCertificateResultSet bulk_issue_certificates(organization, project, ca, horus_bulk_issue_input, x_csrf_token=x_csrf_token)

Bulk issue certificates

Issues up to 20 CSRs independently and returns one result for each request. The operation is partially successful when some CSR or policy checks fail.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_bulk_certificate_result_set import HORUSBulkCertificateResultSet
from rivergate_sdk.models.horus_bulk_issue_input import HORUSBulkIssueInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    horus_bulk_issue_input = rivergate_sdk.HORUSBulkIssueInput() # HORUSBulkIssueInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Bulk issue certificates
        api_response = api_instance.bulk_issue_certificates(organization, project, ca, horus_bulk_issue_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->bulk_issue_certificates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->bulk_issue_certificates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **horus_bulk_issue_input** | [**HORUSBulkIssueInput**](HORUSBulkIssueInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSBulkCertificateResultSet**](HORUSBulkCertificateResultSet.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Per-request issuance results |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_renew_certificates**
> HORUSBulkCertificateResultSet bulk_renew_certificates(organization, project, horus_bulk_renew_input, x_csrf_token=x_csrf_token)

Bulk renew certificates

Renews up to 20 certificates independently using replacement CSRs supplied by their key holders.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_bulk_certificate_result_set import HORUSBulkCertificateResultSet
from rivergate_sdk.models.horus_bulk_renew_input import HORUSBulkRenewInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    horus_bulk_renew_input = rivergate_sdk.HORUSBulkRenewInput() # HORUSBulkRenewInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Bulk renew certificates
        api_response = api_instance.bulk_renew_certificates(organization, project, horus_bulk_renew_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->bulk_renew_certificates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->bulk_renew_certificates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **horus_bulk_renew_input** | [**HORUSBulkRenewInput**](HORUSBulkRenewInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSBulkCertificateResultSet**](HORUSBulkCertificateResultSet.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Per-request renewal results |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **check_certificate_ocsp_status**
> bytes check_certificate_ocsp_status(ca, body)

Check certificate OCSP status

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    ca = 'ca_example' # str | 
    body = None # bytes | 

    try:
        # Check certificate OCSP status
        api_response = api_instance.check_certificate_ocsp_status(ca, body)
        print("The response of HORUSPKIApi->check_certificate_ocsp_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->check_certificate_ocsp_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ca** | **str**|  | 
 **body** | **bytes**|  | 

### Return type

**bytes**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/ocsp-request
 - **Accept**: application/ocsp-response, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | DER encoded OCSP response |  -  |
**400** | Request is invalid |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **configure_dns_provider**
> HORUSDNSProvider configure_dns_provider(provider_type, organization, project, horusdns_provider_input, x_csrf_token=x_csrf_token)

Configure DNS provider

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusdns_provider import HORUSDNSProvider
from rivergate_sdk.models.horusdns_provider_input import HORUSDNSProviderInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    provider_type = 'provider_type_example' # str | 
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    horusdns_provider_input = rivergate_sdk.HORUSDNSProviderInput() # HORUSDNSProviderInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Configure DNS provider
        api_response = api_instance.configure_dns_provider(provider_type, organization, project, horusdns_provider_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->configure_dns_provider:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->configure_dns_provider: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider_type** | **str**|  | 
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **horusdns_provider_input** | [**HORUSDNSProviderInput**](HORUSDNSProviderInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSDNSProvider**](HORUSDNSProvider.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | DNS provider configured using a reference to an ANUBIS secret |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **configure_external_caest_enrollment**
> configure_external_caest_enrollment(organization, project, ca, horusest_enrollment_input, x_csrf_token=x_csrf_token)

Configure external caest enrollment

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusest_enrollment_input import HORUSESTEnrollmentInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    horusest_enrollment_input = rivergate_sdk.HORUSESTEnrollmentInput() # HORUSESTEnrollmentInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Configure external caest enrollment
        api_instance.configure_external_caest_enrollment(organization, project, ca, horusest_enrollment_input, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->configure_external_caest_enrollment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **horusest_enrollment_input** | [**HORUSESTEnrollmentInput**](HORUSESTEnrollmentInput.md)|  | 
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
**204** | EST enrollment endpoint configured; Basic Auth secret remains in ANUBIS |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_acme_account**
> HORUSACMEAccount create_acme_account(organization, project, horusacme_account_input, x_csrf_token=x_csrf_token)

Create ACME account

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusacme_account import HORUSACMEAccount
from rivergate_sdk.models.horusacme_account_input import HORUSACMEAccountInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    horusacme_account_input = rivergate_sdk.HORUSACMEAccountInput() # HORUSACMEAccountInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create ACME account
        api_response = api_instance.create_acme_account(organization, project, horusacme_account_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->create_acme_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->create_acme_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **horusacme_account_input** | [**HORUSACMEAccountInput**](HORUSACMEAccountInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSACMEAccount**](HORUSACMEAccount.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | ACME account registered with an ANUBIS protected account key |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_certificate_discovery_target**
> HORUSCertificateDiscoveryTarget create_certificate_discovery_target(organization, project, create_certificate_discovery_target_request, x_csrf_token=x_csrf_token)

Create certificate discovery target

Registers an exact host and port for scheduled TLS certificate inspection. The scanner performs a TLS handshake only and sends no application data.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.create_certificate_discovery_target_request import CreateCertificateDiscoveryTargetRequest
from rivergate_sdk.models.horus_certificate_discovery_target import HORUSCertificateDiscoveryTarget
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    create_certificate_discovery_target_request = rivergate_sdk.CreateCertificateDiscoveryTargetRequest() # CreateCertificateDiscoveryTargetRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create certificate discovery target
        api_response = api_instance.create_certificate_discovery_target(organization, project, create_certificate_discovery_target_request, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->create_certificate_discovery_target:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->create_certificate_discovery_target: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **create_certificate_discovery_target_request** | [**CreateCertificateDiscoveryTargetRequest**](CreateCertificateDiscoveryTargetRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificateDiscoveryTarget**](HORUSCertificateDiscoveryTarget.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | TLS discovery target registered |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_intermediate_certificate_authority**
> HORUSCertificateAuthority create_intermediate_certificate_authority(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)

Create intermediate certificate authority

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusca_input import HORUSCAInput
from rivergate_sdk.models.horus_certificate_authority import HORUSCertificateAuthority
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    horusca_input = rivergate_sdk.HORUSCAInput() # HORUSCAInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create intermediate certificate authority
        api_response = api_instance.create_intermediate_certificate_authority(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->create_intermediate_certificate_authority:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->create_intermediate_certificate_authority: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **horusca_input** | [**HORUSCAInput**](HORUSCAInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created subordinate CA; key reference is not returned |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_offline_intermediate_request**
> HORUSCASigningRequest create_offline_intermediate_request(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)

Create offline intermediate request

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusca_input import HORUSCAInput
from rivergate_sdk.models.horusca_signing_request import HORUSCASigningRequest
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    horusca_input = rivergate_sdk.HORUSCAInput() # HORUSCAInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create offline intermediate request
        api_response = api_instance.create_offline_intermediate_request(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->create_offline_intermediate_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->create_offline_intermediate_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **horusca_input** | [**HORUSCAInput**](HORUSCAInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCASigningRequest**](HORUSCASigningRequest.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created protected intermediate key and CSR for offline parent signing |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_root_certificate_authority**
> HORUSCertificateAuthority create_root_certificate_authority(organization, project, horusca_input, x_csrf_token=x_csrf_token)

Create root certificate authority

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusca_input import HORUSCAInput
from rivergate_sdk.models.horus_certificate_authority import HORUSCertificateAuthority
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    horusca_input = rivergate_sdk.HORUSCAInput() # HORUSCAInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Create root certificate authority
        api_response = api_instance.create_root_certificate_authority(organization, project, horusca_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->create_root_certificate_authority:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->create_root_certificate_authority: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **horusca_input** | [**HORUSCAInput**](HORUSCAInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created root CA with public certificate and opaque key reference omitted |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_certificate_discovery_target**
> delete_certificate_discovery_target(organization, project, target, x_csrf_token=x_csrf_token)

Delete certificate discovery target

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    target = 'target_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Delete certificate discovery target
        api_instance.delete_certificate_discovery_target(organization, project, target, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->delete_certificate_discovery_target: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **target** | **str**|  | 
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
**204** | Discovery target and observation removed |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **destroy_certificate_authority_key**
> destroy_certificate_authority_key(organization, project, ca, x_csrf_token=x_csrf_token)

Destroy certificate authority key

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Destroy certificate authority key
        api_instance.destroy_certificate_authority_key(organization, project, ca, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->destroy_certificate_authority_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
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
**204** | Encrypted CA private key destroyed; public certificate inventory retained |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_acmehttp01_challenge**
> str get_acmehttp01_challenge(token)

Get acmehttp 01 challenge

Public, short-lived HTTP-01 key authorization. DNS-01 and TLS-ALPN-01 do not use this endpoint.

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    token = 'token_example' # str | 

    try:
        # Get acmehttp 01 challenge
        api_response = api_instance.get_acmehttp01_challenge(token)
        print("The response of HORUSPKIApi->get_acmehttp01_challenge:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->get_acmehttp01_challenge: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**|  | 

### Return type

**str**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Key authorization as plain text |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_certificate**
> HORUSCertificate get_certificate(organization, project, certificate)

Get certificate

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate import HORUSCertificate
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    certificate = 'certificate_example' # str | 

    try:
        # Get certificate
        api_response = api_instance.get_certificate(organization, project, certificate)
        print("The response of HORUSPKIApi->get_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->get_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **certificate** | **str**|  | 

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Public X.509 certificate and lifecycle metadata |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_certificate_revocation_list**
> bytes get_certificate_revocation_list(ca)

Get certificate revocation list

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    ca = 'ca_example' # str | 

    try:
        # Get certificate revocation list
        api_response = api_instance.get_certificate_revocation_list(ca)
        print("The response of HORUSPKIApi->get_certificate_revocation_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->get_certificate_revocation_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ca** | **str**|  | 

### Return type

**bytes**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pkix-crl, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | DER encoded X.509 CRL |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_public_ca_certificate**
> str get_public_ca_certificate(ca)

Get public CA certificate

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    ca = 'ca_example' # str | 

    try:
        # Get public CA certificate
        api_response = api_instance.get_public_ca_certificate(ca)
        print("The response of HORUSPKIApi->get_public_ca_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->get_public_ca_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ca** | **str**|  | 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/x-pem-file, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | PEM encoded public CA certificate |  -  |
**404** | Resource not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_external_certificate_authority**
> HORUSCertificateAuthority import_external_certificate_authority(organization, project, horus_external_ca_input, x_csrf_token=x_csrf_token)

Import external certificate authority

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate_authority import HORUSCertificateAuthority
from rivergate_sdk.models.horus_external_ca_input import HORUSExternalCAInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    horus_external_ca_input = rivergate_sdk.HORUSExternalCAInput() # HORUSExternalCAInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Import external certificate authority
        api_response = api_instance.import_external_certificate_authority(organization, project, horus_external_ca_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->import_external_certificate_authority:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->import_external_certificate_authority: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **horus_external_ca_input** | [**HORUSExternalCAInput**](HORUSExternalCAInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Imported external CA public certificate; no signing key is stored |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_offline_intermediate_certificate**
> HORUSCertificateAuthority import_offline_intermediate_certificate(organization, project, request, import_offline_intermediate_certificate_request, x_csrf_token=x_csrf_token)

Import offline intermediate certificate

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate_authority import HORUSCertificateAuthority
from rivergate_sdk.models.import_offline_intermediate_certificate_request import ImportOfflineIntermediateCertificateRequest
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    request = 'request_example' # str | 
    import_offline_intermediate_certificate_request = rivergate_sdk.ImportOfflineIntermediateCertificateRequest() # ImportOfflineIntermediateCertificateRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Import offline intermediate certificate
        api_response = api_instance.import_offline_intermediate_certificate(organization, project, request, import_offline_intermediate_certificate_request, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->import_offline_intermediate_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->import_offline_intermediate_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **request** | **str**|  | 
 **import_offline_intermediate_certificate_request** | [**ImportOfflineIntermediateCertificateRequest**](ImportOfflineIntermediateCertificateRequest.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Imported the certificate signed for this pending CA request |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **issue_acme_certificate**
> HORUSCertificate issue_acme_certificate(organization, project, account, provider, horus_issue_input, x_csrf_token=x_csrf_token)

Issue ACME certificate

DNS-01 issuance uses a configured provider; the API token remains an ANUBIS secret.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate import HORUSCertificate
from rivergate_sdk.models.horus_issue_input import HORUSIssueInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    account = 'account_example' # str | 
    provider = 'provider_example' # str | 
    horus_issue_input = rivergate_sdk.HORUSIssueInput() # HORUSIssueInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Issue ACME certificate
        api_response = api_instance.issue_acme_certificate(organization, project, account, provider, horus_issue_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->issue_acme_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->issue_acme_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **account** | **str**|  | 
 **provider** | **str**|  | 
 **horus_issue_input** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Issued and verified ACME certificate chain |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **issue_acme_certificate_http01_or_tlsalpn01**
> HORUSCertificate issue_acme_certificate_http01_or_tlsalpn01(organization, project, account, horus_issue_input, x_csrf_token=x_csrf_token)

Issue ACME certificate HTTP 01 or tlsalpn 01

Issues using HTTP-01 or TLS-ALPN-01. HTTP-01 requires public routing of /.well-known/acme-challenge/ to HORUS. TLS-ALPN-01 requires HORUS_TLS_ALPN_ADDR to receive public TCP/443 challenge connections.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate import HORUSCertificate
from rivergate_sdk.models.horus_issue_input import HORUSIssueInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    account = 'account_example' # str | 
    horus_issue_input = rivergate_sdk.HORUSIssueInput() # HORUSIssueInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Issue ACME certificate HTTP 01 or tlsalpn 01
        api_response = api_instance.issue_acme_certificate_http01_or_tlsalpn01(organization, project, account, horus_issue_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->issue_acme_certificate_http01_or_tlsalpn01:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->issue_acme_certificate_http01_or_tlsalpn01: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **account** | **str**|  | 
 **horus_issue_input** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Issued and verified ACME certificate chain |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **issue_certificate**
> HORUSCertificate issue_certificate(organization, project, ca, horus_issue_input, x_csrf_token=x_csrf_token)

Issue certificate

Workload identities may call this operation with certificate.issue permission; CA private keys are never returned.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate import HORUSCertificate
from rivergate_sdk.models.horus_issue_input import HORUSIssueInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    horus_issue_input = rivergate_sdk.HORUSIssueInput() # HORUSIssueInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Issue certificate
        api_response = api_instance.issue_certificate(organization, project, ca, horus_issue_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->issue_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->issue_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **horus_issue_input** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Issued public certificate after ANUBIS signing and durable audit |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_acme_accounts**
> ListACMEAccounts200Response list_acme_accounts(organization, project)

List ACME accounts

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_acme_accounts200_response import ListACMEAccounts200Response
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # List ACME accounts
        api_response = api_instance.list_acme_accounts(organization, project)
        print("The response of HORUSPKIApi->list_acme_accounts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->list_acme_accounts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**ListACMEAccounts200Response**](ListACMEAccounts200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Configured ACME accounts |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_certificate_authorities**
> ListCertificateAuthorities200Response list_certificate_authorities(organization, project)

List certificate authorities

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_certificate_authorities200_response import ListCertificateAuthorities200Response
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # List certificate authorities
        api_response = api_instance.list_certificate_authorities(organization, project)
        print("The response of HORUSPKIApi->list_certificate_authorities:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->list_certificate_authorities: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**ListCertificateAuthorities200Response**](ListCertificateAuthorities200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Certificate authorities |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_certificate_discovery_targets**
> ListCertificateDiscoveryTargets200Response list_certificate_discovery_targets(organization, project)

List certificate discovery targets

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_certificate_discovery_targets200_response import ListCertificateDiscoveryTargets200Response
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # List certificate discovery targets
        api_response = api_instance.list_certificate_discovery_targets(organization, project)
        print("The response of HORUSPKIApi->list_certificate_discovery_targets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->list_certificate_discovery_targets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**ListCertificateDiscoveryTargets200Response**](ListCertificateDiscoveryTargets200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Certificate discovery targets |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_certificates**
> ListCertificates200Response list_certificates(organization, project)

List certificates

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_certificates200_response import ListCertificates200Response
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # List certificates
        api_response = api_instance.list_certificates(organization, project)
        print("The response of HORUSPKIApi->list_certificates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->list_certificates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**ListCertificates200Response**](ListCertificates200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Issued certificate inventory |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_dns_providers**
> ListDNSProviders200Response list_dns_providers(organization, project)

List DNS providers

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_dns_providers200_response import ListDNSProviders200Response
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # List DNS providers
        api_response = api_instance.list_dns_providers(organization, project)
        print("The response of HORUSPKIApi->list_dns_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->list_dns_providers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**ListDNSProviders200Response**](ListDNSProviders200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Configured DNS providers |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_pending_ca_requests**
> ListPendingCARequests200Response list_pending_ca_requests(organization, project)

List pending CA requests

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.list_pending_ca_requests200_response import ListPendingCARequests200Response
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 

    try:
        # List pending CA requests
        api_response = api_instance.list_pending_ca_requests(organization, project)
        print("The response of HORUSPKIApi->list_pending_ca_requests:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->list_pending_ca_requests: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 

### Return type

[**ListPendingCARequests200Response**](ListPendingCARequests200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pending offline CA signing requests |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recover_compromised_ca**
> recover_compromised_ca(organization, project, ca, x_csrf_token=x_csrf_token)

Recover compromised CA

Revokes the CA and descendants, revokes their leaf certificates, destroys managed descendant signing keys, and republishes the parent CRL when available. A compromised root still requires out-of-band trust-store replacement.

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Recover compromised CA
        api_instance.recover_compromised_ca(organization, project, ca, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->recover_compromised_ca: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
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
**204** | Authority marked compromised and affected managed keys destroyed |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **renew_acme_certificate**
> HORUSCertificate renew_acme_certificate(organization, project, account, provider, certificate, horus_issue_input, x_csrf_token=x_csrf_token)

Renew ACME certificate

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate import HORUSCertificate
from rivergate_sdk.models.horus_issue_input import HORUSIssueInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    account = 'account_example' # str | 
    provider = 'provider_example' # str | 
    certificate = 'certificate_example' # str | 
    horus_issue_input = rivergate_sdk.HORUSIssueInput() # HORUSIssueInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Renew ACME certificate
        api_response = api_instance.renew_acme_certificate(organization, project, account, provider, certificate, horus_issue_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->renew_acme_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->renew_acme_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **account** | **str**|  | 
 **provider** | **str**|  | 
 **certificate** | **str**|  | 
 **horus_issue_input** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Replacement ACME certificate issued and old certificate marked superseded |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **renew_acme_certificate_http01_or_tlsalpn01**
> HORUSCertificate renew_acme_certificate_http01_or_tlsalpn01(organization, project, account, certificate, horus_issue_input, x_csrf_token=x_csrf_token)

Renew ACME certificate HTTP 01 or tlsalpn 01

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate import HORUSCertificate
from rivergate_sdk.models.horus_issue_input import HORUSIssueInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    account = 'account_example' # str | 
    certificate = 'certificate_example' # str | 
    horus_issue_input = rivergate_sdk.HORUSIssueInput() # HORUSIssueInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Renew ACME certificate HTTP 01 or tlsalpn 01
        api_response = api_instance.renew_acme_certificate_http01_or_tlsalpn01(organization, project, account, certificate, horus_issue_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->renew_acme_certificate_http01_or_tlsalpn01:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->renew_acme_certificate_http01_or_tlsalpn01: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **account** | **str**|  | 
 **certificate** | **str**|  | 
 **horus_issue_input** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Replacement ACME certificate issued and old certificate marked superseded |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **renew_certificate**
> HORUSCertificate renew_certificate(organization, project, certificate, horus_issue_input, x_csrf_token=x_csrf_token)

Renew certificate

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horus_certificate import HORUSCertificate
from rivergate_sdk.models.horus_issue_input import HORUSIssueInput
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    certificate = 'certificate_example' # str | 
    horus_issue_input = rivergate_sdk.HORUSIssueInput() # HORUSIssueInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Renew certificate
        api_response = api_instance.renew_certificate(organization, project, certificate, horus_issue_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->renew_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->renew_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **certificate** | **str**|  | 
 **horus_issue_input** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Replacement certificate issued; the prior certificate is marked superseded |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_certificate**
> revoke_certificate(organization, project, certificate, revoke_certificate_request, x_csrf_token=x_csrf_token)

Revoke certificate

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.revoke_certificate_request import RevokeCertificateRequest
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    certificate = 'certificate_example' # str | 
    revoke_certificate_request = rivergate_sdk.RevokeCertificateRequest() # RevokeCertificateRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Revoke certificate
        api_instance.revoke_certificate(organization, project, certificate, revoke_certificate_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->revoke_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **certificate** | **str**|  | 
 **revoke_certificate_request** | [**RevokeCertificateRequest**](RevokeCertificateRequest.md)|  | 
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
**204** | Certificate revoked and cached CRL invalidated |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rollover_acme_account_key**
> rollover_acme_account_key(organization, project, account, x_csrf_token=x_csrf_token)

Rollover ACME account key

Creates a replacement protected key, rolls the registered ACME account key, and retains a recoverable pending key reference across interruptions.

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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    account = 'account_example' # str | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Rollover ACME account key
        api_instance.rollover_acme_account_key(organization, project, account, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->rollover_acme_account_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **account** | **str**|  | 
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
**204** | ACME account key rolled over |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rollover_intermediate_ca**
> HORUSCertificateAuthority rollover_intermediate_ca(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)

Rollover intermediate CA

Creates a new intermediate under the same parent and disables issuance from the old intermediate. Previously issued leaf certificates retain their old chain.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusca_input import HORUSCAInput
from rivergate_sdk.models.horus_certificate_authority import HORUSCertificateAuthority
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    horusca_input = rivergate_sdk.HORUSCAInput() # HORUSCAInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Rollover intermediate CA
        api_response = api_instance.rollover_intermediate_ca(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->rollover_intermediate_ca:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->rollover_intermediate_ca: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **horusca_input** | [**HORUSCAInput**](HORUSCAInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Replacement intermediate created and linked to the previous CA |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rollover_root_ca**
> HORUSCertificateAuthority rollover_root_ca(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)

Rollover root CA

Creates an independent replacement root, links it to the previous root, and disables issuance throughout the old CA hierarchy. Existing certificate chains are unchanged; the operator distributes the replacement root to relying parties out of band. The new root is not cross-signed by the previous one.

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.horusca_input import HORUSCAInput
from rivergate_sdk.models.horus_certificate_authority import HORUSCertificateAuthority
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    horusca_input = rivergate_sdk.HORUSCAInput() # HORUSCAInput | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Rollover root CA
        api_response = api_instance.rollover_root_ca(organization, project, ca, horusca_input, x_csrf_token=x_csrf_token)
        print("The response of HORUSPKIApi->rollover_root_ca:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->rollover_root_ca: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **horusca_input** | [**HORUSCAInput**](HORUSCAInput.md)|  | 
 **x_csrf_token** | **str**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] 

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Replacement root created and old hierarchy disabled |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_certificate_authority_status**
> set_certificate_authority_status(organization, project, ca, set_certificate_authority_status_request, x_csrf_token=x_csrf_token)

Set certificate authority status

### Example

* Api Key Authentication (BrowserSession):
* Bearer (opaque) Authentication (BearerToken):

```python
import rivergate_sdk
from rivergate_sdk.models.set_certificate_authority_status_request import SetCertificateAuthorityStatusRequest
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
    api_instance = rivergate_sdk.HORUSPKIApi(api_client)
    organization = 'organization_example' # str | 
    project = 'project_example' # str | 
    ca = 'ca_example' # str | 
    set_certificate_authority_status_request = rivergate_sdk.SetCertificateAuthorityStatusRequest() # SetCertificateAuthorityStatusRequest | 
    x_csrf_token = 'x_csrf_token_example' # str | Required for cookie-authenticated mutations; not used with bearer tokens. (optional)

    try:
        # Set certificate authority status
        api_instance.set_certificate_authority_status(organization, project, ca, set_certificate_authority_status_request, x_csrf_token=x_csrf_token)
    except Exception as e:
        print("Exception when calling HORUSPKIApi->set_certificate_authority_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organization** | **str**|  | 
 **project** | **str**|  | 
 **ca** | **str**|  | 
 **set_certificate_authority_status_request** | [**SetCertificateAuthorityStatusRequest**](SetCertificateAuthorityStatusRequest.md)|  | 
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
**204** | CA status updated |  -  |
**400** | Request is invalid |  -  |
**403** | Authentication succeeded but the operation is not authorized |  -  |
**404** | Resource not found |  -  |
**409** | Resource conflicts with current state |  -  |
**503** | Dependency unavailable or durable operation could not commit |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

