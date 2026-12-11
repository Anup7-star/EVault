# EVault

A wallet-gated vault for sharing secrets with time-limited access, where the permission is read live from a smart contract before every decryption.

An admin stores an encrypted secret and grants a team member's wallet address access with an expiry. The grant lives in a Solidity contract. Each time someone asks to reveal the secret, the backend verifies their Sign-In with Ethereum (SIWE) session, re-reads the permission from the chain, and decrypts only if the grant is currently valid. If the grant is expired or revoked, or the chain can't be reached, nothing is revealed.

<!-- TODO: add 1-2 screenshots or a short demo GIF here (admin dashboard, user reveal, denied-after-revoke) -->

**Trust model, stated upfront:** the backend holds the AES master key. The contract controls what an honest backend will reveal; it does not protect against a compromised backend host. See [Limitations](#limitations).

## Why this exists

In most secret managers, "who can read this and until when" is enforced by a server you have to trust completely, and expiry is a database field or token lifetime that an admin, a bug, or a compromised server can silently extend. EVault moves that decision onto a public ledger: expiry is evaluated by the contract at read time, so there is no cleanup job to forget and no cached approval to go stale.

## How it works

```mermaid
flowchart LR
    W[Wallet<br/>MetaMask] --> F[Next.js frontend<br/>wagmi + RainbowKit]
    F -- "SIWE login, reveal request" --> B[Rust backend<br/>Axum, ethers-rs]
    W -. "admin tx: create / grant / revoke" .-> C[(VaultAccessRegistry<br/>Solidity)]
    B -- "live permission read<br/>on every reveal" --> C
    B -- "ciphertext, sessions,<br/>nonces, audit rows" --> P[(PostgreSQL)]
```

**Reveal protocol (`GET /vaults/:vaultId/secret`):**
1. Validate the bearer token and session (`401` otherwise).
2. Read the wallet's permission for the vault from the contract. No cache.
3. Chain unreachable → `503`. Permission absent, expired, or revoked → `403`.
4. Only after authorization succeeds: fetch ciphertext, decrypt (AES-256-GCM), return it.
5. Write an audit record (accessible in the admin **Audit Trail & Permissions** tab via `GET /vaults/:vaultId/audit-logs`).

Admins send `createVault`, `grantAccess`, and `revokeAccess` transactions straight from their wallet to the contract. The backend only reads chain state.

## Stack

| Layer | Technology |
|---|---|
| Smart contract | Solidity `^0.8.20`, Hardhat (`VaultAccessRegistry`: create vault, grant with expiry, revoke, live-computed permission state) |
| Frontend | Next.js 14 (TypeScript), Tailwind CSS, RainbowKit + wagmi, `siwe` |
| Backend | Rust: Axum, SQLx, `ethers-rs` |
| Database | PostgreSQL (Docker Compose) |
| Auth | SIWE (EIP-4361): single-use expiring nonce, domain and chain binding, 24 h JWT session recorded in a table so it can be revoked |
| Encryption | AES-256-GCM, fresh random 96-bit nonce per encryption |

## Quick start (local, no testnet ETH needed)

**Prerequisites:** Node.js, Rust toolchain, Docker, MetaMask. Full environment variables and troubleshooting are in [SETUP.md](SETUP.md).

**Environment setup (before starting):**
Copy `.env.local.example` to `.env.local`, and copy `backend/.env.example` to `backend/.env`. In `backend/.env`, set `ENCRYPTION_KEY_HEX` (64 hex chars), `SESSION_SECRET`, and `DATABASE_URL`.

```bash
npm install

# 1. database
cd backend && docker compose up -d && cd ..

# 2. local blockchain (leave running)
npx hardhat node

# 3. deploy the contract (writes lib/contract.json), then put the printed
#    address in backend/.env as CONTRACT_ADDRESS
npm run deploy:local

# 4. backend (reads the contract address once at startup)
cd backend && cargo run

# 5. frontend (new terminal, repo root)
npm run dev
```

`npm run dev:up` runs steps 1 to 5 together ([SETUP.md](SETUP.md), Section 4). Note that `npm run build` fetches Google Fonts (`Outfit`) and requires network access.

Open `http://localhost:3000`. In MetaMask add network RPC `http://127.0.0.1:8545`, chain ID `31337`, and import two of the private keys printed by `npx hardhat node`: one as admin, one as user. Use two separate browser profiles so each keeps its own wallet.

**Run the tests:**
```bash
npx hardhat test                               # contract
cd backend && cargo test -- --test-threads=1   # backend (serial: tests share a deployer account's nonces)
```

## Demo flow

1. **Admin** (`/admin`, Hardhat account #0): connect and sign in with Ethereum.
2. Create a vault with a name and a secret. Confirm the on-chain transaction in MetaMask; the backend stores the encrypted secret.
3. Copy the vault ID and grant access to the second account's address with a future expiry.
4. **User** (`/user`, account #1, other browser profile): connect and sign in. Only vaults granted to this wallet are listed.
5. Click **Reveal Secret**. The decrypted secret appears.
6. As admin, revoke the access on-chain (and inspect the **Audit Trail & Permissions** tab). The user clicks **Reveal Secret** again, without refreshing, and is denied.
7. A wallet that was never granted access is also denied.

## Security properties and the tests behind them

| Property | Behavior | Evidence |
|---|---|---|
| Authorize before decrypt | Decryption happens only after a valid session and a passing on-chain check | `vault_integration` |
| No stale approvals | Permission read live on every request, never cached | revoke test; 10/10 denials after revocation (see Results) |
| Fail closed | RPC down → `503`, nothing disclosed | `test_chain_unavailable_503` |
| Owner needs a grant too | The owner reveals their own vault by granting their own address | `vault_integration` |
| Tamper detection | Modified ciphertext or auth tag fails decryption | encryption tests, `test_tampered_ciphertext_500` |
| Login replay | Nonce is single-use and expires | `test_replay_attack_rejected` |
| Forged login | Wrong domain, wrong chain ID, wrong wallet or tampered signature rejected | `auth_integration` |
| Session control | Revoked sessions and missing auth headers return `401` | `auth_integration` |
| Database leak | Only ciphertext and nonce are stored | encryption tests |

**Test counts:** 14 contract tests (verified) and [TODO: confirm backend test count] backend unit/integration tests.

## Results (from the paper's evaluation; not reproducible from this repo)

Measured on a single workstation with the backend, PostgreSQL, and a local Hardhat node. These show feasibility under local conditions; they are not production capacity numbers, and the benchmark scripts are not included in this repository.

| Measurement | Result |
|---|---|
| End-to-end reveal, 1,000 sequential requests | all succeeded; mean 12.52 ms, p95 16.02 ms |
| Isolated on-chain permission check, 500 runs | mean 4.22 ms (measured separately, so the ratio to 12.52 ms is indicative only) |
| Revocation, 10 trials | first reveal after confirmed revocation returned `403` in 10/10; confirmation-to-denial mean 9.48 ms (excludes transaction confirmation; not blockchain finality) |
| Controlled RPC outage | `503` in about 2.15 s, nothing disclosed; recovered without restarting the backend |
| Throughput | peaks at 282 req/s at 10 connections, falls to 154 req/s at 100; cause not profiled |
| Static analysis (Slither 0.11.6) | no high or medium findings; 4 low (timestamp dependence, inherent to time-based expiry) and 1 informational |

Gas on Arbitrum Sepolia: `createVault` ≈ 118.9k, `grantAccess` ≈ 142.5k. The `revokeAccess` figure (≈ 43.7k) is an estimate of an unmined transaction, and L1 data-posting fees were not measured.

## Deployment

Deployed to Arbitrum Sepolia (chain ID `421614`): [0xA4B7295B1c1e69d91EAC319C7B86ff5De45e93E9](https://sepolia.arbiscan.io/address/0xA4B7295B1c1e69d91EAC319C7B86ff5De45e93E9) <!-- TODO: confirm this address is still the live deployment -->

## Limitations

- **The backend is trusted with the key.** A single AES master key is loaded from an environment variable (`ENCRYPTION_KEY_HEX`). A compromised server can read secrets regardless of the contract. Closing this needs client-side or threshold encryption.
- **Availability trade-off.** Failing closed means the vault is unavailable whenever the chain can't be checked.
- **Single-owner vaults.** No delegation, multi-sig admin, social recovery, or key rotation. A lost wallet key cannot be reset like a password.
- **Projection drift.** The vault list and its `ACTIVE`/`EXPIRED` badge come from a database projection and can differ from chain state. The authorization decision never uses it.
- **Existence leak.** A signed-in wallet can tell a nonexistent vault (`404`) from a denied one (`403`). Vault IDs are random UUIDs, so this is low severity.
- **Privacy and compliance.** Ciphertext lives off-chain and can be deleted; wallet addresses, vault IDs, and grant events on-chain are immutable, which conflicts with erasure requirements like GDPR's right to be forgotten.
- **Not audited.** Slither is not a substitute for an independent audit. Don't use this to guard real secrets.
- **Scope of evaluation.** Nothing here covers wide-area networks, remote RPC providers, or production-scale load.

## Roadmap

- KMS/HSM key custody and rotation
- Client-side or threshold encryption
- Multi-signature delegation and social recovery
- Profile the throughput drop beyond ~10 connections
- Public-network evaluation including L1 fees; independent contract audit

## Contributing

Use a branch and a pull request. `main` must always pass `cargo test -- --test-threads=1` and `npm run build`. No mock data or silent fallbacks: if the backend or chain is down, the UI must show an error. See the Team Guidelines in [SETUP.md](SETUP.md).

## Team

| Name | Contribution |
|---|---|
| Tanmay Nair | Smart contract (`VaultAccessRegistry`) and Rust backend |
| Anup S | <!-- TODO: fill in --> |
| Ayaan Saju | <!-- TODO: fill in --> |

Built at VIT Chennai. A paper describing the design and evaluation accompanies this project: *EVault: A Wallet-Authenticated Vault with Live On-Chain Authorization for Time-Limited Secret Sharing*.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). The smart contract also carries an `Apache-2.0` SPDX identifier.
