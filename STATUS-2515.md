# Group Agent 2515 takeover status

## Live
| Worker | Version |
| --- | --- |
| bot | `75bd65bf-913d-4161-8863-c05e2daea548` |
| calendar | `b8f7c7b0-3158-43cc-a6f3-d95035d09669` |

## Silent kickoff root cause (2026-12-07 ~7:22 CT)
1. Kickoff hit before auto-approve deploy (~2 min earlier) → pending captured, no Access approve → silence.
2. Expired pending unique on `pin_hash`/conversation blocked retries.
3. Calendar `/availability` required enroll flag even with `GROUP_CALENDAR_ENABLED` → dispatch would hold.

## Fixes live
- Stale pending cleared; auto-kickoff reclaims non-committed pending.
- Availability bridge no longer requires enroll when calendar is enabled.
- Held dispatch/consume now send a group message instead of silence.

## Kickoff
`Agent, schedule a one-hour in-person meeting with CJ this week`
