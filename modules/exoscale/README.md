# Exoscale DNS

`autocert.exoscale` · version 0.1.0 · DNS-01 provider · category `ch_dach` · vendor Exoscale

Creates the _acme-challenge TXT through the Exoscale API v2 (Zurich data center) and deletes it afterwards by record ID. Requests are signed with EXO2-HMAC-SHA256.

> **Status: not tested against a real system.** Replaces the Exoscale driver that was built into AutoCert up to 0.9.x (type `exoscale`); existing configurations are migrated to this module, but the new required field `zone_name` has to be filled in once. The built-in driver sent the full name and the wrong value field, so it is unlikely to have worked. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://api-ch-dk-2.exoscale.com`. DNS is a global Exoscale service, so the zone of the endpoint does not matter.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `domain_id` | DNS domain ID (UUID) – In the Exoscale portal under DNS for the domain. | required |
| `zone_name` | Zone (domain) – So the name is set relative to the zone. | required |
| `api_key` | API key | required |
| `api_secret` | API secret – IAM key with a role that allows only the dns service. | required, secret |

## Calls

**present**

1. `create-txt` – `POST /v2/dns-domain/{{cred.domain_id|url}}/record`

**cleanup**

1. `delete-txt` – `DELETE /v2/dns-domain/{{cred.domain_id|url}}/record/{{var.id|url}}`
