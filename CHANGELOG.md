# Changelog

## 0.2.0

Vendor API fixes, session cleanup, STS support, DE/EN field hints, and expanded mock test coverage across target and DNS modules:

- **Target systems:**
  - `paloalto-panos`: removed invalid `&passphrase=autocert` query parameter when uploading unencrypted PEM private keys.
  - `synology-dsm`: upgraded to `SYNO.API.Auth` v7 with `X-SYNO-TOKEN` CSRF protection, and split `replace` vs `create` so first-time creation omits an empty `&id=` parameter.
  - `netscaler`: added `"bundle": "YES"` on `sslcertkey` create/update so intermediate chains inside `fullchain` PEM are recognized, plus least-privilege hint and filename-length note.
  - `cisco-fmc`: added `revokeaccess` logout step at end of deploy so concurrent API token sessions are released; expanded tests to cover both update and create.
  - `f5-bigip`: added optional `save_config` step (`POST /mgmt/tm/sys/config`) enabled by default and role hint.
  - `opnsense`: added optional `reconfigure` step (`POST /api/trust/settings/reconfigure`) enabled by default so trust changes apply automatically.
  - `pfsense`: removed unsupported `"type": "server"` attribute on certificate create (`POST /api/v2/system/certificate`).
  - `kubernetes-secret`: switched secret update from destructive `PUT` to `PATCH` (`application/strategic-merge-patch+json`) to preserve existing annotations and owner references.
  - `hashicorp-vault`: only send `X-Vault-Namespace` when `cfg.namespace` is set (clean Vault OSS support).
  - `aws-acm` & `route53`: added optional AWS STS `session_token` credential field (used with AutoCert's updated AWS SigV4 engine that signs all `x-amz-*` headers including `X-Amz-Target`).
  - `fortigate`, `fortimail`, `fortipam`, `truenas`, `kemp-loadmaster`, `vmware-nsx`, `vmware-vcenter`, `azure-keyvault`: added missing DE/EN field hints, version/API caveats in READMEs, and expanded `module.test.json` cases.
- **DNS providers:**
  - `netcup`: added `logout` cleanup step in both `present` and `cleanup` to avoid leaking CCP API sessions.
  - `hosttech`: clarified `zone` field label/hint (domain name required rather than numeric ID) and broadened delete `expect_status` to `[200, 204, 404]`.
  - `exoscale`, `godaddy`, `ionos`, `powerdns`, `porkbun`: broadened idempotent `expect_status` handling and added API key/secret hints.
  - `hetzner`, `infoblox`, `azure-dns`, `desec`, `digitalocean`, `gandi`: added DE/EN hints and expanded `module.test.json` cleanup/multi-value test coverage.
- **CI/Release:** enforced DE/EN metadata parity and README version matching in CI; added `trap` cleanup for `MODULE_SIGNING_KEY` and `module-check` before signing in release workflow.

## 0.1.0

First release of the official AutoCert modules. None of them has been tested against a real system yet; each one is covered by mock tests (`module.test.json`). Modules keep a version below 1.0.0 until they have been verified against a real system.

- Ported from the connectors built into AutoCert up to 0.9.x (configurations are migrated automatically): FortiGate, FortiMail, FortiPAM, Citrix NetScaler, Palo Alto PAN-OS, Sophos SFOS, Kemp LoadMaster, F5 BIG-IP, Synology DSM, Proxmox VE, Proxmox Backup Server, VMware vCenter; DNS: Cloudflare, Infomaniak, Hetzner, IONOS, Azure DNS, PowerDNS, netcup.
- Fixes compared with the built-in versions: F5 uploads the files before installing them, Sophos sends certificate and key as files, Kemp sends one PEM file, Synology checks the sign-in and replaces the certificate with the same description, IONOS and netcup delete the TXT record again, Azure DNS and PowerDNS keep several TXT values, FortiGate binds VIPs, PAN-OS commits only the API administrator's changes if wanted, Azure DNS signs in with an app registration instead of a static token.
- New target systems: OPNsense, pfSense (REST API package), Cisco FMC, TrueNAS, VMware NSX, Kubernetes TLS secret, HashiCorp Vault (KV v2), Cloudflare custom certificate, AWS Certificate Manager, Azure Key Vault.
- New DNS providers: Exoscale (replaces the built-in driver; the field `zone_name` must be filled in once), Amazon Route 53, GoDaddy, Gandi LiveDNS, Porkbun, hosttech, Infoblox NIOS (WAPI), deSEC, DigitalOcean.
