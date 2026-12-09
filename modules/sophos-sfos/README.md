# Sophos Firewall (SFOS)

`autocert.sophos-sfos` · version 0.1.0 · target system · category `firewall` · vendor Sophos

Uploads certificate and key through the SFOS XML API (multipart with files). If the name exists, the existing certificate is updated.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `sophos_sfos`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | Firewall address (port 4444) | required |
| `cert_name` | Certificate name – Empty: the certificate's name in AutoCert. |  |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | API user – Enable API access and allow AutoCert's address under Backup & firmware → API. | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `add` – `POST /webconsole/APIController` (may fail)
2. `update` – `POST /webconsole/APIController` (only if `failed:add`)

