---
icon: layer-group
---

# Token Issuance

The protocol issues crypto tokens (ERC-20 on EVM-compatible chains) that represent athletes in different sports (football, basketball, etc). We call them player tokens. They run on Base.

### Supply

Each player token starts with **100 million tokens**, split like this:

| Where the tokens go | Share | What they are for |
| --- | ---: | --- |
| Issuing wallet | 50% | Tokens for the bonding curve |
| Treasury | 40% | Long-term reserve, including liquidity and other ecosystem needs |
| Airdrop wallet for that sport | 10% | Rewards and airdrops |

**Minting is limited, not fixed.** After launch, new tokens are minted through a smart contract with a weekly limit for each token. The limit starts at **1% of supply a week**, based on the supply when the first mint of that week takes place. The contract doesn't allow a limit above **10% a week**.

Minting supports the [weekly mint and burn](rewards.md#weekly-mint-and-burn) and other approved needs. It increases supply, while burning reduces it.

### The bonding curve

How can tokens be introduced to the market? One way is an auction system. But we found it can be hard to bootstrap liquidity with auctions. So we use a bonding curve for the initial token sale. A bonding curve is a mathematical formula that links a token's price to the reserves in a smart contract.

SVM uses a **constant-product curve**:

**(Virtual USDC + real USDC) × token reserve = a constant, before fees**

* Buying adds USDC and removes tokens, so the price rises.
* Selling adds tokens and removes USDC, so the price falls.
* The virtual USDC helps set the starting price. It isn't money available to pay sellers.

After this first stage, tokens can be traded on a secondary market. See [Trading Tokens](trading-tokens.md).

### Issuance process

1. SVM chooses which new player tokens to issue. Once the [SVM DAO](../svm-dao/governance.md) is running, the community will vote on them.
2. If all conditions are met, including a reliable source of data, an authorized wallet creates the token.
3. The first 100 million tokens are split as shown above.
4. Tokens from the issuing wallet are added to the bonding curve, and the sale opens.
5. When the curve closes, its remaining assets go to the treasury, which provides liquidity on a DEX.

Admin permissions use a multisignature wallet. As the [SVM DAO](../svm-dao/governance.md) develops, it will help guide how those permissions are used.
