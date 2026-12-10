# IONOS DNS

`autocert.ionos` · version 0.2.0 · DNS-01 provider · category `ch_dach` · vendor IONOS

Creates the _acme-challenge TXT through the IONOS hosting DNS API and deletes it again afterwards.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `ionos`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://api.hosting.ionos.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone_id` | Zone ID – From GET /dns/v1/zones. | required |
| `api_key` | API key (prefix.secret) – Generate the key in the IONOS Developer Portal; passed in prefix.secret format. | required, secret |

## Calls

**present**

1. `create-txt` – `POST /dns/v1/zones/{{cred.zone_id|url}}/records`

**cleanup**

1. `delete-txt` – `DELETE /dns/v1/zones/{{cred.zone_id|url}}/records/{{var.id|url}}`

