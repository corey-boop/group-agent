# Group Agent 2515 takeover status

## Live
| Worker | Version | Role |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `31525891-73bd-4312-9971-1bff2c7a0ad0` | **Group Agent** (SMS + Equalized + Cedar Field Log R/W + calendar self-bound) |

Calendar shard `group-agent-2515-calendar` **deleted** 2026-12-08.

## Cedar Park / Floor Sequence
- Secret `CEDAR_FIELD_LOG_KEY` on Group Agent Worker (read/write).
- Service binding `CEDAR_FIELD_LOG` → `cedar-park-field-log`.
- Write tools + SMS photo confirm-post on Nate thread (`YES <room> [note]` / `NO`).

## Calendar
- Fixed SMS calendar checks: freebusy window reduced 14d→7d (longer windows returned 403 `review_required`).
- Twilio credentials present; calendar bridge + OAuth grants OK (availability works). Event *booking* via `create_event` still uses separate Google SA/oauth vars (not the Field Log OAuth client).
- `GOOGLE_OAUTH_CLIENT_SECRET` + `OAUTH_SEAL_KEY` on Group Agent.
- `CALENDAR_LUNCH` / `GROUP_CALENDAR` / `GROUP_VENUE` self-bound.

## Private source archive
- https://github.com/corey-boop/group-agent-2515-source (private) @ `ee22a73`

## CJ meeting
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Still open
1. Prove clean auto `roundQueue` on a fresh kickoff
