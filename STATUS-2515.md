# Group Agent 2515 takeover status

## Live
| Worker | Version |
| --- | --- |
| bot | `9401742e-f872-4d2f-a74b-c2ac0391e70d` |
| calendar | `b8f7c7b0-3158-43cc-a6f3-d95035d09669` |

## CJ meeting pilot
- Send gates, immediate ack, reclaim, clean times SMS.
- Meeting email: owner may supply; extract single address; numbered choice may include trailing text.
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Nate thread Equalized access
- Conversation `CHc0a30441ea13a31203a7d01711054bf1` added to `BOARD_CONVERSATION_SIDS` (with existing `CH6d0a74…`).
- Read-only Equalized board tools enabled in that thread (`BOARD` → `equalized-board`, `BOARD_TOKEN` present).

## Nate thread Cedar Park (Floor Sequence / Field Log)
- Wrong path removed: cpcosttracker pay-app audit DB is not Floor Sequence knowledge.
- Correct path: Field Log MCP gateway  
  `https://cedar-park-field-log.parametric-research.workers.dev/api/native/mcp`
- Nate SID in `CEDAR_PARK_CONVERSATION_SIDS`; read-only `cedar_*` tools map to MCP  
  `list_project_sources`, `resolve_project_entities`, `search_project_knowledge`,  
  `get_project_context`, `trace_project_dependencies`, `analyze_project`,  
  `get_project_evidence`, `get_idf_sprint`, `search_field_log`, `get_field_log_item`.
- **Blocked on secret:** Worker needs `CEDAR_PARK_FIELD_LOG_KEY` (`flk_…` Field Log read key, permission `field-log:read`). Without it, Cedar tools stay off.

## Research-bot lunch reply guard
No invented clock times/venues when calendar unavailable.

## Kickoff (CJ)
`Agent, schedule a one-hour in-person meeting with CJ this week`

## Still open
1. Add `CEDAR_PARK_FIELD_LOG_KEY` to `industrializing-nebraska-backend` (Field Log key settings → device label `Grok — Cedar Park`, `field-log:read` only)
2. Private GitHub package push (403)
3. Prove clean auto `roundQueue` on a fresh kickoff (no manual repair)
