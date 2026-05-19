# On-Chain Delivery Patterns for TLSN Proofs

A raw TLSN presentation is too large to verify directly inside an EVM contract — the presentation contains the TLS handshake commitments, the redacted transcript, the Merkle openings, and the notary signature, and verifying all of it on-chain would be prohibitively expensive in gas. Every production deployment compresses or transforms the proof so the consumer can verify cheaply.

This reference walks the four common patterns, their cost shapes, and their trust implications.

## Pattern 1 — Off-chain attestation service → on-chain signature check

**Shape:**

```
TLSN presentation
  ↓  (off-chain)
Attestation Service verifies it, parses the relevant fields
  ↓  (off-chain)
Service emits EIP-712 signed struct: { intentHash, releaseAmount, dataHash }
  ↓  (on-chain)
Contract verifies the signature against a witness key set (1-of-1 or m-of-n)
  ↓
Contract enforces application invariants (nullifier, snapshot, rate floor)
```

**Used by:** ZKP2P. Also the de facto pattern for most "off-chain oracle that signs an EIP-712 message" designs.

**On-chain cost:** ~5k gas (one ECDSA verify per signer + a few SLOADs).

**Trust:** ends in the attestation service / witness set. Compromising m-of-n witnesses lets you forge.

**When this is right:**
- You want cheap on-chain verification and accept some operator trust.
- You need to support multiple proof primitives (TLSN, zkEmail, Reclaim) behind one on-chain interface — the EIP-712 struct is primitive-agnostic.
- You can govern the witness set on-chain (rotation, threshold changes).

**When this is wrong:**
- High-value applications where a witness compromise could move funds without recourse. (ZKP2P mitigates this with tight on-chain invariants — nullifiers, snapshots — so a corrupted witness can only fail-open one intent at a time, not drain the escrow.)
- Applications that need third-party verifiability of the underlying proof at consumption time.

## Pattern 2 — zkVM wrapping (RISC Zero, SP1, Jolt)

**Shape:**

```
TLSN presentation + application predicate
  ↓  (off-chain, in a zkVM guest)
Guest verifies TLSN presentation, applies predicate (extract field, check threshold, etc.)
Guest emits public outputs into the journal
  ↓  (off-chain)
Host produces a succinct ZK proof of correct guest execution
  ↓  (on-chain)
Contract verifies the ZK proof against a known guest program ID
  ↓
Contract reads public outputs and acts
```

**Used by:** vlayer (Solidity Prover compiled into RISC Zero guest + verifier in `Verifier` base contract). Verity's RISC Zero VDPE path.

**On-chain cost:** ~250k-400k gas for a Groth16 SNARK verify on Ethereum mainnet (varies by curve).

**Off-chain proving cost:** seconds-to-tens-of-seconds depending on the size of the TLSN session and predicate complexity. Real cost in operational dollars per proof.

**Trust:** ends in the zk circuit's soundness (and whatever the circuit *says* about the TLSN proof). No operator trust at consumption time. Operators of the proving infrastructure are trusted for liveness and DoS resistance, not security.

**When this is right:**
- The consumer is EVM and you need third-party-verifiable proofs.
- You want developers to write predicates in a high-level language (Solidity in vlayer, Rust in Verity/Risc0) without rolling a custom circuit.
- The proving time and cost are acceptable for the use case (probably not for high-frequency oracles; fine for user-initiated actions).

**When this is wrong:**
- Latency-sensitive applications.
- Very high throughput proof generation.
- Applications where the predicate is simple enough that the zkVM overhead dominates.

**Engineering watchouts:**
- The circuit *must* check the TLSN signature against the notary pubkey *inside* the circuit. If the circuit only re-asserts a value extracted off-chain, you've gained nothing.
- Cert chain verification inside a zkVM is non-trivial. Most systems pin a small set of CAs or pre-verify the cert off-chain and pass it as a trusted input.
- Selective disclosure: predicates need to operate on the *redacted* transcript and Merkle openings, not on the full plaintext.

## Pattern 3 — Threshold-signed compressed proof

**Shape:**

