# Progress Kemp LoadMaster

`autocert.kemp-loadmaster` · version 0.2.0 · target system · category `loadbalancer` · vendor Progress

Uploads certificate, chain and key as one PEM file through the LoadMaster REST API (addcert) and replaces an existing certificate of the same name.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `kemp_loadmaster`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | LoadMaster address | required |
| `cert_name` | Certificate name – Empty: the certificate's name in AutoCert. |  |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | User – User with certificate management permission. | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `addcert` – `POST /access/addcert?cert={{cfg.cert_name ?? cert.slug|form}}&replace=1`

