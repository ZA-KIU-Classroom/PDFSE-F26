# The ten slots: pitch deck v1

**Helps with:** Lab 11, checkpoint 3, steps 8 to 11. Optional.

## The idea

Your first pitch deck is not written. It is assembled. Every one of the ten slots already has a file behind it, from interviews in Week 2 to the moat statement you wrote an hour ago:

| Slot | Built from |
|---|---|
| 1 Problem | `icp.md`, `problem-statement.md` |
| 2 Discovery proof | interview logs, patterns file, `DECISIONS.md` |
| 3 Product | `mvp-boundary.md` |
| 4 Live demo | your live URL |
| 5 Traction | the live dashboard, `break-readout.md` |
| 6 Model | `unit-economics.md` |
| 7 Moat | `moat-statement.md` |
| 8 Team | `DECISIONS.md` owners, sprint files |
| 9 Ask | kill assumption, hypotheses |
| 10 Close | `positioning.md` |

So the job is to copy, cut and check, not to invent. When a slot has nothing behind it, it stays empty and goes on the work list on slide 1, with an owner and a date. An empty slot is a to-do. A slot filled with a guess is a liability, because a judge will ask where it came from, and in Lab 12 you will be on a stage when they do.

Slot 5 has the strictest rule. A count, not a percentage. By week. Your prediction beside the result. One user's words, with the log number. Labelled: real users, your own traffic filtered out. And only numbers a judge could find on your live dashboard.

## Why it matters

Frank was a start-up that helped American students fill in the federal student aid form. In 2021 JPMorgan Chase bought it for 175 million dollars. Frank's founder said it had more than 4 million users. It had about 300,000.

When the bank asked for the customer list, the founder had a data scientist generate millions of fake student records to match the claim. The bank later emailed a test sample of the "users". Most of the emails bounced, and very few were opened. The founder was convicted of fraud in March 2025 and sentenced that September to more than seven years in prison.

Your team will never do that. But the first step on that road is small and common: a traction number that cannot be checked, rounded up because the slide looked thin. That is why slot 5 takes only what a judge could find on your dashboard, and why "empty is better than estimated" is a rule, not advice.

## Worked example

Sakhli, the invented guesthouse product. The team split as the README says: NK and GT on the deck, LK on the launch video.

1. **Copy.** Slot 5 came straight from the dashboard: 4 confirmed bookings in the field week, predicted 3; 23 link opens, 11 requests, from 2 of 4 hosts; Oni-1's line about one night; "Real hosts only. Our test house is filtered out."
2. **Leave empty.** Slot 9, the ask. Their kill assumption is that a host pays again next spring, and nobody had decided what they need to find that out. Slot 9 went on the work list: NK, by Lab 12.
3. **Run the agent pass.** They gave their coding agent the repo files and the ten slots, and asked for a draft of each slide from those files only, three hard judge questions per slide, and every claim with no file behind it. The agent flagged "replies in seconds" on slot 3: nothing measured it, so it came out. It also flagged "about 140 guesthouses in Racha". That one had a source, LK's count from map listings, so it stayed, with the source in the notes. The questions went into the speaker notes. One line went in `docs/ai-usage-log.md`.
4. **Export.** Link in the README row "Pitch deck", PDF committed to `05-fundraising/`.

## Common mistakes

| What the team wrote | What to do |
|---|---|
| "Growing 40% week on week" from 5 to 7 users | Write the counts by week. A percentage on a small number hides it |
| A traction number that includes your own clicks | Filter out your own traffic, and say on the slide that you did |
| "A 2 billion dollar market" on slot 1 | Slot 1 is one person and one problem. Market size is not the problem |
| Every slot filled the night before, from memory | Fill only from the file named on the slide. The rest goes on the work list |
| Slot 8 with photographs and titles | Who did what, with initials and evidence |
| Accepting every agent draft as written | The agent drafts. You check each line against the file and cut what has no file |

## Check yourself

1. For every number in your deck, can you open the file or the dashboard it came from?
2. Which slots are on your work list, and does each one have an owner and a date?
3. Which of the agent's three hardest questions per slide could you not answer yet?
