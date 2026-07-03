---
name: bs-ai-e2e
description: Use when validating complex end-to-end browser workflows that require user interaction plus runtime evidence such as network responses, console errors, API state, screenshots, or performance signals.
triggers:
  - /bs-ai-e2e
  - /full-e2e
  - 全量测试
  - 深度测试
  - end-to-end test
  - full browser test
  - 自动化诊断
  - failure diagnosis
version: 3.0.0
---

# BS AI E2E

Release-grade workflow validation. Drive the browser like a user and collect runtime evidence like a debugger. Use the repo's real E2E setup first; add MCP/DevTools only when available and useful.

## Use For

- Multi-page or cross-module workflows: login -> create/edit/approve/order/payment-like flows.
- Changes touching persistence, auth, permissions, workflow state, or multiple services.
- Failures that need root-cause evidence, not just pass/fail.

Use `bs-ai-lightweight` for simple smoke checks and `bs-ai-standard` for single-feature testing.

## Evidence Contract

For each critical step, capture enough evidence to prove both UI and system behavior:

- User action and expected result.
- Visible UI assertion or screenshot.
- Relevant network/API status and payload summary.
- Console errors/warnings.
- Data or state check when the feature depends on persistence.

## Failure Protocol

On any failure, do not immediately rerun from the start. Collect evidence, then read `autopsy-matrix.md` and classify the root cause before retrying.

Allowed auto-heal is limited to transient service delay, session expiry, selector drift, or dismissible UI overlay. Do not auto-heal frontend bugs, backend 5xx, state corruption, security warnings, or repeated failures.

## Report

Always output a short dev card in chat. Save a full report only when the user asks, the run is release-facing, or the workflow produced non-trivial evidence. Use `test-report-template.md` for saved reports.

## Guardrails

- Do not test production-mutating flows without explicit authorization and a cleanup plan.
- Do not call a flow passed unless both visible behavior and relevant network/API evidence agree.
- Do not hide flaky behavior behind repeated retries.
- Keep local, staging, and production verification clearly separated.

## References

- Failure classification: `autopsy-matrix.md`
- Saved report format: `test-report-template.md`
