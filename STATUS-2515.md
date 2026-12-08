# Group Agent 2515 takeover status

## Live
| Worker | Version | Role |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `22084319-5352-45fd-82d8-46e163101fcb` | **Group Agent** (SMS + Equalized + Cedar Field Log R/W + calendar self-bound) |

Calendar shard `group-agent-2515-calendar` **deleted** 2026-12-08.

## Cedar Park / Floor Sequence
- Secret `CEDAR_FIELD_LOG_KEY` on Group Agent Worker (read/write).
- Service binding `CEDAR_FIELD_LOG` → `cedar-park-field-log`.
- Write tools + SMS photo confirm-post on Nate thread (`YES <room> [note]` / `NO`).

## Calendar
- `GOOGLE_OAUTH_CLIENT_SECRET` + `OAUTH_SEAL_KEY` on Group Agent.
- `CALENDAR_LUNCH` / `GROUP_CALENDAR` / `GROUP_VENUE` self-bound.
- If the seal key was newly generated, re-connect Google at `/owner/calendar/status`.

## Private source archive
- https://github.com/corey-boop/group-agent-2515-source (private) @ `ee22a73`

## CJ meeting
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Still open
1. Prove clean auto `roundQueue` on a fresh kickoff
2. Re-connect Google calendar if seal key was rotated
