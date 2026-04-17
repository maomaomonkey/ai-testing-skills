---
name: bs-ai-standard
description: Use when testing individual BS-architecture features with browser interaction and built-in assertions, when network mocking or auth state persistence is needed, when running form-heavy workflows, or when generating reusable Playwright test code from AI-driven exploration.
triggers:
  - /bs-ai-standard
  - /bs-test
  - 标准测试
  - 功能测试
  - standard test
  - feature test
version: 1.0.0
---

# BS Testing Standard

Single Playwright MCP with extended capability groups for daily feature testing. Best balance of power and simplicity.

## Overview

Playwright MCP provides browser interaction through accessibility snapshots (not screenshots), making it LLM-friendly without vision models. Extended capability groups add assertions, network mocking, form handling, and test code generation.

**Core principle:** Snapshot → Interact → Verify → Repeat. Each step uses structured element refs, fragile selectors never appear.

## When to Use

- Testing individual features or user stories
- Form-heavy workflows (registration, data entry, settings)
- Need to mock API responses during testing
- Want to generate reusable Playwright test code from exploration
- Routine feature verification before release

**Do NOT use for:** deep debugging / performance analysis (use `bs-ai-e2e`), quick smoke checks (use `bs-ai-lightweight`)

## MCP Server Setup

### Quick Start

```bash
# Install
npm install -g @playwright/mcp

# Start with capability groups
npx @playwright/mcp@latest --caps=testing,network,storage,forms
```

### Available Capability Groups

| Capability | Tools Added | When to Enable |
|-----------|-------------|----------------|
| `testing` (default) | browser_assert_text, browser_assert_value, browser_generate_playwright_test | Always |
| `network` | browser_network_inspect, browser_network_mock | API testing, mock responses |
| `storage` | browser_storage_save, browser_storage_restore | Auth state, session persistence |
| `forms` | browser_form (bulk form fill) | Form-heavy pages |
| `devtools` | browser_start_tracing, browser_stop_tracing | Performance analysis |
| `vision` | browser_press_key, browser_mouse_click_xy | Coordinate-based interaction |
| `pdf` | browser_pdf_save | Export pages as PDF |

### Claude Code MCP Configuration

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--caps=testing,network,storage,forms"]
    }
  }
}
```

### Local Chromium Connection

```bash
# Start local Chromium with debugging
chromium --remote-debugging-port=9222 --user-data-dir="%TEMP%\chrome-debug"

# Playwright MCP connects automatically
# No extra config needed — it manages its own browser instance by default
```

## Core Workflow

### Step 1: Navigate + Snapshot

```
browser_navigate("http://app.example.com/feature")
browser_snapshot
→ Returns accessibility tree with refs:
  ref="input[用户名]"     [textbox]
  ref="input[密码]"       [textbox]
  ref="button[登录]"      [button]
  ref="link[忘记密码]"     [link]
```

### Step 2: Interact Using Refs

```
browser_click(ref="input[用户名]")
browser_type(ref="input[用户名]", text="admin")
browser_type(ref="input[密码]", text="123456")
browser_click(ref="button[登录]")
```

### Step 3: Verify

```
browser_snapshot  → new page state
browser_assert_text("Welcome")
browser_assert_value(ref="input[用户名]", "admin")
```

### Step 4: Persist State (optional)

```
browser_storage_save  → saves cookies + localStorage to .auth/state.json
```

Next test: `browser_storage_restore` to skip login.

## Complete Examples

### Example 1: User Registration Flow

```
1. Navigate
   browser_navigate("http://app/register")

2. Snapshot to find elements
   browser_snapshot

3. Fill form (using forms capability)
   browser_form(ref="registration-form", fields: {
     "用户名": "testuser",
     "邮箱": "test@example.com",
     "密码": "SecurePass1!",
     "确认密码": "SecurePass1!"
   })

4. Submit
   browser_click(ref="button[注册]")

5. Verify success
   browser_snapshot
   browser_assert_text("Registration successful")
   browser_assert_text("testuser")

6. Save auth state for next test
   browser_storage_save
```

### Example 2: API Mock Testing

```
1. Navigate
   browser_navigate("http://app/dashboard")

