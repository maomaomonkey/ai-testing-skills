---
name: bs-ai-e2e
description: Use when testing complex BS-architecture workflows requiring both browser interaction AND deep runtime debugging (network inspection, console errors, performance traces), when validating end-to-end business flows across multiple pages with API-level verification, or when automated failure diagnosis and self-healing retry are needed during testing.
triggers:
  - /bs-ai-e2e
  - /full-e2e
  - 全量测试
  - 深度测试
  - end-to-end test
  - full browser test
  - AI dual MCP test
  - 自动化诊断
  - failure diagnosis
version: 2.0.0
---

# BS E2E Testing (Dual MCP + Auto-Heal)

Full-stack browser automation using **Playwright MCP** (interaction) + **Chrome DevTools MCP** (inspection) simultaneously, with automated failure diagnosis, self-healing retry, and standardized test report generation.

## Overview

Single MCP tools have a fundamental gap: Playwright MCP can operate the browser but cannot see network requests, console errors, or performance data. Chrome DevTools MCP can inspect everything but cannot reliably drive user flows. This skill combines both.

**Core principle:** Playwright MCP drives the browser like a user. Chrome DevTools MCP watches the browser like a debugger. Run both in parallel for complete coverage. When things break, AI automatically diagnoses the root cause and attempts self-healing before reporting.

**Design priority:** Minimize manual work. Token cost is not a concern. Every failure triggers automatic diagnosis — no "check the logs yourself."

## When to Use

- Complex multi-page business flows (login → order → payment → confirmation)
- Testing requires both interaction verification AND API-level validation
- Need to catch hidden errors (console warnings, failed XHR, slow responses)
- Performance regression testing alongside functional testing
- Enterprise systems with many concurrent network requests
- **Development-time feedback**: after implementing a feature, run this to verify it works before committing
- **Automated failure diagnosis**: you want AI to tell you *why* something broke, not just *that* it broke

**Do NOT use for:** simple page checks, smoke tests, CI/CD batch runs (use `bs-ai-lightweight` instead)

## Architecture

```
┌─────────────────────────────────────────────┐
│       AI Agent (You)                        │
├──────────────┬──────────────────────────────┤
│ Playwright   │ Chrome DevTools              │
│ MCP          │ MCP                          │
│              │                              │
│ • Navigate   │ • Network monitor            │
│ • Click/type │ • Console capture            │
│ • Snapshots  │ • Performance trace          │
│ • Assertions │ • DOM inspection             │
│ • Tab mgmt   │ • JS evaluate                │
└──────────────┴──────────────────────────────┘
         │                      │
    ┌────▼──────────────────────▼────┐
    │   Phase 4: Autopsy & Auto-Heal│
    │   • Parallel fault collection  │
    │   • Root cause classification  │
    │   • Self-healing retry         │
    │   • Breakpoint resume          │
    └────────────────────────────────┘
         │
    ┌────▼────────────────────────────┐
    │   Phase 5: Report Generation    │
    │   • Dev feedback card (light)   │
    │   • Standard report (full)      │
    │   • Historical comparison       │
    └─────────────────────────────────┘
```

## MCP Server Setup

### Quick Start

```bash
# Install both MCP servers
npm install -g @playwright/mcp chrome-devtools-mcp

# Start Playwright MCP (with all capability groups)
npx @playwright/mcp@latest --caps=testing,network,storage,forms,devtools

# Start Chrome DevTools MCP (in a separate terminal)
npx chrome-devtools-mcp@latest

# Or connect to existing Chromium (if locally deployed)
npx chrome-devtools-mcp@latest --remote-debugging-port=9222
```

### Claude Code MCP Configuration

Add to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--caps=testing,network,storage,forms,devtools"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"]
    }
  }
}
```

### Local Chromium Connection

If you have a local Chromium deployment, start it with remote debugging:

```bash
# Windows
"chromium.exe" --remote-debugging-port=9222 --user-data-dir="%TEMP%\chrome-debug"

# Then connect Chrome DevTools MCP to it
npx chrome-devtools-mcp@latest --remote-debugging-port=9222
```

## Core Workflow: 5 Phases

### Phase 1: Navigate + Inspect (parallel)

```
You: "Test the login flow at http://app.example.com"

Parallel actions:
  [Playwright MCP]  browser_navigate("http://app.example.com/login")
  [DevTools MCP]    get_network()  → baseline network state
  [DevTools MCP]    console → clear and watch
