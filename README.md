# Evan Longar

Associate SysAdmin in the St. Louis area. I keep a manufacturer's Windows, network and security stack running by day (Active Directory, Hyper-V, Fortinet, Ubiquiti, Wazuh, CMMC Level 2) and run a three-node Proxmox lab and a small IT business, Lit Little Laboratories, the rest of the time.

## What I build

- **[proxmox-homelab-portfolio](https://github.com/longarevan13/proxmox-homelab-portfolio)**: how my lab is designed and run. Four tiers with one naming scheme, encrypted Proxmox Backup Server with an off-site cloud copy and a full-destruction recovery plan, a self-hosted password vault defended in depth, admin interfaces kept off the internet, a written change process, and AI-assisted operations with guardrails.
- **[two-person-deploy-gate](https://github.com/longarevan13/two-person-deploy-gate)**: a Bash release gate that enforces "a second person approves every production deploy" on the server itself, for GitHub plans without protected environments. Checksums, health checks, automatic rollback, 27-check test suite.
- **proxmox-mcp** (private): a Node.js MCP server with about 90 tools that lets an AI assistant inspect and operate the lab (Proxmox, Docker, TrueNAS, Pi-hole, Home Assistant, backups, GitHub) behind a client allow-list.

## Recent work

- **Dec 2026:** client-side encrypted backups with a weekly off-site copy to object storage, restores tested from the cloud, and a written disaster recovery runbook.
- **Dec 2026:** self-hosted Vaultwarden behind Cloudflare, an origin lock and a host firewall, replacing a commercial password manager.
- **Nov 2026:** Proxmox Backup Server as the single backup system; a security audit of the lab with ranked findings and fixes; app source moved into git with CI and PR gates for human and AI contributors.

## Toolbox

Proxmox VE, Proxmox Backup Server, TrueNAS / ZFS, Docker Compose, Linux (Debian, Ubuntu, Fedora), Windows Server and Hyper-V, Active Directory and PKI, Pi-hole, Nginx, Cloudflare, Tailscale, Backblaze B2, Vaultwarden, Prometheus, Grafana, Alertmanager, Wazuh, Bash, PowerShell, Node.js, Python, PocketBase, GitHub Actions, Git.

## How I work

Explain the change, back it up, test it in dev, verify it with evidence, and write down how to undo it.

[litlittlelab.com](https://litlittlelab.com)
