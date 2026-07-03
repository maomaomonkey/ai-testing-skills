---
name: ai-dev-orchestrator
description: Use when code changes need post-change validation in a Spring Boot, Maven multi-module, or similar full-stack application, especially when compile, smoke, API, or browser checks may be required.
triggers:
  - /dev-orchestrate
  - /开发编排
  - 开发完成后验证
  - 一键验证
  - 全流程验证
version: 2.0.0
---

# AI Dev Orchestrator

Post-change validation entrypoint. Use the lightest verification path that can prove the change works; do not force a fixed pipeline when the repo already exposes a better build, test, or smoke command.

## Use When

- Source changes affect entities, services, controllers, repositories, config, API contracts, frontend behavior, auth, permissions, or integration points.
- The user asks for `/dev-orchestrate`, `/开发编排`, one-click validation, smoke testing, or "AI finished, verify it".
- You are unsure whether compile, backend smoke, API checks, or browser checks are needed.

Skip when the diff is comments, formatting, docs-only, or a clearly isolated text/style tweak with no runtime behavior.

## Validation Contract

1. Inspect the actual diff and project commands first. Prefer existing repo scripts, CI config, Makefile, Maven/Gradle/npm scripts, and test docs over examples in this skill.
2. Choose validation depth by risk. If uncertain, read `../ai-test-route/SKILL.md` and `../ai-test-route/references/test-depth-guide.md`.
3. Run the closest meaningful checks: compile/build, focused tests, smoke/API checks, then browser/E2E only when justified.
4. If a check fails from mechanical desync, read `../ai-dev-fix/SKILL.md`. Fix only the cause of the failure, then rerun the failed check.
5. Produce a concise report with: diff summary, checks run, pass/fail evidence, files changed during auto-fix, remaining risks, and whether verification was local-only or live/online.

## Guardrails

- Do not use hardcoded paths, ports, accounts, package names, or endpoints unless the project configuration or user provides them.
- Do not weaken tests, delete assertions, skip failing tests, or change expected behavior just to get green.
- Stop after repeated failed fixes and report the exact blocker with command output and file locations.
- Keep local green separate from online/live verified.

## References

- Maven command patterns: `references/maven-phases.md`
- Smoke endpoint template: `references/smoke-checks.md`
