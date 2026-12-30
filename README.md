<p align="center">
  <img src="assets/header.webp" alt="Perpsly. Leveraged token launchpad. Built on Elysium and Hyperliquid." width="100%">
</p>

<p align="center">
  <a href="https://perpsly.app"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://x.com/perpsly_app"><b>X</b></a> &nbsp;·&nbsp;
  <a href="docs/how-it-works.md"><b>How it works</b></a> &nbsp;·&nbsp;
  <a href="docs/safety.md"><b>Safety and risks</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Perpsly/perpsly-contracts"><b>Contracts</b></a> &nbsp;·&nbsp;
  <a href="brand/README.md"><b>Brand</b></a>
</p>

Perpsly is a leveraged token launchpad on [Elysium](https://elysium.kinetiq.xyz). A token's trading fees become the margin of perpetual positions on [Hyperliquid](https://hyperliquid.xyz), picked by its creator. When positions make a profit, most of it buys the token back and burns it.

> [!NOTE]
> **The site is open** at [perpsly.app](https://perpsly.app). The launchpad's own token is Perpsly, with the symbol **PLY**, live on Elysium since 2026-12-30. This is its only address: [`0xB585B3976599175867B2e14aa5A457Cdd1CE592f`](https://perpsly.app/token/0xb585b3976599175867b2e14aa5a457cdd1ce592f). Anything else under either name is fake. News comes only from [@perpsly_app](https://x.com/perpsly_app).

## How it works

<img src="assets/how-it-works.webp" alt="1. People trade the token on Montra and pay its trading fee. 2. The fees go to a vault that belongs to this one token. 3. The vault opens the positions its creator picked, at 5x or less. 4. Profit comes home, buys the token back and burns it." width="100%">

A creator launches a new token through [Montra](https://montramarkets.xyz) or connects one they already have, then picks up to ten markets: crypto, stocks, indices or commodities, long or short. [Read more](docs/how-it-works.md)

## Where the fees go

<img src="assets/fees.webp" alt="$1,000 traded at a 3% fee pays $30.00. Montra keeps $4.00, $23.40 goes to the token's positions and $2.60 to Perpsly. Of later profit, 80% burns the token and 20% goes to its creator." width="100%">

Perpsly takes a tenth of the fees that reach a vault and nothing from profit. The rest goes to the positions, unless the creator chose at launch to keep a part. That choice is fixed and shown on the token's page.

Real profit, after losses are made up, is split 80 to 20: most buys the token back and burns it, the rest rewards the creator.

## What the contracts enforce

| Rule | What it means |
| --- | --- |
| **Separate vaults** | Every token has its own. A loss in one does not touch the others |
| **No withdrawals by the bot** | It chooses when to trade. It has no way to send funds to itself |
| **Fixed terms** | Markets, direction, leverage, strategy and the creator's share cannot change after launch |
| **5x at most** | With isolated margin only |
| **A way out** | If the bot goes silent, anyone can close positions, and creators can take their fees back |

These limits reduce risk. They do not remove it: positions can be liquidated, and fees put into them can be lost. [Safety and risks](docs/safety.md)

## Status

- [x] Vault contracts, tested against copies of the live networks
- [x] Internal review, in two rounds
- [x] Website preview with live markets and wallets
- [x] Test with real funds on mainnet
- [x] Contracts deployed on Elysium and HyperEVM
- [x] Trading bot live
- [x] [Contract source published](https://github.com/Perpsly/perpsly-contracts)
- [x] Website open to everybody
- [x] [Launch of PLY](https://perpsly.app/token/0xb585b3976599175867b2e14aa5a457cdd1ce592f)

## License

All rights reserved. Perpsly is not affiliated with Elysium, Kinetiq, Hyperliquid or Montra.
