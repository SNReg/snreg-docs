# 0019: Notification email

**Status:** Accepted. Builds the optional SMTP that ADR 0007 deferred.

## Context

Notifications were in-app only. Helpdesk agents and requesters don't keep SNReg open all day, so new tickets and replies went unseen.

## Decision

- **What gets mailed:** the in-app notifications, nothing else. Every row in `notifications` is also mailed to its user when `[smtp]` has a host and the user has an email address. The text is the notification's own (it never quotes a comment, TK-3), plus a link to the ticket.
- **How:** a background task every 30 s sends pending rows, oldest first, through lettre over rustls, with the system's trusted CAs so internal relays work. `starttls` is the default. `tls` (implicit) and `none` are available, `none` for a local relay.
- **Exactly once, eventually:** each notification gets `emailed_at` once it's sent or skipped (no address, disabled user, bad address, older than a day). An SMTP error stops the round and the rest wait for the next one, so outages and restarts lose nothing and send nothing twice. Notifications from before the upgrade are marked as already sent.
- **Config is checked at startup:** a host with a bad `from` or an unknown `security` stops the server. The password is redacted in logs and debug output. It's best set through `SNREG_SMTP_PASSWORD`.
- **Air-gapped mode** allows it: mail goes only to the relay the admin configured, which is not an outbound connector.

## Consequences

- There's no per-user opt-out yet. If people ask for one, add a setting on the user.
- Mail is plain text. HTML or digests can come later.
- `quoted_printable` (a lettre dependency) is 0BSD, which is allowed for that crate only in `deny.toml`.
