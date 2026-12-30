# Safety and risks

The contracts are on mainnet. They have been reviewed by the team that wrote them and have **not** been audited by anyone independent.

## Who can do what

| Role | Can | Cannot |
| --- | --- | --- |
| Bot | Trade within the limits below, buy back, move funds between a token's two vaults | Withdraw funds, or pick other markets, directions or leverage |
| Owner | Replace the bot, pause trading and buybacks, change the transfer route after three days' notice | Withdraw funds, or change a vault's terms |
| Creator | Withdraw their own share | Change the share, or touch the token's part |

## Limits in the contracts

| Limit | Value |
| --- | --- |
| Leverage | 5x at most, isolated margin only |
| Order price | Within 1% of the Hyperliquid oracle |
| Trading volume | At most three times the vault's full exposure per day |
| Buybacks | A daily budget, checked against the pool's recent price |

## What can go wrong

- **Liquidation.** Leveraged positions can lose everything put into them. A market can move faster than any strategy reacts.
- **A stolen bot key.** A thief could not withdraw, but could lose money through bad trades: up to about 15% of a vault's capital a day at 5x, until the key is replaced.
- **Strategy rules run off chain.** Taking profit, buying dips, dividing money between markets and working out the profit are done by the bot. The contracts do not enforce them, but they cap the creator's part at a fifth of all money that comes home.
- **Other systems.** Perpsly depends on Montra, Relay, Elysium's bridge and Hyperliquid. A failure in one of them can delay or lock funds.
- **Bugs.** Tests and reviews find many mistakes, never all of them.

## Contracts

| Contract | Network | Address |
| --- | --- | --- |
| Factory | Elysium and HyperEVM | `0xef8F26241734E369039755C16dA44deB74CE7C24` |
| FeeVault, copied for every token | Elysium | `0x39a58b720c01eD008adce61B93170f476E87e1c0` |
| TradeVault, copied for every token | HyperEVM | `0xc068801c2D55867dE2631bfe295dca394cE4341C` |

PLY, the launchpad's own token, is `0xB585B3976599175867B2e14aa5A457Cdd1CE592f` on Elysium.

The code of the contracts cannot be changed, and [all of it is public](https://github.com/Perpsly/perpsly-contracts). The first run with real funds, on 2026-12-30, opened and closed two small positions and brought the money home. It says nothing about large orders, liquidations or a busy exchange.

## Still open

- An independent audit
- An owner with several signatures instead of a single wallet
