# AutoCert Modules

Official extension modules for [AutoCert](https://github.com/mawi-ch/AutoCert): target systems that receive certificates and DNS providers for ACME DNS-01. They are kept apart from AutoCert, so they can be fixed and extended without a new AutoCert release.

> **Not tested against real systems.** Every module is covered by mock tests (`module.test.json`), but none has been verified against a real device or service yet. Try each module in a test environment first, and please report what works and what does not. Untested modules keep a version below 1.0.0; a module gets 1.0.0 once it has been verified against a real system.

## How AutoCert uses them

- Every release publishes one signed ZIP per module (`<id>.zip`) and `catalog.json`. AutoCert shows the catalog under **Extension modules → Catalog**; a superadmin installs a module and approves it there.
- The modules are signed with the official AutoCert key, which is built into AutoCert. A superadmin still has to approve each module before it runs.
- AutoCert ships the release it was built with, so it also works without internet access. Configurations of the connectors that were built into AutoCert up to 0.9.x are migrated to these modules automatically.

## Modules

**Target systems**

| Module | Category |
| :--- | :--- |
| [Fortinet FortiGate](modules/fortigate) · [FortiMail](modules/fortimail) · [FortiPAM](modules/fortipam) | firewall |
| [Palo Alto Networks PAN-OS](modules/paloalto-panos) · [Sophos Firewall](modules/sophos-sfos) · [OPNsense](modules/opnsense) · [pfSense](modules/pfsense) · [Cisco FMC](modules/cisco-fmc) | firewall |
| [Citrix NetScaler](modules/netscaler) · [F5 BIG-IP](modules/f5-bigip) · [Kemp LoadMaster](modules/kemp-loadmaster) | loadbalancer |
| [VMware NSX](modules/vmware-nsx) | network |
| [VMware vCenter](modules/vmware-vcenter) · [Proxmox VE](modules/proxmox-ve) | hypervisor |
| [Synology DSM](modules/synology-dsm) · [TrueNAS](modules/truenas) · [Proxmox Backup Server](modules/proxmox-pbs) | storage |
| [Azure Key Vault](modules/azure-keyvault) · [AWS Certificate Manager](modules/aws-acm) · [Cloudflare custom certificate](modules/cloudflare-custom-cert) | cloud |
| [Kubernetes TLS secret](modules/kubernetes-secret) · [HashiCorp Vault](modules/hashicorp-vault) | devops |

**DNS providers**

| Module | Region |
| :--- | :--- |
| [Cloudflare](modules/cloudflare) · [Amazon Route 53](modules/route53) · [Azure DNS](modules/azure-dns) · [Gandi](modules/gandi) · [GoDaddy](modules/godaddy) · [Porkbun](modules/porkbun) · [DigitalOcean](modules/digitalocean) · [PowerDNS](modules/powerdns) · [Infoblox](modules/infoblox) | global |
| [Infomaniak](modules/infomaniak) · [hosttech](modules/hosttech) · [Exoscale](modules/exoscale) · [Hetzner](modules/hetzner) · [IONOS](modules/ionos) · [netcup](modules/netcup) · [deSEC](modules/desec) | CH/DACH |

Built into AutoCert, not modules (they need more than HTTPS calls): SSH (NGINX, Apache, HAProxy), WinRM, the Windows agent (DC, Exchange, NPS, RDS, IIS), the signed webhook, RFC 2136 and Windows DNS through the agent.

## What a module is

A folder with three files:

- `module.json`: form fields plus a fixed sequence of HTTPS calls to one host. Modules contain no code. The schema is described in AutoCert's manual, chapter "Extension modules".
- `module.test.json`: test cases that run an action against a mock server and compare every request.
- `README.md`: what the module does, its fields and calls.

Rules that matter when you write one:

- Every value is inserted through a placeholder with an explicit filter, e.g. `{{cred.api_token|raw}}` in a header or `{{cert.fullchain|json}}` in a JSON body.
- A literal `}}` is not allowed outside placeholders: write `} }` in JSON bodies.
- Reuse the field names of the system's own terminology; changing a field name later breaks saved configurations.

## Local checks

Build `autocert-cli` from the AutoCert repository, then:

```bash
autocert-cli module-check modules/<name>/module.json   # same rules as the server, lists the calls
autocert-cli module-test modules/<name>                # runs module.test.json against a mock server
autocert-cli module-pack modules/<name> dist           # writes dist/<id>.zip
autocert-cli module-catalog dist                       # writes dist/catalog.json
```

## Releases

Pushing a tag `vX.Y.Z` runs `.github/workflows/release.yml`: it tests and signs every module with the secret `MODULE_SIGNING_KEY` and publishes the ZIPs and `catalog.json`. Raise the module's `version` whenever you change its `module.json`. AutoCert offers an update when the catalog version is higher than the installed one.

While the AutoCert repository is private, the workflows need the secret `AUTOCERT_REPO_TOKEN` (fine-grained token with read access to the contents of `mawi-ch/AutoCert`) to build `autocert-cli`.

## License

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Product and company names belong to their owners and only describe compatibility.
