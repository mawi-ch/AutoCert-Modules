# Infoblox NIOS (WAPI)

`autocert.infoblox` · version 0.2.0 · DNS-01 provider · category `global` · vendor Infoblox

Creates the _acme-challenge TXT through the Infoblox WAPI and deletes it afterwards by object reference.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | Grid Master address | required |
| `wapi_version` | WAPI version | default `v2.12` |
| `view` | DNS view | default `default` |
| `username` | User – NIOS user with WAPI access and write permission on TXT records (record:txt). | required |
| `password` | Password | required, secret |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Calls

**present**

1. `create-txt` – `POST /wapi/{{cred.wapi_version|url}}/record:txt`

**cleanup**

1. `delete-txt` – `DELETE /wapi/{{cred.wapi_version|url}}/{{var.ref|urlpath}}`

