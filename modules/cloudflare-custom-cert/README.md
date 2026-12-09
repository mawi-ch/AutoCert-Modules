# Cloudflare custom certificate

`autocert.cloudflare-custom-cert` · version 0.1.0 · target system · category `cloud` · vendor Cloudflare

Uploads the certificate as a custom edge certificate (custom SSL) of a Cloudflare zone. With a certificate ID the existing one is replaced, otherwise a new one is created.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://api.cloudflare.com`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone_id` | Zone ID | required |
| `custom_certificate_id` | ID of the existing custom certificate – Empty the first time; then enter the ID from the Cloudflare dashboard so it is renewed instead of created again. |  |
| `bundle_method` | Bundle method – force: chain as supplied; ubiquitous or optimal: Cloudflare builds the chain. | default `force` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `api_token` | API token – Token with the permission Zone → SSL and Certificates → Edit. | required, secret |

## Calls

**deploy**

1. `replace` – `PATCH /client/v4/zones/{{cfg.zone_id|url}}/custom_certificates/{{cfg.custom_certificate_id|url}}` (only if `cfg.custom_certificate_id`)
2. `create` – `POST /client/v4/zones/{{cfg.zone_id|url}}/custom_certificates` (only if `!cfg.custom_certificate_id`)

