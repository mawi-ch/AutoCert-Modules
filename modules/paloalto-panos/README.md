# Palo Alto Networks (PAN-OS)

`autocert.paloalto-panos` · version 1.0.0 · target system · category `firewall` · vendor Palo Alto Networks

Imports certificate and key through the PAN-OS XML API under a fixed name and optionally commits (only the API administrator's changes if given).

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `paloalto_panos`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | Firewall address | required |
| `cert_name` | Certificate name on the firewall – Empty: the certificate's name in AutoCert. Select the same name once in the SSL/TLS service profile. |  |
| `commit` | Commit afterwards | checkbox, default `false` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_key` | API key – Generated with /api/?type=keygen for a dedicated administrator allowed to import and commit. | required, secret |
| `admin_user` | Administrator of the API key – If set: partial commit of only this administrator's changes. Empty: full commit. |  |

## Calls

**deploy**

1. `import-cert` – `POST /api/?type=import&category=certificate&format=pem&certificate-name={{cfg.cert_name ?? cert.slug|form}}`
2. `import-key` – `POST /api/?type=import&category=private-key&format=pem&passphrase=autocert&certificate-name={{cfg.cert_name ?? cert.slug|form}}`
3. `commit-partial` – `POST /api/` (only if `cfg.commit && cred.admin_user`)
4. `commit` – `POST /api/` (only if `cfg.commit && !cred.admin_user`)

