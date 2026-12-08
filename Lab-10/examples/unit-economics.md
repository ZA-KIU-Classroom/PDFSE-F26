# Unit economics

**This is the Sakhli team's file.** Theirs lives at `04-gtm/financials/unit-economics.md`; yours goes to the same path. Sakhli is the course's invented running example, and every number here is invented: copy the shape, not the content.

Labels used in this file: **observed** (it happened and you counted it), **decided** (you chose it), **guessed** (nobody has seen it yet).

## 1. What we believed (pause 1, pasted unchanged)

| | Our gut number |
|---|---|
| Cost to get one person using it | 30 GEL: the printed cards and one marshrutka to Oni |
| What they would pay per month | 40 GEL |
| How many months they would stay | 24 |
| The one we were least sure of | What they would pay. We have never said a price to a host. |

## 2. What one active user cost us

| | Amount |
|---|---|
| Hours spent getting people to use it: visits to Oni and Ambrolauri (NK, 14 h), phone calls and WhatsApp follow-ups (NK and GT, 9 h), setting up each host's page by hand (LK, 7 h) | 30 hours x 15 GEL = 450 GEL |
| Cash spent: travel 120, printed cards 20 | 140 GEL |
| **Total** | 590 GEL |
| People reached (given a working link): counted from the hosts table, test house removed | 10 hosts |
| Active users (confirmed or declined at least one request; events `host_confirms_first_direct_booking` or `host_declines_request`) | 5 hosts |
| **Cost per active user** | 590 divided by 5 = 118 GEL |

Counting only cash, the number is 28 GEL. That is the one we wanted on our slide. It is wrong by a factor of four, and by a factor of ten once you ask who would pay.

## 3. Our inputs, labelled

| Input | Value | Label | If observed: how many, and when. If guessed: why this number |
|---|---|---|---|
| Reach: new people per month | 10 hosts | decided | It is what 30 hours bought us once. We have not shown we can repeat it. |
| Cost to reach one person, GEL | 59 | observed | 590 GEL for 10 hosts, field weeks |
| Activate: share who become active | 50 percent | observed | 5 of 10 hosts, field weeks. Small. |
| Pay: share of active users who pay | 40 percent | guessed | Nobody has been asked. 2 in 5 is a hope. |
| Price per month, GEL | 40 | decided | Pro plan. No host has paid it. |
| Cost to serve one customer per month, GEL: model calls about 1, email under 1, about ten minutes of our time at 15 GEL an hour | 4 | guessed | Estimated from four real bookings. Not measured over a month. |
| Leave: share of paying customers who leave each month | 5 percent | guessed | It sounded reasonable. Our product is weeks old. |

Guesses counted: 3 of 7. Two more are decisions nobody has tested.

## 4. One customer

| Result | How | Value | Label |
|---|---|---|---|
| Margin per month | 40 minus 4 | 36 GEL | guessed |
| Months a customer stays | 1 divided by 0.05 | 20 | guessed |
| Lifetime value (LTV) | 36 x 20 | 720 GEL | guessed |
| Cost per paying customer (CAC) | 59 divided by (0.5 x 0.4) | 295 GEL | guessed (the 0.4) |
| LTV to CAC | 720 divided by 295 | 2.4 to 1 | guessed |
| Payback, in months | 295 divided by 36 | 8.2 | guessed |

What changed from section 1, in one sentence: we believed a host cost 30 GEL to get, and a paying host costs about 295, ten times our gut number.

## 5. The kill assumption

| The guess | Worst value we could plausibly see | LTV to CAC then |
|---|---|---|
| Pay: share of active hosts who pay | 20 percent, half as many | 1.2 to 1 |
| Cost to reach one host | 104 GEL, twice the hours | 1.4 to 1 |
| Leave | 32 percent a month: a host who joins in season pays for about three months, then has no guests | 0.4 to 1 |

**The business fails if:** hosts stop paying when the season ends.
**We will know by:** the deposit test in `04-gtm/pricing-test.md` this month, then the first spring renewal.
**Who finds out:** NK
**Our counter-move, if we have one:** one price for the year, 300 GEL, paid in spring. Year one brings 300 minus 48 to serve, 252 GEL, which is 0.9 to 1. If she pays again the next spring it is 1.7 to 1, and a third time 2.6. No new code. The assumption it leaves us with: a host who paid this spring pays again next spring.

## 6. The investor's three questions

| The cell they will push on | Our answer: "It is a guess. We find out by ___, by ___." |
|---|---|
| Pay, 40 percent | It is a guess. Nobody has been asked. We find out by asking five active hosts for a 50 GEL deposit toward the annual plan, by the end of this month. |
| Reach, 10 hosts a month | It is a decision, not a result. The first ten cost 30 hours. We find out whether it repeats by counting hosts who arrive through another host, with no visit from us, by Lab 12. |
| Leave, 5 percent | It is a guess, and we think it is wrong: hosts have no guests in winter. So we changed how they pay. We find out at the first spring renewal. |

Default alive or default dead, on today's costs and today's revenue: alive in cash terms, because our costs are free plans and our own time. Dead as a business: revenue is zero, and at 590 GEL of effort a month the model's running total is still about 2,400 GEL down after twelve months.
The question we could not answer in the lab: "What does a host do with Sakhli in February?" GT is calling Oni-1 to ask what she did last February.

## 7. One salary

One modest salary for a year: 30,000 GEL. What one customer brings in a year, after the cost of serving them: 252 GEL on the annual plan. Customers needed to pay one person: 119. Customers like this that exist and that we can reach: about 140 family guesthouses in Racha, counted by LK by hand from map listings. One salary needs nearly all of them, so one valley is not a business. The second valley is not optional.
