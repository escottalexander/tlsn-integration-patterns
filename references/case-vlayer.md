# Case Study: vlayer

**Pattern in one line:** Single-operator TLSN notary + zkEVM-wrapped Solidity `Prover` contract with `web_proof.verify()` and `json.get_string()` precompiles. Developers write predicates over the parsed HTTP response in plain Solidity; everything is compiled into a RISC Zero proof.

**When to copy this pattern:** You're building an EVM-native dApp, want developers to write the business logic in Solidity (not Rust or Noir), and are comfortable trusting a single notary operator at launch.

## What vlayer is

vlayer markets itself as *"trustless verifiable data infrastructure powered by zero-knowledge proofs"* for the EVM. The product surface is four primitives sharing a common Prover/Verifier architecture: **Web Proofs** (TLSN-backed), **Email Proofs** (DKIM/zkEmail-style), **Time Travel** (historical state via `setChainId()`), and **Teleport** (cross-EVM call).

A Web Proof is, in their definition, *"a cryptographically signed attestation of a TLS transcript that enables secure integration of Web2 data into blockchain applications"* — i.e., a TLSN presentation made consumable from Solidity.

## How TLSN is used

vlayer **operates its own TLSN notary**. The JS SDK defaults to `https://test-notary.vlayer.xyz` for development; production deployments either use vlayer's mainnet notary or pass a custom URL when constructing an `ExtensionWebProofProvider`. The notary runs TLSN's **MPC mode** — co-runs the TLS session with the user's browser via the WebSocket proxy, splitting session keys, never seeing plaintext.

Notably, vlayer's docs do **not** claim TEE hosting or multi-notary attestation. In their own blog post comparing approaches, they explicitly contrast their single-notary model with ZKP2P's "optimistic notaries", Opacity's SGX-attested commit-and-reveal, and Reclaim's proxy attestors. **Trust in vlayer-the-company's notary is a baseline assumption** if you ship on the default infrastructure.

## The three layers vlayer adds on top of TLSN

### Layer 1 — Solidity-native verification precompiles

Two custom precompiles inside vlayer's zkEVM:

- `webProof.verify(dataUrl)` — validates a TLSN presentation, returns the parsed HTTP transcript.
- `jsonGetString("$.field")` — extracts a field from a JSON response body using JSONPath.

This means a developer can write Solidity like this (conceptually):

```solidity
contract MyProver is Prover {
  function proveBalance(WebProof calldata wp) public returns (uint256) {
    Web memory web = wp.verify("https://api.example.com/balance");
    string memory balanceStr = web.jsonGetString("$.balance");
    return parseUint(balanceStr);
  }
}
```

…and have the TLSN verification and JSON parsing happen inside the zk circuit. This is the **distinguishing developer-experience choice**. Reclaim and others require the integrator to know zk circuits or to trust an off-chain extraction service. vlayer hides both behind precompiles inside a Solidity-first surface.

### Layer 2 — zkEVM wrapping (RISC Zero)

The `Prover` contract runs **off-chain** inside vlayer's ZK Prover Server, not on a real chain. The server runs the user's Solidity bytecode inside a RISC Zero zkEVM with the Web Proof as input and emits a succinct RISC Zero proof plus ABI-encoded public outputs.

Two endpoints:
- `POST /compress-web-proof` — verifies the Web Proof, parses HTTP transcript, returns a ZK proof + outputs.
- `GET /guest-id` — returns the RISC Zero guest program ID used.

The **on-chain** `Verifier` contract is a thin wrapper that checks the RISC Zero proof against the known guest ID and the expected `(proverAddress, functionSelector)` tuple. There is no direct TLSN signature check in Solidity — that all happened inside the zk circuit.

### Layer 3 — Selective disclosure / redaction

TLSN redaction is a first-class step. Sensitive headers and cookies never leave the prover; the verifier sees a redacted transcript plus the notary signature over the Merkle commitment.

## Developer flow

**Off-chain (JS SDK):**
```
createVlayerClient()
  └─ createWebProofRequest()
       .startPage(...)
       .expectUrl(...)
       .notarize(...)            // scripts the user's session in the extension
  └─ createExtensionWebProofProvider({ notaryUrl })
  └─ proveWeb({ proverAbi, proverAddress, functionName, args, chainId })
```

