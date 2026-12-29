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
| FeeVault | Elysium | Collects and splits the fees, buys the token back and burns it |
| TradeVault | HyperEVM | Owns the Hyperliquid account and places every order |

The part of the fees meant for positions reaches the Hyperliquid account through [Relay](https://relay.link), usually within seconds. The official bridge is the fallback and takes about a day.

## Fees

The creator picks a trading fee on Montra from 1% to 10%. Montra keeps 0.4% of the traded volume. The rest reaches the vault and is split there.

| Part | Share of vault fees |
| --- | --- |
| Perpsly | 10% |
| Creator | 0% to 30%, fixed at launch |
| Token | The rest, for positions, the reserve and buybacks |

Profit is not charged. All of it goes to buybacks.

## Positions

A creator picks one to ten markets and sets a direction, a leverage and a share of new margin for each. The shares make 100% and cannot change later. Profit, losses and the exchange's smallest order size move the real division away from them over time. One strategy covers all positions. The strategy sets how much of the fees buys the token back right away, how much waits in reserve for dips, and when part of a winning position is closed.

Hyperliquid does not accept orders under $10, so the first position opens once a token has earned enough fees.

## Silence

The bot signals that it is running at least once a day. If the signal stops:

| After | What becomes possible |
| --- | --- |
| 14 days | Anyone can close positions and send the funds back to Elysium |
| 30 days | Creators can take their fee stream back, and any ordinary wallet can trigger small buybacks |
