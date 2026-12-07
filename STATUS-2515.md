# Group Agent 2515 takeover status

## Verified
- Archive SHA-256 matches `d45e87ad5c3ed587576fe1b0e4dac01721c8c3f4630b29c5debd12860e472031`
- Revision `99a85341f7b7767942b7a50d2e90fecea6ba862d`
- Supplied live bot/calendar hashes match `production/live-rebase/BASELINE.json`
- Nine discovery tests: 9 pass / 0 fail
- Wrangler OAuth as `corey@parametricresearch.co` / account `cca959af8000d65e100f9f3657087302`

## Live deploy (America/Chicago)

| Worker | Version ID | Message |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `080eeb34-069a-4d4d-917e-40489b877efa` | Stage2: negotiation+venue+calendar ON; booking OFF |
| `group-agent-2515-calendar` | `5e1a15ba-e9f0-4b90-8ad2-68189569681d` | Stage2: negotiation+venue+calendar ON; pinHash set; booking/writes OFF |

### Flags ON
Discovery/capture/owner-control/consumer/routing, negotiation, curated venue (+ content approved), group calendar reads.

### Flags OFF (intentional)
`GROUP_BOOKING_ENABLED`, `CALENDAR_WRITES_ENABLED`, private demo transport. Booking turns on only after a live group reply with two times + Beacon Hills is observed.

### Other
- Beacon Hills curated evidence extended through **2026-12-12** (expires `2026-12-13T06:00:00Z`).
- Rollback versions: bot `05461235-75ef-4a59-9e31-fc00fce0a087`, calendar `cc34deda-0eb8-4644-bfb8-1426a3957886`.
- Ephemeral pinprobe worker deleted after pinHash set.
- Private GitHub package push still blocked (createRepository denied).

## Live proofs (required separately — not yet claimed)
1. **Deployed version** — IDs above (done)
2. **Live reply delivery** — pending fresh kickoff + Access approve
3. **Calendar event confirmation** — blocked until booking flag enabled after (2)

## Kickoff now (Corey, existing Corey+CJ group only)

Within ~90 seconds of sending, open Access and approve:

```text
Agent, schedule a one-hour in-person meeting with CJ this week
```

Approve URL (Cloudflare Access):  
`https://group-agent-2515-calendar.parametric-research.workers.dev/owner/calendar/group-approval`

Pending receipt expires in **2 minutes**; do not delay between text and Approve.
