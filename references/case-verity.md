# Case Study: Verity (Usher Labs)

**Pattern in one line:** Fork TLSN, run the Notary inside an Intel TDX TEE, coordinate via an Internet Computer canister Verifier, and deliver proofs either as RISC Zero zkSNARKs (for EVM) or threshold-ECDSA-signed results (for cross-chain). Adds collusion prevention, source-reactive MPC-TLS, and chain-friendly proof transformation.

**When to copy this pattern:** You need TEE-rooted notary trust, deliver to multiple chains (or a non-EVM chain like Move or Cosmos), or want to compute on data inside a verifiable processing environment before delivery.

## What Verity is

A data security infrastructure layer for proving the authenticity, integrity, and *transformation* of data sourced from any TLS-enabled HTTPS endpoint. Where vanilla TLSN stops at "this response came from server X", Verity wraps the sourcing → processing → delivery pipeline into one verifiable artifact called a **Data Flow Proof (DFP)**.

Verity is positioned as the missing trust layer for *private or niche* data that decentralized oracle networks like Chainlink can't fully cover — anywhere you'd otherwise need to write a custom oracle integration with a single team's API.

## Relationship to vanilla TLSN

Verity forks and extends TLSNotary rather than replacing it. From `tech/cryptography`, four explicit additions:

1. **Server-reactive state management** — adapts MPC-TLS sessions to real-world server timeouts and errors.
2. **Cryptographic collusion prevention** — enforces TLSN's "non-colluding Prover/Notary" assumption via TEE attestation + external Verifier (TLSN itself only assumes this).
3. **Authorized Notary selection** — the Verifier cross-references Prover and Notary inputs so the Prover can't silently pick a colluding Notary.
4. **Proof portability** — TLSN proofs are decomposed into sub-proofs that can be re-verified inside a zkVM or converted into chain-friendly threshold signatures.

## The TEE story

This is the most distinctive part of Verity and the cleanest example in the ecosystem of TEE-based trust minimization layered on TLSN.

- **The Notary runs inside Intel TDX** in trusted cloud providers (AWS Nitro, Azure Confidential Compute, GCP Shielded VMs are the named allowed set).
- TLS session keys are generated and held *inside* the TEE. Even the Prover — which may be operated by the same entity — cannot extract them. The docs phrase this as: *"the Notary remains a secure, isolated black box."*
- Remote attestation evidence from the TEE is checked against an on-chain allow-list of authorized OS images on the Internet Computer (IC) Verifier canister (mainnet `yf57k-fyaaa-aaaaj-azw2a-cai`).
- The attestation chain runs: TDX quote → cloud provider root → Verifier canister allow-list.

**What this buys them:** TLSN's classic "Prover and Notary must be non-colluding, please trust us" assumption is upgraded to a hardware-rooted, on-chain-verifiable guarantee. This is precisely the construction to study if your application's security model can't tolerate a "trust the notary operator" baseline.

Important detail: the **VDPE** (Verifiable Data Processing Environment), where derived computations happen, is *not* a TEE. It's either a RISC Zero zkVM (Groth16 zkSNARKs) or the Internet Computer itself (replicated compute + chain-key cryptography). TEE security covers only the *Notary*; data *processing* is covered by ZK or replicated-state guarantees. This separation of concerns is worth copying.

## The full trust ladder

| Layer | Mechanism | What it secures |
|---|---|---|
| Cryptographic | MPC-TLS / forked TLSN | Bytes-from-server authenticity |
| Hardware | Intel TDX with attested OS image | Notary cannot collude with Prover |
| Coordination | IC canister Verifier with authorized-Notary list | Only sanctioned Notaries get used |
| Economic | Bitcoin staking bonds + PoS | Fraud insurance / participation gating |
| Signing | Chain-key cryptography (DKG + threshold ECDSA) | No single signer can forge cross-chain output |

The economic layer is interesting: notary operators must post a Bitcoin stake described as *"fraud insurance, enforced by protocol-level rules"*. This is the only one of the four reference architectures that does economic security on the notary itself.

## Architecture entities

Five entities (from `tech/architecture`):

- **Source** — the TLS-enabled HTTPS endpoint.
- **Prover** — orchestrates the MPC-TLS session, dispatches proofs into the VDPE.
- **Notary** — TEE-resident, co-runs the session via MPC.
- **Verifier** — IC canister; verifies TEE attestation, validates TLS proofs, signs results with tECDSA.
- **Destination** — the consuming chain or off-chain system.

## Data flow (four stages)

1. **Data Sourcing.** Prover and TEE-resident Notary jointly run MPC-TLS against the Source. Forked-TLSN TLS proof produced; Notary signs session commitments.
2. **Data Processing.** Prover orchestrates the TLS proof(s) into the **VDPE** — either RISC Zero zkVM (stateless pure-Rust functions producing Groth16 SNARKs) or IC canisters (replicated compute producing threshold-ECDSA signatures over the result).
3. **Output.** A succinct artifact: zkSNARK (privacy-preserving, EVM-cheap) or tECDSA-signed result (cheapest to verify on most chains via existing ECDSA precompile).
4. **Delivery.** The Orchestrator pushes the DFP on-chain, optionally through partnered Decentralized Oracle Networks (DONs) or Data Delivery Networks (DDNs).

