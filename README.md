# btc Domain Manager (PWA)

A single-file Progressive Web App for managing BNS `.btc` names on Ethereum.

**Open inside MetaMask Mobile's Web3 browser** (or Coinbase Wallet, Trust, Rainbow,
Brave's wallet, etc.) for the smoothest experience — `window.ethereum` is injected
by the wallet, so connect + sign happen in-place without any deep-linking, app
switching, or WalletConnect relay.

## Features

- Connect any injected wallet (MetaMask, Coinbase Wallet, Trust, Rainbow)
- Read-only browse: enter any address to view its `.btc` portfolio
- Auto-discovery: scans Transfer events on the BNS BaseRegistrar to find owned names
- Per-name detail view: NFT owner, registry owner, resolver, `addr`, contenthash,
  text records, expiry, tokenId, namehash
- Transfer flow (`safeTransferFrom`) with `.eth` / `.btc` recipient resolution
- Set records flow:
  - Inline single-row edit (tap a row) — direct setX, one signature
  - "Edit all records" — multicall, all changes in one signature
- Renewal flow with live `rentPrice` quotes for 1 / 2 / 5 years
- One-tap IPFS contenthash encoding via [`content-hash`](https://www.npmjs.com/package/content-hash)

## Verified contract suite (Ethereum mainnet)

```
BaseRegistrar (NFT):  0x457efd33def0bff2dfe33089d385898d919d3a10
BNS Registry:         0x799f64ec92e82cc1ec504b53dd79b3e2ea92396b
Public Resolver:      0xbbb50544abb041ec04b1b0de68eac6aad3787e56
RegistrarController:  0x7d311ccb3b4f5006a1215418bfc45961fc5609e4
```

## Structure

This is a single static HTML page that pulls `ethers@6` and `content-hash@2`
from a CDN at runtime. No build step. To deploy, copy `index.html` and
`manifest.webmanifest` to any static host.
