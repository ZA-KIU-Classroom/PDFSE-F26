# Observed, decided, guessed: labels and the five-row model

**Helps with:** Lab 10, checkpoint 1, step 3, and checkpoint 2, step 5. Optional.

## The idea

Every number in your plan has one of three origins.

- **Observed.** It happened, and you counted it. An observed number carries how many and when: "5 of 10 hosts, field weeks".
- **Decided.** You chose it. A price is a decision until somebody pays it. So is "we will reach ten new people a month".
- **Guessed.** Nobody has seen it. How long a customer stays is always a guess when the product is a few weeks old.

One rule follows. An observed number multiplied by a guessed number is a guess. A forecast is several numbers multiplied together across twelve months, so it is only as certain as its weakest input.

A forecast needs five rows: who you reach, who becomes active, who pays, what they pay, and who leaves. Reach, Activate, Pay, Price, Leave. The model sheet in this lab is those five rows and nothing else.

## Why it matters

Quibi was a video service for phones, started by two of the best-known executives in American media. It raised about 1.75 billion dollars before it launched in April 2020. Its plan, as reported by the Wall Street Journal, was 7.4 million paying subscribers in the first year. That number sat in the middle of the budget: it justified more than a billion dollars of programmes.

Nobody had observed it. Not one person had yet paid for the product. Six months after launch, press reports put paying subscribers at about 500,000. In October 2020 the company announced it was shutting down.

The 7.4 million was a guess. In the plan it looked the same as the cost of a programme, which was a signed contract. A label would not have made the guess right. It would have told everyone which number to test before spending against it.

## Worked example

Sakhli's seven inputs, labelled.

| Input | Value | Label | Why |
|---|---|---|---|
| Reach | 10 hosts a month | decided | What 30 hours bought once. Not shown to repeat |
| Cost to reach one host | 59 GEL | observed | 590 GEL for 10 hosts, field weeks |
| Activate | 50 percent | observed | 5 of 10, field weeks |
| Pay | 40 percent | guessed | Nobody has been asked |
| Price | 40 GEL | decided | No host has paid it |
| Cost to serve | 4 GEL | guessed | Estimated from four bookings |
| Leave | 5 percent a month | guessed | It sounded reasonable |

Three steps to put this into the sheet.

1. Open `Lab-10/templates/model-12-month.xlsx` in Google Sheets or Excel. Type the seven values into the yellow cells in column B. Percentages go in as percentages.
2. Type each label in column C and its reason in column D. An observed number with no "how many, and when" is not observed yet.
3. Read the twelve months. For Sakhli: 2 new paying hosts a month, about 18 paying after a year, 5,227 GEL of revenue against 7,080 spent reaching people. The running total is still about 2,400 GEL down in month 12.

Then say out loud which rows of that result are facts. For Sakhli: two of seven.

## Common mistakes

| What the team wrote | What to do |
|---|---|
| "Observed" beside a number from a blog post or an industry report | That is someone else's observation of someone else's product. For you it is a guess |
| "Observed: 100 percent activate" from 2 of 2 users | Write "2 of 2". Do not write a percentage of two |
| A price labelled observed because a user said "I would pay that" | Saying is not paying. It stays decided |
| No guesses at all | Look at Pay and Leave again. For almost every team in this course, both are guesses |
| Formulas edited to make month 12 look better | Change inputs, never formulas. If the result embarrasses you, it is doing its job |

## Check yourself

1. For each number you labelled observed: how many, and when?
2. Which of your decided numbers have you already tested, and which are only chosen?
3. If an investor could ask about one cell only, which one would you least want it to be?
