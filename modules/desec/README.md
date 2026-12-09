# deSEC

`autocert.desec` · version 0.1.0 · DNS-01 provider · category `ch_dach` · vendor deSEC

Sets the _acme-challenge TXT through the deSEC REST API (desec.io). Several values under one name (wildcard + domain) are written together.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://desec.io`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone` | Domain at deSEC | required |
| `token` | API token – Token from desec.io → Token Management; ideally restricted to this domain. | required, secret |

## Calls

**present**

1. `set-txt` – `PATCH /api/v1/domains/{{cred.zone|url}}/rrsets/`

**cleanup**

1. `remove-txt` – `PATCH /api/v1/domains/{{cred.zone|url}}/rrsets/`

