<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg">
  <img alt="Albert (@iavl) · Senior Protocol & Execution-Layer Engineer · Smart Contract Security" src="./assets/masthead-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="#engineering-timeline"><strong>Timeline</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#security-research"><strong>Security Research</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#core-stack"><strong>Stack</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="./PROJECTS.md"><strong>Full Project Catalog (12 Systems) ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#connect"><strong>Connect</strong></a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/stack-architecture-light.svg">
  <img alt="Three engineering layers: Protocol Architecture, Execution Layer & Clients, and Security & Audit Tooling" src="./assets/stack-architecture-dark.svg" width="100%">
</picture>

<br>

## Engineering Timeline

14+ years in software engineering (9+ in blockchain), progressing from distributed backend systems to custom L1 / L2 execution clients, mainnet Solidity protocols (zero user funds lost across upgrades), and independent DeFi security research.

<table width="100%">
  <thead>
    <tr>
      <th align="left" width="26%">Stage</th>
      <th align="left" width="74%">Focus &amp; Representative Work</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <strong>● Present · Protocol Security Research</strong><br>
        <sub>WhiteHexLabs · Independent</sub>
      </td>
      <td valign="top">
        Built a staged AI-assisted audit workflow (<a href="https://github.com/WhiteHexLabs/evm-audit-skills"><strong>evm-audit-skills</strong></a>, <a href="https://github.com/WhiteHexLabs/finding-lifecycle"><strong>finding-lifecycle</strong></a>) gated strictly on reproducible Foundry mainnet-fork PoCs. Filed 27 reports across 15+ live DeFi protocols (<code>Alchemix V3</code>, <code>Across</code>, <code>Origin</code>, <code>Superstate</code>, <code>Zama</code>, and more).
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong>○ Mainnet Protocols &amp; L2 Execution</strong><br>
        <sub>Solidity · Go · Rust</sub>
      </td>
      <td valign="top">
        Led mainnet launches and multi-version upgrades with zero user funds lost across staking, vaults, bridges, and marketplaces (<a href="https://github.com/RSS3-Network/RSS3-Network-Contracts"><strong>RSS3 Network</strong></a>, <a href="https://github.com/Neuralogy/orbal-contracts"><strong>Orbal</strong></a>, <a href="https://github.com/Crossbell-Box/crossbell-bridge-contracts"><strong>Crossbell</strong></a>). Customized <a href="https://github.com/RSS3-Network/op-geth"><code>op-geth</code></a> for native ERC-20 gas and NEAR / Celestia Alt-DA, maintained 1s Clique clients, built 500+ test Foundry CI suites, and prototyped Solana <a href="https://github.com/iavl/smart-account-solana"><code>secp256r1</code> passkey accounts</a> and <a href="https://github.com/iavl/dynamic-bonding-curve-contracts">Q64.64 launch curves</a>.
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong>○ Cosmos Public-Chain R&amp;D</strong><br>
        <sub>Go · Cosmos SDK EVM</sub>
      </td>
      <td valign="top">
        Architected and delivered <a href="https://github.com/netcloth/netcloth-chain"><strong>NetCloth Chain</strong></a>: an in-house Cosmos SDK EVM module executing go-ethereum's <code>core/vm</code> over Cosmos <code>KVStore</code> via <code>StateDB</code>, with on-chain governance voting controlling upgrades at target block heights.
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong>○ Graphene / DPoS Chain R&amp;D</strong><br>
        <sub>Public Chain · WASM</sub>
      </td>
      <td valign="top">
        Led core architecture and mainnet operations for <a href="https://github.com/gxchain/gxb-core"><strong>GXChain</strong></a>, extending the Graphene / DPoS execution engine and integrating a WASM smart contract runtime.
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong>○ Distributed Backend Systems</strong><br>
        <sub>Pre-Blockchain Foundation</sub>
      </td>
      <td valign="top">
        Developed distributed search, web crawling, media acquisition, and copyright-infringement detection components for large-scale video infrastructure.
      </td>
    </tr>
  </tbody>
</table>

<p align="right">
  <a href="./PROJECTS.md"><strong>See all 12 systems, architecture notes &amp; mainnet addresses in PROJECTS.md →</strong></a>
</p>

<br>

## Security Research

Builder-grade EVM and state-machine perspective applied to live DeFi threat modeling and trust-boundary reviews through **WhiteHexLabs**. Automated reconnaissance and lead generation feed into strictly manual root-cause analysis and a mandatory Foundry fork PoC gate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/security-pipeline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/security-pipeline-light.svg">
  <img alt="27 PoC-verified reports filed, ~20 absent from prior audits, 15+ live protocols reviewed, and four-stage deterministic audit pipeline" src="./assets/security-pipeline-dark.svg" width="100%">
</picture>

<br>

<sub><strong>Disclosure channels:</strong> Immunefi · Cantina · HackenProof · Direct disclosure &nbsp;&nbsp;|&nbsp;&nbsp; <strong>Open-source tooling:</strong> <a href="https://github.com/WhiteHexLabs/evm-audit-skills">evm-audit-skills ↗</a> · <a href="https://github.com/WhiteHexLabs/finding-lifecycle">finding-lifecycle ↗</a></sub>

<br>
<br>

## Core Stack

<table width="100%">
  <tbody>
    <tr>
      <td width="28%" valign="top"><strong>Languages &amp; Execution</strong></td>
      <td valign="top"><code>Solidity</code> · <code>Go</code> · <code>Rust (Anchor)</code> · <code>Yul</code> · <code>OP Stack (op-geth / Alt-DA)</code> · <code>go-ethereum / Clique</code> · <code>Cosmos SDK</code></td>
    </tr>
    <tr>
      <td valign="top"><strong>Protocol Primitives</strong></td>
      <td valign="top"><code>ERC-4626</code> · <code>EIP-712 / ERC-1271</code> · <code>ERC-7201 Namespaced Storage</code> · <code>EIP-1153 Transient Storage</code> · <code>Transparent / Beacon Proxies</code></td>
    </tr>
    <tr>
      <td valign="top"><strong>Verification &amp; Security</strong></td>
      <td valign="top"><code>Foundry (500+ unit / fuzz / fork tests)</code> · <code>Slither</code> · <code>Aderyn</code> · <code>Mythril</code> · <code>Automated Storage-Layout Diffs</code></td>
    </tr>
  </tbody>
</table>

<br>

## Connect

Available for remote protocol engineering, execution-layer development, and smart contract security reviews. Email is the fastest channel for technical discussions.

<p align="left">
  <a href="mailto:iavl@proton.me">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-email-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/btn-email-light.svg">
      <img alt="Email iavl@proton.me" src="./assets/btn-email-dark.svg" height="38">
    </picture>
  </a>
  &nbsp;
  <a href="https://t.me/iavlxyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-telegram-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/btn-telegram-light.svg">
      <img alt="Telegram @iavlxyz" src="./assets/btn-telegram-dark.svg" height="38">
    </picture>
  </a>
  &nbsp;
  <a href="https://x.com/iavlxyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-x-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/btn-x-light.svg">
      <img alt="X @iavlxyz" src="./assets/btn-x-dark.svg" height="38">
    </picture>
  </a>
  &nbsp;
  <a href="https://calendar.app.google/jtTaUjNLtxvnbAMZA">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-calendar-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/btn-calendar-light.svg">
      <img alt="Book a call on Google Calendar" src="./assets/btn-calendar-dark.svg" height="38">
    </picture>
  </a>
</p>
