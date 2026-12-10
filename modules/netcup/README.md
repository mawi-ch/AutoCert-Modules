# netcup DNS (CCP API)

`autocert.netcup` · version 0.2.0 · DNS-01 provider · category `ch_dach` · vendor netcup

Sets the _acme-challenge TXT through the netcup CCP DNS API and deletes it afterwards by record ID. Note: netcup sometimes takes several minutes to publish changes.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `netcup`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to `https://ccp.netcup.net`.

## Fields (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `customer_number` | Customer number | required |
| `api_key` | API key | required |
| `api_password` | API password | required, secret |
| `zone_name` | Domain | required |

## Calls

**present**

1. `login` – `POST /run/webservice/servers/endpoint.php?JSON`
2. `add-txt` – `POST /run/webservice/servers/endpoint.php?JSON`
3. `logout` – `POST /run/webservice/servers/endpoint.php?JSON` (may fail)

**cleanup**

1. `login` – `POST /run/webservice/servers/endpoint.php?JSON`
2. `find-txt` – `POST /run/webservice/servers/endpoint.php?JSON`
3. `delete-txt` – `POST /run/webservice/servers/endpoint.php?JSON`
4. `logout` – `POST /run/webservice/servers/endpoint.php?JSON` (may fail)