```
TLSN presentation
  ↓  (off-chain)
Verifier network (e.g., Internet Computer canister) validates the proof
  ↓
Network produces a threshold-ECDSA signature over a small result (e.g., Merkle root + parsed fields)
  ↓  (on-chain)
Contract verifies a single ECDSA signature with a normal precompile
```

**Used by:** Verity (IC canister Verifier → chain-key tECDSA signature).

**On-chain cost:** ~3k gas (one ECDSA precompile call).

**Trust:** ends in the threshold-signing network. Compromising > threshold of the network's nodes lets you forge.

**When this is right:**
- You're delivering to many chains and don't want to write a custom verifier per chain — every EVM and most non-EVMs have ECDSA precompiles, but only some have zkSNARK precompiles.
- The signing network has independent decentralization properties you trust (e.g., IC's subnet model).

**When this is wrong:**
- You want cryptographic, not consensus-based, soundness at the consumer.
- You don't want to depend on a specific external network.

**Engineering watchouts:**
- The threshold-signed message must commit to the *full* result, not just a flag. Otherwise an attacker who can replay the signature gains leverage.
- Replay protection: include a chain ID, a destination contract address, and a nonce in the signed payload.

## Pattern 4 — Off-chain verification, on-chain cache

**Shape:**

```
TLSN presentation + ZK proof of policy compliance (in-browser)
  ↓  (off-chain)
Attestor Service validates everything
  ↓
Attestor writes (wallet, policyId, expiry) row into on-chain credential store
  ↓  (on-chain, later)
Any consumer calls checkCredential(policyId, wallet) → bool
```

**Used by:** Keyring Network (Connect product).

**On-chain cost at the consumer:** ~2.1k gas (one SLOAD).

**Trust:** ends in the attestor writer. Whoever can write to the credential cache can issue arbitrary credentials.

**When this is right:**
- Many independent consumers gate on the same fact (a credential is a shared resource amortized across reads).
- The cost of a bad credential is reputational/revocable, not catastrophic. (e.g., compliance gating where a bad credential can be blacklisted before significant value moves through it).
- You want the cheapest possible consumer integration (`onlyAllowed(msg.sender)` modifier).

**When this is wrong:**
- Single-shot high-value actions. A corrupted attestor can issue one bad credential and drain funds.
- Applications where the proof itself should be verifiable by the consumer.

**Engineering watchouts:**
- Per-policy blacklist / revocation must be implemented on-chain — credentials must be invalidatable.
- Expiry is mandatory; stale credentials are a footgun.
- The attestor is a critical operator. It should be highly available (caching), have key rotation, and ideally be redundant across regions.

## Composition

Real systems compose these. Two examples:

**ZKP2P:** TLSN presentation → Pattern 1 (EIP-712) on-chain. *Plus* the seller-TEE path: TEE attestation → Pattern 1. The off-chain attestation service is the convergence point for multiple input primitives, and the on-chain verifier sees one shape.

**Verity:** TLSN presentation → either Pattern 2 (zkVM) or Pattern 3 (tECDSA) depending on destination. The integrator chooses based on the consumer chain's capabilities.

## How to pick

| Question | If yes → |
|---|---|
| Consumer is EVM and you accept some operator trust? | Pattern 1 (cheapest, most flexible) |
| Consumer is EVM and you need cryptographic trust at consumption? | Pattern 2 (zkVM) |
| Consumer is on many chains, including non-EVM? | Pattern 3 (threshold-signed) |
| Many consumers gate on the same shared fact? | Pattern 4 (on-chain cache) |
| The application supports multiple proof primitives (TLSN, zkEmail, …)? | Pattern 1, designed primitive-agnostic at the on-chain layer |
| Latency-sensitive (sub-second)? | Pattern 1 or 3 (proving in Pattern 2 takes time) |

## A common bad pattern to avoid

**Don't** verify the TLSN signature on-chain directly. Even with a single notary pubkey, the full TLSN presentation (transcript + Merkle openings + handshake commitments) is far larger than what's economical to put in calldata, and the verification routine is substantially more involved than an ECDSA check. Every team that attempts this discovers it's a dead end after the first gas estimate. Pick one of the four patterns above.
