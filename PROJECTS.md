# Selected Systems &amp; Engineering Catalog

Complete index of production protocols, custom execution-layer clients, security tooling, and open-source prototypes across **Solidity / EVM**, **Go (OP Stack, go-ethereum, Cosmos SDK)**, and **Rust (Solana / Anchor)**.

[← Back to Profile README](./README.md)

<p>
  <a href="#core-evm-protocols-solidity"><strong>Core EVM Protocols</strong></a>
  &nbsp;·&nbsp;
  <a href="#chains--execution-layer-go"><strong>Chains &amp; Execution Layer</strong></a>
  &nbsp;·&nbsp;
  <a href="#security-tooling--open-source-prototypes"><strong>Security Tooling &amp; Prototypes</strong></a>
</p>

---

## Core EVM Protocols (Solidity)

### [RSS3 Network](https://github.com/RSS3-Network/RSS3-Network-Contracts) · `Mainnet · Staking & Slashing`

Mainnet staking, reward settlement, and slashing protocol for RSS3 node operators and delegators.

- **Epoch Settlement:** 18-hour epochs distribute 30M annual emissions evenly against an epoch snapshot of total stake rather than per-position loops. Oracle-submitted node operation rewards are capped and idempotent (one settlement per node per epoch), and operators earn full commission only at a 1:25 self-stake ratio.
- **Slashing Economics:** Three oracle-recorded demotions within one epoch schedule a slash, which can only be committed after a mandatory 3-epoch delay. Slashing deducts 1% from the operator pool and 0.5% from the delegator pool (20% reporter, 30% burned, 50% treasury). Core economic parameters are compile-time constants immutable to admin keys.
- **Mergeable Chips NFT:** Staking positions are represented as mergeable ERC-721 Chips (500 tokens per chip). Dropping `ERC721Enumerable` enables O(1) consecutive batch minting while SVG metadata is assembled on-chain by layer into Base64.
- **Upgrade Safety (`reinitializer(5)`):** Runs behind `TransparentUpgradeableProxy`. Legacy slots are pinned through fixed-slot inline-assembly accessors (slot 4 packs the Chips address with two phase flags via bit shifts and masks), while new pool structs live in `ERC-7201` namespaced slots. Every upgrade passes CI storage-layout diffing and a mainnet-fork rehearsal.

