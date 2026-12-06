# 0012: Lua sandbox hardening

**Status:** Accepted. Supersedes decision 9 of ADR 0005.

## Context

A security review of the Lua sandbox (spec §6.2, §7) found two escapes from ADR 0005's host API:

- `snreg.exec` checked only the first argument. `rpm -q --pipe 'sh …'`, `ip -j netns exec … sh` and `ip link set … down` ran as root. `systemctl status -H user@host` opened SSH to another machine.
- `snreg.read_file` used a deny list under `/etc/`, which missed secrets it didn't name: WireGuard and NetworkManager configs, Kerberos keytabs, TLS keys outside `/etc/ssl/private`. It also checked the resolved path, then opened the file, which races with a symlink swap.

## Decisions

1. **Every `exec` argument is checked.** Each binary has a fixed verb list, an option list and, where it makes sense, plain operands: names and paths that never start with `-`. `ip` accepts only `ip [-j|-o|-4|-6|-br|-d] addr|link|route [show|list] [dev NAME]`.
2. **`read_file` reads only world-readable files**, plus a short list of root-only files that detect scripts need and that hold no secrets (`/etc/ssh/sshd_config`, `/etc/ssh/sshd_config.d/`). The prefix allow list and the deny list stay.
3. **Check what was opened.** The file is opened first, then its real path comes from `/proc/self/fd` and its mode from `fstat`. Directories are refused.

## Consequences

- A detect script that needs another root-only file needs an entry on that list, and a review that the file holds no secrets.
- Trusting a signing key still means trusting it with Bash as root. The sandbox only limits what Lua scripts can do. A key that should sign only Lua (for example the community library's) can't be restricted that way yet.
