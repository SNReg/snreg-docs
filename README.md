# snreg-docs

The SNReg documentation site (VitePress): admin and user guides, the self-hosting guide, and the architecture decision records (ADRs).

SNReg is a self-hosted IT operations platform for Linux fleets: identity, device management, assets and ticketing on one data model, shipped as one Rust server binary plus PostgreSQL. It runs fully air-gapped, and targets 50 to 2,000 endpoints on a single server.

## Contents

| Path | For |
|---|---|
| `self-hosting/` | Installing and running the server, configuration, enrolling devices, device login, zero-touch ISOs |
| `admin/` | Admins: users and groups, devices and policies, scripts, assets, tickets, customization |
| `user/` | Everyone else: signing in, the portal, your tickets |
| `adr/` | Why things are the way they are. Append-only: a new ADR supersedes an old one, it never rewrites it |

## Repositories

| Repo | What it is |
|---|---|
| [snreg-server](https://github.com/SNReg/snreg-server) | The server binary: REST API, embedded web UI, WireGuard hub, agent API, background tasks |
| [snreg-agent](https://github.com/SNReg/snreg-agent) | On each device: the daemon, PAM and NSS modules, policies, Lua sandbox, kernel module |
| [snreg-core](https://github.com/SNReg/snreg-core) | Shared Rust crates: types, IDs, API DTOs, agent protocol, TPM structures |
| [snreg-web](https://github.com/SNReg/snreg-web) | The web console and self-service portal |
| [snreg-mobile](https://github.com/SNReg/snreg-mobile) | Phone app: scanning, audits, tickets |
| [snreg-cli](https://github.com/SNReg/snreg-cli) | `snreg`, the admin command line |
| [snreg-deploy](https://github.com/SNReg/snreg-deploy) | Compose, systemd, Helm, Ansible, Terraform, the zero-touch ISO builder |
| [snreg-scripts](https://github.com/SNReg/snreg-scripts) | Lua detection and Bash remediation scripts |
| [snreg-brand](https://github.com/SNReg/snreg-brand) | Logo, palette, design tokens |
| [snreg-docs](https://github.com/SNReg/snreg-docs) | This site |

## Development

```sh
npm ci
npm run dev       # local preview with live reload
npm run build     # static site into .vitepress/dist; CI runs this on every PR
```

Docs describe what has shipped, not plans. Every change that users can see updates the matching page here in the same release.

## License

Not decided yet.
