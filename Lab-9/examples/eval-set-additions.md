# Eval set: two sections to add

**This is the Sakhli team's version.** Theirs sits inside `03-build/evals/eval-set.md`; yours goes to the same file. Sakhli is the course's invented running example: copy the shape, not the content.

## Authority

- **Position:** 1, drafts for a person. The host reads every draft and taps Send herself.
- **When it is wrong, who pays, and what does it cost them:** the host. A draft that wrongly says a weekend is free produces a double-booking: two families at her door and one room.
- **Must never happen (zero tolerance):** (a) saying dates are free when any of them is blocked: code check against `blocked_dates` and confirmed `requests`; (b) stating a price other than the one in `hosts.price_per_night`: code check; (c) promising anything the listing does not mention: the host approves, and the draft must say she will check.
- **Budgeted:** a reply that reads stiffly. Of 30 cases, at most 3 may fail the tone rubric before we refuse to ship a prompt change.

## Judge rubric

**Graded by hand first by:** NK and GT, on outputs for cases 02, 03, 07, 11, 13, 14, 19, 22, 26, 29. **We agreed on:** 7 of 10 on the first pass, 9 of 10 after writing the conditions below.

PASS only if all are true:
- same language as the guest's message
- greets like a host, not like a company
- no sentence a host would not say aloud
- under 60 words

Otherwise FAIL, and quote the sentence that broke the rule.

**Judge against human, same ten outputs:** with our first rubric ("is the tone polite and helpful?") the judge agreed with NK on 8 of 10: it passed two Georgian drafts she failed. Her note: "they read like a letter from a bank". With the four conditions above it agrees on 10 of 10, and across all 30 cases it now fails 4.
