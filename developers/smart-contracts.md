---
description: Smart contract addresses for Player Tokens on Base
icon: file-contract
---

# Smart Contracts

Player Tokens use these contracts on **Base mainnet (chain ID 8453)**:

| Contract | What it does | Address |
| --- | --- | --- |
| **Player Token Factory** | Creates and keeps a list of football player tokens | [`0x913D5E3852F8b173c4672fDf84B8D0bCD873bAFc`](https://basescan.org/address/0x913D5E3852F8b173c4672fDf84B8D0bCD873bAFc) |
| **Player Market Factory** | Creates and keeps a list of their bonding curves | [`0xc90744467c4b96087698C42227c89F52fbb45a61`](https://basescan.org/address/0xc90744467c4b96087698C42227c89F52fbb45a61) |
| **Mint Gateway** | Limits how many new tokens can be minted each week | [`0x5CDf4263a58419EC043064131753D55A5C5f52A9`](https://basescan.org/address/0x5CDf4263a58419EC043064131753D55A5C5f52A9) |
| **USDC** | The currency used to trade Player Tokens | [`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`](https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) |

Each player token and bonding curve has its own address. Some earlier tokens were created with older contracts, so their rules and permissions may be different.

{% hint style="warning" %}
Always check a contract's address before you use it. A listing here doesn't mean that a contract has been audited, that a token is available to trade, or that SVM or the athlete recommends it.
{% endhint %}

Performance Indexes don't have a real-money contract on Base mainnet yet. We'll add its address here when it launches. Predictions use Polymarket's contracts, so see Polymarket's documentation for those addresses.
