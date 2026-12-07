# Group Agent 2515 takeover status

## Live
| Worker | Version |
| --- | --- |
| bot | `00a36e3d-cbf2-49d3-930b-3a9e4ae95ffa` |
| calendar | `b8f7c7b0-3158-43cc-a6f3-d95035d09669` |

## CJ meeting pilot
- Send gates, immediate ack, reclaim, clean times SMS.
- Meeting email: owner may supply; extract single address; numbered choice may include trailing text.
- **Booked** Mon Dec 7 **11:00 AM** Central, Beacon Hills → `cj@goupspring.com`.

## Nate thread Equalized access
- Conversation `CHc0a30441ea13a31203a7d01711054bf1` added to `BOARD_CONVERSATION_SIDS` (with existing `CH6d0a74…`).
- Read-only Equalized board tools enabled in that thread (`BOARD` → `equalized-board`, `BOARD_TOKEN` present).

## Nate thread Cedar Park construction data
- Cursor Cedar Park MCP declined; wired without that connector.
- Same NFM Cedar Park cost-audit DB as the ChatGPT project (`tpykluqhactrjzgyytqj` / cpcosttracker).
- `CEDAR_PARK_CONVERSATION_SIDS` = Nate thread; read-only `cedar_*` tools via Supabase REST + publishable anon key (no OAuth).
- Tools: describe_data, query_table, list_pay_applications, list_gmp_items, list_review_log, search_documents (keyword on `doc_chunks`).

## Research-bot lunch reply guard
No invented clock times/venues when calendar unavailable.

## Kickoff (CJ)
`Agent, schedule a one-hour in-person meeting with CJ this week`

## Still open
1. Private GitHub package push (403)
2. Prove clean auto `roundQueue` on a fresh kickoff (no manual repair)
