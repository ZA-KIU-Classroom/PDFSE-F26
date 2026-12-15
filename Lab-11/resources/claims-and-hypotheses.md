# Claims and hypotheses: the moat statement

**Helps with:** Lab 11, checkpoint 2, steps 5 and 6. Optional.

## The idea

A moat is the reason a bigger company cannot simply copy you next month. At your stage you almost never have one yet. That is fine. What a judge checks is whether you can tell the difference between what you have shown and what you hope.

There are four kinds, from the lecture:

- **Network effect.** Each new user makes the product better for the others.
- **Switching cost.** Leaving would cost the user something real: data, history, habits, money.
- **Scale.** You get cheaper per user as you grow, faster than anyone chasing you.
- **Trust or brand.** People choose you because of who you are to them, not only what you do.

One rule turns a wish into a claim: **three pieces of evidence from your own repo**. A log, a dashboard insight, an eval result, a file with a count in it. Fewer than three, and the line starts with "Hypothesis:". A hypothesis is not a weakness. It is an honest line with a test attached: what you would need to see, who looks, and by when.

Check one more thing about each piece of evidence: do you own it? Evidence that sits on somebody else's platform can disappear when they change their mind.

## Why it matters

Meerkat was a live video app that spread across Twitter in a few weeks in early 2015. Anyone could start a stream from their phone, and Meerkat posted it to their Twitter followers. It looked like a network effect: more streamers, more viewers, more streamers.

The network belonged to Twitter. Twitter had just bought Periscope, another live video app. In March 2015 it cut Meerkat's access to its social graph, so Meerkat could no longer find a new user's followers for them, and launched Periscope a couple of weeks later. Meerkat's growth stalled within months. In 2016 the team shut the app down and moved to a new product, Houseparty.

Meerkat's evidence was real. Its downloads and its streams happened. But every piece of it ran through one gate that someone else controlled. Written as a moat statement, the honest line would have been "Hypothesis: a network effect, if we keep access to Twitter's graph", with "Twitter says no" as the way it fails.

## Worked example

Sakhli, the invented guesthouse product. The team had three candidate claims.

1. **Hosts bring other hosts** (trust). Evidence: 14 of 23 link opens in the field week came from a WhatsApp forward the team did not send; GT's homework shows the first real request came from Oni-1's cousin, because Oni-1 forwarded the link herself; and in `04-gtm/pricing-test.md`, 2 of the 5 active hosts were introduced by another host. Three pieces. Claim.
2. **Replies in Georgian a host would send** (trust). The model is not the advantage, because anyone can call the same model. The eval set built from real guest messages is: 30 cases, 11 of them real, run 2 scoring 30 of 30, and NK's blind read passing 8 of 10. Three pieces. Claim.
3. **Guest history makes leaving costly** (switching cost). Evidence: 4 confirmed bookings. That is not a history. And log 11 shows the switching cost today protects the notebook, not Sakhli. Hypothesis, with NK checking at the first spring renewal.

Ask the ownership question too. Claim 1 runs through WhatsApp. But the thing it shows is hosts trusting each other, and that would move with them to any channel. It stays.

## Common mistakes

| What the team wrote | What to do |
|---|---|
| "Our AI is our moat" | Anyone can call the same model. Name what you built around it: your evals, your data, your users' trust |
| "First mover advantage" | Not one of the four kinds. What would a second mover find hard to copy? |
| A claim with one link | Add two more pieces, or write "Hypothesis:" in front |
| Evidence that is a plan: "we will build a community" | Plans go in the hypothesis table, with who looks and by when |
| Every line labelled a claim | Your judge will find the weakest one. Label it first |
| Evidence that lives on a platform you do not control | Ask what happens if that platform says no, and write it down |

## Check yourself

1. For each claim, can you open all three pieces of evidence in your repo right now?
2. Which hypothesis would you most like to turn into a claim, and when will you know?
3. If the platform your strongest evidence runs through shut you out tomorrow, which claim would survive?
