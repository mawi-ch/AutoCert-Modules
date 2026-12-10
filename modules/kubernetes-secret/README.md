# Kubernetes TLS secret

`autocert.kubernetes-secret` · version 0.2.0 · target system · category `devops` · vendor Kubernetes

Writes certificate and key as a secret of type kubernetes.io/tls through the Kubernetes API (strategic merge patch, otherwise create). Ingress controllers pick it up without a restart.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | API server address | required |
| `namespace` | Namespace | default `default` |
| `secret_name` | Secret name | required |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the service has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `token` | Service account token – Token of a service account with get/create/patch on secrets in the namespace. | required, secret |

## Calls

**deploy**

1. `replace` – `PATCH /api/v1/namespaces/{{cfg.namespace|url}}/secrets/{{cfg.secret_name|url}}` (may fail)
2. `create` – `POST /api/v1/namespaces/{{cfg.namespace|url}}/secrets` (only if `failed:replace`)

