# Group Agent 2515 takeover status

## Live
| Worker | Version | Role |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `3b4152da-e1fe-410f-9e61-99df8f6d2753` | **Group Agent** (SMS + Equalized + Cedar + calendar entrypoints in package) |
| `group-agent-2515-calendar` | `72edb83b-d2ef-442c-b645-1875610251aa` | Temporary OAuth/calendar **shard** (Google secrets + redirect hostname) |

## Architecture (product direction)
- **One codebase** (`index.mjs` = bot + calendar modules) deployed as Group Agent.
- Calendar Worker remains only until `GOOGLE_OAUTH_CLIENT_SECRET` + `OAUTH_SEAL_KEY` are on the main Worker; then retarget `GROUP_CALENDAR` / `CALENDAR_LUNCH` / `GROUP_VENUE` to self and delete the shard.
- Owner calendar HTTP also served from main Worker at `/owner/calendar/*` once OAuth secrets land there (update Google redirect URIs).

## CJ meeting pilot
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Nate thread
- Equalized: `BOARD_CONVERSATION_SIDS` includes `CHc0a304…`
- Cedar Park Floor Sequence: Field Log MCP gateway; tools enabled when `CEDAR_FIELD_LOG_KEY` or `CEDAR_PARK_FIELD_LOG_KEY` is set (Worker already has `CEDAR_FIELD_LOG_KEY`).

## Still open
1. Copy `GOOGLE_OAUTH_CLIENT_SECRET` + `OAUTH_SEAL_KEY` onto Group Agent Worker → flip calendar bindings to self → delete calendar shard
2. Private GitHub package push (403)
3. Prove clean auto `roundQueue` on a fresh kickoff
