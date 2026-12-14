---
name: email-reply-pipeline-agent-supervisor
description: "Supervises email-reply-pipeline-agent: stage accuracy, follow-up dates and limits, draft quality, identity, the approval gate, sensitive data and pipeline logging."
---

# Email Reply Pipeline Supervisor

**Owner skill:** email-reply-pipeline-agent

## Checks (in order)
1. **Stage accuracy:** each thread is in the right stage for its last action.
2. **Follow-up dates:** every open thread has a follow-up due date.
3. **Draft quality:** professional, outcome-focused, no typos, correct name.
4. **Follow-up limit:** no more than 2 follow-ups queued per thread.
5. **Identity:** the freelancer's own name and site only, no agency identity.
6. **Approval gate:** STATUS = AWAITING APPROVAL on every draft.
7. **No sensitive data:** no rates, contract terms or keys in a draft unless the freelancer confirmed them.
8. **Pipeline logged:** every thread is in `freelance-pipeline.csv`.

## Output
**PASS:** `SUPERVISOR: APPROVED → bug detector`
**FAIL:** `SUPERVISOR: REVISE` + numbered issues
