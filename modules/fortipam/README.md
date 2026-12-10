# Fortinet FortiPAM

`autocert.fortipam` · version 0.2.0 · target system · category `firewall` · vendor Fortinet

Imports certificate and key through the FortiPAM REST API and optionally binds it to the admin GUI and the PAM gateway.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `fortipam`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | FortiPAM address | required |
| `bind_admin_gui` | Bind to the admin GUI | checkbox, default `false` |
| `bind_pam_gateway` | Bind to the PAM gateway | checkbox, default `false` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_token` | API token – REST API administrator with write access to VPN certificates, system global, and ZTNA portal. | required, secret |

## Calls

**deploy**

1. `import` – `POST /api/v2/monitor/vpn-certificate/local/import`
2. `bind-admin-gui` – `PUT /api/v2/cmdb/system/global` (only if `cfg.bind_admin_gui`)
3. `bind-pam-gateway` – `PUT /api/v2/cmdb/ztna/web-portal` (only if `cfg.bind_pam_gateway`)

