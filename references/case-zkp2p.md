# Case Study: ZKP2P

**Pattern in one line:** Off-chain attestation service compresses many proof primitives (TLSN, zkEmail, Reclaim, TEE) into a single EIP-712 signature; on-chain trust roots in a governed witness committee plus escrow invariants (nullifiers, snapshots, rate floors).

**When to copy this pattern:** You're building a fiat on/off-ramp, P2P payments, or any application where a smart contract must react to an off-chain payment event AND you want to support more than one proof primitive cleanly.

## What ZKP2P does

A non-custodial peer-to-peer fiat ↔ crypto on/off-ramp. A buyer escrows nothing; the seller escrows crypto. The buyer pays the seller fiat through Venmo/Wise/Revolut/Cash App/PayPal/bank, proves the payment happened, and the contract releases the seller's crypto to the buyer.

The hard problem: how does a smart contract become convinced that "buyer X paid seller Y $200 on Venmo at time T"?

## How TLSN fits in

TLSN is one of several supported primitives. In docs it sits alongside zkEmail, Reclaim, and AWS Nitro Enclaves. The TLSN path is internally tagged `buyer-zktls`:

1. The buyer's browser runs an MPC-TLS session with the payment provider (e.g., Venmo's transaction history page) via a TLSN notary - browser extension enabled.
2. The presentation reveals only the fields the protocol needs: `payeeId`, `amount`, `currency`, `timestamp`, `paymentId`.
3. The presentation is submitted to the **off-chain Attestation Service**, not directly to a contract.

## The layered construction

