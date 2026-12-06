# 0011: TPM-bound device identity

**Status:** Accepted

## Context

The `hwid` (`sha256(product_uuid | board_serial | machine_id)`) decides which device an enrollment belongs to. None of those values is secret. Anyone with root on a device, or on the hypervisor under it, can read them. Together with any enrollment token (and the zero-touch ISO carries an auto-approve one), they could enroll another machine as that device. The server swapped in the new tunnel key at once and kept the device approved, so the real machine was cut off and the copy took over its policies and allowed users. A reinstall also changes `machine_id`, so a reinstalled machine came back as a second device.

## Decisions

1. **The device identity is a TPM 2.0 key.** It is an ECDSA P-256 signing key, created as a *primary* key in the endorsement hierarchy from a fixed template. The TPM derives the same key from its endorsement seed every time: after a disk wipe, an OS reinstall, even `TPM2_Clear`. The private half never leaves the chip, and no other TPM can derive it.
2. **Enrollment proves it.** The agent signs `snreg-enroll-v1\n<wg_pubkey>\n<unix time>` with the TPM. The server checks the signature (and that the time is within 10 minutes) and pins the public key on the device (`devices.tpm_pubkey`, unique among live devices).
3. **Matching a device.** The TPM key comes first, then the hwid. A reinstalled machine with the same TPM is the same device, keeps its ID, address, asset and approval, and its hwid is updated.
4. **Re-enrollment rules.**
   - TPM on file, same TPM proven: keeps its status. This is the zero-touch reinstall path.
   - TPM on file, a different TPM or none: refused with `409 tpm_mismatch`, audited as `device.enroll_failed`. The tunnel key isn't touched. To move a device to new hardware, retire it and enroll again.
   - No TPM on file: goes back to `pending`, even with an auto-approve token, because hardware IDs alone prove nothing. A TPM key proven at this point is pinned once an admin approves.
5. **Attestation on every connect.** When the agent opens the stream, the server sends `Attest {nonce}`. The agent signs `snreg-attest-v1\n<wg_pubkey>\n<nonce>` with the TPM. Nothing else goes down the stream until the answer checks out. A wrong answer sets the device to `pending` and is audited as `device.attestation_failed`. No answer within 30 s only closes the stream, because it may be the network.
6. **The WireGuard key is sealed to the TPM.** A second primary key (HMAC, same hierarchy) gives a secret that only this TPM produces. `wg.key.sealed` is AES-256-GCM under that secret. A copy of the disk can't bring up the tunnel.
7. **No tpm2-tss.** The agent sends the four commands it needs (CreatePrimary, Sign, HMAC, FlushContext) straight to `/dev/tpmrm0`. That means no C library, nothing extra to package, and the same binary on all five distros. Tests run against `swtpm`.
8. **Devices without a TPM still enroll**, and so does a TPM that refuses us (for example, endorsement auth set). Their re-enrollments need approval (decision 4). The device page shows which kind each device is.

## Consequences

- The TPM key is trusted on first use. The server doesn't check the TPM vendor's endorsement certificate yet, so it can't tell a real TPM from a software key on the *first* enrollment. That doesn't weaken decision 4, because a takeover needs the key pinned earlier. But a "require a TPM" token setting would be meaningless until the EK chain is verified (credential activation against the vendor CAs). That's the next step.
- Whoever controls a virtual TPM's state (the hypervisor) can clone it along with the VM. For VMs, the trust boundary is the hypervisor.
- Root on a running device can still ask the TPM to sign, or read the tunnel key from the kernel. That is control of the device itself, which this doesn't try to prevent.
- Replacing the motherboard (and with it the TPM) means retiring the device and enrolling it again.
- Devices enrolled before this change have no TPM key. Their next re-enrollment goes to `pending`, and approving it pins the key.
