# 0013: Proving a TPM is genuine

**Status:** Accepted. Extends ADR 0011.

## Context

ADR 0011 pins a device's TPM-bound identity key on first use. The server couldn't tell a real TPM from a software key at that first enrollment, so a "devices must have a TPM" rule would have meant nothing.

## Decisions

1. **The manufacturer's endorsement key certificate is the root of trust.** Every TPM ships with an endorsement key (EK) and a certificate for it from its manufacturer, stored in NV. The agent reads the RSA EK certificate (NV index `0x01C00002`).
2. **Credential activation proves the identity key is in that TPM.**
   - `POST /api/v1/enroll/ek-challenge` takes a token, the identity key and the EK certificate. The server checks the certificate, then runs TPM2_MakeCredential in software: it encrypts a credential to the EK, for the identity key's TPM *name*. The name is the hash of its public area, including `fixedTPM`.
   - Only a TPM holding that EK's private key *and* an object with that name can decrypt it, with TPM2_ActivateCredential.
   - The agent sends the credential back in `/api/v1/enroll`.
3. **No server state between the two calls.** The credential is `HMAC(key derived from the master key, identity key ‖ SHA-256(EK cert) ‖ time)`, valid for 10 minutes.
4. **Trust anchors.**
   - Every certificate in `tpm.ca_dir` is trusted, roots and intermediates alike. The default is `/usr/share/snreg/tpm-ca`.
   - The packages and the container image ship Microsoft's TrustedTpm.cab there, covering Infineon, Nuvoton, STMicro, Intel, AMD, Qualcomm and others. `packaging/fetch-tpm-ca.sh` refreshes it.
   - The EK certificate must be signed directly by one of these certificates.
   - Certificate validity dates aren't enforced: EK certificates outlive their dates in the field, and the proof of possession is the activation.
5. **Tokens can require it.** With `require_tpm`, an enrollment without a genuine TPM gets `403 tpm_required` (audited). The device records which CA vouched for its TPM (`tpm_vendor`).
6. **Same no-library approach as ADR 0011.** The agent sends NV_ReadPublic, NV_Read, StartAuthSession, PolicySecret and ActivateCredential itself. MakeCredential (KDFa, RSA-OAEP, AES-CFB, HMAC) lives in `snreg-tpm` in snreg-core, so the agent's tests check it against swtpm.

## Consequences

- **Only RSA EK certificates in NV are supported.** Some firmware TPMs keep their EK certificate online instead: older Intel PTT and some AMD fTPMs. Those devices still get ADR 0011's TPM binding, but can't use `require_tpm` tokens until the agent fetches those certificates. ECC EK certificates come later.
- **Intermediate certificates aren't fetched over the network.** The server doesn't follow AIA URLs, which would let a device make it fetch arbitrary URLs. A chain whose intermediate isn't in the bundle isn't trusted.
- **Revocation isn't checked.** TPM vendors rarely revoke EK certificates.
- **Virtual TPMs need their own CA.** swtpm and hypervisor vTPMs aren't vouched for by a manufacturer. Add the hypervisor's EK CA (for swtpm, the swtpm-localca issuer) to `tpm.ca_dir` to accept them.
