# 0017: WireGuard key rotation

**Status:** Accepted. Builds the rotation spec §7 asked for and ADR 0005 deferred.

## Context

A device's WireGuard key is its tunnel identity. It was only ever replaced by re-enrolling. Spec §7 asks for a new key every 90 days, so a key copied off a device stops working on its own.

WireGuard lets an address belong to one peer at a time, so the server can't accept the old and the new key side by side. The switch is a cutover, and a lost message during it must not cut the device off for good.

## Decision

- **When:** the server tracks `devices.wg_key_at`, which enrollment and every rotation set. When an approved device connects with a key older than 90 days, the server sends `RotateKey`. An hourly sweep does the same for devices that stay connected.
- **Agent:** makes a new key and stores it next to the current one (`wg.next.key`, sealed to the TPM when the current key is). Then it sends `NewKey { wg_pubkey }` on the live stream, never queued. A repeated `RotateKey` reuses the pending key.
- **Server:** checks the key (32 bytes, not used by another live device) and sends `KeyAccepted`. After 2 s it moves the peer to the new key, updates the row and records `device.key_rotated` in the audit log and events, all in one transaction. If adding the new peer fails, it restores the old one.
- **Cutover:** on `KeyAccepted` the agent makes the new key current and keeps the old one pending, then brings `snreg0` up again. A pending key is dropped as soon as a stream connects, because that proves the current key works. After 3 failed connects with a key pending, the agent swaps to the other key, and keeps alternating until one connects. Whichever side a lost message or a crash leaves the server on, the device finds its way back.
- Only devices that already passed attestation on this connection can ask for a new key, so a TPM device's rotation is bound to its TPM like the rest of the stream (ADR 0011).

## Consequences

- A rotation costs a few seconds of tunnel downtime for each device every 90 days.
- If someone has copied a device's key, rotating cuts them off. If they rotate first (only possible without a TPM), the real device is cut off and has to re-enroll. That doesn't make a stolen key any worse than it already was.
- The swap is three file renames, not atomic. A crash at the wrong moment leaves the key in `wg.swap.tmp`, and the device has to re-enroll. This is marked in the code.
- Agents older than this change ignore `RotateKey` (they log "bad server message"), and the server asks again on every connect.
