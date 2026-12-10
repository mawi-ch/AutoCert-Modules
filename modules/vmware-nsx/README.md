# VMware NSX Manager

`autocert.vmware-nsx` · version 0.2.0 · target system · category `network` · vendor Broadcom VMware

Imports the certificate into NSX trust management and applies it to the cluster VIP and/or a manager node (NSX 3.2 or later).

> **Status: not tested against a real system.** Written from the vendor's API documentation; the requests are covered by mock tests (`module.test.json`) only. Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | NSX Manager address | required |
| `apply_cluster` | Apply to the cluster VIP | checkbox, default `true` |
| `node_id` | Node ID (optional) – UUID of a manager node if the certificate should also be used for its API. |  |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | User – User with Enterprise Admin or certificate management role. | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `import` – `POST /api/v1/trust-management/certificates?action=import`
2. `apply-cluster` – `POST /api/v1/trust-management/certificates/{{var.id|url}}?action=apply_certificate&service_type=MGMT_CLUSTER` (only if `cfg.apply_cluster`)
3. `apply-node` – `POST /api/v1/trust-management/certificates/{{var.id|url}}?action=apply_certificate&service_type=API&node_id={{cfg.node_id|form}}` (only if `cfg.node_id`)

