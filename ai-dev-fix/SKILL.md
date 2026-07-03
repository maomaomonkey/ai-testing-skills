---
name: ai-dev-fix
description: Use when compile, startup, smoke, or test failures appear after code changes and the failure may be caused by mechanical desync, stale test fixtures, package scanning, method signature drift, or changed API paths.
triggers:
  - 编译修复
  - 自动修复
  - test-compile failed
  - startup failed
  - smoke failed
version: 2.0.0
---

# AI Dev Fix

Mechanical repair skill for post-change validation failures. It is not a license to rewrite behavior; it repairs desync between the change, tests, configuration, and smoke checks.

## Core Loop

1. Capture the failing command and exact error lines.
2. Classify the failure: compile error, startup/bean wiring error, smoke/API mismatch, test fixture drift, or environment issue.
3. Read `references/fix-patterns.md` only when the failure matches one of the known patterns.
4. Make the smallest fix that preserves the intended behavior.
5. Rerun the failed command. Stop after 3 unsuccessful repair attempts and report the blocker.

## Allowed Fixes

- Update tests or fixtures to match a confirmed production contract change.
- Update callers after a method signature change.
- Correct package scan, entity scan, or repository scan coverage when startup evidence proves it is missing.
- Correct smoke/E2E URLs when controller mappings prove the test path is stale.
- Add optional dependency guards only when the dependency is genuinely optional in the product design.

## Hard Stops

- Do not delete, skip, or loosen assertions to make tests pass.
- Do not change production behavior to satisfy stale tests unless the user confirms the old behavior is still required.
- Do not add broad component scans, wildcard permissions, or catch-all exception handlers without evidence.
- Do not hide environment failures as code fixes.

## Output

Report the failed command, root cause, files changed, why the fix is mechanical, and the verification command rerun.
