# Case Study: Keyring Network

**Pattern in one line:** Use TLSN to import KYC already done by a centralized exchange (Binance, Kraken, Coinbase, Revolut), produce a ZK proof of policy compliance in-browser, store the resulting credential in an on-chain cache written by a trusted attestor. Consumers gate functions with a cheap view call: `checkCredential(policyId, wallet) -> bool`.

**When to copy this pattern:** You need on-chain access control gated on real-world compliance facts (KYC, sanctions, accreditation), your consumers tolerate a trusted writer to the on-chain cache, and you want the cheapest possible on-chain integration (one boolean read).

## What Keyring is

On-chain compliance infrastructure. From their docs: *"Keyring equips financial platforms with permissioning tools for compliant transactions on-chain, powered by zero-knowledge privacy."* Target users are DeFi protocols, RWA issuers, and permissioned liquidity pools that need KYC/AML-style gating without sacrificing pseudonymity.

The output: a boolean check, callable from any smart contract. The chain knows nothing about the user except that they satisfy a named policy at a recent timestamp.

Keyring ships **two products** sharing the same on-chain settlement layer:

- **Keyring Pro** — traditional KYC. Operators (Policy Owners) collect PII directly and approve users. Does **not** use TLSN.
- **Keyring Connect** — TLSN-based reuse of existing KYC done by centralized exchanges.

This case study focuses on Connect, which is the TLSN-relevant one.

## TLSN's role in Keyring Connect

Docs explicitly: *"Keyring Connect: Data extraction (via TLSN)"*. MPC-TLS is the underlying cryptographic scheme. (Keyring uses "MPC-TLS" and "TLSN" somewhat interchangeably.)

Mechanically:
- When a user logs into Binance, the **Keyring browser extension** acts as **Prover**.
- The **Attestation Service** acts as **Notary** in the MPC-TLS handshake.
- The session is co-computed so the notary can attest to authenticity without seeing user credentials.
- The extension constructs a **Merkle proof** over the notarized transcript, revealing only policy-relevant fields (KYC status, residence country, etc.) and committing to the rest.

The CEX (Binance, etc.) becomes the **root of trust for the underlying facts**, not Keyring. Keyring is just transporting and re-asserting the CEX's existing compliance attestation onto the chain.

## The full data flow

Seven steps from the data-flow page:

1. **Onboarding** — user selects a Policy and submits info/docs (Pro) or connects an exchange account (Connect).
2. **Verification** — Pro: data lands in the Basis Theory vault, Policy Owner reviews. Connect: browser extension notarizes the exchange session via MPC-TLS/TLSN.
3. **Wallet selection** — user picks which wallet(s) to bind the credential to.
4. **Attestation generation** — user sends an attestation to the Attestor Service for witnessing.
5. **Proof generation** — *the browser generates zero-knowledge proofs* showing policy compliance without revealing underlying data. ZK proving is **browser-side**.
6. **Credential generation** — proofs are combined into a Credential `(wallet, policyId, timestamp)` and stored in the on-chain cache.
7. **Allow action** — integrators call `checkCredential(policyId, msg.sender) -> bool`.

## Trust minimization stack (and an honest limitation)

| Layer | Mechanism |
|---|---|
| Source authentication | MPC-TLS/TLSN — CEX is root of trust for the underlying facts |
| Separation of duties | Attestation Service (verifies Merkle proof of TLS data) and Attestor Service (witnesses policy compliance, gates credential issuance) are separate roles |
| Privacy | Browser-side ZK proving — operators never see raw inputs |
| Encrypted storage | Pro data sits in Basis Theory; unmasking requires authorized parties using **Policy Owner Regime Keys** (threshold decryption, not unilateral) |
| On-chain revocation | Per-policy blacklisting in the Core Contract |
| Upgrade path | Admin-upgradable proxies (acknowledged centralization vector; full governance on the roadmap) |

**The honest limitation worth surfacing:** the on-chain layer does *not* verify a ZK proof. Proofs are validated off-chain by the Attestor Service, and the Core Contract trusts whichever operator writes to the credential cache. So the *cryptographic* trust-minimization (TLSN + ZK) lives entirely off-chain; the on-chain layer is a permissioned write-cache with public reads.