```

### Phase 2: Interact + Monitor (parallel)

```
  [Playwright MCP]  browser_snapshot
                    → identify ref="username-input", ref="password-input", ref="login-btn"

  [Playwright MCP]  browser_type(ref="username-input", text="admin")
  [DevTools MCP]    get_network()  → verify /api/auth request is clean

  [Playwright MCP]  browser_type(ref="password-input", text="secret")
  [Playwright MCP]  browser_click(ref="login-btn")

  [DevTools MCP]    get_network()  → check for 200 response
  [DevTools MCP]    console       → check for JS errors
```

### Phase 3: Verify + Report

```
  [Playwright MCP]  browser_snapshot
                    → verify dashboard elements present
  [Playwright MCP]  browser_assert_text("Welcome")
  [DevTools MCP]    get_trace()     → performance metrics
  [DevTools MCP]    evaluate("window.__APP_STATE__") → app state check
```

### Phase 4: Autopsy & Auto-Heal (on failure)

**Trigger:** Any step in Phase 1-3 fails — assertion fails, element not found, network error, timeout, page crash.

**Step 4.1: Parallel Fault Collection** (run ALL simultaneously, do NOT wait for one before starting another)

```
[Playwright MCP]  browser_snapshot           → current DOM state
[Playwright MCP]  take_screenshot            → visual evidence
[Playwright MCP]  browser_console_messages   → full console log
[DevTools MCP]    get_network                → recent network requests
[DevTools MCP]    evaluate("window.__error__") → global error object (if any)
[DevTools MCP]    get_elements               → check if target elements exist
```

**Step 4.2: Root Cause Classification**

AI examines all collected data and classifies the failure using the matrix below. Walk through each row — the first matching pattern determines the branch.

| Symptom Pattern | Root Cause | Auto-Heal Action |
|----------------|------------|-----------------|
| Console has JS error (TypeError, Unhandled Promise, ReferenceError) + Network requests all 2xx | Frontend bug | Do NOT retry. Generate bug report: file path (from stack trace), error type, line number, suggested fix. Mark step as "FAILED (frontend bug)". |
| Network has 5xx response + Console clean | Backend error | Do NOT retry. Generate backend fault report: URL, status code, response body, request payload. Mark step as "FAILED (backend error)". |
| Network request timed out or no response | Network/Service down | Retry step 1 time. If still timeout → mark "FAILED (service unavailable)". |
| Target element ref NOT in snapshot + similar element IS present | Selector drift | Re-snapshot page. Use semantic understanding to find replacement element. Update ref. Retry this specific step from breakpoint. |
| Page redirected to login or returns 401 | Session expired | Auto-execute login flow (restore saved state if available, or full login). After login, retry from breakpoint. |
| Page structure changed (UI redesign) but functionality works | UI change | Record UI difference points. Use new refs to retry step. Mark as "PASSED (auto-healed, UI changed)". Report UI diff details. |
| Element exists but interaction fails (click blocked, overlay) | UI overlay/z-index issue | Wait 2s, re-snapshot. If overlay persists, try keyboard navigation (Tab + Enter). If still blocked → mark "FAILED (UI blocking)". |
| Multi-step flow: earlier step succeeded but state is wrong | State corruption | Collect full DOM + console + network. Do NOT retry from start — diagnose what corrupted state. Report with evidence. |

**Step 4.3: Breakpoint Retry**

When auto-healing, AI remembers which step failed and retries from that step — NOT from the beginning. This saves time and avoids re-executing already-passed steps.

```
Example:
  Step 1: Navigate → PASS
  Step 2: Select product → PASS
  Step 3: Add to cart → FAILED (selector drift)
    → Auto-heal: re-snapshot, find new ref, click
    → Retry Step 3 → PASS
  Step 4: Checkout → (continue from here, NOT Step 1)
