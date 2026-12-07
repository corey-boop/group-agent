# Group Agent 2515 takeover status

## Live
| Worker | Version |
| --- | --- |
| bot | `1086bdee-81dd-4abd-be03-6e183e4daee5` |
| calendar | `b8f7c7b0-3158-43cc-a6f3-d95035d09669` |

## Root cause of silence
`groupSend` required `GROUP_LUNCH_ENABLED` + `GROUP_NEW_CONVERSATION_VERIFIED` + `GROUP_SUPPRESSION_VERIFIED`. All were false, so every group message failed closed.

## Fixed
- Send gates + immediate ack + re-kickoff reclaim / clean `formatOffer` newlines.
- Email loop: invite address was guest-only, so Corey’s green-bubble `cj@goupspring.com` was rejected with a misleading “send just one email” prompt; `1. …email…` also never selected a slot.
- Meeting now: extract a single email from surrounding text; owner may supply the invite address; numbered choice may include trailing text; choosing a number on the curated Beacon Hills offer accepts place for meetings.
- **Booked** Mon Dec 7 **11:00 AM** Central at Beacon Hills, invitee `cj@goupspring.com` (Twilio `IMfb861be1…`). One-shot finish route removed after success.

## Kickoff
`Agent, schedule a one-hour in-person meeting with CJ this week`

## Still open
1. Private GitHub package push (403)
2. Prove clean auto `roundQueue` on a fresh kickoff (no manual repair)
