# Group Agent 2515 takeover status

## Live
| Worker | Version |
| --- | --- |
| bot | `ec9d5d76-5ce8-49e5-9f52-90bd36660b48` |
| calendar | `b8f7c7b0-3158-43cc-a6f3-d95035d09669` |

## Root cause of silence
`groupSend` required `GROUP_LUNCH_ENABLED` + `GROUP_NEW_CONVERSATION_VERIFIED` + `GROUP_SUPPRESSION_VERIFIED`. All were false, so every group message failed closed.

## Fixed + repaired
- Send gates fixed for negotiation/meeting.
- Immediate ack path live.
- Stuck 8:36 round: ack sent + Beacon Hills / two times sent; round marked `active`.

## Kickoff
`Agent, schedule a one-hour in-person meeting with CJ this week`
