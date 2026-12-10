# OPNsense

`autocert.opnsense` · version 0.2.0 · target system · category `firewall` · vendor Deciso

Updates a certificate in the OPNsense trust store (24.7 or later) through the API: if the description exists it is overwritten (bindings stay), otherwise it is imported.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | OPNsense address | required |
| `cert_name` | Certificate description | required |
| `reconfigure` | Apply trust settings (reconfigure) | checkbox, default `true` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_key` | API key | required |
| `api_secret` | API secret – User with the privilege System: Certificate Manager. | required, secret |

## Calls

**deploy**

1. `find` – `GET /api/trust/cert/search?searchPhrase={{cfg.cert_name|form}}` (may fail)
2. `update` – `POST /api/trust/cert/set/{{var.uuid|url}}` (only if `ok:find`)
3. `add` – `POST /api/trust/cert/add` (only if `failed:find`)
4. `reconfigure` – `POST /api/trust/settings/reconfigure` (only if `cfg.reconfigure`)

