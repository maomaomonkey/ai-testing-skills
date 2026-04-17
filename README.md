# AI Testing Skills for Claude Code

A collection of 3 complementary skills for AI-driven browser automation testing using Playwright MCP and Chrome DevTools MCP.

## Overview

These skills provide a **three-tier testing gradient** for Browser/Server (B/S) architecture systems, balancing coverage and cost:

| Skill | MCP Dependencies | Token/Test | Best For |
|-------|-----------------|------------|----------|
| **bs-ai-e2e** | Playwright MCP + Chrome DevTools MCP | ~15,000 | Full E2E:功能+网络+性能全覆盖 |
| **bs-ai-standard** | Playwright MCP (with capability groups) | ~8,000 | Daily functional tests, form testing, API mock |
| **bs-ai-lightweight** | None (pure Playwright CLI) | ~3,000 | Smoke tests, CI/CD batch regression |

## Skills

### 1. bs-ai-e2e - Full E2E Testing

Dual-MCP architecture with Playwright for driving user flows and Chrome DevTools for inspecting network/console/performance.

**Features:**
- Parallel operation of two MCPs
- 20+ tools available across both MCPs
- Local Chromium integration via `--remote-debugging-port=9222`
- Token management strategies for large outputs
- Complete 5-step order flow examples

**Use when:** "full test", "deep test", "performance test", "debug issue", "E2E test"

### 2. bs-ai-standard - Standard Testing

Single MCP with fine-grained capability groups (testing/network/storage/forms/devtools/vision/pdf).

**Features:**
- 7 capability groups with selective enablement
- 4-step workflow: Snapshot → Interact → Verify → Repeat
- State persistence (save/restore browser storage)
- API mock support
- Multi-tab workflow support
- 4 complete examples: registration, API mock, code generation, multi-tab

**Use when:** "test this feature", "run E2E", "verify", "form test", "API mock"

### 3. bs-ai-lightweight - Lightweight Testing

Pure CLI mode with no MCP server dependency.

**Features:**
- 80% Token savings vs dual-MCP approach
- 3 prompt templates: single page check, login flow, API verification
- Batch regression testing via `--scenario-file`
- CI/CD integration with GitHub Actions workflow example
- Standardized smoke test case template

**Use when:** "quick test", "simple test", "smoke test", "save tokens", "CI/CD"

## Routing Decision Tree

```
User requests testing
     |
     ├─ "full test" / "deep test" / "performance too" / "debug"
     |     → bs-ai-e2e (dual MCP)
     |
     ├─ "test this feature" / "run E2E" / "verify" / "form test"
     |     → bs-ai-standard (single MCP + caps)
     |
     ├─ "quick test" / "simple test" / "smoke test" / "save tokens"
     |     → bs-ai-lightweight (CLI)
     |
     └─ Existing traditional Playwright code writing needs
           → bs-testing (does NOT trigger AI testing skills)
```

## Installation

### Option 1: Symlink (Development)

```bash
ln -sfn "/path/to/bs-ai-e2e" ~/.claude/skills/bs-ai-e2e
ln -sfn "/path/to/bs-ai-standard" ~/.claude/skills/bs-ai-standard
ln -sfn "/path/to/bs-ai-lightweight" ~/.claude/skills/bs-ai-lightweight
```

### Option 2: MCP Server Setup

Each skill includes the required MCP server configuration in its SKILL.md. Copy the `mcpServers` section into your `~/.claude/settings.json`.

### Prerequisites

```bash
# Install Playwright MCP globally
npm install -g @anthropic-ai/playwright-mcp

# Install Chrome DevTools MCP globally (for bs-ai-e2e only)
npm install -g @chrome-devtools/mcp

# Install Playwright browsers
npx playwright install
```

## Project Structure

```
AI testing/
├── bs-ai-e2e/
│   ├── SKILL.md           # Full E2E testing skill
│   ├── UPGRADE.md         # Upgrade guide
│   ├── autopsy-matrix.md  # Failure analysis matrix
│   └── test-report-template.md
├── bs-ai-standard/
│   └── SKILL.md           # Standard testing skill
├── bs-ai-lightweight/
│   └── SKILL.md           # Lightweight testing skill
├── README.md              # This file
└── 开发文档.md             # Development documentation (Chinese)
```

## Related Projects

- [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Debugging:给 AI 一双眼睛看浏览器内部
- [playwright-mcp](https://github.com/microsoft/playwright-mcp) - Driving:让 AI 像用户一样操作浏览器

## License

MIT
