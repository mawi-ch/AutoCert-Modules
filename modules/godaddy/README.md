# GoDaddy DNS

`autocert.godaddy` · version 0.2.0 · DNS-01 provider · category `global` · vendor GoDaddy

Adds the _acme-challenge TXT through the GoDaddy Domains API and removes it afterwards. GoDaddy only enables the API for accounts with many domains.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://api.godaddy.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone` | Domain | required |
| `api_key` | API key | required |
| `api_secret` | API secret – Production key/secret from developer.godaddy.com (account usually requires >=10 domains). | required, secret |

## Calls

**present**

1. `add-txt` – `PATCH /v1/domains/{{cred.zone|url}}/records`

**cleanup**

1. `keep-remaining` – `PUT /v1/domains/{{cred.zone|url}}/records/TXT/{{rec.name|url}}` (only if `rec.values`)
2. `delete-txt` – `DELETE /v1/domains/{{cred.zone|url}}/records/TXT/{{rec.name|url}}` (only if `!rec.values`)

