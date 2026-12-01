# Lab 9: Quality Audit (Milestone 2)

You leave with Milestone 2 tagged, or a named owner and a time tonight.

## This lab produces

| File | Path in your team repo |
|---|---|
| Eval set, grown to 20 or more cases, with checks and a judge rubric | `03-build/evals/eval-set.md` |
| Results of your first run | `03-build/evals/results/run-1.md` |
| SLO sheet | `03-build/reliability/slo-sheet.md` |
| Privacy notice | `07-legal/privacy-notice.md` |
| Pivot-or-persevere line | Bottom of `DECISIONS.md` |
| The tag | `m2-quality` |

## Bring

From the Lab 8 homework: your AI feature line in `DECISIONS.md`, `03-build/evals/prompt-v0.md`, and 10 or more cases in `03-build/evals/eval-set.md`. From the Week 9 recording: your seven pause answers.

The recording says code-based grader and model-based grader. Your files say code check and judged check. Same things.

## Checkpoint 1 (by 0:55): twenty cases, real checks

1. Open `03-build/evals/eval-set.md`. Paste in the two sections from `Lab-9/templates/eval-set-additions.md`: **Authority** goes under your four feature lines, **Judge rubric** goes under your Checks table. Fill Authority now, from pauses 1 and 2.
2. Grow your Cases table to 20 or more rows. You need at least two of each kind: the honest answer is no; your data is silent; the input pushes the feature outside its job; the input is vague or badly typed; the input comes from your logs or field week. A row with no "facts at the time" cannot be graded.
3. Fill the Checks table. At least one check of kind `code` and one of kind `judge`. For a `code` check, write the fact it compares against.

Optional: `Lab-9/resources/writing-cases-that-can-fail.md`.

## Checkpoint 2 (by 1:20): run it once, grade by hand first

4. Copy `Lab-9/templates/run-1.md` to `03-build/evals/results/run-1.md`. Run `prompt-v0.md` on every case and paste each output into the table. By hand, in any model, is fine. No keys in the repo.
5. Two teammates each grade the same ten outputs, pass or fail, without talking. Count how many you agree on. Then write down the conditions you were using, in the Judge rubric section of your eval set. Under 8 of 10: rewrite them and grade the ten again.
6. Give your judge those conditions and have it grade the same ten. Compare it with your own grades. Under 8 of 10: fix the rubric before you trust the column. Then grade all cases and fill in the scores.
7. Read the failures side by side. Put them in groups and name each group. Write up one failure you caught: the case, the output, why it is wrong, what you changed. If nothing failed, argue why your cases were hard enough to have caught something.

Optional: `Lab-9/resources/graders-and-the-judge.md` for steps 5 and 6, `Lab-9/resources/reading-failures.md` for step 7.

## Checkpoint 3 (by 1:40): the promise, the notice, the decision

8. Copy `Lab-9/templates/slo-sheet.md` to `03-build/reliability/slo-sheet.md` and fill it from pause 5. The target is below 100 percent, and the indicator is an event and property that exist in your schema. Optional: `Lab-9/resources/one-slo.md`.
9. Copy `Lab-9/templates/privacy-notice.md` to `07-legal/privacy-notice.md`. Fill the table with your database columns and your event schema open beside it. Ask the six questions of your two busiest flows and write what you found under "What we checked". Put the consent line on your live page. Optional: `Lab-9/resources/privacy-notice-and-threat-check.md`.
10. Add your decision at the bottom of `DECISIONS.md`:

`Wk9 · [Persevere | Pivot the roadmap | Pivot the product]: [what you will do] · evidence: 03-build/analytics/break-readout.md, 03-build/experiments/experiment-1.md, 03-build/evals/results/run-1.md · owner: [initials]`

Narrowing your feature's authority is a roadmap pivot. A line that could have been written before your field week fails this row.

## Checkpoint 4 (by 1:55): self-grade, tag, form

11. Open `Lab-9/MILESTONE-2-RUBRIC.md`: the Lab 8 checklist, explained. One reads each row aloud, another says present or absent.
12. Tag, push, then fill in the M2 form on Teams:

```bash
git tag m2-quality
git push origin m2-quality
```

13. Type `TAGGED` in the chat, or `OWNER` plus a name and a time tonight.

## Homework

**Deliverable:** MILESTONE 2 (team, 10 pts): every row of `Lab-8/MILESTONE-2-RUBRIC.md`. From this lab: `03-build/evals/eval-set.md` (20 or more cases, checks, judge rubric), `03-build/evals/results/run-1.md`, `03-build/reliability/slo-sheet.md`, `07-legal/privacy-notice.md` with the consent line live on your page, and your pivot-or-persevere line at the bottom of `DECISIONS.md`.

**Deadline:** After your Lab 9 and before your Lab 10. The exact time is in the Teams announcement.

**Submission:** Push the tag `m2-quality` to your team repo, then fill in the M2 form posted on Teams. Both, or it is not submitted.

**Points:** Milestone 2: 10 (team).

Before Lab 10: watch the Week 10 recording and do its seven pauses on paper. Its watch-check is due before Lab 10. Bring your team's recruiting hours, any cash you spent, your count of active users, and a price you are prepared to say to a real person.
