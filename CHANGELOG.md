# Changelog

## 0.1.0

First release of the official AutoCert modules. None of them has been tested against a real system yet; each one is covered by mock tests (`module.test.json`). Modules keep a version below 1.0.0 until they have been verified against a real system.

- Ported from the connectors built into AutoCert up to 0.9.x (configurations are migrated automatically): FortiGate, FortiMail, FortiPAM, Citrix NetScaler, Palo Alto PAN-OS, Sophos SFOS, Kemp LoadMaster, F5 BIG-IP, Synology DSM, Proxmox VE, Proxmox Backup Server, VMware vCenter; DNS: Cloudflare, Infomaniak, Hetzner, IONOS, Azure DNS, PowerDNS, netcup.
- Fixes compared with the built-in versions: F5 uploads the files before installing them, Sophos sends certificate and key as files, Kemp sends one PEM file, Synology checks the sign-in and replaces the certificate with the same description, IONOS and netcup delete the TXT record again, Azure DNS and PowerDNS keep several TXT values, FortiGate binds VIPs, PAN-OS commits only the API administrator's changes if wanted, Azure DNS signs in with an app registration instead of a static token.
- New target systems: OPNsense, pfSense (REST API package), Cisco FMC, TrueNAS, VMware NSX, Kubernetes TLS secret, HashiCorp Vault (KV v2), Cloudflare custom certificate, AWS Certificate Manager, Azure Key Vault.
- New DNS providers: Exoscale (replaces the built-in driver; the field `zone_name` must be filled in once), Amazon Route 53, GoDaddy, Gandi LiveDNS, Porkbun, hosttech, Infoblox NIOS (WAPI), deSEC, DigitalOcean.
