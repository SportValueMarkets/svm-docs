---
icon: sitemap
---

# Architecture

<figure><picture><source srcset="../.gitbook/assets/svm-ecosystem-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/svm-ecosystem.png" alt="The SVM app, the first operator, trades SVM's own Performance Indexes and Sport Tokens, run in the protocol, and lists Predictions beside them, with shared protocol services and a future DAO that will govern the protocol"></picture><figcaption><p>The SVM ecosystem</p></figcaption></figure>

SVM is built in two layers that can be run apart:

* **The protocol** is the infrastructure: the contracts of each market, the vaults that hold traders' collateral, settlement from SVM's scoring and sports data, and the rules for listings, fees and risk. The [SVM DAO](../svm-dao/governance.md) will govern it.
* **The operator** runs the venue on top: the SVM app, accounts and identity checks (KYC), support, marketing and market making. SVM, the company, is the first operator, and others will be able to run a venue on the same protocol.

Today SVM, the company, runs both layers. One account trades every market SVM lists, and each market runs in its own way, as set out below.

### SVM app: the first operator

The SVM app provides one account, portfolio and rewards system for every market. Free-to-play coins are kept separate from real money. For real money, users connect a wallet or have one made for them.

**Points and rewards:** One points system connects trading, missions, referrals, leaderboards and community activity across every market.

### Predictions

Prediction markets trade from the same account as every other product. Where SVM lists a third party's markets, that venue matches real-money trades, settles markets and decides results under its own rules. Free-to-play trades use its live prices and results, but they aren't sent to it.

### Performance Indexes

**Index service:** This uses match scores to move each index.

**Trading engine:** This processes trades, funding, liquidation and limits for each index market.

**Index vaults:** A vault for each sport holds traders' collateral and pays out positions. Real-money trading uses USDC, with vault movements recorded publicly on-chain.

### Sport Tokens

**Sport Tokens:** These are ERC-20 tokens with limited minting, one for each athlete SVM lists. They run on Base. Holders can use compatible wallets and exchanges.

**Issuance Contract:** This manages the first token sale through a bonding curve. Not all tokens are sold. The treasury keeps some, including tokens that can be used to provide liquidity on a DEX.

**Mint Gateway:** This limits how many new tokens can be minted each week. It supports the weekly mint and burn.

**DEX:** After the bonding curve, tokens trade on decentralized exchanges, starting with Uniswap.

### Shared protocol services

**Stats Providers:** Specialized companies supply real-world events and player statistics.

**Scoring:** This turns statistics into match scores. The scores are used for Performance Indexes and Sport Token rewards.

**Market rules:** The protocol sets the rules for listing a market, its fees and its risk limits. The DAO will govern them.

### $SVM, the DAO and the treasury

In the future, $SVM holders will govern the protocol, SVM's part of every product, through the [DAO](../svm-dao/governance.md). Operators run the venue on top of it. The DAO treasury will hold its share of protocol revenue and help fund the ecosystem. Traders' collateral is kept separate.
