# How it works

## Launching

There are two ways in.

- **New token.** It is created on Montra, paired with HYPE, and its creator fees point at its vault from the first trade.
- **Existing token.** The wallet that receives a Montra token's fees hands them to a vault. This works for tokens paired with HYPE whose fees go to one ordinary wallet. Tokens that split their fees or pay their holders cannot be connected.

Joining is permanent, so holders know that the fees keep working for the token. The exception is described under [silence](#silence).

## The vault pair

Every token has two contracts, and their addresses follow from the token's terms.

| Contract | Network | Job |
| --- | --- | --- |
| FeeVault | Elysium | Collects and splits the fees and the profit, buys the token back and burns it |
| TradeVault | HyperEVM | Owns the Hyperliquid account and places every order |

The part of the fees meant for positions reaches the Hyperliquid account through [Relay](https://relay.link), usually within seconds. The official bridge is the fallback and takes about a day.

## Fees

The creator picks a trading fee on Montra from 1% to 10%. Montra keeps 0.4% of the traded volume. The rest reaches the vault and is split there.

| Part | Share of vault fees |
| --- | --- |
| Perpsly | 10% |
| Creator | 0% unless the creator chose more at launch, up to 90% |
| Positions | The rest |

## Profit

Losses are made up first. What is left is real profit, and Perpsly takes nothing from it.

| Part | Share of real profit |
| --- | --- |
| Buys the token back and burns it | 80% |
| Creator | 20% |

The token is only bought back with money the positions made, so there are no buybacks before the first profit.

## Positions

A creator picks one to ten markets and sets a direction, a leverage and a share of new margin for each. The shares make 100% and cannot change later. Profit, losses and the exchange's smallest order size move the real division away from them over time.
One strategy covers all positions. It is part of the terms, so it cannot change after launch, and it only decides how they are run:

| Strategy | In positions at once | Kept for dips | Dip buys | Takes profit |
| --- | --- | --- | --- | --- |
| Steady | 75% | 25% | 6, add margin | 33% at +15% |
| Balanced | 80% | 20% | 4, first buy more, then add margin | 20% at +25% |
| Degen | 100% | None | None | 10% at +100% |

A creator can also set these numbers by hand.

Hyperliquid does not accept orders under $10, so the first position opens once a token has earned enough fees.

## Silence

The bot signals that it is running at least once a day. If the signal stops:

| After | What becomes possible |
| --- | --- |
| 14 days | Anyone can close positions and send the funds back to Elysium |
| 30 days | Creators can take their fee stream back, and any ordinary wallet can trigger small buybacks |
