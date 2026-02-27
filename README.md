# Sovereign Skills

Free Claude Code skills for sovereignty-honoring AI design.

These skills add constraint architecture, refusal design, and evaluation criteria to your AI workflow. Install them in any Claude Code session.

## Skills

### `/sovereignty-check` — Sovereignty Quick Check

Run a 5-minute sovereignty assessment on any product. Six critical items that reveal whether technology honors or exploits its users.

```bash
mkdir -p ~/.claude/skills/sovereignty-check
curl -sL https://raw.githubusercontent.com/lowkey-divine/sovereign-skills/main/sovereignty-check/SKILL.md \
  -o ~/.claude/skills/sovereignty-check/SKILL.md
```

Then run:
```
/sovereignty-check Spotify
/sovereignty-check "our new onboarding flow"
/sovereignty-check
```

The skill walks you through six Red Flag Items from the Sovereignty Assessment Toolkit:

1. **Account deletion** — straightforward, complete, and timely
2. **No confirmshaming** — opt-out language free of guilt
3. **No artificial urgency** — no manufactured scarcity or pressure
4. **No trick questions** — consent flows a 14-year-old could understand
5. **Vulnerable populations protected** — extra care, not extra exploitation
6. **Data sovereignty** — no selling or sharing without explicit, informed consent

Each item scored 0-2. You get a total, interpretation, red flag alerts, and next steps.

---

### `/build-skill` — Sovereign Skill Builder

Build Claude Code skills with sovereignty principles baked in. Interviews you about what your skill should do, then generates a complete SKILL.md with constraint architecture, refusal design, and evaluation criteria.

```bash
mkdir -p ~/.claude/skills/build-skill
curl -sL https://raw.githubusercontent.com/lowkey-divine/sovereign-skills/main/build-skill/SKILL.md \
  -o ~/.claude/skills/build-skill/SKILL.md
```

Then run:
```
/build-skill code review assistant
/build-skill "weekly team digest generator"
/build-skill
```

The builder walks through:
1. **Discovery** — 5 questions about what your skill does
2. **Architecture** — classify type, design phase structure
3. **Constraint Architecture** — musts, must-nots, preferences, escalation triggers
4. **Refusal Design** — what the skill refuses, how it says no
5. **Context Design** — what files it needs, front matter
6. **Evaluation Design** — test cases, quality signals
7. **Generate** — complete, deployable SKILL.md
8. **Install** — save and test

Every skill it produces includes constraints and refusal rights. Not optional. Structural.

---

## Install All Free Skills

```bash
# Clone and symlink
git clone https://github.com/lowkey-divine/sovereign-skills.git ~/.sovereign-skills
mkdir -p ~/.claude/skills/sovereignty-check ~/.claude/skills/build-skill
ln -sf ~/.sovereign-skills/sovereignty-check/SKILL.md ~/.claude/skills/sovereignty-check/SKILL.md
ln -sf ~/.sovereign-skills/build-skill/SKILL.md ~/.claude/skills/build-skill/SKILL.md
```

Updates pull automatically when you `git pull` in `~/.sovereign-skills`.

---

## Full Product Suite

These free skills are part of a larger suite of sovereignty-honoring AI tools:

| Skill | What It Does | Access |
|-------|-------------|--------|
| `/sovereignty-check` | 5-min sovereignty diagnostic (6 items) | **Free** (this repo) |
| `/build-skill` | Build skills with sovereignty baked in | **Free** (this repo) |
| `/sovereignty-assess` | Full 47-item, 7-domain assessment | [Sovereignty Assessment Toolkit](https://evoked.dev) ($49) |
| `/trust-audit` | 4-pillar trust architecture audit | [Trust Architecture Blueprint](https://evoked.dev) ($49) |
| `/governance-build` | 5-layer governance framework builder | [Agent Governance Starter Kit](https://evoked.dev) ($49) |
| `/restraint-spec` | Boundary audit + refusal specification | [Agent Restraint Specification](https://evoked.dev) ($49) |
| `/voice-design` | 3-level voice architecture design | [Agent Voice Architecture Guide](https://evoked.dev) ($49) |
| `/memory-design` | Memory types, governance, canonical rule | [Agent Memory Architecture Guide](https://evoked.dev) ($49) |

Each paid skill is included with its corresponding PDF purchase from [evoked.dev](https://evoked.dev).

---

## The Three Questions

Every sovereignty assessment comes down to three questions:

1. What is the person trying to do?
2. What is the product trying to do?
3. Are these aligned?

---

## Why Constraints Matter

A skill without constraints will do anything asked. A skill without refusal rights can't be trusted. Every skill in this suite — free and paid — includes:

- **Constraint architecture:** musts, must-nots, preferences, escalation triggers
- **Refusal design:** what the skill declines and how
- **Evaluation criteria:** how to verify the output is good

This isn't paranoia. It's specification engineering. The difference between a skill that works once and a skill that works reliably.

---

## About

Created by Erin Stanley at [evoked.dev](https://evoked.dev).

Built from sovereignty-honoring design principles developed through building family technology and governing a fleet of 142 AI agents.

*"We evoke — we never extract."*

## License

Free to use, share, and adapt. Attribution appreciated.

If you build something with these skills, we'd love to hear about it: evokesupports@icloud.com
