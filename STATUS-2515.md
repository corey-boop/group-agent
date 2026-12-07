# Group Agent 2515 takeover status

## Live
| Worker | Version |
| --- | --- |
| bot | `7a198ac0-309c-4f9e-beb9-713f1c603a0c` |
| calendar | `b8f7c7b0-3158-43cc-a6f3-d95035d09669` |

## CJ meeting pilot
- Send gates, immediate ack, reclaim, clean times SMS.
- Meeting email: owner may supply; extract single address; numbered choice may include trailing text.
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Research-bot lunch reply (Nate / Countryside Village)
Bad reply said calendar wasn’t usable, then invented 11:30/12:30 and The Oven / La Casa.
Cause: no ICS context was injected (null), and booking-off only blocked claiming a booking—not inventing openings.
Fix: always inject `CALENDAR UNAVAILABLE` when ICS/busy can’t be read; stronger booking-off rules; hard block replaces invented clock-time/venue replies before send.

## Kickoff (CJ)
`Agent, schedule a one-hour in-person meeting with CJ this week`

## Still open
1. Private GitHub package push (403)
2. Prove clean auto `roundQueue` on a fresh kickoff (no manual repair)
