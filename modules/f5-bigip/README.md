# F5 BIG-IP

`autocert.f5-bigip` · version 0.2.0 · target system · category `loadbalancer` · vendor F5

Uploads certificate and key as files through iControl REST (file-transfer/uploads) and installs them under a fixed name (sys crypto cert/key). The SSL profile keeps referring to that name.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `f5_bigip`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | BIG-IP address | required |
| `cert_name` | Object name – Empty: the certificate's name in AutoCert. |  |
| `save_config` | Save the configuration (save sys config) | checkbox, default `true` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | User – Account with Certificate Manager role (or Administrator for save sys config). | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `upload-cert` – `POST /mgmt/shared/file-transfer/uploads/{{cfg.cert_name ?? cert.slug|url}}.crt`
2. `upload-key` – `POST /mgmt/shared/file-transfer/uploads/{{cfg.cert_name ?? cert.slug|url}}.key`
3. `install-cert` – `POST /mgmt/tm/sys/crypto/cert`
4. `install-key` – `POST /mgmt/tm/sys/crypto/key`
5. `save-config` – `POST /mgmt/tm/sys/config` (only if `cfg.save_config`)

