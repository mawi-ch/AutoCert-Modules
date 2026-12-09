# Proxmox Backup Server

`autocert.proxmox-pbs` · version 1.0.0 · target system · category `storage` · vendor Proxmox

Sets the custom certificate of the Proxmox Backup Server through its API and restarts the web interface.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `proxmox_pbs`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | Address | required |
| `node` | Node name (usually localhost) | default `localhost` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_token` | API token – Token with Sys.Modify on /nodes/<node> (without the prefix PBSAPIToken=). | required, secret |

## Calls

**deploy**

1. `set-custom-cert` – `POST /api2/json/nodes/{{cfg.node|url}}/certificates/custom`

