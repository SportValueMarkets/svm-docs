---
icon: person-running
---

# Player Indexes

A player index follows an athlete's form using their match scores.

### How it moves

After each counted match, the index moves **10% of the way** toward the player's match score:

**New index = old index + 10% × (match score − old index)**

| Old index | Match score | New index |
| ---: | ---: | ---: |
| 40 | 100 | 46 |
| 40 | 10 | 37 |

A single great match nudges the index. A run of great matches moves it further.

### During a match

In football, the index also moves while the match is being played. At each live update, it moves 10% of the way from its level at kickoff toward the score the match is heading for: the player's points so far, the rest of the match at their current pace while they're on the pitch, and the likely result and clean sheet. A player who hasn't come on yet stays where they are, and a stopped match holds the level. When the match is scored, the final score sets the level, starting from the level at kickoff. If a match doesn't count for the player, the index goes back to its level at kickoff.

### The rules

* Each sport has its own [scoring rules](../resources/scoring-matrix.md), so scores from different sports can't be compared.
* A new index uses up to 60 past matches, so that it starts with the player's recent form.
* Each counted match moves the index once. It is added only when the data is ready.
* Where a sport provides playing-time data, a player must play for the match to count. Sitting on the bench doesn't lower their index.
* The index can't fall below 1. There is no limit on how far one match can move it.
* Corrections made after a match has been applied don't change the index.
* A change to an index's scoring speed or minimum level doesn't move the index by itself. It applies from the index's next counted match.

### Which players have one

Each week, SVM lists the top 100 players in each sport by fantasy score over the past year, and the top 10 in each football league it covers. Players aren't delisted for dropping out of the ranking.

Some sports aren't a good fit. For example, MMA fighters compete too rarely for an index to show their form reliably.

Match scores come from real-world statistics. Data may be late or contain mistakes, so every index shows the matches that moved it.
