# AI Dev & Testing Skills for Claude Code

> Automate the full "analyze → fix → compile → smoke test → test" pipeline after AI modifies code. You just look at the result.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.1.0-green.svg)]()

---

## Overview

A **6-skill system** for AI-driven development on Spring Boot multi-module projects:

| Layer | Skill | Purpose | Trigger |
|-------|-------|---------|---------|
| **Orchestration** | `ai-dev-orchestrator` | Main entry, runs full validation pipeline | `/dev-orchestrate` or `/开发编排` |
| **Auto-fix** | `ai-dev-fix` | Auto-fixes compilation errors, test desync, scan issues | Internal (called by orchestrator) |
| **Test routing** | `ai-test-route` | Smart test depth selection based on change scope | Internal (called by orchestrator) |
| **Lightweight test** | `bs-ai-lightweight` | CLI smoke test, no MCP needed | Via orchestrator or `/bs-ai-lightweight` |
| **Standard test** | `bs-ai-standard` | Single-MCP functional + API testing | Via orchestrator or `/bs-ai-standard` |
| **Full E2E** | `bs-ai-e2e` | Dual-MCP: Playwright + Chrome DevTools | Via orchestrator or `/bs-ai-e2e` |

## Quick Start

```
1. AI modifies code    → "Change Inventory.unit from Enum to String"
2. AI finishes         → Run "/dev-orchestrate"
3. Read the report     → Pass = submit, Fail = let AI fix
```

---

## Architecture

```
                    /dev-orchestrate
                          │
                          ▼
                 ai-dev-orchestrator
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
        ai-dev-fix    (compile+smoke)  ai-test-route
      (auto-fix)     (internal)      (test router)
                                            │
                                    ┌───────┼───────┐
                                    ▼       ▼       ▼
                              bs-ai-  bs-ai-  bs-ai-
                              light  standard  e2e
```

### Pipeline

| Phase | What it does | Duration |
|-------|-------------|----------|
| 1. Impact Analysis | Scans changes, identifies what needs syncing | 10s |
| 2. Auto Fix | Fixes test desync, import errors, component scan gaps | 30s-2m |
| 3. Compile | `mvn test-compile` + `mvn install` | 1-3m |
| 4. Smoke Test | Checks core APIs return 200 | 30s-1m |
| 5. Smart Test | Selects test depth based on change scope | 3-20m |
| 6. Report | Summary card (always output) | 5s |

---

## Orchestration Skills

### ai-dev-orchestrator

Main entry point. Orchestrates the full validation pipeline.

**Triggers**: `/dev-orchestrate`, `/开发编排`

**When to use**: After any code change that affects Entity, Controller, Service, Repository, or frontend components.

**When to skip**: Only changed comments, formatting, or whitespace.

### ai-dev-fix

Auto-fix engine. Not directly triggered by users.

**Fix patterns**:

| Pattern | Symptom | Fix |
|---------|---------|-----|
| Entity field change | Test compilation type mismatch | Sync type references in tests |
| Mockito ambiguity | `thenReturn(T)` ambiguous | Add type cast or use `doReturn` |
| @ComponentScan miss | Bean not found | Add missing package to scan |
| Optional dependency | WebSocket bean missing | Add `@ConditionalOnBean` + `@Nullable` |
| GlobalExceptionHandler not working | Exceptions return 500 | Verify package scan coverage |
| Method signature change | Caller compilation fails | Remove/update method calls |
| API path mismatch | E2E test 404 | Fix test URL |
| Dependency version mismatch | Maven can't resolve | Install dependencies in order |

### ai-test-route

Smart test depth selector. Not directly triggered by users.

| Change scope | Test depth | External skill | Duration |
|-------------|-----------|---------------|----------|
| Frontend text/style only | Frontend smoke | Direct check | 30s |
| Single Entity/Service | Lightweight | bs-ai-lightweight | 3-5m |
| Controller/API changes | Standard | bs-ai-standard | 5-10m |
| New module, multi-module refactor | Deep E2E | bs-ai-e2e | 10-20m |

---

## Testing Skills

### bs-ai-e2e - Full E2E Testing

Dual-MCP architecture with Playwright for driving user flows and Chrome DevTools for inspecting network/console/performance.

**Features**:
- Parallel operation of two MCPs
- 20+ tools available across both MCPs
- Local Chromium integration via `--remote-debugging-port=9222`
- Token management strategies for large outputs
- Complete 5-step order flow examples

**Use when**: "full test", "deep test", "performance test", "debug issue", "E2E test"

### bs-ai-standard - Standard Testing

Single MCP with fine-grained capability groups (testing/network/storage/forms/devtools/vision/pdf).

**Features**:
- 7 capability groups with selective enablement
- 4-step workflow: Snapshot → Interact → Verify → Repeat
- State persistence (save/restore browser storage)
- API mock support
- Multi-tab workflow support

**Use when**: "test this feature", "run E2E", "verify", "form test", "API mock"

