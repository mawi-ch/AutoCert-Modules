# hosttech DNS

`autocert.hosttech` · version 0.2.0 · DNS-01 provider · category `ch_dach` · vendor hosttech

Creates the _acme-challenge TXT through the hosttech DNS API and deletes it afterwards by record ID. Data in Switzerland.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://api.ns1.hosttech.eu`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone` | Zone (domain) – Enter the domain name (not a numeric zone ID) so relative TXT names are calculated accurately. | required |
| `token` | API token – Create it in the hosttech customer center under DNS editor → API. | required, secret |

## Calls

**present**

1. `create-txt` – `POST /api/user/v1/zones/{{cred.zone|url}}/records`

**cleanup**

1. `delete-txt` – `DELETE /api/user/v1/zones/{{cred.zone|url}}/records/{{var.id|url}}`

