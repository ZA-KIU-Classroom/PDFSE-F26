# The privacy notice and the threat check

**Helps with:** Lab 9, checkpoint 3, step 9. Optional. This topic is taught in the lab and in this guide; it was not in the Week 9 recording.

## The idea

Two short pieces of work, done together.

A **privacy notice** is a plain statement of what you hold about people, why, where it lives, who can see it, and for how long. It is only worth anything if it matches what your product really stores.

A **threat check** is thirty minutes in which the whole team asks how the product could hurt the people using it. There is a standard list of six questions for this, called STRIDE, which comes from Microsoft. You do not need the acronym. You need to have asked the questions before a stranger does.

## Why it matters

**It is the law you operate under.** Georgia's Law on Personal Data Protection was adopted in June 2023, and its main provisions came into force on 1 March 2024. It sets requirements for how consent is obtained. If your product stores a real person's name or phone number, a notice that matches what you collect is not a courtesy.

**A link is not a lock.** In 2019 the security journalist Brian Krebs reported that the website of First American Financial, a large American title insurer, exposed about 885 million documents, including bank account numbers and mortgage records. Customers were sent a link to their own document. Changing one digit in that link showed someone else's. No login was needed. If your product gives anyone a private link, this is your case.

**Text leaves your product.** In 2023 Samsung restricted staff use of generative AI tools after engineers pasted internal source code into ChatGPT. Nobody intended a leak. The data went to a third party because pasting was convenient. If your AI feature sends a user's message to a model provider, that is a fact your notice must state.

## Worked example

**The notice.**

1. Open your database tables and your event schema.
2. For every column and every event property that says something about a person, write a row: what, why, where it lives, who can see it, how long.
3. Add one sentence for your AI feature: which text goes to which provider, and what you remove first.
4. Write the consent line, one sentence under the button where the person hands over their data, in the language of the page. Put it on the live page.

**The six questions**, asked of your two busiest flows:

| Question | Security name |
|---|---|
| Who could pretend to be someone else? | Spoofing |
| What could be changed that should not be? | Tampering |
| What could someone do and then deny? | Repudiation |
| What could the wrong person see? | Information disclosure |
| What could be made unavailable? | Denial of service |
| Who could do more than they are meant to? | Elevation of privilege |

For each, write what could happen, why it is possible today, and what you did. If you did nothing, write "known gap". A gap you wrote down is a decision. One you never looked for is an accident. Your findings go under "What we checked" at the bottom of the notice.

## Common mistakes

- **Writing the notice from memory.** It will describe the product you meant to build. The audit reads your notice beside your columns; anything you hold that the notice does not mention is the finding.
- **Personal data in analytics.** Events carry internal ids, not names or phones. You fixed this in Lab 7; check that it still holds.
- **A consent line in a file and not on the page.**
- **Empty rows in the threat table.** "Nothing could go wrong" is not an answer anyone believes.
- **Treating a secret link as authentication.** At least make it long and random, and give the owner a way to reset it.

## Check yourself

1. Name one thing your database holds about a person that your notice does not yet mention.
2. What text does your AI feature send out of your product, and to whom?
3. If someone forwards a private link from your product, what can the person who receives it do?
