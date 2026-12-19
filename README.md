# Rivergate Python SDK

Typed Python client for Rivergate ANUBIS, HORUS and OSIRIS APIs. It includes secrets and versions, project KMS, workload identity, dynamic credentials, certificate authorities and certificates, ACME, DNS providers, observability, operations and recovery.

## Install

Python 3.11 or newer:

```sh
python -m pip install .
```

## Use

Exchange a projected Kubernetes ServiceAccount JWT or a trusted OIDC workload JWT for the five-minute Rivergate bearer token. Keep that token in memory and use HTTPS outside loopback.

```python
from rivergate_sdk import ApiClient, Configuration
from rivergate_sdk.api import AuthenticationApi, AnubisSecretsApi
from rivergate_sdk.models import ExchangeWorkloadTokenRequest

configuration = Configuration(host="https://rivergate.example.com")
client = ApiClient(configuration)
token = AuthenticationApi(client).exchange_workload_token(
    ExchangeWorkloadTokenRequest(
        cluster_id="prod-cluster",
        workload_token=projected_oidc_jwt,
    )
)
configuration.access_token = token.access_token

secrets = AnubisSecretsApi(client)
page = secrets.list_secrets("org-id", "project-id", "prod", limit=100)
```

For a local HTTP deployment, use only a loopback origin such as `http://127.0.0.1:8080`. Never send workload JWTs or API tokens to a non-loopback HTTP URL. The generated API classes provide typed requests and responses; `ApiClient` and `Configuration` are available for transport customization.

## Generate from the API contract

`spec/openapi.yaml` is the versioned contract snapshot. To regenerate with the pinned OpenAPI Generator 7.28.0 Docker image, run:

```sh
./generate.sh
```

The source contract lives in [`rivergate/api/openapi.yaml`](https://github.com/rivergate-dev/rivergate/blob/main/api/openapi.yaml).