```

**Step 4.4: Final Determination**

- Auto-heal succeeded → mark as "PASSED (auto-healed)" with note on what was fixed. Continue to next step.
- Auto-heal failed → mark as "FAILED" with root cause and all collected evidence. Proceed to Phase 5.

**Red Flags for Phase 4 — STOP and escalate if:**
- Multiple consecutive steps fail with different root causes → system-level issue, not isolated
- Auto-heal creates a loop (heal → fail → heal → fail) → stop after 2 cycles, report
- Console has security warnings (CORS, CSP, mixed content) → flag as security issue

### Phase 5: Test Report Generation

**Always runs after Phase 3 (all pass) or Phase 4 (with failures).**

AI generates output in TWO formats — a lightweight dev feedback card for daily development, and a full standard report for QA/release.

#### Format 1: Dev Feedback Card (always output to chat)

Short, scannable summary shown in the conversation. Use this for development-time feedback after implementing a feature:

```
✅ E2E Check | 2026-04-16 14:30
Feature: Order submission page
────────────────────────────────
[PASS] Page load (200, 312ms)
[PASS] Form validation - required fields blocked
[PASS] Submit success (201, orderId=ORD-4821)
[WARN] Console: 1 non-fatal warning
[PASS] API: POST /api/orders 201
────────────────────────────────
Verdict: Feature works. 1 console warning (non-blocking).
```

#### Format 2: Standard Test Report (save to file)

Save to `reports/e2e/YYYY-MM-DD-HHMM-<test-name>.md`. Full template available in `test-report-template.md` in this skill directory.

```markdown
# E2E Test Report

**Date**: 2026-04-16 14:30:00
**Target**: Order full flow
**Browser**: Chromium 131.0.6778.0
**Duration**: 2m 34s

## Summary
| Pass | Fail | Auto-healed | Total |
|------|------|-------------|-------|
| 8    | 0    | 2           | 10    |

## Step Details
| # | Step | Result | Notes |
|---|------|--------|-------|
| 1 | Navigate to product list | ✅ | 200, 312ms |
| 2 | Select product | ✅ | 200, 198ms |
| 3 | Add to cart | 🔄 | Selector auto-healed, retry succeeded |
| ... | ... | ... | ... |

## Console Log
[Categorized: errors / warnings / info]

## Network Summary
[All API requests: method, URL, status, duration]

## Performance Metrics
| Metric | Value | Baseline | Status |
|--------|-------|----------|--------|
| TTI | 2.1s | < 3s | ✅ |
| FCP | 0.8s | < 1.5s | ✅ |
| CLS | 0.02 | < 0.1 | ✅ |

## Screenshot Evidence
[Key step screenshots + failure screenshots if any]

## Historical Comparison
[Compare with most recent previous report in reports/e2e/]
- Performance regressions: none
- New failures: 0
- Resolved: 2 items from last report
```

**Historical comparison**: AI reads the most recent report file in `reports/e2e/` directory and automatically compares step results, performance metrics, and failure counts. Marks any regressions or improvements.

## Complete Example: Order Flow Test

```
Step 1: Navigate to product list
  → [PW] browser_navigate("http://app/products")
  → [DT] get_network() → verify /api/products 200

Step 2: Select product
  → [PW] browser_snapshot → find product card ref
  → [PW] browser_click(ref="product-123")
  → [DT] get_network() → verify /api/products/123 200, < 500ms

Step 3: Add to cart
  → [PW] browser_snapshot → find "Add to Cart" button ref
  → [PW] browser_click(ref="add-to-cart")
  → [DT] get_network() → verify POST /api/cart 200
  → [DT] console → check no warnings

Step 4: Checkout
  → [PW] browser_click(ref="checkout-btn")
  → [PW] browser_snapshot → verify order form present
  → [PW] browser_form(ref="form", fields: {...})
  → [PW] browser_click(ref="submit-order")
  → [DT] get_network() → verify POST /api/orders 201
  → [DT] get_trace() → verify TTI < 3s

Step 5: Final verification
  → [PW] browser_assert_text("Order confirmed")
  → [DT] evaluate("window.__ORDER_ID__") → capture order ID
  → [PW] browser_generate_playwright_test("order-flow.spec.ts")

