# 0014: Agent login and home directory hardening

**Status:** Accepted.

## Context

A security review of the agent's login path (offline cache, `/agent/v1/auth` handling, first-login home directories) and of the kernel module found three problems in the agent. It found none in the kernel module.

- **Home directories.** agentd created the user's `home` path as root (with parents) and chowned it to the user. `home` is free text set by an admin. A home of `/etc/systemd/system/sshd.service.d` gave the user a drop-in directory they owned, which means root on every device they can log in to.
- **Offline guessing.** Offline login had no attempt limit. While the server was unreachable, any local user could run `su alice` in a loop against the cached hash. The server's lockout never sees those attempts.
- **4xx meant offline.** agentd treated any non-2xx answer from `/agent/v1/auth` as "server unreachable" and fell back to the cache. A server that refused the device (pending, retired) still let cached passwords in.

## Decisions

1. **Homes only directly inside a home root.** agentd creates a home only when its parent is one of `home_roots` in `/etc/snreg/agent.toml` (default `["/home"]`). Otherwise no home is created and the PAM session step fails. It is `optional` in the recommended stack, so the login still goes through, without a home. Existing directories are never touched, as before.
2. **10 wrong offline attempts in a row turn offline login off for that user** until their next successful online login. A successful offline login resets the count.
3. **Only silence and 5xx mean offline.** A 4xx from `/agent/v1/auth` is a refusal.
4. Bash job scripts are written to `/run/snreg/jobs`, now 0700, so local users can't read script bodies.

## Consequences

- Sites that keep homes elsewhere (`/export/home`, `/var/home`) must list that directory in `home_roots`.
- A user who mistypes their password 10 times while offline can't log in offline until they're back online.
- The kernel module needs no change: `/dev/snreg` is root-only 0600 and also needs `CAP_SYS_ADMIN`, and all copies to and from user space are bounded.
