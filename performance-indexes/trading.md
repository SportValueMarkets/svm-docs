---
icon: arrow-trend-up
---

# Long and Short Trading

### Choose a side

* **Long:** you can gain if the price rises and lose if it falls.
* **Short:** you can gain if the price falls and lose if it rises.

You will choose an amount, how much leverage to use and the worst price you'll accept. The ticket will show the estimated price, fee, funding and liquidation level before you confirm. You will be able to close the position while trading is open.

### Leverage

Leverage will be optional. The planned choices are **1×, 2×, 3× and 5×**, with lower limits for larger positions. A 3× position will be about three times the size of your margin, which is the money backing it. **Leverage increases both gains and losses.**

#### Example

You put 100 coins into a 3× long. This example uses the planned trading fee of 0.25% of the position's value, charged when you open it and again when you close it.

| | Price rises 5% | Price falls 5% |
| --- | ---: | ---: |
| Margin after the opening fee | 99.26 | 99.26 |
| Position value | 297.77 | 297.77 |
| Gain or loss | +14.89 | −14.89 |
| Closing fee | −0.78 | −0.71 |
| **Returned to you** | **113.36** | **83.66** |

The price change is from your entry price to your exit price. Funding isn't included, and amounts are rounded.

### Match windows

Trading on an index will pause before a match and reopen after the match has been applied. If the data isn't ready in time, the match won't count and trading will reopen. This will stop people from trading on team news or a result before the index reflects it. You won't be able to open or close a position during the pause, but you will still be able to add margin.

### Funding

Funding will help keep the market price close to the index. Traders on the side that has pushed the price away from the index will pay funding. Traders on the other side will receive it. The receiving side will never get more than the other side pays.

The plan is for funding to build up at a daily rate, with a maximum limit.

### Margin and liquidation

If losses, fees and funding reduce your margin too far, part or all of your position may be closed. This is called **liquidation**. We plan to check margin using the index and a limited version of the market price, and to reduce a position in stages where possible. Leverage will also be limited going into a match.

You will be able to add margin to a position. We also plan to send a margin call when a position gets close to liquidation, but a large move after a match could happen without warning. **You will be able to lose all the margin in a position, including any you add, but no more than that.**

### Protecting the market

Each sport will have a vault that holds traders' margin and pays out positions. House capital, an insurance fund, and limits on traders and positions are planned to help protect it. If those protections run out, some profitable positions may be closed early to cover a shortfall. This is called **auto-deleveraging**.

### Real-money trading

Real-money trading in **USDC** is planned using a vault on Base. It will open only:

* where it is legally allowed
* after the legal review, contract audit and key-security work are complete
* to people who meet the eligibility rules

There is no launch date. The plan is for free to play and real money to use the same trading rules, so people can learn with coins first. Being able to trade with coins won't mean that someone is eligible to use real money. Vault movements will be recorded publicly on-chain, and users will have a way to request their money if SVM stops responding.

### Risks

* Leverage, fees, funding and price changes can quickly reduce your margin.
* You won't be able to close a position while trading is paused for a match. One result could lead to liquidation.
* A large trade may get a worse price. Markets may also reach their limits, be paused or be removed.
* Data can be late or wrong, and later corrections won't change an index.
* Real-money trading will also carry legal, smart-contract, stablecoin, network and wallet risks.
