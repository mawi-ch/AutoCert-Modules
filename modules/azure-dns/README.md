# Azure DNS

`autocert.azure-dns` · version 0.2.0 · DNS-01 provider · category `global` · vendor Microsoft

Sets the _acme-challenge TXT as a record set in Azure DNS (several values together) and removes it afterwards. Sign-in uses an app registration (client credentials) at login.microsoftonline.com.

> **Status: not tested against a real system.** Replaces the DNS driver that was built into AutoCert up to 0.9.x (type `azure`). That driver used a static bearer token, which expires after about an hour; this module signs in with an app registration instead, so migrated providers need tenant ID, client ID and client secret once. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://management.azure.com`; the access token comes from `login.microsoftonline.com` (OAuth2 client credentials).

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `subscription_id` | Subscription ID | required |
| `resource_group` | Resource group | required |
| `zone_name` | DNS zone – Full DNS zone name in the resource group so relative TXT names are set accurately. | required |
| `tenant_id` | Tenant ID | required |
| `client_id` | Client ID of the app registration | required |
| `client_secret` | Client secret – The app needs the role "DNS Zone Contributor" on the zone. | required, secret |

## Calls

**present**

1. `put-txt` – `PUT /subscriptions/{{cred.subscription_id|url}}/resourceGroups/{{cred.resource_group|url}}/providers/Microsoft.Network/dnsZones/{{cred.zone_name|url}}/TXT/{{rec.name|url}}?api-version=2018-05-01`

**cleanup**

1. `put-remaining` – `PUT /subscriptions/{{cred.subscription_id|url}}/resourceGroups/{{cred.resource_group|url}}/providers/Microsoft.Network/dnsZones/{{cred.zone_name|url}}/TXT/{{rec.name|url}}?api-version=2018-05-01` (only if `rec.values`)
2. `delete-txt` – `DELETE /subscriptions/{{cred.subscription_id|url}}/resourceGroups/{{cred.resource_group|url}}/providers/Microsoft.Network/dnsZones/{{cred.zone_name|url}}/TXT/{{rec.name|url}}?api-version=2018-05-01` (only if `!rec.values`)

