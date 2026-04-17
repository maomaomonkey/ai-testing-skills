---
name: bs-ai-lightweight
description: Use when running quick smoke tests, regression checks, or CI/CD batch verification where token efficiency is prioritized, when testing simple single-page flows without complex assertions, or when token budget is limited and MCP server overhead is unacceptable.
triggers:
  - /bs-ai-lightweight
  - /bs-quick
  - /bs-smoke
  - 快速测试
  - 轻量测试
  - 冒烟测试
  - quick test
  - smoke test
version: 1.0.0
---

# BS Testing Lightweight

Playwright CLI-driven browser automation with SKILL guidance. Minimum token overhead, maximum speed for quick checks.

## Overview

Instead of running an MCP server (which adds tool descriptions, schema overhead, and bidirectional communication), Playwright CLI executes commands directly. Combined with a lightweight SKILL file, this approach uses ~78% fewer tokens than MCP-based testing while maintaining full browser automation capability.

**Core principle:** CLI commands + SKILL guidance = fast, cheap, deterministic. No MCP protocol overhead, no tool discovery phase, no verbose schema.

## When to Use

- Smoke testing: verify critical paths are alive after deployment
- Regression checks: confirm a fix didn't break obvious flows
- CI/CD batch runs: many quick tests where token cost matters
- Token budget limited: working with models that have small context windows
- Simple single-page flows that don't need deep debugging

**Do NOT use for:** complex multi-step business flows (use `bs-ai-standard`), deep debugging / performance analysis (use `bs-ai-e2e`)

## Setup

### Install Playwright CLI

```bash
npm install -g @playwright/cli
# Verify
playwright --version
```

### No MCP Server Needed

This skill runs CLI commands directly. No MCP configuration required.

### Local Chromium Connection

```bash
# If you have local Chromium, Playwright CLI uses it automatically
# Or install Playwright browsers:
npx playwright install chromium
```

## Core Workflow

The CLI operates through natural language prompts. The SKILL file provides structured patterns.

### Pattern 1: Smoke Test

```
Input to Playwright CLI:
"Navigate to http://app.example.com, verify the page title contains 'Dashboard',
and confirm there is a navigation menu with 'Orders', 'Products', and 'Settings'."

Expected: Pass/Fail with screenshot on failure
```

### Pattern 2: Login Verification

```
Input to Playwright CLI:
"Go to http://app.example.com/login.
Fill username 'admin' and password 'admin123'.
Click the login button.
Verify the redirected page contains 'Welcome' text.
Take a screenshot."
```

### Pattern 3: Form Submission

```
Input to Playwright CLI:
"Navigate to http://app.example.com/products/new.
Fill in: Name='Test Product', Category='Electronics', Price='99.99'.
Click Save.
Verify success message appears."
```

## CLI Command Patterns

### Basic Navigation

```bash
# Run a single test scenario
playwright test --scenario="Navigate to http://localhost:3000 and verify page loads"

# Run with specific browser
playwright test --browser=chromium --scenario="..."

# Run headless (default for CI)
playwright test --headless --scenario="..."
```

### With SKILL Guidance

The SKILL file provides the prompt templates. You fill in the URLs and expected outcomes.

```markdown
## Smoke Test Template

Target: {{BASE_URL}}

| Step | Action | Expected |
|------|--------|----------|
| 1 | Navigate to {{BASE_URL}} | Page loads, title contains "{{APP_NAME}}" |
| 2 | Click "{{LOGIN_BUTTON}}" | Redirected to /login |
| 3 | Fill username, password | Fields accept input |
| 4 | Click submit | Redirected to dashboard |
| 5 | Verify "{{WELCOME_TEXT}}" | Text visible on page |
```

### Batch Regression

```bash
# Run multiple quick checks
playwright test --scenario-file="smoke-tests.txt"

# smoke-tests.txt:
# Line 1: Navigate to http://app.example.com, verify "Home" visible
# Line 2: Navigate to http://app.example.com/about, verify "About Us" in title
# Line 3: Navigate to http://app.example.com/login, verify login form present
```

## Quick Reference

### Common CLI Scenarios

