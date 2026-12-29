<p align="center">
  <img src="assets/header.webp" alt="Perpsly. Trading fees open perp positions. Profit buys the token back and burns it." width="100%">
</p>

<p align="center">
  <a href="https://perpsly.app"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="docs/how-it-works.md"><b>How it works</b></a> &nbsp;·&nbsp;
  <a href="docs/safety.md"><b>Safety and risks</b></a> &nbsp;·&nbsp;
  <a href="brand/README.md"><b>Brand</b></a>
</p>

Perpsly is a launchpad for tokens on [Elysium](https://elysium.kinetiq.xyz). A token's trading fees become the margin of perpetual positions on [Hyperliquid](https://hyperliquid.xyz), picked by its creator. When a position makes a profit, the profit buys the token back and burns it.

> [!NOTE]
> **In development.** Nothing is live and there is no token to buy. The website is a closed preview.

## How it works

<img src="assets/how-it-works.webp" alt="1. People trade the token on Montra and pay its trading fee. 2. The fees go to a vault that belongs to this one token. 3. The vault opens the positions its creator picked, at 5x or less. 4. Profit comes home, buys the token back and burns it." width="100%">

A creator launches a new token through [Montra](https://montramarkets.xyz) or connects one they already have, then picks up to ten markets: crypto, stocks, indices or commodities, long or short. [Read more](docs/how-it-works.md)

## Where the fees go

<img src="assets/fees.webp" alt="$1,000 traded at a 1% fee pays $10.00. Montra keeps $4.00, the token gets $4.50 for positions and buybacks, the creator $0.90 at a 15% share, and Perpsly $0.60." width="100%">

Perpsly takes a tenth of the fees that reach a vault and nothing from profit. The creator's share is set once, at launch, and shown on the token's page.

## What the contracts enforce

| Rule | What it means |
| --- | --- |
| **Separate vaults** | Every token has its own. A loss in one does not touch the others |
| **No withdrawals by the bot** | It chooses when to trade. It has no way to send funds to itself |
| **Fixed terms** | Markets, direction, leverage and the creator's share cannot change after launch |
| **5x at most** | With isolated margin only |
| **A way out** | If the bot goes silent, anyone can close positions, and creators can take their fees back |

These limits reduce risk. They do not remove it: positions can be liquidated, and fees put into them can be lost. [Safety and risks](docs/safety.md)

## Status

- [x] Vault contracts, tested against copies of the live networks
- [x] Internal review
- [x] Website preview with live markets and wallets
- [ ] Test with real funds on mainnet
- [ ] Trading bot
- [ ] Contract source published
- [ ] Launch

## License

All rights reserved. Perpsly is not affiliated with Elysium, Kinetiq, Hyperliquid or Montra.
