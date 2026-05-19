# Trust Minimization Constructions on TLSN

TLSN's core security argument requires that the Prover and Notary do not collude. Production deployments harden this in several ways. This file inventories the techniques, what they protect against, and how to combine them.

## What the bare TLSN trust model gives you

In an MPC-TLS session, the Notary holds half the TLS session keys; the Prover holds the other half. Neither side sees the full keys in plaintext. The Notary signs a Merkle commitment over the transcript without seeing the plaintext.

**The vulnerability:** if the Prover and Notary collude (or are the same party), the Prover can construct an arbitrary "transcript" and have the Notary sign it. TLSN's spec is upfront about this — it's a deliberate scoping choice that leaves the integration layer to address.

## Construction 1 — Single-operator notary

The simplest deployment: one operator runs the notary. **This provides no verifiable backing on its own.** If the prover and notary collude (or are the same party), they can sign an arbitrary transcript. A verifier who accepts the attestation is trusting the operator's honesty — there is nothing in the TLSN presentation a third party can independently audit to confirm the notary behaved correctly.

**Adversarial model:** Treat the prover as adversarial. They benefit from a forged attestation; the operator can collude with them without your consent. This applies equally to on-chain verifiers, Vouch webhooks, and any backend that accepts the operator's word. Before relying on a single-operator attestation, ask what **actually** backs it — and stack another construction from this file if the answer is "nothing."

**Used by:** vlayer (default — notary *and* ZK prover server), the public TLSN test notary. ZKP2P uses a single notary at proof-generation but **does not** treat it as the security root; delivery-layer invariants provide the backing (see `case-zkp2p.md`).

**When unbacked single-operator is tolerable:**
- **Operator is only the party with something at stake.** — The operator is the one relying on a valid attestation before providing a service. Whatever loss could occur from a frogery is the operators risk.
- **Another construction in this file provides the backing.** For TLSN, that means the single notary is not the security root: a TEE-hosted notary, a notary committee, slashable stake, source diversity, or delivery-layer invariants must be doing the real work.

**When it isn't:**
- **Any flow where a prover gains from forgery** — on-chain state changes, gated access, credentials, payouts, reputation. Includes vlayer Vouch POSTing to your backend: a colluding prover + operator can forge the payload you receive.
- Third parties (counterparties, LPs, other users) must accept the attestation without verifying independent backing.
- High-value or irreversible actions ride on the attestation alone.
- vlayer's default stack. vlayer controls notary + prover; that path has no verifiable backing against prover/operator collusion.

**Cost:** ~zero. Just run the binary. **Residual trust:** total, unless you stack something else.

## Construction 2 — TEE-hosted notary

The notary process runs inside a Trusted Execution Environment (Intel SGX, Intel TDX, AMD SEV-SNP, AWS Nitro Enclaves). The TEE generates and protects the notary's key material; even the operator cannot extract it.

**Used by:** Verity (Intel TDX in approved clouds), Opacity (Intel SGX). ZKP2P's seller-TEE path also uses AWS Nitro, but as a separate TEE attestor for seller-side payment verification, not as a TLSN notary.

**Why this defangs the prover/notary collusion concern:** even if the same entity operates both the Prover and the Notary, the Notary's keys are inaccessible outside the enclave. The TEE's remote attestation proves which code is running and what hardware it's running on — a verifier can require the attestation chain (e.g., AWS Nitro PCR8 pin, Intel TDX quote) and reject any notary signature that doesn't carry a valid attestation from an approved image.

**Three concrete attestation models in the wild:**

- **AWS Nitro:** Enclave produces a COSE-signed attestation document containing PCR measurements (PCR0–PCR8). Verifiers pin specific PCR values (PCR8 binds the enclave image signature). The full chain runs: enclave attestation → AWS Nitro cert chain → Amazon root.
- **Intel TDX:** TD quote signed by Intel; verifiers check the quote against Intel's PCS (Provisioning Certification Service) and an allow-list of approved TD measurements.
- **Intel SGX:** Older; quote signed by Intel; uses DCAP or EPID attestation. Largely superseded by TDX for new builds.

**Where the trust ends up:** in the hardware vendor (Intel, AMD, Amazon) and in whoever approves which enclave images count as valid. Verity moves this approval list onto an Internet Computer canister so the trust is *publicly visible* rather than implicit.

**Failure modes to know about:**
- Side-channel attacks on the TEE (real but most need physical or co-located access).
- Vendor compromise (Intel, AWS) — low probability, high impact.
- Bugs in the enclave software — mitigated by reproducible builds + open-source enclave image + measured boot.

