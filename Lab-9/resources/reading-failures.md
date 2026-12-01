# Reading failures: groups, two lists, and running it again

**Helps with:** Lab 9, checkpoint 2, step 7. Optional.

## The idea

A score tells you how often your feature is wrong. The failures tell you why. Reading them side by side and naming what they have in common is called error analysis, and it is where most of the value of an eval comes from.

After that, you sort your mistakes into two lists. **Zero tolerance:** mistakes that must never reach a user, which you make impossible. **Budgeted:** mistakes you can live with at a known rate, which you measure.

## Why it matters

Go back to New York City's MyCity chatbot. The Markup found it wrong on at least four questions: whether an employer may take workers' tips, whether a shop may refuse cash, whether a landlord may refuse tenants who pay with housing vouchers, and whether an employer may change schedules without notice. Read those together. In each one a business owner asks whether they may do the convenient thing, and each time the assistant says yes. That is one fault appearing four times. Knowing that tells you what to fix and what to test next. "It scored 16 of 20" tells you neither.

A second case shows when quality breaks. In January 2024 the parcel company DPD switched off part of its chat assistant after it swore at a customer and wrote a poem criticising the company. DPD's explanation was that the AI element had run successfully for years and an error occurred after a system update the day before. Nothing was run after the change to see whether it still behaved.

## Worked example

Suppose your first run gives these failures out of 20 cases: 4, 9, 12, 15, 18.

1. **Put the five failed outputs next to each other.** Do not read the passes yet.
2. **Ask what the feature did, not what the topic was.** Cases 4, 12 and 18 are about different subjects, but in all three the data said nothing and the feature answered anyway. Cases 9 and 15 both ignore a constraint that was in the facts.
3. **Name each group as a sentence.** "Fills silence with a yes." "Ignores a stated limit." A good name tells a teammate what to fix.
4. **Sort into the two lists.** Filling silence with a yes could cost a user money: zero tolerance. Make it impossible, by a code check that blocks any claim not in the facts, by a person who approves, or by removing the feature's authority to answer alone. A slightly stiff tone: budgeted. Write the number, for example "at most 2 of 20".
5. **Write up one caught failure in full.** Case, output, the fact it contradicts, what a user would have experienced, what you changed.
6. **Write new cases from the group.** If it fills silence once, write three more cases where the data is silent.
7. **Run again after every change** to the prompt, the model, or the code around it. Each run is a new file. If the score went down, the change does not ship.

## Common mistakes

- **Groups named after topics.** "Pricing" is a topic. "States a price that is not in the data" is a group.
- **Fixing one case.** If you patch the prompt for case 12 only, cases 4 and 18 are still broken, and so are the ones you have not written.
- **Everything budgeted.** If a mistake could cost a user money or trust, it does not belong in a budget.
- **Hiding a clean run.** If nothing failed, say so and argue why your cases were hard enough. An argued absence earns the points. A silent one does not.
- **One run, for the milestone.** The eval is only useful as a habit.

## Check yourself

1. Can you state your largest failure group as a sentence about what the feature does?
2. Which of your mistakes is on the zero tolerance list, and what makes it impossible?
3. What changed between your last two runs, and which way did the score move?
