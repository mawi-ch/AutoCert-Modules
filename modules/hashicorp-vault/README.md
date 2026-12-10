# HashiCorp Vault (KV v2)

`autocert.hashicorp-vault` · version 0.2.0 · target system · category `devops` · vendor HashiCorp

Writes certificate, chain, key and metadata as a new version of a KV v2 secret. Applications and Vault Agent read it from there.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | Vault address | required |
| `mount` | KV mount | default `secret` |
| `path` | Secret path | required |
| `namespace` | Namespace (Enterprise, optional) |  |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the service has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `token` | Vault token – Token with create/update on <mount>/data/<path>; ideally a periodic token. | required, secret |

## Calls

**deploy**

1. `write-ns` – `POST /v1/{{cfg.mount|urlpath}}/data/{{cfg.path|urlpath}}` (only if `cfg.namespace`)
2. `write` – `POST /v1/{{cfg.mount|urlpath}}/data/{{cfg.path|urlpath}}` (only if `!cfg.namespace`)