| Scenario | CLI Input Template |
|----------|-------------------|
| Page loads | "Navigate to {{URL}}, verify page title contains '{{TITLE}}'" |
| Button works | "Go to {{URL}}, click '{{BUTTON}}', verify '{{RESULT}}' appears" |
| Form submits | "Go to {{URL}}, fill {{FIELD}}='{{VALUE}}', submit, verify '{{SUCCESS}}'" |
| Link works | "Go to {{URL}}, click link '{{TEXT}}', verify redirected to '{{PATH}}'" |
| Error handling | "Go to {{URL}}, verify error message '{{MSG}}' for invalid input" |

### SKILL Prompt Templates

```
## Single Page Check

"Test this page: {{URL}}
1. Verify page title: '{{EXPECTED_TITLE}}'
2. Verify key element: '{{EXPECTED_ELEMENT}}' is visible
3. Report PASS or FAIL with reason"

## Login Flow Check

"Test login at {{URL}}:
1. Fill username: '{{USER}}', password: '{{PASS}}'
2. Click login
3. Verify redirected contains '{{DASHBOARD_TEXT}}'
4. Report PASS or FAIL"

## API Integration Check

"Test at {{URL}}:
1. Trigger action '{{ACTION}}'
2. Wait for response
3. Verify '{{EXPECTED_RESULT}}' appears
4. Report PASS or FAIL"
```

## Token Efficiency Comparison

| Approach | Tokens per Test | Relative Cost |
|----------|----------------|---------------|
| Dual MCP (bs-ai-e2e) | ~15,000 | 100% |
| Single MCP (bs-ai-standard) | ~8,000 | 53% |
| CLI + SKILL (bs-ai-lightweight) | ~3,000 | 20% |

**Savings: 80% fewer tokens vs dual MCP, 62% fewer vs single MCP.**

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Writing complex multi-step flows as quick tests | Split into separate single-page tests |
| Expecting detailed debugging from CLI | CLI is for PASS/FAIL only; use other skills for debugging |
| Not specifying clear expected outcomes | Every test needs a verifiable expected result |
| Using MCP when CLI suffices | If the test is "navigate, verify text, done" — use CLI |
| Skipping screenshot on failure | Always capture screenshot when test fails |

## Rationalization Table

| Excuse | Reality |
|--------|---------|
| "I need the full MCP for this simple check" | Simple checks (navigate + verify text) waste 80% of tokens on MCP protocol overhead. CLI does the same job cheaper. |
| "CLI can't handle complex interactions" | It can — but if the interaction IS complex, use a heavier testing mode. CLI is for simple, quick checks. |
| "I'll just manually verify" | Manual verification doesn't scale. A 10-second CLI check catches regressions you'd miss after code changes. |
| "Token savings aren't worth the trade-off" | At scale (100+ regression checks/day), 80% token savings = significant cost reduction. |
| "CLI tests are too simple to be useful" | Simple is the point. Smoke tests should be simple. Complex flows belong in standard/e2e modes. |

## Red Flags — STOP and Use a Heavier Testing Mode

- Test requires network inspection or API-level verification
- Multi-tab or multi-window workflow
- Need to mock API responses
- Performance regression analysis
- Complex form with 10+ fields and validation rules

**All of these mean: upgrade to `bs-ai-standard` or `bs-ai-e2e`.**

## When Stuck

| Problem | Solution |
|---------|----------|
| CLI can't find element | Verify element is visible — CLI has no accessibility tree like MCP |
| Test times out | Increase timeout or check if URL is correct |
| Need more detail on failure | Add "take screenshot and describe the page" to prompt |
| CLI not installed | `npm install -g @playwright/cli` |
| Browser not found | `npx playwright install chromium` |

## CI/CD Integration

```yaml
# .github/workflows/smoke.yml
name: Smoke Tests
on:
  deployment_status:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours

jobs:
  smoke:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm install -g @playwright/cli
      - run: npx playwright install chromium
      - run: |
          playwright test --headless --scenario="
            Navigate to ${{ vars.APP_URL }},
            verify page title contains 'Dashboard',
            verify navigation contains 'Orders'
          "
        env:
          APP_URL: ${{ vars.STAGING_URL }}
```