This is a deliberate design choice that maximizes integration ergonomics — one cheap view call, no Groth16 verifier gas — at the cost of trust-budget shift to the Attestor Service. Whether this is the right tradeoff depends on the use case. For compliance gating, where the cost of a bad credential is reputational and reversible (revoke + blacklist), it's a defensible call. For value-bearing actions where a single bad credential could drain funds, it's not enough on its own.

## Selective disclosure / privacy (three nested layers)

1. **TLSN-level selective disclosure** — Merkle proof over the notarized session reveals only fields named by the Policy (e.g., "KYC = passed", "residence ∉ FATF blacklist"). The transcript is committed to but not fully revealed.
2. **ZK proof over the disclosed fields** — the browser then proves the policy predicate *without exposing even the disclosed fields to the chain*. The on-chain Credential carries only `(wallet, policyId, timestamp)` — no PII, no hashes of PII.
3. **Wallet–identity unlinkability** — *"Wallet logins can derive a user ID without explicit linkage."* Identity-to-wallet binding lives behind threshold-decryption Regime Keys.

This three-layer disclosure stack — TLSN redaction → ZK predicate → unlinkable on-chain credential — is the most thorough application of TLSN's selective-disclosure capability in any of the four reference architectures. If your application needs privacy-preserving compliance gating, study it carefully.

## On-chain integration surface

The on-chain API is intentionally minimal:

- **Core Contract** (`KeyringCredentialViewer`) — stores `(wallet → policyId → credential with expiry)`. Deployed on Ethereum, Arbitrum, Base, Optimism, Avalanche, Polygon, Linea, and Solana.
- **Integration call:** `function checkCredential(uint256 policyId, address entity) external view returns (bool);`
- **Integration patterns:** Uniswap v4 hooks, Euler v2 vault hooks, ERC-4626 deposit/transfer guards. Integrators just gate sensitive functions on the boolean.

What the contract does NOT do:
- Does not verify EIP-712 attestor signatures at call time.
- Does not run a ZK verifier.
- Does not check the underlying PII.
- There is no on-chain `Groth16Verifier` / `PlonkVerifier`.

The Attestor Service writes credentials directly; the contract trusts that writer.

## Architectural divergence from a "pure TLSN dApp"

In Keyring, the TLSN proof is consumed off-chain and converted into a database row stored on-chain. The chain sees a *permissioned cache*, not a *ZK verification result*. This is the **off-chain verification, on-chain cache** pattern.

When this is the right pattern:
- Consumers want O(1) gas for the check (one SLOAD).
- The application can tolerate a trusted writer behind a separation-of-duties + revocation safety net.
- Credentials live across many integrators — amortizing the off-chain verification cost across reads.

When it isn't:
- Single-shot, high-value actions where you can't afford a trusted writer to silently issue a bad credential.
- Anywhere you need third-party verifiability of the proof itself at the point of consumption.

## What to take away if you're copying

1. **The three-layer disclosure stack** is gold. TLSN selective reveal → ZK predicate → unlinkable on-chain credential. This is how to maximize privacy with TLSN.
2. **Don't conflate "TLSN integration" with "on-chain ZK verification."** Many use cases are better served by off-chain verification + on-chain cache. Choose deliberately.
3. **Separate the Attestation Service from the Attestor Service.** One verifies the cryptographic proof; the other gates credential issuance. Compromising one shouldn't yield end-to-end forgery.
4. **TLSN is a great fit for *importing* existing third-party attestations** (in this case, CEX KYC). The integrator doesn't replicate the underlying compliance work; they just transport the existing attestation onto the chain. This is a very high-leverage use of TLSN.
5. **Policy as a configurable boolean.** The whole system reduces to `checkCredential(policy, wallet) -> bool`. Even on the inside, where the math is hairy, the integration surface is one line. Worth copying when you're designing an integration-facing API.

## Sources

- https://docs.keyring.network/docs/protocol-guide/data-flow
- https://docs.keyring.network/docs/protocol-guide/sandbox/keyring-connect
- https://docs.keyring.network/docs/protocol-guide/sandbox/keyring-pro
- https://docs.keyring.network/docs/protocol-guide/data-flow/data-storage
- https://docs.keyring.network/docs/protocol-guide/smart-contracts
- https://github.com/Keyring-Network/keyring-smart-contracts
- https://github.com/Keyring-Network/keyring-integration-examples
