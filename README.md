# AI Dev & Testing Skills

> Lean post-change validation skills for AI-assisted development.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.0.0-green.svg)]()

## Overview

This repository provides six skills for validating code after an AI agent changes it. v2 is designed for stronger models: the entry skills stay small, the model chooses the lightest sufficient verification path, and detailed repair/testing guidance lives in references.

The goal is not to force every project through a fixed pipeline. The goal is to make sure the agent proves the change with the right evidence and does not hide failures by weakening tests.

## Skills

| Skill | Role | Use when |
| --- | --- | --- |
| `ai-dev-orchestrator` | Main validation entrypoint | A code change may need compile, smoke, API, browser, or E2E checks |
| `ai-dev-fix` | Mechanical failure repair | Compile/startup/smoke/test failures look like desync, stale fixtures, scan gaps, or path drift |
| `ai-test-route` | Risk-based validation selector | The right test depth is unclear |
| `bs-ai-lightweight` | Fast local smoke checks | A quick page/API/login/single-flow check is enough |
| `bs-ai-standard` | Feature-level browser testing | A single feature needs interaction, assertions, API awareness, forms, or auth state |
| `bs-ai-e2e` | Release-grade workflow validation | A cross-page or cross-module workflow needs UI plus runtime evidence |

## Validation Contract

`ai-dev-orchestrator` should:

1. Inspect the actual diff, project scripts, CI config, and existing tests.
2. Choose validation depth by behavior risk, not by a fixed script.
3. Prefer existing repo commands over generic examples.
4. Use `ai-dev-fix` only for mechanical desync, never to weaken tests.
5. Report evidence: commands run, pass/fail results, files changed during repair, skipped checks, residual risk, and whether verification was local-only or live/online.

## Test Depth

| Risk | Typical change | Minimum validation |
| --- | --- | --- |
| Tiny | Docs, comments, static copy, isolated style | No runtime check or targeted UI smoke |
| Low | Internal refactor, entity/DTO/service change with no API contract shift | Compile/build + focused unit/integration tests |
| Medium | Controller, API response shape, error handling, auth edge case, form behavior | Compile/build + focused tests + API/browser smoke |
| High | New module, cross-module flow, database migration, permissions, payments/order-like workflow | Full workflow E2E with network/console evidence |

## Guardrails

- Do not use hardcoded paths, ports, accounts, package names, or endpoints unless the project configuration or user provides them.
- Do not delete, skip, or loosen tests just to get green.
- Do not call a browser flow passed unless UI assertions and relevant network/API evidence agree.
- Do not downgrade a failed high-risk check to a lighter one.
- Keep local green separate from staging or production verification.

## Installation

Copy the skill directories into your agent's skills directory.

```bash
cp -r ai-dev-orchestrator ~/.claude/skills/
cp -r ai-dev-fix ~/.claude/skills/
cp -r ai-test-route ~/.claude/skills/
cp -r bs-ai-lightweight ~/.claude/skills/
cp -r bs-ai-standard ~/.claude/skills/
cp -r bs-ai-e2e ~/.claude/skills/
```

For Codex local skills:

```bash
cp -r ai-dev-orchestrator ~/.codex/skills/
cp -r ai-dev-fix ~/.codex/skills/
cp -r ai-test-route ~/.codex/skills/
cp -r bs-ai-lightweight ~/.codex/skills/
cp -r bs-ai-standard ~/.codex/skills/
cp -r bs-ai-e2e ~/.codex/skills/
```

## References

Heavy guidance is kept out of the entry skills and loaded only when needed:

- `ai-dev-fix/references/fix-patterns.md`
- `ai-dev-orchestrator/references/maven-phases.md`
- `ai-dev-orchestrator/references/smoke-checks.md`
- `ai-test-route/references/test-depth-guide.md`
- `bs-ai-e2e/autopsy-matrix.md`
- `bs-ai-e2e/test-report-template.md`

## License

MIT License. See [LICENSE](LICENSE).
