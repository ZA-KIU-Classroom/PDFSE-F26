# One SLO

**Helps with:** Lab 9, checkpoint 3, step 8. Optional.

## The idea

An SLO, a service level objective, is one promise about your product with a way to check it. The idea comes from Google's site reliability engineering practice, and it has four parts.

- **The promise**, in your user's words.
- **The indicator**, or SLI: the measurement that tells you whether you are keeping it.
- **The target and window**: how often it must hold, over how long.
- **The error budget**: one minus the target. It is the amount of failure you allow yourself before you stop building features and fix reliability.

## Why it matters

Google's own guidance is blunt on one point: 100 percent is the wrong reliability target. It cannot be reached, and chasing the last fraction of a percent costs more than users can notice. So a team chooses a target below 100 and writes it down. At 99.9 percent, the error budget is 0.1 percent, about 43 minutes of failure in 30 days.

The budget settles an argument before it starts. While you are inside it, you ship features. When it is spent, you stop and fix. A team of three needs that rule more than a large company does, because nobody else will tell you to stop.

The second point Google insists on is the indicator. A promise with no measurement is not an SLO. On the Milestone 2 checklist, "fast and reliable" earns nothing.

## Worked example

1. **Find the moment.** Ask: at which single moment does slow or wrong cost my user something real? Look in your interview logs, not in your head. For a booking product it might be the moment a host confirms: if the calendar does not close those dates at once, a second guest can ask for them.
2. **Write the promise in their words.** "When I confirm, those dates are closed before anyone else can ask."
3. **Find the indicator in your schema.** You need an event and a property that already record this. In Week 6 you added a timing property to one event for exactly this purpose. If you have none, add one line to the schema, mark it `Live: no`, and name who adds it.
4. **Set the target and window.** "99 percent of confirmations are reflected within 5 seconds, over any 28 days." Choose a threshold your user would notice, not one that is easy.
5. **State the budget in plain numbers.** "1 in 100 may be slower."
6. **Write what happens when it is spent, and who decides.**
7. **Be honest about today.** If you have four measurements, say four, and say that it is too few to claim the target. The method is set; the claim waits for volume.

## Common mistakes

| What the team wrote | What is missing |
|---|---|
| "The app should be fast and reliable" | A number, a window, an indicator |
| "100 percent uptime" | Honesty. You will miss it, and then nobody believes targets |
| "Pages load in under 2 seconds" | Your user's pain. Nobody in your logs complained about it |
| "99.9 percent of requests succeed" | The indicator: counted where, by what, over how long? |

Two more. **A list of five SLOs:** you will watch none of them, so choose one. **Claiming the target from a handful of events:** four out of four is not 100 percent of anything.

## Check yourself

1. Which interview log contains the moment your promise is about?
2. What is the exact event name and property you will read, and where?
3. How many real measurements do you have today, and is that enough to claim your target?
