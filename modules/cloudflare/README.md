# Cloudflare DNS

`autocert.cloudflare` · version 0.1.0 · DNS-01 provider · category `global` · vendor Cloudflare

Creates the _acme-challenge TXT through the Cloudflare API (v4) and deletes it afterwards by record ID.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `cloudflare`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://api.cloudflare.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone_id` | Zone ID – In the domain's dashboard on the right under API. | required |
| `api_token` | API token – Token with Zone → DNS → Edit, restricted to this zone. | required, secret |

## Calls

**present**

1. `create-txt` – `POST /client/v4/zones/{{cred.zone_id|url}}/dns_records`

**cleanup**

1. `delete-txt` – `DELETE /client/v4/zones/{{cred.zone_id|url}}/dns_records/{{var.id|url}}`

