# Gandi LiveDNS

`autocert.gandi` · version 0.1.0 · DNS-01 provider · category `global` · vendor Gandi

Sets the _acme-challenge TXT as an RRset through Gandi LiveDNS (several values together) and removes it afterwards.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://api.gandi.net`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone` | Domain | required |
| `token` | Personal access token – Token with the permission "Manage domain name technical configurations". | required, secret |

## Calls

**present**

1. `put-rrset` – `PUT /v5/livedns/domains/{{cred.zone|url}}/records/{{rec.name|url}}/TXT`

**cleanup**

1. `put-remaining` – `PUT /v5/livedns/domains/{{cred.zone|url}}/records/{{rec.name|url}}/TXT` (only if `rec.values`)
2. `delete-rrset` – `DELETE /v5/livedns/domains/{{cred.zone|url}}/records/{{rec.name|url}}/TXT` (only if `!rec.values`)

