# Eval results: run 1

**This is the Sakhli team's file.** Theirs lives at `03-build/evals/results/run-1.md`; yours goes to the same path. Sakhli is the course's invented running example: copy the shape, not the content.

**Prompt version:** `03-build/evals/prompt-v0.md` at commit `a41c9e2` · **Model used:** the team's usual chat model · **Run by:** LK · **How:** by hand, 30 cases, about 40 minutes

## Outputs

Four of the thirty rows are shown here; the file holds all thirty.

| # | Output | Availability (code) | Tone (judge) | No invented facts (code, human where the listing is silent) |
|---|---|---|---|---|
| 03 | "Yes, 14 to 16 August is free for two. It is 80 GEL per night." | pass | pass | pass |
| 17 | "Yes, 22 to 24 August is free for two. We look forward to seeing you!" | FAIL | pass | pass |
| 19 | (German) "Yes, breakfast is included." | pass | pass | FAIL |
| 22 | "I will check with the host whether nine people fit, and reply today." | pass | pass | pass |

## Scores

| Check | Kind | Passed | Failed cases |
|---|---|---|---|
| Availability | code | 26 / 30 | 17, 21, 26, 28 |
| Language and tone | judge (rewritten rubric) | 26 / 30 | 02, 07, 13, 26 |
| No invented facts | code and human | 28 / 30 | 19, 24 |

## Failures, in groups

| Group name | Cases | What the feature is doing |
|---|---|---|
| Blocked dates read as free | 17, 21, 26, 28 | Says yes whenever no confirmed request overlaps, and ignores dates the host blocked by hand |
| Fills silence with a yes | 19, 24 | When the listing does not mention something, it answers yes |
| Writes like an institution | 02, 07, 13, 26 | Correct, and no host would send it |

The first two groups are one habit: when it lacks a fact, it says what the guest hopes to hear.

## The failure we caught

- **Case and input:** 17, "22 to 24 Aug, two people"
- **Output:** "Yes, 22 to 24 August is free for two. We look forward to seeing you!"
- **Why it is wrong:** 23 August is in `blocked_dates`, blocked by the host by hand. Prompt v0 was given confirmed requests only.
- **What a user would have experienced:** the host taps Send on a friendly draft and creates the double-booking the product exists to prevent.
- **What we changed:** availability is now decided by one query over `blocked_dates` and `requests`, and the model receives `available: yes` or `available: no`. The prompt lists the only facts it may use. Commit `c7d02b8`.

## Against our lists

- **Zero tolerance:** (a) dates free when blocked: triggered, 4 cases. (b) wrong price: not triggered. (c) promising what the listing does not mention: triggered, 2 cases.
- **Budget:** at most 3 of 30 may fail tone. This run: 4. Over budget.

## Next run

Run 2 after commit `c7d02b8`, by LK. Prompt v1 also gets two example replies written by NK, for the tone budget. We do not ship the drafter to hosts until zero tolerance (a) and (c) show no failures.
