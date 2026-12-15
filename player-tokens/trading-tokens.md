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

When SVM decides a token is ready, it closes the bonding curve and the token "graduates." Closing a curve is permanent. Its remaining reserves go to SVM's treasury, which opens a Uniswap V3 pool for the token against USDC and provides the pool's liquidity. From then on, the SVM app trades the token in that pool, and the **Trade token** panel shows the venue as **Uniswap V3**.

### Why move to an AMM?

* Open market: the pool's price comes from trading, not from a formula, and anyone can trade in it.
* Liquidity from the treasury: the treasury's position in the pool keeps the token tradable after the curve closes.
* Standardization: player tokens are standard ERC-20 tokens on Base, and most of the DeFi world (bots, charts, wallets) is built to read Uniswap pools, so the token works with common crypto tools.

### Before you trade

Each trade shows the expected amount, the fee and the minimum amount you receive. Large trades can move the price. Bonding curves and pools may have limited liquidity, so you may not always be able to sell when you want or at the price you expect.
