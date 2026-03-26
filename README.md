# ChatGPT Orders Skill

A self-contained skill for routing explicit ChatGPT requests into copy/paste-ready orders for ChatGPT Deep Research, ChatGPT Agent, or ChatGPT Pro review.

This repo is the public, standalone version of a skill I use in my own workspace. The internal version had private workspace references and helper-skill dependencies. This version removes those and keeps the core behavior intact.

## What It Does

When a user explicitly asks for ChatGPT, this skill helps the local agent decide whether to:

- keep the work local
- create a `ChatGPT Deep Research Order`
- create a `ChatGPT Agent Order`
- create a `ChatGPT Pro Review Order`

Each lane returns:

- why this lane is the right fit
- what context to include
- a copy/paste-ready order
- what to bring back so the local agent can reconcile the result

## Why This Exists

If you use Codex or Claude Code heavily, ChatGPT can be a useful overflow lane for:

- deep research that would burn local tokens
- browser-side Agent work
- second-pass reviews on hard questions, drafts, or architecture decisions

The local agent should still stay canonical. ChatGPT is leverage, not the source of truth.

## Repo Layout

```text
chatgpt-orders-skill/
├── SKILL.md
├── README.md
├── LICENSE
├── MIGRATION.md
├── agents/
│   └── openai.yaml
├── nodes/
│   ├── lane-agent.md
│   ├── lane-deep-research.md
│   ├── lane-pro-review.md
│   ├── selector.md
│   └── trust-boundary.md
├── references/
│   └── chatgpt-handoffs.md
├── shared/
│   ├── interaction-gates.md
│   └── output-discipline.md
└── tests/
    └── parity.json
```

## Install

Clone or copy this repo into your tool's skills directory as `chatgpt`.

### Codex

If you use the default Codex skills path:

```bash
git clone https://github.com/Jdjohnson/chatgpt-orders-skill.git ~/.codex/skills/chatgpt
```

If you use `CODEX_HOME`, place it at:

```text
$CODEX_HOME/skills/chatgpt
```

### Claude Code

Place the repo in the skills directory your Claude Code setup scans, keeping `SKILL.md` at the root of the installed skill folder.

## Trigger Phrases

Typical prompts that should trigger this skill:

- `$chatgpt research the vendor landscape for X and draft the right order`
- `Place a ChatGPT order to use Agent for this`
- `$chatgpt give me a second-pass review on this architecture`

## Design Notes

- Explicit ChatGPT wording wins over ambient local research behavior.
- Bare `order` language is not enough to trigger the skill.
- The skill is local-first. If ChatGPT is unnecessary, it should return `Keep Local`.
- Returned ChatGPT output is evidence until the local agent reconciles it.

## License

MIT
