# Synology DSM

`autocert.synology-dsm` · version 0.2.0 · target system · category `storage` · vendor Synology

Signs in to the DSM WebAPI and imports certificate, chain and key (SYNO.Core.Certificate). A certificate with the same description is replaced, otherwise a new one is created; optionally set as default.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `synology_dsm`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | DiskStation address | required |
| `description` | Certificate description – AutoCert finds the certificate again by this description at the next renewal. | default `AutoCert` |
| `set_as_default` | Set as default certificate | checkbox, default `false` |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | User (administrator, without 2FA) | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `login` – `POST /webapi/auth.cgi` (auth v7 with `enable_syno_token=yes`)
2. `find` – `GET /webapi/entry.cgi?api=SYNO.Core.Certificate.CRT&method=list&version=1&_sid={{var.sid|form}}` (may fail)
3. `replace` – `POST /webapi/entry.cgi?api=SYNO.Core.Certificate&method=import&version=1&_sid={{var.sid|form}}&id={{var.cert_id|form}}&desc={{cfg.description|form}}&as_default={{cfg.set_as_default|form}}` (only if `ok:find`)
4. `create` – `POST /webapi/entry.cgi?api=SYNO.Core.Certificate&method=import&version=1&_sid={{var.sid|form}}&desc={{cfg.description|form}}&as_default={{cfg.set_as_default|form}}` (only if `failed:find`)
5. `logout` – `GET /webapi/auth.cgi?api=SYNO.API.Auth&version=7&method=logout&session=Core&_sid={{var.sid|form}}` (may fail)

