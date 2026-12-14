# Email Follow-Up Assistant: AI Email Reply Drafts & Sales Pipeline

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757) ![claude.ai](https://img.shields.io/badge/claude.ai-skill-D97757) ![Skills](https://img.shields.io/badge/skills-3-blue) ![Version](https://img.shields.io/badge/version-1.0.0-green)

**AI email follow-up assistant for Claude: tracks client and prospect threads through a 7-stage sales pipeline, drafts email replies and follow-ups, and never sends on its own.**

> Part of **[ai-agent-skills](https://github.com/alikhn-Tech/ai-agent-skills)**: 31 free skills for freelancers and small businesses, one install.

## Quick start

```bash
git clone https://github.com/alikhn-Tech/email-follow-up-assistant.git && mkdir -p ~/.claude/skills && cp -r email-follow-up-assistant/skills/* ~/.claude/skills/
```

Then open Claude Code and ask: "Go through these client emails and update my pipeline: [paste threads]"

**Who it's for:** Freelancers who lose deals because follow-ups slip.

## What it does

- Puts every thread in a stage: new lead, replied, proposal sent, negotiating, contract sent, active, closed.
- Drafts the next reply and sets a dated follow-up.
- Caps follow-ups at 2 per thread without your decision.
- A supervisor and a bug detector check stages, dates, tone, identity and the approval gate.

## Skills in this repo

| Skill | What it does |
|---|---|
| `email-reply-bug-detector` | Bug detector for email-reply-pipeline-agent: stages, follow-up dates and limits, draft tone, identity, approval and pipeline logging. |
| `email-reply-pipeline-agent` | Tracks client and prospect email threads through a 7-stage freelance pipeline, drafts replies and dated follow-ups for review, and never sends anything on its own. |
| `email-reply-pipeline-agent-supervisor` | Supervises email-reply-pipeline-agent: stage accuracy, follow-up dates and limits, draft quality, identity, the approval gate, sensitive data and pipeline logging. |

## Install

### Claude Code

```bash
git clone https://github.com/alikhn-Tech/email-follow-up-assistant.git
mkdir -p ~/.claude/skills
cp -r email-follow-up-assistant/skills/* ~/.claude/skills/
```

On Windows, copy each folder inside `skills/` into `%USERPROFILE%\.claude\skills\`. To use the skills in one project only, copy them into that project's `.claude/skills/` folder instead. Start a new Claude Code session and the skills load on their own.

### claude.ai

1. Download this repo (Code → Download ZIP) and unzip it.
2. Zip each folder inside `skills/` on its own (the folder that holds `SKILL.md`).
3. In claude.ai, open Settings, find the Skills section, and upload each zip.

### Set up

- Pairs well with freelance-invoice-generator and client-onboarding-agent.

## Example prompts

- "Go through these client emails and update my pipeline: [paste threads]"
- "Which threads need a follow-up today? Draft them."

## Safety by design

These skills draft and check. They never send, post, pay, apply or sign on their own: every output waits for your written approval.

## Contributing

Found a bug or have an idea? Open an issue, or read [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. See [LICENSE](LICENSE).

---

If this skill saves you time, a ⭐ star helps other freelancers find it.

Built by **Ali Khan** · [alikhn.com](https://alikhn.com) · AI automation, web development and growth marketing for small businesses.
