# Milestone 2: Quality Audit · the checklist, explained for Lab 9

**10 points, team. Due after Lab 9 (exact time in the Teams announcement).**

This is the same checklist you received in Lab 8 (`Lab-8/MILESTONE-2-RUBRIC.md`). The rows and the points have not changed. Under the table, each row is explained in terms of the files you make in Lab 9.

**To submit:** push the tag `m2-quality` to your team repo, then fill in the M2 form posted on Teams. Both, or it is not submitted.

```bash
git tag m2-quality
git push origin m2-quality
```

**Precondition:** the gate from Lab 7. No live product, no audit.

| # | What | Where | Present when | Pts |
|---|---|---|---|---|
| 1 | Live product | Live product row of your `README.md` | The link loads on a phone and the journey completes through your north star step | 1 |
| 2 | Dashboard | Analytics dashboard row of your `README.md` | Opens without a login; north star event firing on data from people who are not your team | 1 |
| 3 | Event schema | `03-build/analytics/event-schema.md` | Every event marked `Live` exists in PostHog under that exact name | 1 |
| 4 | Eval set and results | `03-build/evals/eval-set.md`, `03-build/evals/results/` | 20 or more cases for your AI feature; at least one check decided by code and one judged; at least one failure caught and written up, or an argued case for why none was found | 2 |
| 5 | SLO sheet | `03-build/reliability/slo-sheet.md` | One promise in your user's words, the event and property that measure it, a target with a window | 1 |
| 6 | Privacy notice and consent | `07-legal/privacy-notice.md`, and the line on your page | The notice lists what you hold, why, where, and who sees it, and matches your table columns and event properties; the consent line is live on the page | 1 |
| 7 | Pivot or persevere | Bottom of `DECISIONS.md` | One line: persevere, pivot the roadmap, or pivot the product, linked to your readout and experiment | 1 |
| 8 | Quality band | The whole submission | 0, 1 or 2. See below | 2 |

## What each row means in Lab 9

**Row 1 · Live product (1 point).** Open your live link on a phone, on mobile data. Do the whole journey, up to and including the step that fires your north star event. If it stops one step early, the row is absent. A preview link does not count.

**Row 2 · Dashboard (1 point).** Open your dashboard link in a private browser window. It must open without a login. The internal filter must be on, and at least one north star event must come from a person who is not on your team.

**Row 3 · Event schema (1 point).** For every event marked `Live` in your schema file, find it in PostHog under exactly that name. One event in the file that never fired makes the row absent.

**Row 4 · Eval set and results (2 points).** You need all three parts. You make them in checkpoints 1 and 2.
- **Cases.** 20 or more, in `03-build/evals/eval-set.md`. Every case has an input, the facts at the time, and what a correct output must do.
- **Checks.** At least one check of kind `code`, with the fact it compares against, and at least one of kind `judge`. Your judged check must have been compared with a human at least once: that is the agreement number in your Judge rubric section.
- **Results.** `03-build/evals/results/run-1.md` has an output for every case and one failure written up: the case, the output, why it is wrong, what you changed. If nothing failed, write the argument for why your cases were hard enough.

**Row 5 · SLO sheet (1 point).** `03-build/reliability/slo-sheet.md` has one promise in your user's words, an indicator that is a real event and property in your schema, and a target with a time window. Set the target below 100 percent. "Fast and reliable" is absent.

**Row 6 · Privacy notice and consent (1 point).** Open your database tables and your event schema next to `07-legal/privacy-notice.md`. Every column and property that says something about a person has a row in the notice. The consent sentence is on your live page, not only in the file. Also fill in the six questions under "What we checked": they count in row 8.

**Row 7 · Pivot or persevere (1 point).** The last line of `DECISIONS.md` says persevere, pivot the roadmap, or pivot the product. It links your Lab 8 readout and your experiment. Add `run-1.md` as well. If the line could have been written before your field week, the row is absent.

**Row 8 · Quality band (2 points).** I read your eval set, your run, your SLO sheet and your notice together.
- **0 points.** One or more of these files is still a template, is copied from the Sakhli example, or does not describe your product.
- **1 point.** All four files are filled in with true content about your own product.
- **2 points.** Everything for 1 point, and your eval set or your SLO sheet holds up when an engineer checks it. For the eval set, that means: cases where the right answer is "no" or "I do not know", both agreement numbers filled in, and failure groups written as sentences. For the SLO sheet, that means: it says how many real measurements you have today.

## Before you tag

One teammate reads each row aloud. Another says present or absent. A file that is still a template is absent.

Individual grades may be adjusted on documented non-contribution; any member may be asked about any row.
