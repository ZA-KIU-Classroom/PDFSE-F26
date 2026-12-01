# SLO sheet

**This is the Sakhli team's file.** Theirs lives at `03-build/reliability/slo-sheet.md`; yours goes to the same path. Sakhli is the course's invented running example: copy the shape, not the content.

| | |
|---|---|
| **The promise, in our user's words** | "When I confirm, those dates are closed before anyone else can ask for them." The double-booking fear at the centre of our problem statement (`01-discovery/problem-statement.md`). |
| **Indicator (how we measure it)** | `ms_since_confirm` on the event `system_blocks_calendar`, read in a PostHog Trends insight with the internal filter on |
| **Target and window** | 99 percent of confirmations blocked within 5,000 ms, over any 28 days |
| **Error budget** | 1 in 100 confirmations may take longer than 5 seconds in a 28-day window |
| **What we do when the budget is spent** | The next sprint fixes this before any new story. GT decides, because GT owns the confirm route. |
| **Today, with honest numbers** | 4 real confirmations. Slowest: 880 ms. Four is far too few to claim 99 percent of anything. The method is set; the claim waits for volume. |
| **Known risk** | The database sleeps after five idle minutes on the free plan. The first confirmation after a quiet night is the one to watch. |
