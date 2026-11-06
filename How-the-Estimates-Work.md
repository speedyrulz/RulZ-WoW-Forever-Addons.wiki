# How the Estimates Work

## Time to level

The estimate is the XP you still need divided by your XP rate in the selected mode. It needs at least 60 seconds of tracked time and some XP earned.

The rate counts all your play time, including travel and breaks, unless you're flagged AFK. Time stops while you're AFK. If you've just spent ten minutes on a flight, your rate drops, and the estimate goes up.

Each mode can give a different answer. **1 Hour** reacts fastest to what you're doing now, and **All Time** changes the slowest.

## Rested XP

Rested XP doubles the XP from kills until your pool runs out. It doesn't apply to quests.

The estimate leaves past rested bonus out of your rate, so a rested stretch doesn't make your normal pace look faster than it is. It then uses the rested XP you have left to shorten the time, based on how much of your recent XP actually got the bonus. A character who mostly quests gets less of a reduction than one who mostly kills.

## Kills left

A same-level kill is worth:

```
level × 5 + 45
```

So a kill at level 33 is worth 210 XP. **Kills left** counts rested kills as double until your pool runs out.

## Quests left

Quest XP comes from a built-in table for levels 1 to 59, using the values on the [Wowhead Forever experience calculator](https://www.wowhead.com/forever/experience-calculator?level=33). Rested XP doesn't apply.

| Your level | Same-level kill | Same-level quest |
| --- | --- | --- |
| 11 | 100 XP | 880 XP |
| 33 | 210 XP | 2,650 XP |

## Why your numbers may differ

**Kills left** and **Quests left** are typical figures, shown with a `~`. Mobs above your level pay more. Mobs below your level pay less, and quests pay less once you're six or more levels above them.

## Pet estimates

A pet's estimate uses the XP it still needs and its own rate in the selected mode. It uses the same 60-second minimum. Rested XP doesn't apply.
