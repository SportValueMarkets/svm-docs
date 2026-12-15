---
icon: person-running
---

# Trade Player Indexes

Use coins to trade a football player's form. Go **long** if you think their form will hold or rise, or **short** if you think it will fade. Check that **Free to play** is selected at the top of the page.

## Find a player

Select **Indexes**, then choose a league from the menu beside the list, or **All leagues**. You can search by name, club or league, or filter by country, club or national team. Use **Players** and **Teams** to switch between player and team indexes.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-indexes.jpg" alt="Football player indexes with a league menu, their level, 7-day change, daily funding, next match, and Long and Short buttons"><figcaption><p>Football player indexes</p></figcaption></figure></div>

| Column | What it shows |
| --- | --- |
| **Level** | The player's current form index |
| **7 days** | How much the index has changed in the past 7 days |
| **Funding** | The current funding rate, per day |
| **Next match** | The player's next match and its kickoff. During a match, it shows the minute and the score, or why trading is paused |

The **Live prices** strip under the header shows the busiest indexes' market prices and how much they've changed in 24 hours. Prices flash green when they rise and red when they fall. Use the button at the end of the strip to stop it.

## Read an index

Select a player to see their chart, latest trades and recent matches.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index.jpg" alt="A player's form index, market price, premium, funding per day, last match score, chart and trading ticket"><figcaption><p>A player's index</p></figcaption></figure></div>

* **Form index** measures the player's form. Each scored match moves it **10% of the way** toward the player's match score. Trading doesn't change it.
* **Market price** is moved by trading. When the index moves, the market price moves by the same percentage.
* **Premium** is how far the market price is above or below the index.
* **Funding per day** is the rate that the side holding the premium pays. See [Funding](#funding).

While the player's match is being played, the index moves with each live update, toward the score the match is heading for. When the match is scored, its final score sets the new level.

**Latest trades** shows trades on the index as they happen: when each one was made, whether it opened or closed a long or a short, its size and its price. It never shows who traded.

## Open a position

1. Sign in and choose **Long** (Form holds) or **Short** (Form fades).
2. Choose **1×, 2×, 3× or 5×** leverage. The ticket shows the most you can use for your amount: larger positions can use less leverage.
3. Enter at least **1 coin**, or choose **10**, **25**, **50** or **100**.
4. Choose a **price limit** of **0.5%, 1% or 2%**.
5. Check the entry price, worst price, margin, fee, exposure, funding per day and liquidation margin price.
6. Select **Open** to open your position.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index-ticket.jpg" alt="A ticket for a 2× long with 100 coins, a 1% price limit, and its entry price, worst price, margin, fee, exposure, funding per day and liquidation margin price"><figcaption><p>Check the details before you trade</p></figcaption></figure></div>

The **price limit** is how far the price can move from the entry price shown. If your order can't fill within it, it doesn't fill at all. **Worst price** is the furthest price your order can fill at. The ticket also tells you how far the index would need to move against you to reach liquidation.

The fee comes out of the amount you enter, and the rest is your margin. In this example, 100 coins at 2× becomes 99.50 coins of margin, a 0.50 coin fee and 199 coins of exposure.

The fee is **0.25% of your position's exposure** when you open it. When you close it, the fee is 0.25% of its exit value. Higher leverage increases both gains and losses.

If you leave the ticket before your order has filled, a message tells you how it ended.

New positions on a sport's indexes can pause while that sport's vault is short of capital or at its exposure limit. You can still close positions while they're paused.

## During a match

Football player indexes keep trading while the player's match is being played.

* **From 90 minutes before kickoff** until the match is scored, a new position can use at most **3×** leverage. A position above 3× is reduced to 3× when this window opens, with no fee. You'll be told an hour before.
* **During the match,** the index moves with each live update. Updates come every few minutes, so the index can jump.
* **If the match data stops** for 15 minutes, or the match is stopped, opening and closing pause until the next update. You can still add margin, and funding and liquidation carry on.
* **After full time,** the index stays at its full-time level, and you can still trade, until the match is scored.

## Funding

Funding builds up every second, at a daily rate, while the market price is away from the index:

* If the market price is above the index, long positions pay.
* If it's below, short positions pay.

The other side receives the funding. The rate depends on the premium, up to **0.29% of a position's exposure per day**. It's shown as **Funding per day** on the index and the ticket, and each open position shows how much it has paid or received. Funding is settled when you close.

## Add margin or close a position

You can see your open positions under **Your positions** on the player's index page, and in your [portfolio](manage-your-portfolio.md). Each one shows its side and exposure, such as **Long · exposure 199.00**, with what you put in, the entry and current prices, its liquidation level, the funding it has paid or received, and its unrealised profit or loss.

### Add margin

Adding margin lowers the risk of liquidation but puts more coins at risk. The exposure of your position stays the same.

1. Under **Your positions**, select **Add margin**.
2. In **Margin to add**, enter at least **1 coin**.
3. Check the new margin and liquidation level, then select **Add**, or **Keep as is** to cancel.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index-add-margin.jpg" alt="Adding 25 coins to a long position, with its new margin and liquidation level"><figcaption><p>Adding 25 coins to a long position</p></figcaption></figure></div>

### Close a position

You can close a whole position while trading is open:

1. Under **Your positions**, select **Close**.
2. Check about how many coins you'll get back and how far the price can move. If it moves further than that first, nothing closes.
3. Select **Confirm close**, or **Keep it open** to cancel.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/guide-index-close.jpg" alt="Confirming the close of a long position, with Confirm close and Keep it open buttons"><figcaption><p>Check the amount before you close</p></figcaption></figure></div>

## Liquidation

A position can be closed automatically, or **liquidated**, if its remaining value falls to **5% of its size**. The ticket and each position show the **liquidation margin price**.

* The check uses a margin price that follows the market price, averaged over 15 minutes, but stays within 5% of the index. It runs after each trade and every minute.
* A position is liquidated in parts: each check closes up to a quarter of it, only as much as it needs to. Each part closed pays a **1% fee**. A large move can close the whole position at once.
* You'll get a **margin call** if a check finds your position's value at **8%** of its size or lower. A **Margin call** badge stays on it until it recovers.

A large move could liquidate your position without warning. You can lose all the margin in a position, including any you add, but no more than that.
