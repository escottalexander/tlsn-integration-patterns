---
name: tlsn-integration-patterns
description: Use whenever someone is exploring, designing, or evaluating an integration of TLSNotary (TLSN), zkTLS, MPC-TLS, or web proofs into an application — including questions about notary trust, on-chain verification of HTTPS data, oracles that read Web2 sites, fiat on/off-ramps, KYC/credential reuse from CEXes, social-graph proofs, or any system where a smart contract needs to react to data fetched from an authenticated HTTPS endpoint. Also trigger on adjacent terms; web proof, web attestation, TLS oracle, "proof of HTTPS response", Reclaim, Opacity, vlayer, ZKP2P, Keyring, Verity, Usher. This skill is the orientation map — it does not write integration code itself; it picks the right construction stack and points at concrete prior art before any code is written.
---

# TLSN Integration Patterns

## What this skill is for

A developer is thinking about using TLSN (or an adjacent web-proof primitive) in something they're building. They have a concrete need ("I want my contract to react to a Venmo payment", "I want users to prove they're KYC'd on Binance without re-doing KYC", "I want an oracle that reads from a niche HTTPS API") but probably **not** a clear picture of what TLSN alone gives them, which trust assumptions they inherit, which extra layers production deployments add, and which existing project's pattern they should copy versus build from scratch.

This skill answers those questions first, before any code is written. The output of using it should be: a clear decision about (1) which TLSN construction matches the use case, (2) which trust-minimization layers are needed, (3) which existing project (vlayer / ZKP2P / Verity / Keyring / roll-your-own) is the closest reference, and (4) what the next concrete steps are.

If the user is asking *how to write Rust code against `tlsn-core`*, that's downstream — orient them with this skill first, then refer to the local `crates/examples/` (basic, attestation, basic_zk) for code.

## What TLSN actually proves

TLSN turns a TLS session between a User (Prover) and a Server into a signed commitment that a third party (Notary) can attest to **without ever seeing the plaintext of that session**. The notary holds half of the TLS session keys via MPC; the user holds the other half. After the session, the user can selectively reveal portions of the transcript (e.g., a single JSON field) and produce a "presentation" that anyone can verify against the notary's signature plus the server's TLS certificate.

What this gives you:
- **Authenticity** — the revealed bytes really came from that server over a real TLS session.
- **Integrity** — nothing was altered after the fact.
- **Selective disclosure** — fields can be redacted; only the parts the user reveals are seen by the verifier.
- **Non-repudiation by the server** — the server cannot deny it served those bytes, because the cert binds the session.

What this does **not** give you on its own:
- A cheap on-chain verifier (raw TLSN presentations are large — see `references/on-chain-delivery.md`).
- Trustless notarization — the notary could in principle collude with the prover (see `references/trust-minimization.md`).
- Any opinion about what the bytes *mean* — TLSN delivers authenticated bytes; turning them into a useful attestation is the integrator's job.

The TLSN spec is intentionally narrow. **Almost every production deployment wraps it.** Understanding which wrappers and why is the substance of this skill.

## The three design questions every integrator faces

When you sit down to design a TLSN-based system, three questions dominate the architecture. Answering them up front saves rework.

### 1. How does the consumer trust the notary?

TLSN's core security argument requires that the Prover and Notary do not collude. In a real deployment you must decide what makes that assumption tolerable to your users:

