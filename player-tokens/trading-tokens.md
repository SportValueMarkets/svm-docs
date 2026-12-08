---
icon: right-left
---

# Trading Tokens

SVM uses both a Bonding Curve and an AMM (Automated Market Maker) because they serve two completely different stages of a token's lifecycle: the Birth (fair launch) and the Adult Life (open market trading).

Think of the Bonding Curve as a "protected nursery" for new tokens and the AMM as the "open ocean" once they are strong enough to swim on their own.

### 1. The Bonding Curve: The "Nursery"

When trading first opens, a new player token trades on a bonding curve. The [Token Issuance](token-issuance.md) page describes it in detail.

### Why use a Bonding Curve?

* No Initial Liquidity Needed: In a traditional launch, a creator must provide thousands of dollars in "seed" liquidity to start a liquidity pool. With a bonding curve, the smart contract is the liquidity. You buy from the contract and sell back to the contract.
* Fair Launch: Everyone trades on the same curve. Early buyers may get a better price, but the price discovery is transparent and automated.
* Buyers can sell back (for a fee) if they need to, even before the token graduates, as long as trading is open and the curve has enough USDC.

### 2. The AMM: The "Open Ocean" (Post-Graduation)

Once enough people have bought the token, SVM closes the bonding curve, and the token "graduates." At this point, it moves to an AMM (Uniswap first, and then any other exchange).

### Why move to an AMM?

* Decentralized Trading: Once on an AMM, the token can be listed on other DEXes (Decentralized Exchanges) or even centralized exchanges willing to list it.
* Permanent Liquidity: SVM takes the USDC raised during the bonding curve phase, pairs it with the remaining tokens, and deposits it into the AMM.
* Standardization: Most of the DeFi world (bots, charts, wallets) is built to read AMM pools. Moving to an AMM makes the token "official" and easier to use with crypto tools.

### Before you trade

Each trade shows the expected amount, the fee and the minimum amount you receive. Large trades can move the price. Bonding curves and pools may have limited liquidity, so you may not always be able to sell when you want or at the price you expect.
