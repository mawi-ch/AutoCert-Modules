# Hetzner DNS

`autocert.hetzner` · version 0.2.0 · DNS-01 provider · category `ch_dach` · vendor Hetzner

Creates the _acme-challenge TXT through the Hetzner DNS API (dns.hetzner.com) and deletes it afterwards by record ID.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `hetzner`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://dns.hetzner.com`. Note: This module targets the classic Hetzner DNS Console API (`dns.hetzner.com`); zones migrated to the newer Hetzner Cloud DNS Console use a different endpoint.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone_id` | Zone ID | required |
| `zone_name` | Zone (domain) – Set this so the record name is relative to the zone (otherwise Hetzner appends the domain twice). |  |
| `api_token` | API token – DNS API token from dns.hetzner.com (Auth-API-Token). | required, secret |

## Calls

**present**

1. `create-txt` – `POST /api/v1/records`

**cleanup**

1. `delete-txt` – `DELETE /api/v1/records/{{var.id|url}}`

