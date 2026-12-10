# VMware vCenter Server

`autocert.vmware-vcenter` · version 0.2.0 · target system · category `hypervisor` · vendor Broadcom VMware

Replaces the vCenter machine SSL certificate through the vSphere Automation API (certificate-management/vcenter/tls). The vCenter services restart afterwards.

> **Status: not tested against a real system.** Ported from the connector that was built into AutoCert up to 0.9.x (type `vmware_vcenter`); existing configurations are migrated to this module automatically. The requests are covered by mock tests (`module.test.json`). Please report what works and what does not.

Calls go to the address entered in the field `base_url`. The module receives the private key. Note: When switching to a new CA, ensure its root/intermediate CA is already present in vCenter's Trusted Root Store (`/api/vcenter/certificate-management/vcenter/trusted-root-chains`) before replacing the machine SSL certificate.

## Configuration

| Field | Description | Notes |
| :--- | :--- | :--- |
| `base_url` | vCenter address | required |
| `insecure_skip_tls` | Do not verify the TLS certificate – Only while the device has a self-signed certificate. | checkbox, default `false` |

## Credentials (stored encrypted)

| Field | Description | Notes |
| :--- | :--- | :--- |
| `username` | User – SSO account with the CertificateManagement.Administer privilege. | required |
| `password` | Password | required, secret |

## Calls

**deploy**

1. `session` – `POST /api/session` (auth basic)
2. `replace-tls` – `PUT /api/vcenter/certificate-management/vcenter/tls`
3. `logout` – `DELETE /api/session` (may fail)

