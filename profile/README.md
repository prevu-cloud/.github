# Prevu Cloud

**Preview environments for coding agents.**

Prevu gives AI coding agents disposable staging environments with SSH access, public preview URLs, and a simple CLI workflow — so changes can be tested and shared without wiring up CI, servers, or long-lived dev boxes.

## What we open source

- [`prevu`](https://github.com/prevu-cloud/prevu) — public CLI, agent skills, and staging image contract.
- `@prevu/cli` — create, list, connect to, and share Prevu environments from the terminal.
- `@prevu/skills` — agent-facing instructions that help coding agents use Prevu consistently.

The hosted Prevu service, account system, billing, and internal orchestration remain separate from the public components.

## Get started

```sh
npm install -g @prevu/cli
prevu auth login
prevu env list
```

Learn more at [prevu.cloud](https://prevu.cloud).
