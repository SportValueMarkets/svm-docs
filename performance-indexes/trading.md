---
icon: arrow-trend-up
---

# Long and Short Trading

### Choose a side

* **Long:** you can gain if the price rises and lose if it falls.
* **Short:** you can gain if the price falls and lose if it rises.

You choose an amount, how much leverage to use and the worst price you'll accept. The ticket shows the estimated price, fee, funding and liquidation level before you confirm. You can close the position while trading is open.

### Leverage

Leverage is optional. The choices are **1×, 2×, 3× and 5×**, with lower limits for larger positions. A 3× position is about three times the size of your margin, which is the money backing it. **Leverage increases both gains and losses.**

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

### Match windows

Trading on an index pauses before a match - 90 minutes before kickoff in football - and reopens after the match has been applied. If the data isn't ready in time, the match doesn't count and trading reopens. This stops people from trading on team news or a result before the index reflects it. You can't open or close a position during the pause, but you can still add margin.

### Funding

Funding helps keep the market price close to the index. Traders on the side that has pushed the price away from the index pay funding. Traders on the other side receive it. The receiving side never gets more than the other side pays.

Most indexes charge funding once per match, capped at 2% of a position's value at the index. Some indexes charge it at a daily rate instead, with a daily cap.

### Margin and liquidation

If losses, fees and funding reduce your margin to 5% of your position's size, the position is closed. This is called **liquidation**. You get a margin call when a position gets close to that level, but a large move after a match can happen without warning.

On indexes with daily funding, margin is checked against a price that follows the market but stays within 5% of the index, a position may be reduced in stages, and leverage above 3× is reduced before a match.

You can add margin to a position. **You can lose all the margin in a position, including any you add, but no more than that.**

### Protecting the market

Each sport has a vault that holds traders' margin and pays out positions, with limits on each trader and on each side of a market. House capital and an insurance fund add protection. If those protections run out, some profitable positions may be closed early to cover a shortfall. This is called **auto-deleveraging**.

### Real-money trading

Real-money trading is in **USDC**, through an on-chain vault. It is open only:

* where it is legally allowed
* to people who meet the eligibility rules

Free to play and real money use the same trading rules, so you can learn with coins first. Being able to trade with coins doesn't mean that someone is eligible to use real money. Vault movements are recorded publicly on-chain, and you have a way to get your money back if SVM stops responding.

### Risks

* Leverage, fees, funding and price changes can quickly reduce your margin.
* You can't close a position while trading is paused for a match. One result could lead to liquidation.
* A large trade may get a worse price. Markets may also reach their limits, be paused or be removed.
* Data can be late or wrong, and later corrections don't change an index.
* Real-money trading also carries legal, smart-contract, stablecoin, network and wallet risks.
