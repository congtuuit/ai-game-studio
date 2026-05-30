# Agent Prompts

System prompts for each AI agent role in AI Game Studio.

## Usage

Copy the content of each file as the **system prompt** when initializing the corresponding AI agent in your tool of choice (Claude, GPT-4, Gemini, etc.).

## Agents

| File | Agent Role | Token Budget |
|------|-----------|-------------|
| [design-director.md](./design-director.md) | Design Director AI | 800 tokens/response |
| [economy-analyst.md](./economy-analyst.md) | Game Economy Analyst AI | 600 tokens/response |
| [engineering-director.md](./engineering-director.md) | Engineering Director AI | 1000 tokens/response |
| [qa-auditor.md](./qa-auditor.md) | QA Auditor AI | 600 tokens/response |
| [devops-automation.md](./devops-automation.md) | DevOps / Automation AI | 500 tokens/response |

## Context to Always Inject

Before any agent starts work on a task, inject these documents:

1. **Constitution** → `AI GAME STUDIO CONSTITUTION.md` (always)
2. **Decision Log** → `DECISION_LOG.md` (last 10 entries)
3. **Feature Document** → relevant GDD/TDD file (task-specific)

## Onboarding Template

```
[PASTE AGENT SYSTEM PROMPT HERE]

---

CONTEXT LOADED:
- Constitution: [version 2.0.0]
- Decision Log: [last 10 entries — paste here]
- Current Task: [TIER X] — [Feature Name]
- Feature Doc: [paste or "None"]
- Knowledge Base: [relevant entries or "None"]
```

## File Naming Convention for Feature Docs

```
docs/
├── features/
│   ├── DES-YYYYMMDD-NNN-feature-name.md    ← Design proposal
│   └── TDD-YYYYMMDD-NNN-feature-name.md    ← Technical design
├── agent-prompts/                            ← This folder
└── architecture/
    ├── client-architecture.md
    └── server-architecture.md
```
