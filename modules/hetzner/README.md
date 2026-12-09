# Hetzner DNS

`autocert.hetzner` · version 0.1.0 · DNS-01 provider · category `ch_dach` · vendor Hetzner

Creates the _acme-challenge TXT through the Hetzner DNS API (dns.hetzner.com) and deletes it afterwards by record ID.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `hetzner`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://dns.hetzner.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone_id` | Zone ID | required |
| `zone_name` | Zone (domain) – So the name is set relative to the zone. |  |
| `api_token` | API token | required, secret |

## Calls

**present**

1. `create-txt` – `POST /api/v1/records`

**cleanup**

1. `delete-txt` – `DELETE /api/v1/records/{{var.id|url}}`

