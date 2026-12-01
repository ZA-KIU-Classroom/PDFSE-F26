# Privacy notice

**This is the Sakhli team's file.** Theirs lives at `07-legal/privacy-notice.md`; yours goes to the same path. Sakhli is the course's invented running example: copy the shape, not the content.

## What we hold

| What we hold | Why | Where it lives | Who can see it | How long |
|---|---|---|---|---|
| Guest's first name and one contact (`requests.guest_name`, `requests.guest_contact`) | So the host can answer | Our database | That host only | Deleted 30 days after the stay ends |
| Visits and request counts (events, with internal ids only) | To see whether the product works | PostHog | The team | 12 months |
| The text of a guest's inquiry (`requests.message`) | To draft the host's reply | Our database; sent to a model provider for that one draft | The host | Deleted with the request |
| Host's calendar and listing (`hosts`, `blocked_dates`) | To show free dates | Our database | Guests see free dates only | Until the host leaves |

**What our AI feature sends out of our product:** the inquiry text and the listing text, to the model provider, once per draft. Phone numbers and email addresses are removed by a pattern match before sending.

**How to ask us to delete your data:** message the number on the host's page, or write to the team address in the page footer. NK reads it.

## The consent line

"Your name and contact go only to this host. Your message is used to draft her reply. Sakhli is a student project." On the guest page, under the Request dates button, in the language of the page.

## What we checked

Flows: the guest's request, and the host's private page.

| Question | What could happen | Why it is possible today | What we did, or "known gap" |
|---|---|---|---|
| Who could pretend to be someone else? | Anyone holding a host's private link can confirm bookings | There is no login; the link is the key, and hosts forward links | A "Reset my link" button; the private link never appears in anything a guest receives |
| What could be changed that should not be? | A guest could resubmit with different dates after a confirmation | Requests are not locked after confirm | Confirmed requests are now read-only |
| What could someone do and then deny? | A host could say she never confirmed | We store the confirm time, not the device | Known gap |
| What could the wrong person see? | Guest contacts, through a forwarded host link | Same cause as the first row | Same fix; contacts hidden after the stay |
| What could be made unavailable? | A script fills a host's page with fake requests | The form is open with no limit | Three requests per contact per day. Known gap beyond that |
| Who could do more than they are meant to? | A guest's message could try to instruct the reply drafter | Inquiry text goes into the prompt | The drafter cannot send; the host approves every message. A code check blocks any draft that states a price not in the listing |