**Cost:** moderate. You need to (a) host on a confidential-compute provider, (b) maintain the enclave image, (c) update the approved-measurement list as you ship new versions, (d) on the verifier side, implement attestation-chain verification (this is non-trivial — Verity ships theirs on the IC).

**When to use:** when "trust the notary operator" is not an acceptable baseline.

## Construction 3 — Multi-notary committee

Multiple independent notaries each sign the same session commitment; the verifier requires m-of-n.

**Used by:** ZKP2P's witness-set architecture (default 1-of-1 today but designed for m-of-n). Conceptual analog in Opacity's "commit-and-reveal" multi-notary scheme.

**Why this helps:** even if one notary is compromised, it cannot unilaterally produce a valid attestation. Forcing collusion across multiple operators raises the cost of an attack substantially.

**Hard parts:**
- Running MPC-TLS with multiple notaries simultaneously is expensive. The naive design is N concurrent sessions to the same server.
- Coordinating notaries is its own protocol (which notary leads? what happens if one drops?).
- Slashing/rotation governance — who can add/remove a notary, on what basis?

**Cost:** high operational complexity, moderate on-chain code (a Merkle-of-signatures verifier is small).

**When to use:** high-value applications where a single TEE compromise would be catastrophic. Often combined with TEE hosting per notary for layered defense.

## Construction 4 — Economic security (staking + slashing)

Notary operators post a bond. Detected fraud results in slashing.

**Used by:** Verity (Bitcoin staking bonds described as *"fraud insurance, enforced by protocol-level rules"*).

**Detection mechanisms (the hard part):**
- Direct contradiction: two attestations from the same notary over the same session showing different content. Cryptographically detectable.
- Server-attested contradiction: if the server is willing to re-sign the same query later, a fraud proof can be assembled. Rare; depends on server behavior.
- Whistleblower with the original session keys (essentially impossible without colluding notary opt-in).

In practice, detection is hard because TLS sessions are non-replayable and most servers don't sign their responses outside the TLS handshake. So staking is best understood as a *commitment device* and *reputation cost*, not as an automatic guarantee.

**Cost:** moderate technical (bond + slashing contract), high economic (operators need to lock up capital).

**When to use:** as a complement to TEE / multi-notary, not as a substitute. Staking alone without strong detection is largely a reputation play.

## Construction 5 — Source / primitive diversity

Don't trust any single notary; instead support multiple primitives (TLSN, zkEmail, Reclaim, TEE-based oracle) and let the application require at least one to land — or require attestations from multiple primitives for a single action.

**Used by:** ZKP2P (TLSN + zkEmail + Reclaim + Nitro TEE all funnel through one EIP-712 `PaymentAttestation` interface).

**Why this helps:** different primitives have different trust assumptions and different failure modes. A bug in TLSN doesn't take down the zkEmail path. An attack on Reclaim doesn't affect TLSN.

**Cost:** moderate code (each primitive needs its own verifier and adapter), high engineering surface (each primitive has its own developer flow).

**When to use:** when you're building infrastructure that aggregates many off-chain rails. The marginal cost of adding a second primitive is high upfront and pays off long-term in resilience and rail coverage.

## How to combine

Real production systems stack at least two. Here's a useful matrix:

| Application type | Recommended stack |
|---|---|
| Hackathon / demo | Unbacked single operator — only because nothing is at stake |
| Platform-hosted proofs (vlayer default) | Requires TEE, stake, or invariants — unbacked operator is not safe even off-chain (Vouch webhook) |
| Mid-stakes with third-party reliance | On-chain invariants (nullifiers, snapshots) **or** TEE notary — not reputation alone |
| Compliance / KYC gating | Single notary (CEX is true root of trust) + separated attestation/attestor services |
| Cross-chain oracle / data feed | TEE notary + threshold-signed delivery + economic stake |
| High-value financial primitives | TEE notary + multi-notary committee + source diversity |

The key insight: **TLSN's trust assumption is in scope for your architecture choice, not for the TLSN library itself.** The library does exactly what its spec says; the integrator's job is to wrap it so the residual trust is acceptable for the application.

## The "rolling your own TEE notary" warning

If you're tempted to build a TEE-hosted notary from scratch, know that the production-grade engineering is mostly *not* in the cryptography. It's in:

- Reproducible enclave image builds.
- Attestation evidence verification (cert chains, revocation, PCR pinning).
- Operations: enclave restarts, key rotation, image upgrades without invalidating old attestations.
- Side-channel mitigations and patch cadence.

Unless you have a specific reason to build your own, prefer to consume Verity's notary infrastructure or run the open-source TLSN notary inside a vetted TEE template (e.g., AWS Nitro with a published reference image).
