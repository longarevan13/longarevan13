# Evan Longar

Associate SysAdmin in the St. Louis area. I keep a manufacturer's Windows, network and security stack running by day (Active Directory, Hyper-V, Fortinet, Ubiquiti, Wazuh, CMMC Level 2) and run a three-node Proxmox lab and a small IT business, Lit Little Laboratories, the rest of the time.

## What I build

- **[homelab](https://github.com/longarevan13/homelab)**: how my lab is designed and run. Four tiers with one naming scheme, Proxmox Backup Server with tested restores and off-site copies, admin interfaces kept off the internet, a written change process, and AI-assisted operations with guardrails.
- **[two-person-deploy-gate](https://github.com/longarevan13/two-person-deploy-gate)**: a Bash release gate that enforces "a second person approves every production deploy" on the server itself, for GitHub plans without protected environments. Checksums, health checks, automatic rollback, 27-check test suite.
- **proxmox-mcp** (private): a Node.js MCP server with about 90 tools that lets an AI assistant inspect and operate the lab (Proxmox, Docker, TrueNAS, Pi-hole, Home Assistant, backups, GitHub) behind a client allow-list.

## Toolbox

Proxmox VE, TrueNAS / ZFS, Proxmox Backup Server, Docker Compose, Linux (Debian, Ubuntu, Fedora), Windows Server and Hyper-V, Active Directory and PKI, Pi-hole, Nginx, Cloudflare, Tailscale, Prometheus, Grafana, Alertmanager, Wazuh, Bash, PowerShell, Node.js, Python, PocketBase, Git.

## How I work

Explain the change, back it up, test it in dev, verify it with evidence, and write down how to undo it.

[litlittlelab.com](https://litlittlelab.com)
