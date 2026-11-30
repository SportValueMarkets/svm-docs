---
icon: right-left
---

# Trading Tokens

SVM will use both a Bonding Curve and an AMM (Automated Market Maker) because they will serve two completely different stages of a token's lifecycle: the Birth (fair launch) and the Adult Life (open market trading).

Think of the Bonding Curve as a "protected nursery" for new tokens and the AMM as the "open ocean" once they are strong enough to swim on their own.

### 1. The Bonding Curve: The "Nursery"

When trading first opens, a new player token will trade on a bonding curve. The [Token Issuance](token-issuance.md) page describes it in detail.

### Why use a Bonding Curve?

* No Initial Liquidity Needed: In a traditional launch, a creator must provide thousands of dollars in "seed" liquidity to start a liquidity pool. With a bonding curve, the smart contract will be the liquidity. You will buy from the contract and sell back to the contract.
* Fair Launch: Everyone will trade on the same curve. Early buyers may get a better price, but the price discovery will be transparent and automated.
* Buyers will be able to sell back (for a fee) if they need to, even before the token graduates, as long as trading is open and the curve has enough USDC.



### 2. The AMM: The "Open Ocean" (Post-Graduation)

Once enough people buy the token and it hits a defined market cap (around $100,000), the bonding curve will "complete" or "graduate." At this point, the token will move to an AMM (initially Uniswap, and then any other exchange).

### Why move to an AMM?

* Decentralized Trading: Once on an AMM, the token can be listed on other DEXes (Decentralized Exchanges) or even centralized exchanges willing to list it.
* Permanent Liquidity: SVM will take the USDC raised during the bonding curve phase, pair it with the remaining tokens, and deposit it into the AMM.
* Standardization: Most of the DeFi world (bots, charts, wallets) is built to read AMM pools. Moving to an AMM will make the token "official" and easier to use with crypto tools.

### Before you trade

Each trade will show the expected amount, the fee and the minimum amount you will receive. Large trades can move the price. Bonding curves and pools may have limited liquidity, so you may not always be able to sell when you want or at the price you expect.
