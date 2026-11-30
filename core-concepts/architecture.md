---
icon: sitemap
---

# Architecture

<figure><picture><source srcset="../.gitbook/assets/svm-ecosystem-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/svm-ecosystem.png" alt="The SVM app will connect Predictions, Performance Indexes and Player Tokens to their markets, shared data, rewards and future DAO"></picture><figcaption><p>Our vision for the SVM ecosystem</p></figcaption></figure>

One app will bring all three products together, but each product will run its market in a different way.

### SVM app

The SVM app will provide one account, portfolio and rewards system. Free-to-play coins will be kept separate from real money. For real money, users will be able to connect a wallet or have one made for them.

### Predictions

SVM will connect fans to Polymarket's sports markets. For real money, Polymarket will match trades, settle markets and decide results, using the Polygon network. Free-to-play trades will use Polymarket's live prices and results, but they won't be sent to Polymarket.

### Performance Indexes

**Index service:** This will use match scores to move each index.

**Trading engine:** This will process trades, funding, liquidation and limits for each index market.

**Index vaults:** A vault for each sport will hold traders' collateral and pay out positions. Real-money trading is planned to use USDC, with vault movements recorded publicly on Base.

### Player Tokens

**Player Tokens:** These will be ERC-20 tokens with limited minting. They will start on Base and may be made available on other networks later. Holders will be able to use compatible wallets and exchanges.

**Issuance Contract:** This will manage the first token sale through a bonding curve. Not all tokens will be sold. The treasury will keep some, including tokens that can be used to provide liquidity on a DEX.

**Mint Gateway:** This will limit how many new tokens can be minted each week. It will support the weekly mint and burn.

**Token Vault (future):** This will hold staked player tokens. Staked tokens may qualify for performance bonuses. There will be one vault for each player token contract.

**Rewards Pool (future):** This will pay staking bonuses. It may be funded by the treasury, staking fees and liquidity fees, depending on the final plan.

**DEX:** After the bonding curve, tokens will trade on decentralized exchanges, starting with Uniswap. Over time, we plan to add more exchanges and networks.

### Shared services

**Stats Providers:** Specialized companies will supply real-world events and player statistics.

**Scoring:** This will turn statistics into match scores. The scores will be used for Performance Indexes and Player Token rewards. They won't decide Prediction results.

**Oracles (future):** Oracles connect blockchains to the outside world. Relying on a single oracle would create a centralization risk, so the plan is to use a decentralized service such as Chainlink. Polymarket will continue to use its own process to resolve its markets.

**Points and rewards:** One points system will connect trading, missions, referrals, leaderboards and community activity.

### $SVM, the DAO and the treasury

In the future, $SVM holders will help guide SVM's part of all three products through the [DAO](../svm-dao/governance.md). The DAO treasury will hold its share of protocol revenue and help fund the ecosystem. Traders' collateral will be kept separate.
