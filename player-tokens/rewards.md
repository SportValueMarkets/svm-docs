---
icon: fire
---

# Holder Rewards

Player Token holders are rewarded with points and a weekly mint and burn.

{% hint style="info" %}
The numbers on this page are the current settings, and they may change.
{% endhint %}

### Points for holders

Each week, SVM rewards people who hold tokens of top-performing players:

* In each sport, the 10 tokens whose players had the highest scores the week before qualify, as long as each player scored at least 1.
* To earn points, you must have traded a player token during the scored week and hold a qualifying token when balances are recorded.
* Your points depend on how many tokens you hold and the player's rank.
* Each person has a weekly limit.

### Weekly mint and burn

The mint and burn uses real-world performance to change token supply. It runs **once a week, separately for each sport**. Money from one sport isn't used for another.

{% hint style="info" %}
The mint and burn is paused at the moment.
{% endhint %}

1. **Rank:** listed, tradable tokens are ranked by their players' scores from the week before.
2. **Mint:** for each token **outside the top 10**, new tokens equal to **0.1% of its supply** are minted, within its weekly limit.
3. **Sell:** the new tokens are sold for USDC.
4. **Support the treasury:** **10%** of the USDC goes to the treasury.
5. **Buy:** the rest buys the **top 10** tokens. Those with higher scores get a larger share.
6. **Burn:** the tokens bought in step 5 are permanently burned.

Trades have slippage limits. If no top-10 token has a score above zero, there are no purchases or burn that week, and the money set aside for them stays in that sport's buyback wallet.

#### Example

In one sport, selling the new tokens raises **1,000 USDC**:

* **100 USDC** goes to the treasury.
* **900 USDC** is used to buy top-10 tokens.
* The top 10 scores add up to 600. A token whose player scored 60 gets 10% of the money, so **90 USDC** is used to buy it. Those tokens are then burned.

#### What this means for holders

* **Outside the top 10:** minting increases supply and dilutes holders. Selling the new tokens may also push the price down.
* **In the top 10:** purchases add demand, and burning reduces supply. **Neither guarantees a higher price.**
* Rankings change each week. A token can be in the top 10 one week and outside it the next.
