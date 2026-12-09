# Citrix NetScaler (ADC)

`autocert.netscaler` · version 0.1.0 · target system · category `loadbalancer` · vendor Citrix

Uploads certificate and key to /nsconfig/ssl through the NITRO API and updates the existing certkey object (all vServer bindings stay). If it does not exist, it is created. Optionally saves the configuration.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `netscaler`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | NetScaler address (NSIP) | required |
| `certkey_name` | certkey name – Name of the SSL certkey object bound to the vServers. | required |
| `save_config` | Save the configuration (save ns config) | checkbox, default `true` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | NITRO user | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `upload-cert` – `POST /nitro/v1/config/systemfile`
2. `upload-key` – `POST /nitro/v1/config/systemfile`
3. `update-certkey` – `POST /nitro/v1/config/sslcertkey?action=update` (may fail)
4. `create-certkey` – `POST /nitro/v1/config/sslcertkey` (only if `failed:update-certkey`)
5. `save-config` – `POST /nitro/v1/config/nsconfig?action=save` (only if `cfg.save_config`)

