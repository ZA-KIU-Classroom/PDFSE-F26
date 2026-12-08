# Beyond five rows

**Optional. Nothing here is required for any grade.** Read it after your model is committed, if you want to take it further.

## 1. Leave is not one number

The model uses one Leave rate for every month. Real products lose most people early: many in the first month, fewer in the second, and a small steady share after that. If you have enough users to see it, replace the single rate with three: month one, months two and three, and after. Your lifetime number will usually get shorter, which is worth knowing now.

## 2. Seasons

If your customers' year has a shape (tourism, the academic calendar, harvests, holidays), a flat model hides the months that matter. Add one row under Reach with a multiplier per month, 0 to 1, and multiply new customers by it. Do the same for Leave in the months people stop needing you. Sakhli's model changes most when the winter months are set to almost no new hosts and many cancellations.

## 3. Three versions, side by side

Copy the sheet twice. Keep one as your base case. In the second, set every guess to its worst plausible value at the same time. In the third, set each guess to the best value you could defend to a sceptic. Read the three running totals together. If the worst case ends the business in month four, you want to know which month.

## 4. Cohorts

A cohort is everyone who started in the same month. Once you have three months of real users, make a small table: one row per starting month, one column per month since, and in each cell how many are still active. PostHog's retention insight draws this for you from your north star event. It is the first place your Leave guess can become an observation.

## 5. Payback and cash

A ratio of 3 to 1 can still run out of money if payback takes two years, because you pay to get the customer today and are repaid slowly. Add one line to your file: how many months of spending you can cover before the first customers have paid you back.

## 6. Reading, in order of usefulness

- Paul Graham, "Default Alive or Default Dead?" (2015). Short. The question from the recording, in the author's words.
- David Skok, "SaaS Metrics 2.0". The standard long explanation of CAC, LTV and payback for subscription products.
- Andreessen Horowitz, "16 Startup Metrics". A plain list of the numbers investors ask for and the usual mistakes in each.

If you build any of this, keep your five-row sheet as it is and add a second tab. The five rows are what gets asked about at Demo Day.