**Links:** [Repository ↗](https://github.com/RSS3-Network/RSS3-Network-Contracts) · [Mainnet Contract ↗](https://scan.rss3.io/address/0x28F14d917fddbA0c1f2923C406952478DfDA5578)

---

### [Orbal Contracts](https://github.com/Neuralogy/orbal-contracts) · `Mainnet · ERC-4626 Vault`

Production ERC-4626 yield vault built on a fork of Morpho Vault V2, inheriting adapter-reported real-asset accounting, `Owner` / `Curator` / `Allocator` / `Sentinel` roles with timelocked absolute and relative caps, penalized `forceDeallocate`, virtual shares, and an `EIP-1153` transient-storage asset guard pinning total assets at transaction start.

- **My Scope:** Delivered the **Aave V3 market adapter** (Compound V3 and Euler adapters were later cut), single-call **Beacon-proxy factories** (`OrbalMainVaultFactory`) that atomically deploy, wire adapters and allocators, and validate idle-market parameters, the **`Utilizer`** contract for allocator management and batched calls, and **`migrateFromVault`** for direct share migration from external ERC-4626 vaults.
- **Verification:** Covered by Foundry unit tests across factories, adapters, and migration paths plus end-to-end mainnet-fork tests rehearsing vault deployment and configuration.

**Links:** [Repository ↗](https://github.com/Neuralogy/orbal-contracts)

---

### Crossbell Protocol Suite · `Mainnet · Social · Bridge · Marketplace`

<table width="100%">
  <thead>
    <tr>
      <th align="left" width="25%">Component</th>
      <th align="left" width="57%">Design &amp; Security Guarantees</th>
      <th align="left" width="18%">Source</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><strong>Crossbell Protocol</strong></td>
      <td valign="top">On-chain social protocol where each profile is an ERC-721 NFT owning its posts and social graph. Supports single-signature operator delegation via <code>EIP-712</code> (<code>ERC-1271</code> for contract wallets) with per-signer nonces incremented at digest construction, deadlines, and a partitioned 256-bit permission bitmap.</td>
      <td valign="top"><a href="https://github.com/Crossbell-Box/Crossbell-Contracts">GitHub ↗</a></td>
    </tr>
    <tr>
      <td valign="top"><strong>Crossbell Bridge</strong></td>
      <td valign="top">Two-way 2-of-3 validator bridge between Polygon and Crossbell. Deposits normalize decimals on-chain and release idempotently at threshold. Withdrawal signatures are persisted on-chain committing to chain ID, contract, withdrawal ID, recipient, token, amount, and relayer fee so relaying is permissionless. Strictly ascending signers, single-use hashes, ERC-777 hook rejection, pause switches, and daily outflow limits contain key-compromise blast radius.</td>
      <td valign="top"><a href="https://github.com/Crossbell-Box/crossbell-bridge-contracts">GitHub ↗</a></td>
    </tr>
    <tr>
      <td valign="top"><strong>xShop Marketplace</strong></td>
      <td valign="top">Non-custodial NFT marketplace supporting asks, bids, matching, and royalties where assets and funds move strictly at settlement. Buyers fill asks in a single <code>ERC-777</code> <code>tokensReceived</code> transfer without prior approval; every settlement path enforces <code>nonReentrant</code> and deletes orders before transfers (CEI).</td>
      <td valign="top"><a href="https://github.com/Crossbell-Box/xShop-contracts">GitHub ↗</a></td>
    </tr>
  </tbody>
</table>

---

### Additional Mainnet Contracts

- **[RSS3 Ethereum Pre-Staking](https://github.com/NaturalSelectionLabs/Pre-Staking/tree/dividends)** ([Mainnet Etherscan ↗](https://etherscan.io/address/0x5301cbbedc048abac7e213184132cf982d593563)): Pre-launch Ethereum staking with 90 / 180 / 270 / 360-day lock tiers (`1x` to `4x` weighted shares); each position tracks independent maturity with linear reward vesting.
- **[Folo PowerToken](https://github.com/RSSNext/follow-contracts)** ([Mainnet Contract ↗](https://scan.rss3.io/address/0xE06Af68F0c9e819513a6CD083EF6848E76C28CD8)): Upgradeable ERC-20 points token implementing role-based minting, idempotent per-address daily mint caps as an issuance circuit breaker, fee routing, feed tipping, and Foundry mainnet-fork upgrade rehearsals (`reinitializer(4)` to `(5)`).

---

## Chains &amp; Execution Layer (Go)

### [RSS3 Chain](https://github.com/RSS3-Network/op-geth) · `Mainnet · OP Stack L2`

Customized OP Stack L2 settling transaction gas natively in the RSS3 ERC-20 token with alternative data availability.

- **Native ERC-20 Gas in `StateDB`:** Relocated execution-layer native balances from account state into the `balances` mapping (slot 0) of the predeployed RSS3 ERC-20 contract. Balance opcodes, value transfers, gas pre-charges and refunds, fee-recipient accruals, RPC queries, txpool checks, and gas estimation all price in RSS3 with zero changes to upper EVM or fee logic. Closed subtle semantic gaps including debit-before-transfer on self-destruct and immediate abort on 32-byte word overflow/underflow.
- **NEAR Alt-DA:** Reference-based DA writing channel payloads to chain-namespaced NEAR DA contracts while L1 batch transactions carry only a compact reference (NEAR tx ID + data commitment) under derivation version byte `0xEA`. Uses exponential backoff and byte-for-byte finality read-back, automatically falling back to L1 calldata on failure so block production never stalls.
- **Celestia DA:** Contributed engineering support for upstream Alt-DA commitments (version `0x01`) backed by a standalone DA server persisting blobs to Celestia, including 120s blob inclusion timeouts and post-Ecotone Plasma mode data-source reset handling.

**Links:** [op-geth ↗](https://github.com/RSS3-Network/op-geth) · [Optimism / NEAR DA ↗](https://github.com/RSS3-Network/optimism) · [Optimism / Celestia DA ↗](https://github.com/RSS3-Network/optimism/tree/feat/celestia-da)

---

### [Crossbell Chain](https://github.com/Crossbell-Box/Crossbell) · `Mainnet · go-ethereum / Clique`

Production `go-ethereum` / Clique client (1-second blocks, ChainID 3737) with consensus-level deployment gating and an unlaunched OP Stack free-gas prototype.

- **O(1) Direct-Storage Deployment Gate:** Injects a developer-allowlist system contract at hardfork height 1; consensus validates contract creation by reading the mapping storage slot directly outside the EVM in O(1) without EVM invocation or gas overhead.
- **OP Stack Free-Gas Prototype (`crossbell-op-geth`):** Built an `op-geth` fork where zero-fee transactions targeting allowlisted contracts bypass L1 data fees and bill on-chain gCSB points instead, emitting synthetic `Transfer` logs so explorers and indexers reconcile accurately while standard transactions pay normal fees.

**Links:** [Crossbell Chain Client ↗](https://github.com/Crossbell-Box/Crossbell) · [crossbell-op-geth Fork ↗](https://github.com/iavl/crossbell-op-geth)

---

### [NetCloth Chain](https://github.com/netcloth/netcloth-chain) · `Mainnet · Cosmos SDK EVM`

In-house Cosmos SDK EVM module in Go running go-ethereum's `core/vm` over Cosmos `KVStore` via geth's `StateDB` interface, with on-chain governance voting controlling protocol upgrades at target block heights. Led architecture and end-to-end delivery.

**Links:** [Repository ↗](https://github.com/netcloth/netcloth-chain)

---

### [GXChain](https://github.com/gxchain/gxb-core) · `Mainnet · Graphene / DPoS`

Core architecture and mainnet operations for a Graphene / DPoS public blockchain, extending the execution engine and integrating a WASM smart contract runtime.

**Links:** [Repository ↗](https://github.com/gxchain/gxb-core)

---

## Security Tooling &amp; Open-Source Prototypes

### WhiteHexLabs AI Audit Pipeline · `Security Tooling · Open Source`

Staged AI-assisted smart contract auditing pipeline and finding-lifecycle tracker built on an open-source 20-skill EVM checklist.

- **[evm-audit-skills](https://github.com/WhiteHexLabs/evm-audit-skills):** Extended Austin Griffith's checklist into four deterministic stages: Slither / Aderyn reconnaissance and audit-diff, per-domain hypothesis generation, manual root-cause analysis, and a mandatory Foundry mainnet-fork PoC gate.
- **[finding-lifecycle](https://github.com/WhiteHexLabs/finding-lifecycle):** Enforces hash-bound verified-source intake into a compilable Foundry workspace, freezes audit artifacts, and tracks every candidate lead through root-cause aggregation, confirmation, disclosure, or rejection.

---

### [Passkey Smart Account](https://github.com/iavl/smart-account-solana) · `Prototype · Solana / Rust / Anchor`

Solana Anchor smart account replacing seed phrases with device-bound WebAuthn passkeys and policy-bounded operator execution.

- **Passkey Root Authority:** WebAuthn (Face ID / Touch ID) assertions gate account initialization and fund-destination allowlist mutations, storing uncompressed `x / y` public-key coordinates in Anchor state and compressing to 33 bytes for verification.
- **Bounded Operator Key:** Routine actions are signed by a delegated operator key constrained by recipient, program, and token-mint allowlists (Smart mode restricts system/token transfers to allowlisted contacts; Vibe mode admits only four hardcoded DEX discriminators).
- **Native `secp256r1` Precompile Verification:** Verifies WebAuthn challenges (`base64url(sha256(msg))`) via Solana's native `Secp256r1SigVerify` precompile, inspecting the immediately preceding instruction through the `Instructions` sysvar with inline-offset checks and `validate_not_cpi` to block CPI spoofing.

**Links:** [Repository ↗](https://github.com/iavl/smart-account-solana)

---

### EVM Bonding Curves · `Prototype · Solidity / AMM`

- **[BondingCurve EVM](https://github.com/iavl/bondingcurve-evm):** Constant-product launch curve over virtual reserves bounded by real reserves, mandatory non-zero `amountOutMin` slippage protection, separated trade and migration fee accounting, deterministic `CREATE2` deployment (`predictToken`), and automatic Uniswap V2 migration burning LP tokens to `0x0`.
- **[Dynamic Bonding Curve](https://github.com/iavl/dynamic-bonding-curve-contracts):** Supports up to 20 Uniswap V3-style concentrated liquidity segments (`Q64.64`, `LiquidityDistributionConfig[20]`), caps any single buy at 20% of the migration threshold (`MAX_SWALLOW_PERCENTAGE = 20`) to deter launch sniping, and migrates in a single transaction upon hitting the quote reserve threshold.

---

### [Solana Launchpad](https://github.com/iavl/bondingcurve-solana) · `Prototype · Solana / Rust / Anchor`

Solana Anchor token launch program combining Metaplex mint creation with virtual-reserve constant-product pricing, mandatory non-zero `amountOutMin` slippage bounds, separated trade and migration fee accounting, and threshold completion closing curve trading for DEX pool seeding.

**Links:** [Repository ↗](https://github.com/iavl/bondingcurve-solana)
