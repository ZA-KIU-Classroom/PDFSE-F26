# Finding the kill assumption

**Helps with:** Lab 10, checkpoint 2, steps 6 and 7. Optional.

## The idea

Somewhere in your model there is one guess that, if it is wrong, makes every other number irrelevant. That is the kill assumption. You do not find it by asking which guess feels most frightening. You find it by breaking the model on purpose, one guess at a time, and watching which break takes the ratio under 1 to 1.

Once it has a name, three things become possible. Someone on the team is responsible for watching it. You can design a test for it. And you can look for a counter-move: a change to how you sell or charge that moves the risk somewhere you can see it.

## Why it matters

Webvan delivered groceries ordered online, starting in the San Francisco area in June 1999. One month later, with a single market just opened, it signed a contract worth about 1 billion dollars with the engineering firm Bechtel to build 26 automated warehouses across the United States. In November 1999 it raised 375 million dollars by selling shares to the public.

The whole plan rested on one guess: that enough households in each city would order groceries online, often enough, to fill a warehouse built for that volume. Nobody had observed that in the first city yet. In 2000 Webvan took in about 178 million dollars in sales and spent about 525 million. In July 2001 it stopped operating, laid off 2,000 people, and filed for bankruptcy.

The guess was not hidden. It was simply not written down as the one that mattered, so the company committed a billion dollars before testing it in one place.

## Worked example

Sakhli's base case: LTV 720 GEL, CAC 295 GEL, ratio 2.4 to 1. Three guesses, each set to the worst value the team could plausibly see, one at a time.

1. **Pay.** Half as many active hosts pay: 20 percent, not 40. CAC doubles to 590. Ratio: 1.2 to 1. It hurts. The company is still breathing.
2. **Cost to reach a host.** Recruiting takes twice the hours: 104 GEL per host reached, not 59. CAC becomes 520. Ratio: 1.4 to 1. Still breathing.
3. **Leave.** A host in Oni has no guests in winter. If she joins in season and cancels when it ends, she pays for about three months. That is a Leave rate of about 32 percent a month. LTV falls to 113 GEL. Ratio: 0.4 to 1.

Only the third goes under 1 to 1. That is the kill assumption, and the team writes it as a sentence: **the business fails if hosts stop paying when the season ends.**

In the model sheet, you type each worst value into column E and read the new ratio in column F. That is all this step is.

**The counter-move.** The team changes how a host pays: one price for the year, 300 GEL, in spring. Year one brings 252 GEL after the cost of serving her, 0.9 to 1. If she pays again next spring, 1.7. No code was written. The risk did not disappear. It moved to a new sentence the team can test: a host who paid this spring pays again next spring.

**We will know by.** A kill assumption needs a date or an event. "Eventually" is not one. Sakhli's: the deposit test this month, then the first spring renewal.

## Common mistakes

| What the team wrote | What is wrong |
|---|---|
| "The business fails if people do not like it" | Which people, doing what, by when? It cannot be tested as written |
| "Our kill assumption is competition" | That is a worry, not a cell in your model. Which input does a competitor change? |
| Worst values that are barely worse | "Worst plausible" means the value you would not be shocked to see. Halve it or double it |
| Three kill assumptions | Then you have not finished. Break each one and see which does the most damage |
| A counter-move that needs a new feature | First look for one that changes price, payment timing, or who you sell to |

## Check yourself

1. Which of your guesses, at its worst value, gives the lowest ratio?
2. Can you say your kill assumption as a sentence about a specific kind of person doing or not doing one thing?
3. What will you be able to observe, and by when, that tells you whether it is true?
