---
icon: layer-group
---

# Token Issuance

The protocol will issue crypto tokens (ERC-20 on EVM-compatible chains) that represent athletes in different sports (football, basketball, etc). We call them player tokens. They will start on Base.

### Supply

Each player token is planned to start with **100 million tokens**. The planned split is:

| Where the tokens will go | Share | What they will be for |
| --- | ---: | --- |
| Issuing wallet | 50% | Tokens for the bonding curve |
| Treasury | 40% | Long-term reserve, including liquidity and other ecosystem needs |
| Airdrop wallet for that sport | 10% | Rewards and airdrops |

**Minting will be limited, not fixed.** After launch, new tokens will be minted through a smart contract with a weekly limit for each token. The planned limit will start at **1% of supply a week**, based on the supply when the first mint of that week takes place. The contract won't allow a limit above **10% a week**.

Minting will support the [weekly mint and burn](rewards.md#weekly-mint-and-burn) and other approved needs. It will increase supply, while burning will reduce it. These are planned starting settings and may change before launch.

### The bonding curve

How can tokens be introduced to the market? One way is an auction system. But we found it can be hard to bootstrap liquidity with auctions. We plan to use a bonding curve for the initial token sale. A bonding curve is a mathematical formula that links a token's price to the reserves in a smart contract.

SVM plans to use a **constant-product curve**:

**(Virtual USDC + real USDC) × token reserve = a constant, before fees**

* Buying will add USDC and remove tokens, so the price will rise.
* Selling will add tokens and remove USDC, so the price will fall.
* The virtual USDC will help set the starting price. It won't be money available to pay sellers.

After this first stage, tokens can be traded on a secondary market. See [Trading Tokens](trading-tokens.md).

### Planned issuance process

1. The community will vote on which new player tokens to issue.
2. If all conditions are met, including a reliable source of data, an authorized wallet will create the token.
3. The first 100 million tokens will be split as shown above.
4. Tokens from the issuing wallet will be added to the bonding curve, and the sale will open.
5. When the curve closes, its remaining assets will go to the treasury, which will provide liquidity on a DEX.

Admin permissions will use a multisignature wallet. As the [SVM DAO](../svm-dao/governance.md) develops, it will help guide how those permissions are used.