This orchestrates: browser extension drives the user's session → MPC-TLS notarization → presentation handed to ZK Prover Server → RISC Zero proof returned to dApp.

There are three client surfaces:
- **Browser extension** — for cookie-authed sites (banks, socials).
- **Mobile SDK** (iOS + Android) — same model, native.
- **Server-side REST** (`POST /api/v2.0/prove`) — for bearer-token-authed APIs where the prover doesn't need a user session.
- **Vouch** — an OAuth-like hosted UX. Dapp redirects user to vouch.dev, vouch runs the proof flow, POSTs `(presentationJson, outputs, decodedTranscript)` to the dApp's webhook.

**On-chain (Solidity):**

You write two contracts:
1. **Prover** (inherits `Prover`): takes a `WebProof`, calls `webProof.verify(url)`, calls `jsonGetString("$.field")`, returns public outputs. **This runs in the zkEVM, not on-chain.**
2. **Verifier** (inherits `Verifier` + your domain contract): stores the Prover's address and selector. Gates state-changing functions with `onlyVerified(proverAddress, selector)`. **This is your on-chain contract.**

The `WebProof` enters the system as an argument to the Prover; it exits as ABI-encoded outputs inside a RISC Zero proof checked by the Verifier.

## Actors

- **End user** — runs the extension or mobile SDK; controls one half of the TLS session keys via MPC.
- **Target server** — any HTTPS server, unaware of the notarization.
- **Notary (vlayer-operated)** — holds the other half of the session keys; signs the user's Merkle commitment.
- **WebSocket proxy** — supporting infra giving the browser low-level TLS bytes the browser would normally hide.
- **ZK Prover Server (vlayer-operated)** — runs the user's Prover Solidity inside RISC Zero.
- **Verifier contract (developer-deployed)** — the only on-chain trust anchor visible to the dApp.

## Applications people have built

From ETHGlobal Bangkok 2024 hackathon and vlayer marketing:
- **FitFi** — Strava-backed fitness challenges (skip Strava's APIs entirely).
- **vObywatel** — wallet-backed smart accounts gated on Poland's mObywatel government ID.
- **ActionFlow** — drag-and-drop web3 automation with provable triggers.
- **ZK Credit Score** — cross-chain wallet activity → on-chain credit score.
- **Unigox** — crypto-fiat P2P settlement.
- **Midas** — asset verification attestation engine.

Canonical use cases from vlayer's own docs: Reddit identity verifier (`GET /api/v1/me`), real-world data feeds (commodity prices, weather), proof-of-engagement on socials, on-chain reputation, GitHub-contribution proofs (the documented Vouch tutorial).

## What to take away if you're copying

1. **The Prover-in-zkEVM pattern is powerful** because it lets predicates over HTTP responses be expressed in normal contract code, not in a custom circuit DSL. If you're building a TLSN integration that needs many different predicates over many different sites, this DX choice is worth replicating.
2. **The on-chain side becomes a tiny RISC Zero verifier.** vlayer doesn't publish gas numbers in their public docs, but a Groth16/STARK verify is in the low-six-figure-gas range — orders of magnitude cheaper than verifying a raw TLSN presentation on-chain.
3. **vlayer's default stack is unbacked against prover/operator collusion.** vlayer runs the notary and the ZK prover. Treat the prover as adversarial — collusion can forge attestations whether you verify on-chain or via Vouch webhook. Add TEE, multi-notary, stake, or on-chain invariants (see ZKP2P), or restrict to zero-stakes demos.
4. **Vouch is a good UX model for self-service consumer flows** that don't want to install a browser extension — it's the OAuth analogue for web proofs. It does not reduce notary trust requirements; backing is still required if anyone gains from forgery.

## Sources

- https://docs.vlayer.xyz/introduction/webproofs-about
- https://book.vlayer.xyz/appendix/architecture/web_proof.html
- https://book.vlayer.xyz/features/web.html
- https://book.vlayer.xyz/getting-started/how-it-works.html
- https://docs.vlayer.xyz/blockchain/introduction
- https://docs.vlayer.xyz/client-side/vouch-webhook
- https://www.vlayer.xyz/blog/web-proofs-for-web3-applications-1
