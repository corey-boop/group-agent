# Group Agent 2515 takeover status

## Verified
- Archive SHA-256 matches `d45e87ad5c3ed587576fe1b0e4dac01721c8c3f4630b29c5debd12860e472031`
- Revision `99a85341f7b7767942b7a50d2e90fecea6ba862d`
- Nine discovery tests: 9 pass / 0 fail
- Wrangler OAuth as `corey@parametricresearch.co`

## Live deploy

| Worker | Version ID | Note |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `8e8e0759-1c09-4bd6-8174-7ce40af8af0a` | Owner kickoff auto-starts round (no Access approve) |
| `group-agent-2515-calendar` | `5e1a15ba-e9f0-4b90-8ad2-68189569681d` | negotiation+venue+calendar; booking/writes OFF |

### Behavior (Corey 2026-12-07)
Owner text in the pinned Corey+CJ thread is standing consent. `GROUP_OWNER_KICKOFF_AUTO_APPROVE=true` auto-approves, consumes, and dispatches. **No** `/owner/calendar/group-approval` step.

### Still OFF
`GROUP_BOOKING_ENABLED`, `CALENDAR_WRITES_ENABLED` until a live group reply with two times + Beacon Hills is observed.

## Kickoff (send once in Corey+CJ group)
```
Agent, schedule a one-hour in-person meeting with CJ this week
```
No separate approve page. Expect a group reply with Beacon Hills + two Central times.

## Live proofs
1. Deployed version — done
2. Live reply delivery — awaiting kickoff
3. Calendar event — after (2), then enable booking
