# Porkbun DNS

`autocert.porkbun` · version 0.2.0 · DNS-01 provider · category `global` · vendor Porkbun

Creates the _acme-challenge TXT through the Porkbun API (v3) and deletes it afterwards by record ID. API access must be enabled per domain.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://api.porkbun.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone` | Domain | required |
| `api_key` | API key | required |
| `secret_api_key` | Secret API key – Secret key from Porkbun API settings; API access must be enabled on the domain. | required, secret |

## Calls

**present**

1. `create-txt` – `POST /api/json/v3/dns/create/{{cred.zone|url}}`

**cleanup**

1. `delete-txt` – `POST /api/json/v3/dns/delete/{{cred.zone|url}}/{{var.id|url}}`

