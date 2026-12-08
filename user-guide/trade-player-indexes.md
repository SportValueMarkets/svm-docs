---
icon: person-running
---

# Trade Player Indexes

Use coins to trade a football player's form. Go **long** if you expect the price to rise, or **short** if you expect it to fall. Check that **Free to play** is selected at the top of the page.

{% hint style="info" %}
Screenshots show our test app. Some features and figures may be different in the live app.
{% endhint %}

## Find a player

Select **Indexes**. You can search by name, club or league, or filter by country, league, club or national team.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-indexes.jpg" alt="Football player indexes with their level, 7-day change, funding, next match, and Long and Short buttons"><figcaption><p>Football player indexes</p></figcaption></figure></div>

| Column | What it shows |
| --- | --- |
| **Level** | The player's current form index |
| **7 days** | How much the index has changed in the past 7 days |
| **Funding** | The estimated rate. **/ day** means it's a daily rate; otherwise, it's for the next match |
| **Next match** | When the player's next match starts |

## Read an index

Select a player to see their chart and recent matches. Each counted match moves the index 10% of the way toward the player's match score.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index.jpg" alt="A player's form index, chart, market price, premium, daily funding and trading ticket"><figcaption><p>A player's index</p></figcaption></figure></div>

* **Form index** measures the player's form. Trading doesn't change it.
* **Market price** is moved by trading. When a match moves the index, the market price moves by the same percentage.
* **Premium** is how far the market price is above or below the index.

## Open a position

1. Sign in and choose **Long** or **Short**.
2. Choose **1×, 2×, 3× or 5×** leverage. The ticket shows the most you can use for your amount.
3. Enter at least **1 coin**.
4. Check the entry price, margin, fee, exposure, funding and liquidation level.
5. Choose a **price limit** of **0.5%, 1% or 2%**, then open your position.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index-ticket.jpg" alt="A ticket for a 2× long on Lamine Yamal with 100 coins, a 1% price limit, and its entry price, worst price, margin, fee, exposure, funding and liquidation margin price"><figcaption><p>Check the details before you trade</p></figcaption></figure></div>

The **price limit** is how far the price can move from the entry price shown. If your order can't fill within it, it doesn't fill at all. **Worst price** is the furthest price your order can fill at.

The fee comes out of the amount you enter, and the rest is your margin. In this example, 100 coins at 2× becomes 99.50 coins of margin, a 0.50 coin fee and 199 coins of exposure.

The fee is **0.25% of your position's exposure** when you open it. When you close it, the fee is 0.25% of its exit value. Higher leverage increases both gains and losses.

## During a match

In football, trading pauses **90 minutes before kickoff**. It reopens after the match has moved the index, or if SVM stops waiting for the match data. You can't open or close a position while trading is paused, but you can add margin.

### Funding

* **Live app:** funding is charged once per match, when trading pauses. The most a position can be charged is **2% of its value at the index** per match.
* **Test app:** some indexes charge funding at a daily rate instead. It builds up over time, and the ticket shows **Funding per day**. Indexes that haven't switched still charge it once per match.

If the market price has been above the index on average, long positions pay. If it has been below, short positions pay. The other side receives the funding, but never more than was paid.

## Add margin or close a position

You can see your open positions on the player's index page and in your portfolio. You can close a position from either page, but you can only add margin on the index page.

### Add margin

Adding margin lowers the risk of liquidation but puts more coins at risk. The size of your position stays the same.

1. Under **Your positions**, select **Add margin**.
2. Enter at least **1 coin**.
3. Check the new leverage and liquidation level, then confirm.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index-add-margin.jpg" alt="Adding 25 coins to a 2× long, which lowers its leverage to 1.6× and moves its liquidation level from 40.32 to 30.19"><figcaption><p>Adding 25 coins to a long position</p></figcaption></figure></div>

In this example, leverage falls to 1.6×, and the liquidation level moves from 40.32 to 30.19. The position is still labelled **2× Long**.

### Close a position

You can close a whole position while trading is open. On the index page:

1. Under **Your positions**, select **Close**.
2. Check about how many coins you'll get back and how far the price can move. If it moves further than that first, nothing closes.
3. Select **Confirm close**, or **Keep it open** to cancel.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index-close.jpg" alt="Confirming the close of a 2× long for about 124 coins, with Confirm close and Keep it open buttons"><figcaption><p>Check the amount before you close</p></figcaption></figure></div>

In this example, 125 coins had gone into the position, including the added margin. Closing it returned 124 coins, a loss of about 1 coin. The price had barely moved, so almost all of the loss was the opening and closing fees.

## Liquidation

A position can be closed automatically, or **liquidated**, if its remaining value falls to **5% of its size**. You'll get a margin call if a check finds it at 8% or lower, before liquidation.

* **Live app:** the check uses the index, after a match is applied or funding is charged. Liquidation closes the whole position.
* **Test app, on indexes with daily funding:** the check uses a price that follows the market but stays within 5% of the index. It runs after each trade and every minute. A position may be reduced in parts, but a large loss can close all of it. Before a match, positions above **3×** are reduced to 3×. The ticket shows the **Liquidation margin price**.

A large move could liquidate your position without warning.

You can lose all the margin in a position, including any you add, but no more than that.
