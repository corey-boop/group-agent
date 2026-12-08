# Group Agent 2515 takeover status

## Live
| Worker | Version | Role |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `22084319-5352-45fd-82d8-46e163101fcb` | **Group Agent** (SMS + Equalized + Cedar Field Log R/W + calendar self-bound) |
| `group-agent-2515-calendar` | `72edb83b-d2ef-442c-b645-1875610251aa` | **Safe to delete** after you confirm (bindings no longer point here) |

## Cedar Park / Floor Sequence
- Secret `CEDAR_FIELD_LOG_KEY` on Group Agent Worker (read/write).
- Service binding `CEDAR_FIELD_LOG` → `cedar-park-field-log` (same-account workers.dev fetch is blocked; CF 1042).
- Write tools allowlisted: `create_field_log_item`, `update_field_log_item`, `add_field_log_comment`, `attach_field_log_photo`.
- SMS photo → Field Log: Nate thread MMS is ingested; bot asks for `YES <room> [note]` then uploads via `/api/native/photos`, creates a task, and attaches. `NO` cancels.
- Nate SID in `CEDAR_PARK_CONVERSATION_SIDS`.

## Calendar merge
- `GOOGLE_OAUTH_CLIENT_SECRET` + `OAUTH_SEAL_KEY` on Group Agent.
- `CALENDAR_LUNCH` / `GROUP_CALENDAR` / `GROUP_VENUE` self-bound to this Worker.
- OAuth redirect origin already `industrializing-nebraska-backend.parametric-research.workers.dev`.
- Pending: delete `group-agent-2515-calendar` after your OK (and re-connect Google if the new seal key differs from the shard's).

## Private source archive
- https://github.com/corey-boop/group-agent-2515-source (private) @ `ee22a73`

## CJ meeting
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Still open
1. Confirm calendar still works → delete `group-agent-2515-calendar`
2. Prove clean auto `roundQueue` on a fresh kickoff
