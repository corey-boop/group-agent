# Group Agent 2515 takeover status

## Live
| Worker | Version |
| --- | --- |
| bot | `56b3164a-590e-4f74-8848-f6977315c66b` |
| calendar | `b8f7c7b0-3158-43cc-a6f3-d95035d09669` |

## Root cause of silence
`groupSend` required `GROUP_LUNCH_ENABLED` + `GROUP_NEW_CONVERSATION_VERIFIED` + `GROUP_SUPPRESSION_VERIFIED`. All were false, so every group message failed closed.

## Fixed
- Send gates fixed for negotiation/meeting.
- Immediate ack path live (`waitUntil` then calendar work).
- Owner re-kickoff reclaim: active round with slots → resend clean `formatOffer` (real newlines); stuck/expired → `clearPin` and start fresh.
- Literal `\n` times SMS: came from a debug/escaped string path; production `roundQueue` / `formatOffer` use real line breaks. Corrected offer resent as Twilio `IM3cb49f492ea487c22bbfb2759b393cb6`.
- One-shot `/cj-repair` removed after that resend.

## Current round (Corey+CJ pin)
- state: `active`
- venue: Beacon Hills (Aksarben)
- slots: Mon Dec 7 11:00 AM / 1:00 PM Central
- pending: consumed; outbox: `accepted_not_delivered`
- waiting on CJ pick (`1` / `2`) → calendar invite + Booked

## Kickoff
`Agent, schedule a one-hour in-person meeting with CJ this week`

## Still open
1. Private GitHub package push (403)
2. Prove clean auto `roundQueue` on a fresh kickoff (no manual repair)
3. End-to-end Booked after CJ selects a time
