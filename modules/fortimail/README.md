# Fortinet FortiMail

`autocert.fortimail` · version 0.2.0 · target system · category `firewall` · vendor Fortinet

Imports certificate and key through the FortiMail REST API and optionally sets it as the default certificate (SMTP/STARTTLS, webmail, admin).

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `fortimail`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key. Note: FortiMail 7.6+/8.0 installations also expose session-cookie `/api/v1/AdminLogin` + `/api/v1/SysCertificateCertificate_local`; if your firmware lacks `/api/v1/CertLocal`, adapt the endpoints or verify against your FortiMail API version.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | FortiMail address | required |
| `set_default_smtp` | Set as default certificate | checkbox, default `false` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_token` | API token – REST API administrator with write permission on system certificates. | required, secret |

## Calls

**deploy**

1. `import` – `POST /api/v1/CertLocal/autocert_{{run.timestamp|url}}`
2. `set-default` – `PUT /api/v1/SysCertificateSetting` (only if `cfg.set_default_smtp`)

