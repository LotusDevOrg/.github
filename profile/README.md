<p align="center"><img src="https://raw.githubusercontent.com/LotusDevOrg/lotusd-releases/main/.github/banner.png" alt="Lotus" width="640"></p>

# Lotus (XPI)

**Peer-to-peer digital cash, mined with proof of work. Mainnet has been running since 21 June 2021.**

[Website](https://lotusia.network) · [Download](https://lotusia.network/downloads/) · [Web wallet](https://lotusia.network/wallet/) · [Explorer](https://lotusia.network/explorer/) · [Documentation](https://lotusia.network/docs/) · [Network status](https://status.givelotus.org) · [Telegram](https://t.me/givelotus_spread_flowers)

[![Network](https://status.givelotus.org/badge/status.svg)](https://status.givelotus.org) [![Mainnet](https://status.givelotus.org/badge/mainnet.svg)](https://status.givelotus.org) [![Latest release](https://status.givelotus.org/badge/release.svg)](https://github.com/LotusDevOrg/lotusd-releases/releases/latest) [![Uptime 90 days](https://status.givelotus.org/badge/uptime-90d.svg)](https://status.givelotus.org)

## What works on mainnet today

| | |
|---|---|
| **Payments accepted in about a second** | Three of five notaries sign that they saw a payment first and know of no conflicting one. Anyone can check these receipts, and read [the live figures](https://pool.givelotus.org/api/v1/finality/status). A block then settles the payment. [How it works, and what it doesn't promise](https://lotusia.network/docs/finality/) |
| **Mining for everyone** | Mine with a graphics card, or with Bitcoin, eCash, Bitcoin Cash and Litecoin machines while they mine their own chain (since 16 December 2026). [GPU miner](https://lotusia.network/docs/gpu-miner/) · [Merged mining](https://lotusia.network/docs/merged-mining/) · [Pool](https://lotusia.network/docs/pool/) |
| **RANK** | Burn XPI to vote for or against profiles, posts and anything else with a name. Votes are public and nobody can remove them. [Documentation](https://lotusia.network/docs/rank/) |
| **Tokens, NFTs and launch pools** | Create, send and trade them from the wallet. [Tokens](https://lotusia.network/docs/nft/) · [Launch pools](https://lotusia.network/docs/launch/) |
| **Contracts and games** | Coins locked by rules instead of only a key, and games settled by scripts. [Contracts](https://lotusia.network/docs/contracts/) · [Games](https://lotusia.network/docs/games/) |
| **Messages and names** | Write to an address or to a name registered on chain. [Messages](https://lotusia.network/docs/voix/) · [Names](https://lotusia.network/docs/names/) |
| **A node in your browser** | Our web pages talk to the network directly: the page itself is a light node. [Documentation](https://lotusia.network/docs/browser-node/) |

## Get it

| App | For |
|---|---|
| [Lotus Desktop](https://lotusia.network/downloads/) | Windows, macOS, Linux: wallet, mining, RANK, messages, with its own light node |
| [Browser extension](https://chromewebstore.google.com/detail/lotus-rank/hfajpedcolfmkhgkfhcjlnkabjjakajm) | Chrome; [Firefox file](https://github.com/LotusDevOrg/lotusd-releases/releases/latest) |
| [Phone app](https://lotusia.network/downloads/#phone) | Android |
| [Web wallet](https://lotusia.network/wallet/) | Any browser. Your keys never leave it |
| [Node `lotusd`](https://github.com/LotusDevOrg/lotusd-releases) | Linux, Windows, macOS, Docker, with a web interface, an explorer and an API |

Every release lists its checksums, and the list is signed.

## Build on Lotus

- **[Add a website to RANK](https://github.com/LotusDevOrg/lotus-extension-modules)**: write the module that puts vote buttons on a site's own pages, in the browser extension. No access to anything else is needed.
- **[Social networks of RANK](https://github.com/LotusDevOrg/lotus-networks)**: one data file per network says what a link points at. Add a network, or a link that is read wrongly, with its test case.
- [Quick start for developers](https://lotusia.network/docs/dev-quickstart/)
- [Take payments on any web page](https://lotusia.network/docs/rankbutton/)
- [The browser node library](https://lotusia.network/docs/browser-node-library/)
- [Node API](https://lotusia.network/docs/developers/) and [RANK API](https://lotusia.network/docs/api-rank/)

## Facts you can check

| | |
|---|---|
| Genesis block | 21 June 2021, 03:31:00 UTC, `000000000abc0cde58ee7e919d3d4de183e6844add1fd5d14b4eac89d958f470` |
| One block every | 2 minutes, with the difficulty adjusted at each block |
| Current height, difficulty, supply | [Explorer](https://lotusia.network/explorer/) |
| Address format | `lotus_…` |