- **Single operator** Cheapest to deploy yet provides nothing verifiable. Treat the prover as adversarial — operator/prover collusion forges attestations on-chain or off-chain (Vouch webhook included). Only tolerable when nothing is at stake or another construction supplies the backing (TEE attestation, m-of-n committee, posted stake, on-chain invariants).
- **Hardware attestation** For TLSN, notary keys are generated inside an Intel SGX / TDX / AMD SEV / AWS Nitro enclave. The enclave's remote attestation is checked against a list of approved images. This eliminates collusion *even when the prover and notary are operated by the same organization* — the notary's key material cannot leave the enclave. Verity uses this as a TEE notary. ZKP2P's seller-TEE path is adjacent but distinct: it bypasses TLSN and uses AWS Nitro as a seller-side payment attestor.
- **Witness / notary committee.** Multiple notaries each sign; the verifier requires m-of-n. ZKP2P's on-chain `AttestationVerifier` is built for this (default threshold = 1 today, but the abstraction is m-of-n).
- **Economic security.** Notary operators post a bond (e.g., Verity's BTC stake) that is slashable on detected fraud. Useful when other mechanisms are insufficient, costly to operate alone.
- **Source diversity.** Don't trust any single notary; instead, support multiple primitives (TLSN, zkEmail, Reclaim, TEE-based) and let the application require attestations from more than one. ZKP2P explicitly does this.

Don't pick one in isolation. TEE + committee + economic security can stack, and most production systems stack at least two.

Deep dive: `references/trust-minimization.md`.

### 2. How does the consumer verify the proof?

Raw TLSN presentations are too large to verify directly in EVM-class environments. The integrator must decide how to deliver and verify the proof on the consumer side. Common patterns:

- **Off-chain attestation service, on-chain signature check.** A trusted (or witness-set-governed) off-chain service verifies the TLSN proof and re-signs the *result* (e.g., EIP-712 `PaymentAttestation`). Smart contracts verify the small signature, not the proof. This is **ZKP2P's pattern.** Cheap, flexible, requires trusting the service or witness set.
- **zkVM wrapping (RISC Zero, SP1, Jolt).** The TLSN verification + any application predicate (JSON field extraction, threshold checks) runs inside a zkVM guest. A succinct ZK proof is verified on-chain. This is **vlayer's pattern** (web_proof.verify() + jsonGetString() precompiles inside a RISC Zero `Prover` contract) and **Verity's RISC Zero VDPE path.** More expensive to generate; cheaper and more trust-minimized to verify.
- **Threshold-signed compressed proof.** The proof is verified by a decentralized network (e.g., Internet Computer canister); the network produces a single threshold-ECDSA signature over the result, verifiable on most chains with a normal ECDSA precompile. This is **Verity's IC/tECDSA path.**
- **Off-chain verification, on-chain cache.** Proof is verified entirely off-chain by a trusted attestor that writes a credential row on-chain. Consumers do a cheap view call (`checkCredential(policyId, wallet) -> bool`). This is **Keyring's pattern.** Cheapest reads; weakest cryptographic guarantee at consumption time.

Pick based on (a) consumer environment (Solidity? Move? IC canister? off-chain backend?), (b) gas tolerance, (c) how much trust you'll accept in an intermediate operator.

Deep dive: `references/on-chain-delivery.md`.

### 3. What does the prover reveal?

TLSN supports selective disclosure via redaction over the transcript's Merkle commitment. Design questions:

- Which fields does the application logically depend on?
- Are any fields *adversarially* informative (e.g., a session cookie or auth token must never leak even by length)?
- Does the verifier need to learn the values, or only that a predicate holds (e.g., "balance > $1000")? If only a predicate, push the predicate into a zk circuit so even the field values stay private.
- Replay resistance — if the same proof could be reused, add a nullifier (e.g., `keccak256(paymentId || methodId)` like ZKP2P).

A common mistake: revealing one too many fields "for debugging" and discovering later that an attacker can correlate or replay. Default to revealing the minimum.

## The four reference architectures

The skill carries deep writeups of four production systems. Read whichever one matches the use case closest before designing:

| Reference | Pattern | When to look here |
|---|---|---|
| `references/case-zkp2p.md` | Off-chain attestation service + on-chain witness committee + nullifiers + intent snapshots | Fiat on/off-ramp, P2P payments, anything where multiple proof primitives need to land in the same smart contract |
| `references/case-vlayer.md` | Single-operator notary + zkVM-wrapped Solidity Prover contract with TLSN precompiles | EVM-native dApp where you want developers writing Solidity over the parsed HTTP response; add notary backing or limit to zero-stakes demos |
| `references/case-verity.md` | TEE-hosted notary + IC Verifier canister + RISC Zero or tECDSA proof delivery + BTC staking | Cross-chain delivery, niche/private data, when you specifically need TEE-rooted notary trust |
| `references/case-keyring.md` | TLSN for data extraction, off-chain ZK proving in browser, on-chain credential cache written by trusted attestor | Permissioned-pool / compliance / KYC-style applications where consumers want a cheap on-chain boolean and accept a trusted writer |

## Decision flow

When a user describes their use case, walk this in order. Don't skip to code.

1. **Confirm TLSN is the right primitive at all.** Does the data actually live behind an HTTPS endpoint that the user can authenticate to in a browser? If it's email, prefer DKIM/zkEmail. If it's already an oracle-supported feed, prefer Chainlink. If it's blockchain data, no notary needed.

2. **Where in your product flow does the user generate the proof?** TLSN proofs need a user-driven session, and that session has to live in some surface — a browser extension (the vlayer / Keyring / ZKP2P pattern), a mobile SDK, or a hosted redirect flow like vlayer's Vouch.

3. **Who runs the notary, and what trust does that buy your users?** Your real choices are:
(a) run the open-source TLSN notary yourself on commodity infrastructure 
(b) run it inside a TEE (Intel TDX / AMD SEV / AWS Nitro) so even your own ops team can't extract the signing key
(c) run several notaries — yours, partners', or a mix — as a committee with an m-of-n threshold
(d) layer in economic security where operators post a slashable bond. 

These compose: TEE + committee is the strongest standalone construction in the wild. Match the depth to your application's worst case — a low-stakes consumer app can usually live on (a), anything financially load-bearing wants (b) at minimum, ideally (b) plus (c). See `references/trust-minimization.md` for what each layer actually defends against.

4. **What does the server actually return, and what do you need to extract?** Open the network tab on the real site. Is your field in a JSON API response (the easy case), an SPA-rendered HTML page (notarize the underlying API call instead — TLSN sees bytes on the wire, not the rendered DOM), or a multi-step flow that chains login → CSRF token → action across several requests? Multi-step sessions are doable but materially more engineering, and they reshape what selective disclosure looks like — each response is redacted independently, and your verifier has to understand how to correlate them. The complexity of this answer is the best predictor of how much custom code your integration will need beyond the TLSN library itself.

5. **What's the replay / unique-action story?** If the proof grants something — settling an escrow, minting a credential, issuing a payout — reuse must be cryptographically prevented. Identify the strongest unique identifier the relevant response exposes (a payment ID, transaction hash, message ID, an immutable timestamp) and commit to it in a nullifier, on-chain if your consumer is a contract, in the verifier's state otherwise. Without this you've shipped a replay vulnerability. ZKP2P's `keccak256(paymentMethod || paymentId)` is the canonical reference.

After answering these, map to the closest reference architecture (the table above) and read its case study before writing code. Only then open the local tlsn repo's `crates/examples/` for wire-level Rust APIs.

## Quick-orientation for the tlsn repo

The relevant crates for integrators are:

- `crates/tlsn/` — the main TLSNotary library (entry point for protocol users).
- `crates/sdk-core/` — higher-level SDK for prover/verifier wiring.
- `crates/attestation/` — attestation issuance and verification flow.
- `crates/examples/basic/` — minimal prover/verifier session.
- `crates/examples/attestation/` — prove → present → verify flow with a notary-attestor.
- `crates/examples-zk/` — Noir-based zero-knowledge predicate example (age verification).
- `crates/wasm/` — WASM build target (this is what browser extensions use).

The repo's README notes the project is under active development and not for production use; integrators relying on TLSN today either consume it via wrappers like vlayer/Verity or build on top of tagged releases with care.

## What not to do

- **Don't put a raw TLSN presentation on-chain.** It's too large and too expensive. Wrap it (zkVM, threshold sig, attestor re-sign). Every production system does.
- **Don't skip the nullifier.** If the proof grants an action (settling an escrow, minting a credential, claiming a payout), reusing it must be cryptographically prevented.
- **Don't assume "honest notary" is enough for high-value applications.** TLSN's spec explicitly requires non-collusion; production systems harden this with TEEs, committees, or both.
- **Don't reveal more than the verifier needs.** Default to predicate proofs in a zk circuit; reveal raw values only when the verifier must learn them.

## How to use the references

The four case-study files and the two construction deep-dives in `references/` are organized so you can read just the one that's relevant. SKILL.md gives you the map; each reference is self-contained and runs ~200-400 lines.

Read order recommendation when a user asks "how should I build X with TLSN":
1. SKILL.md (this file) — already loaded.
2. The case study closest to their shape.
3. `references/trust-minimization.md` if the notary trust question is live.
4. `references/on-chain-delivery.md` if the consumer environment is on-chain.

When you've grounded the design discussion in these, *then* dive into code.