→ [Auto] Phase 5: generate dev feedback card + save full report
```

## Tool Reference (Condensed)

### Playwright MCP (interaction tools)

| Tool | Purpose | Example |
|------|---------|---------|
| `browser_navigate` | Go to URL | `browser_navigate("http://localhost:8080")` |
| `browser_snapshot` | Accessibility tree scan | Returns element refs for targeting |
| `browser_click` | Click by ref | `browser_click(ref="submit-btn")` |
| `browser_type` | Type into field | `browser_type(ref="input", text="hello")` |
| `browser_select_option` | Dropdown select | `browser_select_option(ref="role", "admin")` |
| `browser_hover` | Hover element | `browser_hover(ref="menu-item")` |
| `browser_drag` | Drag and drop | `browser_drag(from_ref, to_ref)` |
| `browser_form` | Fill multiple fields | Bulk form fill |
| `browser_tab_*` | Tab management | new/list/select/close |
| `browser_assert_text` | Verify text on page | `browser_assert_text("success")` |
| `browser_assert_value` | Verify element value | Check input value |
| `browser_generate_playwright_test` | Export to code | Generate reusable test file |
| `browser_storage_save` | Save cookies/state | Persist login |
| `browser_storage_restore` | Restore cookies/state | Reuse saved login |

### Chrome DevTools MCP (inspection tools)

| Tool | Purpose | Example |
|------|---------|---------|
| `get_network` | Inspect all requests | Check for 5xx, slow, failed |
| `get_elements` | DOM element list | Structured selectors + positions |
| `take_screenshot` | Visual capture | Full or partial page |
| `take_snapshot` | DOM tree snapshot | Alternative to accessibility tree |
| `evaluate` | Run JS in page | `evaluate("document.cookie")` |
| `get_trace` | Performance trace | FCP, LCP, CLS, TTI |
| `highlight_element` | Flash element | Visual confirmation |
| `list_pages` | List open tabs | Tab management |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Running MCPs sequentially | Run both in parallel — interaction and inspection are independent |
| Only checking UI without network | Always pair `browser_click` with `get_network()` |
| Ignoring console output | Console errors reveal frontend bugs invisible in UI |
| Not saving auth state | Use `browser_storage_save` after login, restore for subsequent tests |
| Using screenshot for assertion | Screenshots are for humans; use `browser_assert_text` for deterministic checks |
| Large page snapshot fills context | Use `get_elements` to get specific selectors instead of full `browser_snapshot` |
| Skipping Phase 4 after failure | Phase 4 is MANDATORY on any failure — never report "it failed" without diagnosis |
| Retrying from Step 1 after heal | Always retry from the failed step (breakpoint), not from the beginning |

## Rationalization Table

| Excuse | Reality |
|--------|---------|
| "One MCP is enough, I can see errors in the UI" | Many errors are invisible: silent 500s, background XHR failures, console warnings. DevTools MCP catches what UI hides. |
| "Running both MCPs is too complex" | It's two terminal commands. The complexity of debugging a failed test without DevTools is 10x worse. |
| "I'll just check the browser visually" | Manual checking doesn't scale. Automated inspection catches regressions you'd miss visually. |
| "Network inspection is overkill for this flow" | If the flow matters enough to test, it matters enough to verify the API layer too. |
| "I'll add DevTools MCP later if needed" | Retrofitting inspection after tests are written means rewriting every test. Plan for both from the start. |
| "The failure is obvious, no need for Phase 4" | "Obvious" failures often have hidden root causes. Phase 4 runs automatically — no skipping. |
| "I already know why it failed" | Your hypothesis might be wrong. Phase 4 collects evidence to confirm or disprove. |
| "Rerun from the beginning to be safe" | Breakpoint retry is intentional. Rerunning from start wastes time and may mask intermittent issues. |

## Red Flags — STOP and Add DevTools MCP

- Clicking buttons without verifying API responses
- Test passes UI check but network shows 500 errors
- Console has warnings/errors you haven't seen
- Performance regression suspected but no trace data
- Multi-step flow tested but no API-level verification at any step
- Phase 4 skipped after any failure

**All of these mean: add Chrome DevTools MCP to your workflow now.**

## Token Management

Both MCPs produce large outputs. Since token cost is not a concern, the priority is completeness of diagnosis. However, for readability:
- Use Chrome DevTools MCP slim mode when available
- Filter network: only check requests matching your API patterns
- Limit `browser_snapshot` to specific page sections via `get_elements`
- Use `take_screenshot` with viewport clipping instead of full page

## When Stuck

| Problem | Solution |
|---------|----------|
| Can't find element ref | `get_elements` returns structured list with selectors |
| Network shows too many requests | Filter: `get_network` then grep for `/api/` pattern |
| MCP server won't start | Check Node.js version >= 18, run `npx` with `@latest` |
| Chromium already in use | Launch with `--remote-debugging-port=9222` and connect |
| Test too slow | Run interaction and inspection in parallel, not sequential |
| Auto-heal keeps failing | Check autopsy-matrix.md for decision tree; may be system-level issue |
