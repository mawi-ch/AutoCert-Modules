# Fortinet FortiGate

`autocert.fortigate` · version 0.2.0 · target system · category `firewall` · vendor Fortinet

Imports certificate and key through the FortiOS REST API (v2) as a new local certificate and optionally binds it to SSL VPN, the admin GUI and VIPs.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `fortigate`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | FortiGate address | required |
| `vdom` | VDOM | default `root` |
| `bind_sslvpn` | Bind to SSL VPN | checkbox, default `false` |
| `bind_admin_gui` | Bind to the admin GUI – May require global scope on multi-VDOM setups; usually works in root on single-VDOM firewalls. | checkbox, default `false` |
| `bind_vip_names` | VIPs (one per line) – Server load balancing VIPs whose ssl-certificate should point to the new certificate. | textarea |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the FortiGate has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_token` | API token – REST API administrator with write access to VPN certificates (and system/firewall if you bind). | required, secret |

## Calls

**deploy**

1. `import` – `POST /api/v2/monitor/vpn-certificate/local/import?vdom={{cfg.vdom|form}}`
2. `bind-sslvpn` – `PUT /api/v2/cmdb/vpn.ssl/settings?vdom={{cfg.vdom|form}}` (only if `cfg.bind_sslvpn`)
3. `bind-admin-gui` – `PUT /api/v2/cmdb/system/global` (only if `cfg.bind_admin_gui`)
4. `bind-vip` – `PUT /api/v2/cmdb/firewall/vip/{{item|url}}?vdom={{cfg.vdom|form}}` (once per line of `cfg.bind_vip_names`)

