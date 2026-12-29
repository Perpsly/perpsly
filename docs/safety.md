# Safety and risks

The contracts are a prototype. They have been reviewed by the team that wrote them and have **not** been audited by anyone independent.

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

## Before launch

- A test with real funds on mainnet
- A second review round
- The contract source published in full
