---
name: ai-test-route
description: Use when choosing how much validation a code change needs, especially when deciding between compile-only, focused unit tests, smoke/API checks, browser feature tests, and full E2E.
triggers:
  - 测试路由
  - 选择测试深度
  - smart test
  - test depth
version: 2.0.0
---

# AI Test Route

Risk-based validation selector. Prefer the cheapest check that can catch the likely regression, then escalate only when the change touches higher-risk behavior.

## Routing Rules

| Risk | Typical change | Minimum validation |
| --- | --- | --- |
| Tiny | Docs, comments, static copy, isolated style | No runtime check or targeted UI smoke |
| Low | Internal refactor, entity/DTO/service change with no API contract shift | Compile/build + focused unit/integration tests |
| Medium | Controller, API response shape, error handling, auth edge case, form behavior | Compile/build + focused tests + API/browser smoke |
| High | New module, cross-module flow, database migration, permissions, payments/order-like workflow | Full workflow E2E with network/console evidence |

Read `references/test-depth-guide.md` when the scope is unclear or the repo has project-specific rules.

## Selection Protocol

1. Inspect changed files and current test assets.
2. Identify behavior touched, not just file count.
3. Prefer existing repo tests and smoke scripts over generic commands.
4. Escalate when the change affects API contracts, persistence, auth, permissions, or multi-step user state.
5. Never downgrade after a high-risk check fails; diagnose or report the failure.

## Output

State selected depth, reason, commands or skills used, skipped checks with rationale, and residual risk.
