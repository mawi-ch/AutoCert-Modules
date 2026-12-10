# Cisco Secure Firewall Management Center (FMC)

`autocert.cisco-fmc` · version 0.2.0 · target system · category `firewall` · vendor Cisco

Creates or updates an internal certificate object (InternalCertificate) in FMC, e.g. for remote access VPN or SSL decryption on FTD. Deploy the change in FMC afterwards.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | FMC address | required |
| `cert_name` | Object name | required |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | API user – Dedicated REST API user allowed to read and manage certificate objects. | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `token` – `POST /api/fmc_platform/v1/auth/generatetoken` (auth basic)
2. `find` – `GET /api/fmc_config/v1/domain/{{var.domain|url}}/object/internalcerts?limit=1000` (may fail)
3. `update` – `PUT /api/fmc_config/v1/domain/{{var.domain|url}}/object/internalcerts/{{var.id|url}}` (only if `ok:find`)
4. `create` – `POST /api/fmc_config/v1/domain/{{var.domain|url}}/object/internalcerts` (only if `failed:find`)
5. `revoke-token` – `POST /api/fmc_platform/v1/auth/revokeaccess` (may fail)

