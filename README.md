# PAI Protocol

[![Checks](https://github.com/pai-network/pai-protocol/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/pai-network/pai-protocol/actions/workflows/checks.yml)

One memory layer for AI hardware from every maker. The user owns it, and any AI can connect.

- **Six standard memory tools on MCP.** Any MCP client can use them, with the user's grant.
- **Local-first.** Memory lives on the user's own home node. The network never stores it and never reads it.
- **Zero-knowledge relay.** Devices talk to the home node through an end-to-end encrypted inbox.
- **Consent.** Every write is a proposal: propose → check → approve. Forgetting reaches every device.
- **A standard Skill** that teaches agents when and how to use memory.

**Status:** spec v0.1 draft, approved 2026-11-18. It covers:
- architecture and the memory model;
- the six tools;
- grants, identity and pairing;
- the inbox and relay;
- write validation;
- export and backups;
- versioning, conformance and security;
- the standard Skill.
**License:** Apache-2.0

## Layout

| Path | What |
|---|---|
| [`spec/pai-spec-0.1.md`](spec/pai-spec-0.1.md) | The specification |
| [`schemas/`](schemas/) | JSON Schemas (draft 2020-12): memory object, registered slots, grants, identity and pairing, inbox messages, export and backup files |
| [`schemas/tools/`](schemas/tools/) | The six MCP tool definitions, ready to serve |
| [`scripts/`](scripts/) | `build_tools.py` regenerates `schemas/tools/` and `schemas/inbox.schema.json`; `check_schemas.py` runs the schema self-tests. [CI](.github/workflows/checks.yml) runs both on every push and pull request. |
| [`skill/pai-memory/SKILL.md`](skill/pai-memory/SKILL.md) | The standard Skill |
| [`conformance/`](conformance/) | Conformance data: the starter write-validation corpus (English and Chinese), and crypto test vectors |
| [`OPEN-QUESTIONS.md`](OPEN-QUESTIONS.md) | Questions still open for v0.1 |

## The six tools

| Tool | Role |
|---|---|
| `memory_profile` | Read: the user's profile, loaded at the start of a conversation |
| `memory_search` | Read: search memory |
| `memory_get` | Read: fetch one memory |
| `memory_propose` | Propose a new or updated memory |
| `memory_forget` | Forget a memory, and remove it from every device |
| `memory_categories` | Scope: list the categories this client may read and write |

Chapter 5 of the spec defines their inputs, outputs and errors.