### bs-ai-lightweight - Lightweight Testing

Pure CLI mode with no MCP server dependency.

**Features**:
- 80% Token savings vs dual-MCP approach
- 3 prompt templates: single page check, login flow, API verification
- Batch regression testing via `--scenario-file`
- CI/CD integration with GitHub Actions workflow example

**Use when**: "quick test", "simple test", "smoke test", "save tokens", "CI/CD"

---

## Typical Scenarios

### Scenario 1: Entity Change

```
You: "Change Inventory unit field from Enum to String"
AI: Modified Inventory.java, InventoryDTO.java
You: "/dev-orchestrate"
AI: Impact Analysis → Fix Tests → Compile → Smoke → Test
    Report: ✅ All passed
```

**Before**: Manual compile → test fails → paste to AI → fix test → recompile → 3 rounds
**Now**: One command, fully automatic

### Scenario 2: New Module

```
You: "Add purchase approval module"
AI: Created Controller/Service/Repository
You: "/dev-orchestrate"
AI: Check component scan → Confirm coverage → Compile → Install → Start → Smoke → E2E
    Report: ✅ All passed, new module APIs normal
```

**Before**: Manual restart → API 404 → debug component scan → fix → restart → 4-5 rounds
**Now**: One command, fully automatic

### Scenario 3: Bug Fix

```
You: "Wrong password login returns 500, should be 401"
AI: Modified GlobalExceptionHandler and component scan
You: "/dev-orchestrate"
AI: Recompile → Reinstall → Detect old process → Prompt restart → Smoke verify 401
    Report: ✅ Bug fix verified
```

---

## Report Examples

### Success

```
✅ Dev Validation Complete | 2026-04-17 14:30
────────────────────────────────
Change: Inventory unit field from Enum to String
Scope: Small
  Impact Analysis: ✅ Complete
  Auto Fix: ✅ Fixed 2 test files
  Compile: ✅ Passed
  Package: ✅ Passed
  Smoke Check: ✅ 6/6 APIs passed
  Test: ✅ 3/3 passed (bs-ai-lightweight)
────────────────────────────────
Total time: 2m 15s
You can: Submit / Continue development
```

### Failure

```
❌ Dev Validation Incomplete | 2026-04-17 14:30
────────────────────────────────
  Impact Analysis: ✅ Complete
  Auto Fix: ❌ Failed after 3 attempts
  Compile Error: PurchaseOrderServiceTest.java:96 cannot find symbol getProcessDefinitionName()
  Suggestion: Manually check test file type matching with entity
────────────────────────────────
Manual intervention required
```

---

## Installation

### Install All Skills

Copy all directories to your Claude Code skills directory (`~/.claude/skills/`):

```bash
# Orchestration skills
cp -r ai-dev-orchestrator ~/.claude/skills/
cp -r ai-dev-fix ~/.claude/skills/
cp -r ai-test-route ~/.claude/skills/

# Testing skills
cp -r bs-ai-e2e ~/.claude/skills/
cp -r bs-ai-standard ~/.claude/skills/
cp -r bs-ai-lightweight ~/.claude/skills/
```

### Prerequisites

- Spring Boot multi-module project with Maven
- Maven installed and available in your shell
- Database running (required for smoke checks)
- (Optional) Playwright MCP + Chrome DevTools MCP for `bs-ai-e2e`

---

## Configuration

See [CONFIGURATION.md](CONFIGURATION.md) for:
- Setting project paths
- Configuring smoke API endpoints
- Customizing component scan packages
- Adapting for Gradle/Node.js projects

---

## File Structure

```
├── LICENSE
├── README.md              ← English (this file)
├── README.zh.md           ← 中文完整文档
├── CONFIGURATION.md       ← Setup guide (bilingual)
├── design.md              ← Design notes (Chinese)
├── ai-dev-orchestrator/
│   ├── SKILL.md
│   └── references/
│       ├── maven-phases.md
│       └── smoke-checks.md
├── ai-dev-fix/
│   ├── SKILL.md
│   └── references/
│       └── fix-patterns.md
├── ai-test-route/
│   ├── SKILL.md
│   └── references/
│       └── test-depth-guide.md
├── bs-ai-e2e/
│   ├── SKILL.md
│   ├── UPGRADE.md
│   ├── autopsy-matrix.md
│   └── test-report-template.md
├── bs-ai-standard/
│   └── SKILL.md
└── bs-ai-lightweight/
    └── SKILL.md
```

---

## Design Principles

| Karpathy Principle | Implementation |
|-------------------|----------------|
| **Think Before Coding** | Phase 1 analyzes impact before compiling |
| **Simplicity First** | Only verifies necessary layers |
| **Surgical Changes** | Fixes only affected files |
| **Goal-Driven Execution** | Success criteria = compile pass + smoke pass + test pass |

## License

MIT License. See [LICENSE](LICENSE) for details.
