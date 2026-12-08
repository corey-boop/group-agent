# Group Agent 2515 takeover status

## Live
| Worker | Version | Role |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `c446adb8-7d8b-4f09-8f1e-ed6b3937edd2` | **Group Agent** (SMS + Equalized + Cedar Field Log R/W + calendar self-bound) |

Calendar shard `group-agent-2515-calendar` **deleted** 2026-12-08.

## Cedar Park / Floor Sequence
- Secret `CEDAR_FIELD_LOG_KEY` on Group Agent Worker (read/write).
- Service binding `CEDAR_FIELD_LOG` → `cedar-park-field-log`.
- Write tools + SMS photo confirm-post on Nate thread (`YES <room> [note]` / `NO`).

## Calendar
- `GOOGLE_OAUTH_CLIENT_SECRET` + `OAUTH_SEAL_KEY` on Group Agent.
- `CALENDAR_LUNCH` / `GROUP_CALENDAR` / `GROUP_VENUE` self-bound.
- Owner portal availability steps by meeting length and spreads early/mid/late free options (no overlapping 15-minute crawl).
- SMS `calendarContext` reads OAuth free/busy via `CALENDAR_LUNCH` `/freebusy` (ICS remains fallback).
- If the seal key was newly generated, re-connect Google at `/owner/calendar/status`.

## Private source archive
- https://github.com/corey-boop/group-agent-2515-source (private) @ `ee22a73`

## CJ meeting
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Still open
1. Prove clean auto `roundQueue` on a fresh kickoff
2. Re-check portal availability after coherent-slot deploy; confirm 1:1 SMS sees free/busy
