# DigitalOcean DNS

`autocert.digitalocean` · version 0.1.0 · DNS-01 provider · category `global` · vendor DigitalOcean

Sets the _acme-challenge TXT through the DigitalOcean API (Domains) and deletes it afterwards by record ID.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://api.digitalocean.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone` | Domain at DigitalOcean | required |
| `token` | API token – Personal access token with write access to domain (custom scopes: domain read/create/delete). | required, secret |

## Calls

**present**

1. `create-txt` – `POST /v2/domains/{{cred.zone|url}}/records`

**cleanup**

1. `delete-txt` – `DELETE /v2/domains/{{cred.zone|url}}/records/{{var.id|url}}`

