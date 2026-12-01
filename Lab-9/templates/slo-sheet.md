# SLO sheet

**Save this file as:** `03-build/reliability/slo-sheet.md`
**Filled-in example:** `Lab-9/examples/slo-sheet.md` (Sakhli)

One promise. Not a list.

| | |
|---|---|
| **The promise, in our user's words** | [the one moment where slow or wrong costs them something real, and who told you: log number] |
| **Indicator (how we measure it)** | [event name and property from `03-build/analytics/event-schema.md`, and where you read it] |
| **Target and window** | [a percentage below 100, a threshold, and a period: for example 95 percent within 10 seconds over 28 days] |
| **Error budget** | [1 minus the target, in plain numbers: how many misses in the window] |
| **What we do when the budget is spent** | [the rule: what stops, and who decides] |
| **Today, with honest numbers** | [how many real measurements you have, the worst one, and whether that is enough to claim the target] |
| **Known risk** | [the thing most likely to break this promise] |

If the property does not exist yet: write the name it will have, add it to your event schema with `Live: no`, and say who adds it and when.
