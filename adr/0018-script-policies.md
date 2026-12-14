# 0018: Script policies

**Status:** Accepted. Builds the `script` policy kind from spec §6.2, which ADR 0005 deferred.

## Context

Jobs run a signed script once, when an admin asks. Many checks need to run all the time instead: NTP synced, firewall on, SSH root login off. When one fails, the device should fix itself.

## Decision

- **Shape:** `{ detect_script_id, remediate_script_id?, interval_minutes }`. The interval defaults to 60 and must be 5 to 10080 minutes (a week). The server sends the device both scripts signed, as `ScriptCheck`.
- **Detect must be Lua**, with purpose `detect`. It runs unattended on every device in scope, so it runs only in the sandbox (ADR 0012). The fix must have purpose `remediate` and may be Bash, which runs as root through `systemd-run`, as a job does.
- **On the device:** a scheduler runs each check when the policy arrives or changes, then every interval. A pass means the device complies. A failure with a fix runs the fix, then detects again, and the device complies only if the second detect passes. The report carries the script's message (`remediated: …`, `still failing after remediation: …`).
- **Trust is the same as for jobs:** every run checks the signature against `/etc/snreg/trusted_keys/`, and `*.lua.pub` keys can't sign Bash (DM-7, ADR 0015). A script that fails the check is refused on the timer too.

## Consequences

- The detect and fix run in turn on one scheduler task, so one slow script delays the others (each has a 300 s limit). If this matters, run them in parallel.
- Because scripts are re-signed per version, editing a script means creating a new version and pointing the policy at it. A policy never runs a body the admin didn't pick.
