# Migration Note: chatgpt

Date: 2026-03-25
Change type: Public standalone extraction (`1.0.0`)

## What Changed

This repo is the standalone extraction of a private workspace skill.

The public version:

- keeps the node-first router pattern
- keeps the `order` output surface
- keeps the local-first trust boundary
- removes private workspace references
- removes the Atlas-specific helper dependency
- replaces private docs with local repo references

## Public Repo Mapping

| Private dependency | Public replacement |
|---|---|
| private workspace handoff doc | `references/chatgpt-handoffs.md` |
| shared private nodes | `shared/interaction-gates.md`, `shared/output-discipline.md` |
| Atlas helper lane | direct `agent` lane |
| Dot / Jarad language | generic `local agent` / `user` language |
