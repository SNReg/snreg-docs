# 0015: Lua-only signing keys

**Status:** Accepted. Resolves the open consequence of ADR 0012.

## Context

Every key in `/etc/snreg/trusted_keys/` could sign Bash, which runs as root. Trusting the community script library's key for its Lua detect scripts therefore meant trusting it with root on every device. The signature covers only the script body, not its language, so the server could also send a Lua script signed by any key as Bash. A body written to be valid in both languages would then run as root.

## Decision

A key whose file name ends in `.lua.pub` may sign only Lua. The agent checks this after verifying the signature, using the job's `lang`. A Bash job signed by such a key is refused and reported as `refused`, like an unsigned one. Other key files keep full trust, so existing installs keep working.

## Consequences

- An admin chooses a key's scope by its file name. Nothing is signed into the key or the script, so the agent never has to trust the server about it.
- Lua scripts still run with the sandbox's read access (ADR 0012), so a Lua-only key can still read world-readable files and the short list of root-only files ADR 0012 allows.
