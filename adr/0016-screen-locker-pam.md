# 0016: Screen lockers can check the user's own password

**Status:** Accepted. Closes the screen-locker gap found in the ADR 0014 audit.

## Context

`pam.sock` was root-only (0600). Login, sshd and sudo run PAM as root, but screen lockers (GNOME, KDE, swaylock, xscreensaver) run it as the locked user. They couldn't reach the agent, so `pam_snreg` failed closed and SNReg users couldn't unlock their screen.

## Decision

`pam.sock` is 0666, and the agent reads the caller's uid with `SO_PEERCRED`, which the caller can't forge. This is the same rule as `unix_chkpwd`:

- Root may send any request.
- Any other caller may only look up, authenticate or check the account of the SNReg user with its own uid. A request about another user is denied. A caller that isn't an SNReg user gets "unknown", so `pam_unix` handles its local account.
- Non-root callers can never open a session (that creates home directories as root).
- Non-root password checks run one at a time, and a wrong password waits 2 s before the answer.

## Consequences

- A process running as a user can guess that user's password at most once every 2 s. Server lockout (per account) and the offline limit of 10 failures (ADR 0014) still apply. A wrong guess from a malware process can lock the user's own account. It can't lock anyone else's.
- The single lock is global: if many users on one device unlock at once, they queue. Make it per uid if that ever matters.
- A request that waits in the queue past the 10 s PAM timeout fails closed: the user tries again.