ZKP2P does **not** verify TLSN on-chain. The on-chain trust root is a tiny EIP-712 signature. Here are the layers from outermost (closest to the chain) to innermost (closest to the user's TLS session):

### Layer A — Off-chain Attestation Service

A backend service receives the TLSN proof (or zkEmail / Reclaim / Nitro attestation, depending on the rail), verifies it, parses out the normalized payment fields, and emits an EIP-712 `PaymentAttestation`:

```
PaymentAttestation(bytes32 intentHash, uint256 releaseAmount, bytes32 dataHash)
```

The on-chain contract never sees the underlying proof. This is the single most important architectural move: it lets the protocol support N proof primitives with one on-chain verifier, and it keeps on-chain gas tiny (one ECDSA verify).

### Layer B — On-chain Witness Committee

`UnifiedPaymentVerifierV2` does not unilaterally trust the Attestation Service's signer. It delegates to a pluggable `AttestationVerifier` / `SimpleAttestationVerifier` that checks the EIP-712 signature against a witness key set with a configurable threshold. The docs note *"Witness rotation is on-chain governed"*. Today the default threshold is 1, but the abstraction supports m-of-n.

If you copy this pattern, design the verifier with m-of-n in mind even if you launch with one signer — migrating from 1-of-1 to m-of-n later is easier when the interface assumed it from day zero.

### Layer C — Seller-TEE Alternative (Seller Automated Release)

ZKP2P supports two payment-verification rails. In the buyer-generated path, the buyer still proves payment evidence through TLSN / zkTLS (or another supported proof primitive). Seller Automated Release (SAR) is the alternative rail: the buyer still pays off-chain, but an AWS Nitro Enclave uses seller-provided platform credentials to query the seller's account and verify the matching inbound payment server-side. Concretely:

- The enclave generates an RSA "seller-upload" keypair; private key stays in enclave memory.
- The public key is embedded in the Nitro **attestation document** (COSE-signed by AWS).
- The seller's credentials are uploaded JWE-encrypted to the enclave-attested pubkey, then sealed under AES-256-GCM with the wrapping key in AWS KMS.
- The enclave queries the payment provider itself, observes the inbound payment, and signs an EIP-712 `PaymentAttestation` exactly as the TLSN path does.
- Clients verify *"nonce binding, freshness, the AWS Nitro certificate chain, the COSE signature, and the trusted PCR8 pin"* via the `@zkp2p/zkp2p-attestation` package.

This is **not** a TLSN trust-minimization example. In SAR, TLSN is not used: the proof source is seller-side account access inside a Nitro enclave. The security argument is hardware attestation plus contract invariants, not "the verifier has funds at stake." The seller still has the practical incentive to verify the Nitro document before uploading credentials, but that incentive is secondary to the verifiable enclave boundary and on-chain checks.

**Lesson:** ZKP2P treats TEE attestation and TLSN as *fungible inputs* to the same `PaymentAttestation` interface. This is the cleanest demonstration of why a multi-primitive design at the on-chain layer pays for itself.

### Layer D — On-chain invariants

Even with a valid EIP-712 signature, the contract enforces:

- **Snapshot match:** intent fields at fulfillment must equal those at signal time. This prevents griefing where a stale or modified intent gets paired with a fresh attestation.
- **Data integrity:** `keccak256(data) == dataHash` ensures the data the attestor saw matches what's being asserted.
- **Nullifier:** `keccak256(paymentMethod || paymentId)` must be unused. **This is the replay protection.** A single Venmo transaction cannot be used to settle two intents.
- **Release cap:** `releaseAmount` is clamped to `intent.amount`. An attestor cannot release more than the buyer asked for.

### Layer E — Pre-intent gating hooks

Per-deposit hooks (`SignatureGatingPreIntentHook`, `WhitelistPreIntentHook`) run before state changes. Crucially, they have *"can only revert"* semantics — they can block, never move funds. This is a useful security property to copy: untrusted extension hooks should be unable to do anything except block.

### Layer F — Oracle-bounded pricing

`ChainlinkOracleAdapter` returns `(isValid, marketRate, updatedAt)`; `EscrowV2` enforces `effectiveFloor = max(fixedRate, oracleRate, delegatedRate)`. A compromised rate manager cannot underprice escrowed funds.

## End-to-end data flow

1. **Curate / gate.** Client gets authorization from a `Gating Service` (KYC/whitelist if applicable); the service supplies payee details for the chosen deposit.
2. **Signal intent.** Buyer calls `OrchestratorV2.signalIntent(...)`. Liquidity in `EscrowV2` is locked; manager fees and `intentMinAtSignal` are snapshotted.
3. **Pay off-chain.** Buyer pays seller through Venmo/Wise/etc., outside the chain entirely.
4. **Generate proof.** Buyer-zktls path: TLSN proof in browser. OR seller-TEE path: enclave-side verification.
5. **Issue attestation.** Attestation Service exposes `POST /verify/{platform}/{actionType}`, validates the proof, returns `(EIP-712 PaymentAttestation, PaymentDetails, IntentSnapshot, metadata)`.
6. **Fulfill on-chain.** An allowlisted orchestrator calls `OrchestratorV2.fulfillIntent(...)`, which routes to `UnifiedPaymentVerifierV2`. Witness signature is checked; data hash matched; snapshot matched; nullifier marked; release amount capped.
7. **Settle.** Fees flow protocol → manager (≤5%, snapshotted at signal) → referral, and the net goes to the recipient or into a post-intent hook.

## Trust assumptions that ZKP2P explicitly addresses

| Risk | Mitigation |
|---|---|
| Dishonest attestation service | Witness-set governance, optional m-of-n |
| Payment replay across intents | `keccak256(paymentMethod \|\| paymentId)` nullifier |
| Over-release / mis-priced release | Release capping, snapshotted fees, max-rate floor |
| Malicious orchestrator | `OrchestratorRegistry` allowlist gating `EscrowV2` |
| TEE compromise (seller path) | Nitro cert chain + COSE sig + PCR8 pin verification |
| Credential leak (seller path) | JWE to enclave-attested pubkey; AES-256-GCM + KMS-wrapped key |
| Underfulfillment | `intentMinAtSignal` rejects partial fills below snapshot minimum |

ZKP2P does **not** stake or slash notaries, and doesn't run a TLSN-notary committee — the TLSN path today routes through a single trusted notary at the proof-generation step. The hardening lives elsewhere: a separate AWS Nitro TEE path (Layer C) acts as an alternative trust root for sellers who'd rather rely on hardware attestation than a buyer-generated TLSN proof; attestation-source diversity (TLSN / zkEmail / Reclaim / TEE) means no single primitive failure breaks settlement; on-chain witness-set governance constrains the post-attestation EIP-712 signer; and tight on-chain invariants (nullifier, snapshot match, release cap) bound the damage a corrupted attestor can do to a single intent rather than the whole escrow. The design choice worth understanding is that the security boundary sits on the *delivery* side — what gets signed and what the contract enforces — rather than on the TLSN notary itself. If your architecture treats the notary as the security root, this design doesn't transplant directly.

## What to take away if you're using a similar pattern

1. **Compile your TLSN proof into a single signed struct off-chain.** This is the move that makes on-chain TLSN economically viable today.
2. **Design the on-chain verifier for m-of-n from day one** even if you launch at 1-of-1.
3. **Always include a nullifier** whose preimage is the strongest unique identifier the underlying data exposes (e.g., a payment ID, a transaction hash, a session-and-timestamp tuple).
4. **Snapshot anything that could change between intent signaling and fulfillment.** Fees, rates, recipient address, minimum amount.
5. **Plan for multi-primitive from day one.** If your off-chain verifier only knows how to validate TLSN proofs, you'll regret it the first time you want to add zkEmail or a TEE path.

## Sources

- https://docs.peer.xyz/protocol/zkp2p-protocol
- https://docs.peer.xyz/protocol/v3/v3-overview
- https://docs.peer.xyz/protocol/v3/v3-attestation-service
- https://docs.peer.xyz/protocol/v3/v3-smart-contracts
- https://docs.peer.xyz/protocol/v3/v3-seller-automated-release