2. Mock a slow API endpoint
   browser_network_mock({
     url: "**/api/reports",
     response: { data: { items: [] }, status: 200 },
     delay: 0  // remove delay for faster testing
   })

3. Verify page handles mocked data
   browser_snapshot
   browser_assert_text("No reports found")
```

### Example 3: Generate Reusable Test Code

```
1. Explore the flow manually (navigate, click, fill, verify)
2. At the end:
   browser_generate_playwright_test({
     name: "User creates new order",
     description: "Navigate to orders, create new, verify success"
   })
3. Outputs Playwright test code you can commit to your test suite
```

### Example 4: Multi-Tab Workflow

```
1. Main tab: browser_navigate("http://app/orders")
2. New tab: browser_tab_new("http://app/products")
3. Switch: browser_tab_select(2)
4. Interact on product tab...
5. Switch back: browser_tab_select(1)
6. Verify order tab updated
   browser_snapshot
   browser_assert_text("New order")
```

## Tool Quick Reference

### Core (always available)

| Tool | Purpose | Key Pattern |
|------|---------|-------------|
| `browser_navigate` | Go to URL | Always snapshot after navigate |
| `browser_snapshot` | Read page state | Source of all element refs |
| `browser_click` | Click by ref | Use ref from last snapshot |
| `browser_type` | Type by ref | Include `ref` from snapshot |
| `browser_tab_list/new/select/close` | Tab management | 1-based tab index |
| `browser_close` | Close browser | End of session |
| `browser_console_messages` | Console output | Check after interactions |

### With `--caps=testing`

| Tool | Purpose |
|------|---------|
| `browser_assert_text` | Verify text visible on page |
| `browser_assert_value` | Verify element value |
| `browser_generate_playwright_test` | Export interactions as test code |

### With `--caps=network`

| Tool | Purpose |
|------|---------|
| `browser_network_inspect` | View recent network activity |
| `browser_network_mock` | Mock API responses |

### With `--caps=storage`

| Tool | Purpose |
|------|---------|
| `browser_storage_save` | Save cookies + localStorage |
| `browser_storage_restore` | Restore saved state |

### With `--caps=forms`

| Tool | Purpose |
|------|---------|
| `browser_form` | Bulk fill form fields by section ref |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Using CSS selectors instead of refs | Always use `ref="..."` from snapshot |
| Clicking without snapshot first | Snapshot first to get current refs |
| Forgetting to enable needed caps | Include all needed `--caps=` at startup |
| Not persisting auth state | Use `browser_storage_save` after login |
| Assuming element text is stable | Use role-based refs, not exact text matches |
| Testing in wrong tab | Always `browser_tab_select` before interacting |

## Rationalization Table

| Excuse | Reality |
|--------|---------|
| "I'll just use text selectors, they're easier" | Text changes with i18n, typos, content updates. Refs from snapshots are semantic and stable. |
| "I don't need network mocking, the API is stable" | Network mocking lets you test edge cases (empty responses, errors, slow APIs) without backend changes. |
| "Generating test code is unnecessary, I can write it" | Exploration captures the real flow. Generated tests reflect actual user paths, not assumptions. |
| "Saving auth state is premature optimization" | Login takes 10+ steps. Doing it in every test wastes 80% of execution time. Save once, restore always. |
| "Forms cap is unnecessary, I can type each field" | `browser_form` is 3x faster for 5+ field forms and handles complex inputs (combobox, sliders) correctly. |

## Red Flags — STOP and Fix

- Using CSS/XPath selectors instead of snapshot refs
- Login flow repeated in every test without `browser_storage_save`
- Testing a multi-tab flow without explicit `browser_tab_select`
- No assertions — only snapshots and clicks without verification
- Capability group needed but not enabled at startup

**All of these mean: stop and apply the correct pattern.**

## When Stuck

| Problem | Solution |
|---------|----------|
| Element ref not in snapshot | Element may be hidden or lazy-loaded — scroll/click to reveal, then re-snapshot |
| Form field not recognized by `browser_form` | Fall back to individual `browser_type` calls |
| Network mock not matching | Use `**` wildcard patterns, check exact URL in `browser_network_inspect` |
| Auth state not restoring | Ensure `browser_storage_save` was called in same browser session |
| Snapshot too large for context | Navigate to specific section first, or use `get_elements` for targeted data |
