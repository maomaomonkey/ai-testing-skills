---
name: bs-ai-lightweight
description: Use when a quick local smoke check or focused regression check is enough, especially for simple page load, login, API reachability, or single-flow validation where MCP/browser-debug overhead is unnecessary.
triggers:
  - /bs-ai-lightweight
  - /bs-quick
  - /bs-smoke
  - 快速测试
  - 轻量测试
  - 冒烟测试
  - quick test
  - smoke test
version: 2.0.0
---

# BS AI Lightweight

Fast validation without MCP. Use existing repo tests first; create a disposable Playwright or curl check only when no focused test exists.

## Use For

- Page loads, login reachability, one critical button/form path, or API 200/401/403 checks.
- Confirming a fix did not break the obvious path.
- CI-style local checks where speed and low context cost matter.

Use `bs-ai-standard` for form-heavy exploration, auth state reuse, API mocking, or reusable test generation. Use `bs-ai-e2e` for multi-page business flows or failure autopsy.

## Reliable Command Pattern

1. Discover project commands: `package.json`, Playwright config, Makefile, CI config, docs.
2. Prefer existing focused tests, for example:
   ```bash
   npx playwright test --grep "login|smoke" --project=chromium
   ```
3. If no focused test exists, write a temporary spec under a scratch/test-output path, run it, then remove it unless the user wants it kept.
   ```ts
   import { test, expect } from '@playwright/test';

   test('smoke: target page loads', async ({ page }) => {
     await page.goto(process.env.BASE_URL!);
     await expect(page.locator('body')).toBeVisible();
   });
   ```
4. For API-only checks, prefer `curl` or the repo's HTTP test helper.

## Guardrails

- Do not invent non-standard CLI flags such as `--scenario` unless the repo provides that wrapper.
- Do not claim browser verification if only an HTTP status was checked.
- Capture failure evidence: command, URL, status/error, and screenshot when browser-based.
- Mark results as local-only unless the target is a verified deployed environment.