The Verifier canister accepts two proof types: **session proofs** (handshake + server identity + keys) and **full proofs** (handshake + HTTP request/response). It SHA-256 hashes responses, builds a Merkle tree, and signs the root with tECDSA. Inside a zkVM consumer, the guest re-verifies that ECDSA signature plus the Merkle proof and commits the result to its journal — this is what they mean by *proof portability*.

## Developer surface

**A. HTTP API on the Prover (`api-reference`):**
- `POST /proxy` / `ANY /proxy` — forwards an arbitrary HTTP request to a target URL and triggers proof generation. Custom headers control behavior:
  - `T-PROXY-URL` — target URL.
  - `T-REQUEST-ID` — UUID, used to retrieve proof later.
  - `T-REDACTED` — selective redaction syntax: `[req|res]:[body|header]:[field_name]`.
  - `T-PROVE-FAILED-REQ` — opt-in to producing proofs even on failed requests.
- `GET /proof/{requestId}` — Server-Sent-Events stream that delivers the proof asynchronously.

**B. Rust Client SDK** (`build/clients/rust`, the only first-class SDK; TypeScript "coming soon"):
- `VerityClient::new(config)`
- Reqwest-style fluent API: `.get(url)` / `.post(url)`, `.json(...)`, `.redact(...)`, `.send().await`
- `.get_notary_info()` for the Notary public key
- Returns `VerityResponse { subject, proof, notary_pub_key }`

**C. VDP Framework** (`build/vdp/*`) — for developers who want to *process* proofs:
- `rs/verity-client` — host-side TLS attestation.
- `rs/verify-remote` — IC-side partial/full verification, produces tECDSA-signed Merkle root.
- `rs/verify-local` — zkVM guest-side: re-verifies the IC's signature + Merkle root + the private TLS sub-proof; commits to journal.
- `rs/verity-tls` — abstraction over the above.
- EVM smart contract templates + IC canister templates for on-chain consumption.

VDPE runs **stateless pure-Rust functions** (e.g., weighted aggregation across oracle price feeds) in RISC Zero or as IC canisters.

**Infrastructure:** Usher runs managed Notary and Prover services. Self-hosting the Prover is *"advised for full security over your data"*; third-party Notary operation is on the roadmap. Nodes operated via CLI: `verity notary start --config ...`, `verity prover start`.

## Use cases enabled beyond raw TLSN

From `use-cases`, five concrete production integrations:

1. **Truflation / Truf Network** — verifiable economic data feeds; the *aggregation* across many TLS sources is proven in-VDPE.
2. **ChainSight** — oracle devs build custom data models with optional full verifiability before cross-chain push.
3. **Rooch Network** — HTTPS request/response client embedded in Move VM; proofs converted into Move-native verification.
4. **IC-ADC (Internet Computer)** — Asset Data Canister offloads proof indexing/verification to the Verifier.
5. **Bitte AI** — NFT minting from Twitter posts where the proof attests (a) data came from Twitter, (b) metric thresholds, (c) no duplicate-post NFTs.

The shared theme: Verity lets you prove **derived values** (aggregates, thresholds, deduplication, cross-source joins), not just raw HTTP responses, and deliver them as a chain-cheap signature or SNARK rather than a fat TLSN transcript.

Three implementation patterns are explicitly supported:
- **Off-Destination** — heavy processing off-chain, light verify on-chain (for Ethereum).
- **On-Destination** — Verifier ensures cryptographic compat, processing on-chain (Rooch/Move).
- **Sovereign Blockchain Extension** — Verifier Sidecars embedded in CometBFT-based chains (e.g., Kwil).

## What to take away if you're copying

1. **TEE + on-chain attestation-list is the gold-standard notary trust model today.** If your security budget allows it, this is the construction to imitate.
2. **Separate the TEE concern from the compute concern.** Verity puts the Notary in a TEE and the *processing* in a zkVM or replicated state. Conflating these two responsibilities into one TEE is tempting but reduces flexibility.
3. **Proof portability via tECDSA is underrated.** If you need to deliver to many chains, having the system produce a single ECDSA signature over a Merkle root means every EVM (and most non-EVM) chains can verify cheaply with existing precompiles. No bespoke verifier per chain.
4. **Server-reactive state management.** A non-obvious source of complexity. Real servers do weird things — timeouts, retries, partial reads — and a naive MPC-TLS session breaks. Borrow this engineering concern, not just the architecture diagrams.
5. **The redaction header pattern (`[req|res]:[body|header]:[field_name]`)** is a clean ergonomic for selective disclosure at the API level. Worth imitating in any TLSN-fronted proxy.

## Sources

- https://docs.verity.usher.so/tech/protocol
- https://docs.verity.usher.so/tech/architecture
- https://docs.verity.usher.so/tech/cryptography
- https://docs.verity.usher.so/tech/proof-of-data-flow
- https://docs.verity.usher.so/tech/data-processing
- https://docs.verity.usher.so/tech/implementations
- https://docs.verity.usher.so/build/verifier
- https://docs.verity.usher.so/build/clients/rust
- https://docs.verity.usher.so/build/vdp/framework
- https://docs.verity.usher.so/api-reference/endpoint/proxy-post
- https://docs.verity.usher.so/use-cases
- https://docs.verity.usher.so/glossary
