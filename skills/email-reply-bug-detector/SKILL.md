---
name: email-reply-bug-detector
description: "Bug detector for email-reply-pipeline-agent: stages, follow-up dates and limits, draft tone, identity, approval and pipeline logging."
---

# Email Reply Bug Detector

**Owner:** email-reply-pipeline-agent

## Bug tests

| # | Test | Pass | Bug if |
|---|---|---|---|
| 1 | Stage correct | Matches last action | Stage not updated after an action |
| 2 | Follow-up date | Set for every open thread | Missing or past due |
| 3 | Follow-up limit | ≤ 2 queued per thread | 3+ without the freelancer's decision |
| 4 | Draft tone | Professional, specific, no typos | Generic, sloppy, wrong name |
| 5 | Identity | Freelancer's own name and site | Agency reference |
| 6 | Approval | AWAITING GO | Sent without GO |
| 7 | Pipeline logged | In freelance-pipeline.csv | Missing |
| 8 | Rate in draft | Only if confirmed | Rate assumed in a reply |

**All clear:** `BUG DETECTOR: CLEAN ✓ — replies ready for the freelancer's GO`
