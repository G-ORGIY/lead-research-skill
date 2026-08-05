# Lead Research Skill

A Claude skill that builds a complete **Lead Research Sheet** for a new inbound B2B lead.

Give it a corporate email (`jane@acme.com`) or a name + company ("Jane Doe at Acme"), and it
researches both the person and the company, then fills out a structured Markdown brief:
the lead, the company, the buying committee, tech stack, trigger events, pain indicators,
marketable insights, and neutral discovery questions.

**Research only.** It does not write pitches, offers, or sales copy — it surfaces what's true
and lets you decide what to do with it.

## Install

**Claude Code** — clone into your skills directory:

```bash
git clone https://github.com/G-ORGIY/lead-research-skill.git ~/.claude/skills/lead-research
```

**Claude.ai / Desktop** — upload `SKILL.md` as a custom skill.

## Use

Just ask:

- "Research this lead: jane@acme.com"
- "Who is Jane Doe at Acme?"
- "New lead came in — prep me for the call"
- "Find trigger events for Acme"

The skill needs web search enabled to do its job.

## License

MIT
