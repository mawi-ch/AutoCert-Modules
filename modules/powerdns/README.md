# PowerDNS (Authoritative API)

`autocert.powerdns` · version 0.2.0 · DNS-01 provider · category `global` · vendor PowerDNS

Sets the _acme-challenge TXT as an RRset through the PowerDNS HTTP API (several values together) and removes it afterwards. The API must be reachable over HTTPS (e.g. behind a reverse proxy).

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (types `powerdns` and `infoblox`); existing configurations are migrated to this module automatically. Unlike the old driver it only talks HTTPS: put a reverse proxy in front of the PowerDNS API if it listens on plain HTTP. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | API address (HTTPS) | required |
| `zone` | Zone (without trailing dot) | required |
| `server_id` | Server ID | default `localhost` |
| `api_key` | API key – Static PowerDNS API key (pdns.conf: api-key). | required, secret |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the API has a self-signed certificate. | checkbox, default `false` |

## Calls

**present**

1. `replace-rrset` – `PATCH /api/v1/servers/{{cred.server_id|url}}/zones/{{cred.zone|url}}.`

**cleanup**

1. `replace-remaining` – `PATCH /api/v1/servers/{{cred.server_id|url}}/zones/{{cred.zone|url}}.` (only if `rec.values`)
2. `delete-rrset` – `PATCH /api/v1/servers/{{cred.server_id|url}}/zones/{{cred.zone|url}}.` (only if `!rec.values`)

