# Group Agent 2515 takeover status

## Live
| Worker | Version | Role |
| --- | --- | --- |
| `industrializing-nebraska-backend` | `7db088b0-197f-4296-bdaf-15c05f920c51` | **Group Agent** (SMS + Equalized + Cedar Field Log R/W + calendar package) |
| `group-agent-2515-calendar` | `72edb83b-d2ef-442c-b645-1875610251aa` | Temporary OAuth/calendar shard |

## Cedar Park / Floor Sequence
- Secret `CEDAR_FIELD_LOG_KEY` on Group Agent Worker (read/write).
- Service binding `CEDAR_FIELD_LOG` → `cedar-park-field-log` (same-account workers.dev fetch is blocked; CF 1042).
- Write tools allowlisted: `create_field_log_item`, `update_field_log_item`, `add_field_log_comment`, `attach_field_log_photo`.
- SMS photo → Field Log: Nate thread MMS is ingested; bot asks for `YES <room> [note]` then uploads via `/api/native/photos`, creates a task, and attaches. `NO` cancels.
- Verified `/admin/cedar-ping` `tools_list` + `photo_flow_status` (binding + write allowlist).
- Nate SID in `CEDAR_PARK_CONVERSATION_SIDS`.

## Architecture
- One codebase (`index.mjs` = bot + calendar). Calendar Worker remains until Google OAuth secrets are copied and bindings flip to self.

## CJ meeting
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Still open
1. Copy `GOOGLE_OAUTH_CLIENT_SECRET` + `OAUTH_SEAL_KEY` → self-bind calendar → delete shard
2. Private GitHub package push (403)
3. Prove clean auto `roundQueue` on a fresh kickoff
