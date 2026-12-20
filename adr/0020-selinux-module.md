# 0020: SELinux module for the agent's sockets

**Status:** Accepted.

## Context

`snreg-agentd` has no SELinux policy of its own, so on Fedora and RHEL it runs as `unconfined_service_t`. Its two sockets, `/run/snreg/agent.sock` (NSS) and `/run/snreg/pam.sock` (PAM), were plain `var_run_t` sockets owned by an unconfined process. Confined services were denied them:

- **NSS:** `auditd`, `crond`, `systemd-userdbd`, `sshd-session` and other confined services couldn't resolve SNReg users and groups.
- **PAM:** `sshd-session` couldn't check an SNReg user's password. Fedora 44's original policy ran that domain in permissive mode, so SSH logins still worked. `selinux-policy` 44.13 enforces it, and on an updated Fedora 44, SSH logins for SNReg users failed.

A broad rule such as "confined NSS clients may connect to unconfined services" would have fixed it. It would also have opened every unconfined service's sockets, abstract ones included, to those clients.

## Decision

- The `.rpm` ships a CIL module, `snreg.cil`, and loads it with `semodule -i` in `%post`, before agentd restarts. CIL is compiled on the device, so one file works on every supported policy version. Removing the package removes the module.
- Each socket gets two labels of its own: a file label (`snreg_nss_sock_t`, `snreg_pam_sock_t`, set by a named type transition and a file context), and a label on the listening socket (`snreg_nss_t`, `snreg_pam_t`). agentd sets the listening-socket label with `sockcreate`, from a short-lived thread, so it can't leak onto the daemon's other sockets. Without SELinux, or without the module, the label write fails and agentd binds as before.
- Only those labels are opened up:
  - NSS: every `nsswitch_domain` (the domains already allowed to use sssd).
  - PAM: `login_pgm` (sshd, sshd-session, login, display managers), `crond_t`, and `init_t` (the PAM session of a user's `user@` manager). What each caller may ask is still decided by agentd (ADR 0016).
- Callers that could use the sockets before keep exactly that access. The socket labels join `domain`, because unconfined callers may connect to any domain's socket. The file labels join `pidfile`. Neither label is ever a process.

## Found along the way

`pam_sm_setcred` returned `PAM_IGNORE`. The auth line is `[success=done user_unknown=ignore default=die]`, so `pam_setcred` died for every user, local ones too. sshd tolerates that, but cron doesn't, so no cron job ran on a device with the agent, on any distro. setcred now returns `PAM_USER_UNKNOWN`, which steps aside. It never granted anything and still doesn't.

## Consequences

- The VM harness upgrades `selinux-policy` on Fedora before testing, so enforcing changes like 44.13's show up. It checks the socket labels, a lookup through the confined `systemd-userdbd`, that no AVC denial mentions agentd's sockets, and a cron job for an SNReg user on both distros.
- agentd still runs unconfined. A confined domain for it would be a much larger policy, and every agent feature would need testing under it.
