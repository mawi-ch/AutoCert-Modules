# Proxmox VE

`autocert.proxmox-ve` · version 1.0.0 · target system · category `hypervisor` · vendor Proxmox

Sets the node's custom certificate (pveproxy) through the Proxmox VE API and restarts the web interface.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `proxmox_ve`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | Address | required |
| `node` | Node name (as in the GUI, e.g. pve01) | default `localhost` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_token` | API token – Token with Sys.Modify on /nodes/<node> (without the prefix PVEAPIToken=). | required, secret |

## Calls

**deploy**

1. `set-custom-cert` – `POST /api2/json/nodes/{{cfg.node|url}}/certificates/custom`

