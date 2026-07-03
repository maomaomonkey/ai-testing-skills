---
name: bs-ai-standard
description: Use when validating an individual browser-facing feature with real interaction, assertions, network/API awareness, auth state, forms, or reusable Playwright test generation.
triggers:
  - /bs-ai-standard
  - /bs-test
  - 标准测试
  - 功能测试
  - standard test
  - feature test
version: 2.0.0
---

# BS AI Standard

Feature-level browser testing. Use Playwright MCP, the repo's Playwright tests, or generated Playwright code depending on what is available in the current environment.

## Use For

- One feature or user story with browser interaction.
- Form-heavy flows, auth state reuse, API response assertions, or mocked edge cases.
- Turning an explored flow into a reusable Playwright test.

Use `bs-ai-lightweight` for quick smoke checks. Use `bs-ai-e2e` for cross-module workflows, performance/runtime autopsy, or release-grade evidence.

## Workflow

1. Identify the feature contract: user action, expected UI result, expected API/network result, and data cleanup needs.
2. Prefer existing tests and helpers. If using MCP, navigate, snapshot, interact by semantic refs, and assert after each meaningful state transition.
3. Check console and relevant network responses after the action, not only visible text.
4. Save or restore auth state only when the repo already supports it or the target environment permits it.
5. If the flow is worth preserving, generate or write a focused Playwright test and run it once.

## Guardrails

- Do not rely on CSS/XPath selectors when semantic locators or MCP refs are available.
- Do not reuse real production accounts or mutate production data unless explicitly authorized.
- Do not treat "page visible" as enough when the feature depends on API behavior.
- Report any mocks, seeded data, skipped cleanup, or environment assumptions.

## Output

Report tested flow, environment, assertions, network/console findings, artifacts created, cleanup performed, and residual risk.
