# Azure Key Vault

`autocert.azure-keyvault` · version 0.1.0 · target system · category `cloud` · vendor Microsoft

Imports certificate, chain and key as a new version of a Key Vault certificate. Sign-in uses an app registration (client credentials) at login.microsoftonline.com.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`; the access token comes from `login.microsoftonline.com` (OAuth2 client credentials). The module receives the private key (PKCS#8 PEM, UNIX `\n` line endings, as issued by AutoCert).

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | Key Vault address | required |
| `cert_name` | Certificate name in Key Vault – Letters, digits and hyphens only. | required |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `tenant_id` | Tenant ID | required |
| `client_id` | Client ID of the app registration | required |
| `client_secret` | Client secret – The app needs the role "Key Vault Certificates Officer" (RBAC) or the access policy certificates: import. | required, secret |

## Calls

**deploy**

1. `import` – `POST /certificates/{{cfg.cert_name|url}}/import?api-version=7.4`

