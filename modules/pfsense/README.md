# pfSense (REST API package)

`autocert.pfsense` · version 0.1.0 · target system · category `firewall` · vendor Netgate

Updates a certificate through the REST API v2 of the pfSense-pkg-RESTAPI package: if the description exists it is overwritten (bindings stay), otherwise it is created.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | pfSense address | required |
| `cert_name` | Certificate description | required |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_key` | API key – Create it under System → REST API → Keys; the package must be installed. | required, secret |

## Calls

**deploy**

1. `find` – `GET /api/v2/system/certificates?descr={{cfg.cert_name|form}}` (may fail)
2. `update` – `PATCH /api/v2/system/certificate` (only if `ok:find`)
3. `create` – `POST /api/v2/system/certificate` (only if `failed:find`)

