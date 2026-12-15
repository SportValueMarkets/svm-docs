---
icon: arrow-trend-up
---

# Long and Short Trading

### Choose a side

* **Long:** you can gain if the price rises and lose if it falls.
* **Short:** you can gain if the price falls and lose if it rises.

You choose an amount, how much leverage to use and the worst price you'll accept. The ticket shows the estimated price, fee, funding and liquidation level before you confirm. You can close the position while trading is open.

### Leverage

Leverage is optional. The choices are **1×, 2×, 3× and 5×**, with lower limits for larger positions: in football, 5× is available up to 2,500 of exposure, 3× up to 10,000 and 2× up to 20,000, and larger positions use 1×. A 3× position is about three times the size of your margin, which is the money backing it. **Leverage increases both gains and losses.**

#### Example

You put 100 coins into a 3× long. The trading fee is 0.25% of the position's value, charged when you open it and again when you close it.

| | Price rises 5% | Price falls 5% |
| --- | ---: | ---: |
| Margin after the opening fee | 99.26 | 99.26 |
| Position value | 297.77 | 297.77 |
| Gain or loss | +14.89 | −14.89 |
| Closing fee | −0.78 | −0.71 |
| **Returned to you** | **113.36** | **83.66** |

The price change is from your entry price to your exit price. Funding isn't included, and amounts are rounded.

### During a match

Football player and team indexes keep trading while their matches are played. The index moves with each live update of the match, and the final score sets its level once the match is scored.

From 90 minutes before kickoff until the match is scored, new positions can use at most 3× leverage, and positions above 3× are reduced to 3× when this window opens, with no fee. Trading pauses only if the match data stops for 15 minutes or the match is stopped. You can't open or close a position during a pause, but you can still add margin, and funding and liquidation carry on.

### Funding

Funding helps keep the market price close to the index. Traders on the side that has pushed the price away from the index pay funding. Traders on the other side receive it.

Funding builds up every second, at a daily rate that depends on the premium: the gap between the market price and the index. It is capped at 0.29% of a position's exposure per day and settled when the position closes.

### Margin and liquidation

If losses, fees and funding reduce your margin to 5% of your position's size, the position is closed. This is called **liquidation**. You get a margin call when a position's value falls to 8% of its size, but a large move during a match can happen without warning.

Margin is checked against a price that follows the market, averaged over 15 minutes, but stays within 5% of the index. The check runs after every trade and every minute. A position is liquidated in parts, only as far as it needs to be, and each part pays a 1% fee to the sport's insurance fund. A large move can close the whole position at once.

You can add margin to a position. **You can lose all the margin in a position, including any you add, but no more than that.**

### Protecting the market

Each sport has a vault that holds traders' margin and pays out positions, with limits on each trader and on each side of a market. House capital and an insurance fund, which receives liquidation fees and part of the trading fees, add protection. New positions pause while a sport's vault is short of capital or at its exposure limit, but closing still works. If those protections run out, some profitable positions may be closed early, or have part of their profit held back, to cover a shortfall. This is called **auto-deleveraging**. These protections apply to coins and real money alike.

### Real-money trading

Real-money trading is in **USDC**, through an on-chain vault. It is open only:

* where it is legally allowed
* to people who meet the eligibility rules

Free to play and real money use the same trading rules, so you can learn with coins first. Being able to trade with coins doesn't mean that someone is eligible to use real money. Vault movements are recorded publicly on-chain, and you have a way to get your money back if SVM stops responding.

### Risks

* Leverage, fees, funding and price changes can quickly reduce your margin.
* You can't close a position while trading is paused during a match. The index can jump at a live update, which may come some minutes after the play on the pitch, and one update could lead to liquidation.
* A large trade may get a worse price. Markets may also reach their limits, be paused or be removed.
* Data can be late or wrong, and later corrections don't change an index.
* Real-money trading also carries legal, smart-contract, stablecoin, network and wallet risks.
