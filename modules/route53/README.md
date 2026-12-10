# Amazon Route 53

`autocert.route53` · version 0.2.0 · DNS-01 provider · category `global` · vendor Amazon Web Services

Sets the _acme-challenge TXT by UPSERT in a Route 53 hosted zone (several values together) and removes it afterwards. Signed with AWS Signature V4.

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to `https://route53.amazonaws.com`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `zone_id` | Hosted zone ID – Only the ID without the /hostedzone/ prefix. | required |
| `access_key_id` | Access key ID | required |
| `secret_access_key` | Secret access key – IAM user with route53:ChangeResourceRecordSets on this hosted zone. | required, secret |
| `session_token` | Session token (optional, STS) – Only required for temporary AWS STS credentials. | secret |

## Calls

**present**

1. `upsert-txt` – `POST /2013-04-01/hostedzone/{{cred.zone_id|url}}/rrset/`

**cleanup**

1. `upsert-remaining` – `POST /2013-04-01/hostedzone/{{cred.zone_id|url}}/rrset/` (only if `rec.values`)
2. `delete-txt` – `POST /2013-04-01/hostedzone/{{cred.zone_id|url}}/rrset/` (only if `!rec.values`)

