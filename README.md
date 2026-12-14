<p align="center">
  <img src="public/brand/logo-mark.svg" width="88" height="88" alt="CYIN logo">
</p>

<h1 align="center">CYIN</h1>

<p align="center">
  <b>Post-quantum security for Robinhood Chain wallets.</b><br>
  Scan a wallet for quantum exposure, create an ML-DSA-44 identity, prove you hold it, and keep assets in a vault that only that key can open.
</p>

<p align="center">
  <a href="https://github.com/CyinQuantum/cyin/actions/workflows/ci.yml"><img src="https://github.com/CyinQuantum/cyin/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/CyinQuantum/cyin/actions/workflows/codeql.yml"><img src="https://github.com/CyinQuantum/cyin/actions/workflows/codeql.yml/badge.svg" alt="CodeQL"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-8b7cff" alt="MIT license"></a>
</p>

<p align="center">
  <img src=".github/assets/hero.jpg" alt="CYIN homepage" width="100%">
</p>

## What it does

Every wallet on Robinhood Chain is protected by an ECDSA (secp256k1) key. Once a wallet has signed a transaction, its public key is visible on-chain, and a large enough quantum computer could recover the private key from it. CYIN adds a second, quantum-safe key to a wallet and makes that key usable on-chain today.

| Page | What you can do |
|---|---|
| **Scanner** | Inspect any Robinhood Chain address: account type, public-key exposure, signature history, post-quantum identity, assets. Read-only, no wallet needed. |
| **Identity** | Generate an ML-DSA-44 key in the browser, export an encrypted backup, and register it to your wallet on-chain. |
| **Verify** | Publish a proof that you hold the key, or check anyone's proof by link or file. |
| **Vault** | Deposit ETH or ERC-20 tokens to your identity. Withdrawals need an ML-DSA-44 signature, so a stolen wallet key alone cannot move them. |
| **Wallet** | Your identity, balances and attested transfers in one place. |
| **Monitor, Stats, Deploy, Integrity** | Quantum-computing progress, live protocol figures, contract status, and a SHA-256 check of every file the site serves. |
| **Token** | The CYIN token page. **Pre-launch:** no contract address is published yet (ticker `$CYIN`). |

Keys never leave the browser. The post-quantum key is encrypted with AES-256-GCM under your passphrase; the site has no server and no account system.

<table>
  <tr>
    <td><img src=".github/assets/scanner.jpg" alt="Scanner"></td>
    <td><img src=".github/assets/vault.jpg" alt="Vault"></td>
  </tr>
  <tr>
    <td align="center">Scanner</td>
    <td align="center">Vault</td>
  </tr>
</table>

## Contracts

CYIN runs on the Veriq Protocol contracts, unchanged. They have no owner, admin key or upgrade path, and sit at the same addresses on Robinhood Chain mainnet (4663) and testnet (46630):

| Contract | Address |
|---|---|
| `MLDSA44Verifier` | `0xa11dc29f0ad03c5270ccdbd562b5fd950ea8a832` |
| `VeriqRegistry` | `0x0c66a3312d3db14fbffbd2d08f1a9cd487760e5a` |
| `VeriqVault` | `0x57f5601c7ebf1a6717e01179132fff7f057ef10b` |

The contract names, the identity prefix `veriq:v1:ml-dsa-44:` and the signed digest types (`Veriq.Proof(…)`, `Veriq.Withdraw(…)`, …) are part of the deployed code, so they keep their original names. Details: [contracts/PROTOCOL.md](contracts/PROTOCOL.md) and [contracts/DEPLOYMENTS.md](contracts/DEPLOYMENTS.md). The contracts have had one internal review ([audit/](audit/)), not a third-party audit.

## Getting started

Needs Node.js 22 (see `.nvmrc`).

```bash
git clone https://github.com/CyinQuantum/cyin.git
cd cyin
npm ci
npm run dev        # builds into dist/ and serves it at http://localhost:4173
```

| Command | What it does |
|---|---|
| `npm run build` | Build the static site into `dist/` |
| `npm start` | Serve `dist/` at port 4173 |
| `npm run check` | Check every link, anchor and page in `dist/` |
| `npm run export` | Offline single-file and folder export into `export/` |
| `npm test` | Contract, adversarial and token-bond tests (needs [Foundry](https://getfoundry.sh)'s `anvil` on the PATH) |
| `npm run test:mldsa` | Solidity ML-DSA-44 verifier against the reference implementation |
| `npm run test:smoke` | Every page in Chromium on desktop and phone (needs Playwright) |
| `npm run chain` | Local copy of Robinhood Chain with the contracts deployed, for end-to-end testing |

## Configuration

Everything about the brand and network lives in [`site.config.json`](site.config.json):

| Key | Now | Fill in when |
|---|---|---|
| `brand`, `short`, `handle`, `tagline` | `CYIN` | – |
| `theme` | Quantum Violet, light and dark | – |
| `url` | empty | you have a domain (turns on canonical links, sitemap and link previews) |
| `ca`, `token` | empty, ticker `CYIN` | the CYIN token is deployed |
| `x` | empty ("coming soon") | the X account exists |
| `privy.appId` | empty (browser wallets) | you have your own Privy app for your domain |

Logo and icons are in `public/brand/` (`logo-mark.svg`, `app-icon.svg`). After changing the brand, run `node scripts/og-image.mjs` (with Playwright installed) to redraw the link previews and app icons, then build again.

## Publishing on GitHub Pages

CI tests every push. To publish the site from `main` after the tests pass: turn on GitHub Pages (Settings → Pages → Source: GitHub Actions), then add the repository variable `PUBLISH_PAGES` with the value `true` (Settings → Secrets and variables → Actions → Variables).

## Security

Report vulnerabilities privately through [GitHub's advisory form](https://github.com/CyinQuantum/cyin/security/advisories/new). See [SECURITY.md](SECURITY.md).

## Credits and license

CYIN is built on [Veriq Protocol](https://github.com/veriq-protocol/veriq-protocol) by the Veriq Protocol contributors, used under the MIT license. The [changelog](CHANGELOG.md) keeps Veriq Protocol's history below the CYIN changes.

Released under the [MIT license](LICENSE). Not financial advice. CYIN is not affiliated with Robinhood Markets, Inc. or with Veriq Protocol.
