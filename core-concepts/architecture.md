---
icon: sitemap
---

# Architecture

<figure><picture><source srcset="../.gitbook/assets/svm-ecosystem-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/svm-ecosystem.png" alt="The SVM app, the first operator, will trade SVM's own Performance Indexes and Sport Tokens, run in the protocol, list Predictions and planned products beside them, with shared protocol services and a future DAO that governs the protocol"></picture><figcaption><p>Our vision for the SVM ecosystem</p></figcaption></figure>

SVM will be built in two layers that can be run apart:

* **The protocol** is the infrastructure: the contracts of each market, the vaults that hold traders' collateral, settlement from SVM's scoring and sports data, and the rules for listings, fees and risk. The [SVM DAO](../svm-dao/governance.md) will govern it.
* **The operator** runs the venue on top: the SVM app, accounts and identity checks (KYC), support, marketing and market making. SVM, the company, will be the first operator, and others will be able to run a venue on the same protocol.

Today SVM, the company, runs both layers. One account will trade every market SVM lists, and each market will run in its own way, as set out below.

### SVM app: the first operator

The SVM app will provide one account, portfolio and rewards system for every market. Free-to-play coins will be kept separate from real money. For real money, users will be able to connect a wallet or have one made for them.

**Points and rewards:** One points system will connect trading, missions, referrals, leaderboards and community activity across every market.

### Predictions

Prediction markets will trade from the same account as every other product. Where SVM lists a third party's markets, that venue will match real-money trades, settle markets and decide results under its own rules. Free-to-play trades will use its live prices and results, but they won't be sent to it.

### Performance Indexes

**Index service:** This will use match scores to move each index.

**Trading engine:** This will process trades, funding, liquidation and limits for each index market.

**Index vaults:** A vault for each sport will hold traders' collateral and pay out positions. Real-money trading is planned to use USDC, with vault movements recorded publicly on Base.

### Sport Tokens

**Sport Tokens:** These will be ERC-20 tokens with limited minting: one for each athlete SVM lists to start with, and later one for each team. They will start on Base and may be made available on other networks later. Holders will be able to use compatible wallets and exchanges.

**Issuance Contract:** This will manage the first token sale through a bonding curve. Not all tokens will be sold. The treasury will keep some, including tokens that can be used to provide liquidity on a DEX.

**Mint Gateway:** This will limit how many new tokens can be minted each week. It will support the weekly mint and burn.

**Token Vault (future):** This will hold staked sport tokens. Staked tokens may qualify for performance bonuses. There will be one vault for each sport token contract.

**Rewards Pool (future):** This will pay staking bonuses. It may be funded by the treasury, staking fees and liquidity fees, depending on the final plan.

**DEX:** After the bonding curve, tokens will trade on decentralized exchanges, starting with Uniswap. Over time, we plan to add more exchanges and networks.

### Shared protocol services

**Stats Providers:** Specialized companies will supply real-world events and player statistics.

**Scoring:** This will turn statistics into match scores. The scores will be used for Performance Indexes and Sport Token rewards.

**Oracles (future):** Oracles connect blockchains to the outside world. Relying on a single oracle would create a centralization risk, so the plan is to use a decentralized service such as Chainlink. Third-party venues will keep their own processes for resolving their markets.

**Market rules:** The protocol will set the rules for listing a market, its fees and its risk limits. The DAO will govern them.

### $SVM, the DAO and the treasury

In the future, $SVM holders will govern the protocol, SVM's part of every product, through the [DAO](../svm-dao/governance.md). Operators will run the venue on top of it. The DAO treasury will hold its share of protocol revenue and help fund the ecosystem. Traders' collateral will be kept separate.
