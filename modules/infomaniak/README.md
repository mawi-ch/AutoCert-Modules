# Infomaniak DNS

`autocert.infomaniak` · version 1.0.0 · DNS-01 provider · category `ch_dach` · vendor Infomaniak

Creates the _acme-challenge TXT through the Infomaniak API (v2) and deletes it afterwards by record ID. Data in Switzerland.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `infomaniak`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://api.infomaniak.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone_name` | Zone (domain) | required |
| `api_token` | API token – Token with the scope domain:read, dns:write. | required, secret |

## Calls

**present**

1. `create-txt` – `POST /2/zones/{{cred.zone_name|url}}/records`

**cleanup**

1. `delete-txt` – `DELETE /2/zones/{{cred.zone_name|url}}/records/{{var.id|url}}`

