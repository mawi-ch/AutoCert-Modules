# TrueNAS

`autocert.truenas` · version 1.0.0 · target system · category `storage` · vendor iXsystems

Imports certificate and key through the TrueNAS REST API (v2.0) and optionally sets it as the web interface certificate.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | TrueNAS address | required |
| `set_ui` | Use for the web interface | checkbox, default `true` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_key` | API key | required, secret |

## Calls

**deploy**

1. `import` – `POST /api/v2.0/certificate`
2. `find` – `GET /api/v2.0/certificate?name=autocert_{{run.timestamp|form}}` (only if `cfg.set_ui`)
3. `set-ui` – `PUT /api/v2.0/system/general` (only if `cfg.set_ui`)
4. `restart-ui` – `POST /api/v2.0/system/general/ui_restart` (only if `cfg.set_ui`)

