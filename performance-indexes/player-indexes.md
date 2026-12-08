---
icon: person-running
---

# Player Indexes

A player index will follow an athlete's form using their match scores.

### How it will move

After each counted match, the index will move **10% of the way** toward the player's match score:

**New index = old index + 10% × (match score − old index)**

| Old index | Match score | New index |
| ---: | ---: | ---: |
| 40 | 100 | 46 |
| 40 | 10 | 37 |

A single great match will nudge the index. A run of great matches will move it further.

### The planned rules

* Each sport will have its own [scoring rules](../resources/scoring-matrix.md), so scores from different sports can't be compared.
* A new index will use up to 60 past matches, so that it starts with the player's recent form.
* Each counted match will move the index once. It will be added only when the data is ready.
* Where a sport provides playing-time data, a player must play for the match to count. Sitting on the bench won't lower their index.
* The index won't fall below 1. There will be no limit on how far one match can move it.
* Corrections made after a match has been applied won't change the index.
* A change to an index's scoring speed or minimum level won't move the index by itself. It will apply from the index's next counted match.

### Which players will have one

We plan to start with each supported sport's top performers and expand from there. We want every player listed on SVM to have an index when there is enough reliable data.

Some sports may need different rules or may not be a good fit. For example, MMA fighters compete too rarely for this approach to show their form reliably.

Match scores will come from real-world statistics. Data may be late or contain mistakes, so every index will show the matches that moved it.
