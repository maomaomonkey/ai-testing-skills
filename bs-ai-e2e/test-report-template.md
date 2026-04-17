# E2E Test Report

**Date**: {{DATE}} {{TIME}}
**Target**: {{TEST_TARGET}}
**Browser**: {{BROWSER_VERSION}}
**Duration**: {{DURATION}}
**Triggered by**: {{TRIGGER}} (feature dev / regression / manual)

---

## Summary

| Pass | Fail | Auto-healed | Skipped | Total |
|------|------|-------------|---------|-------|
| {{PASS_COUNT}} | {{FAIL_COUNT}} | {{HEAL_COUNT}} | {{SKIP_COUNT}} | {{TOTAL_COUNT}} |

**Verdict**: {{PASS / FAIL / PASS_WITH_WARNINGS}}

---

## Step Details

| # | Phase | Step Description | Result | Duration | Notes |
|---|-------|-----------------|--------|----------|-------|
| 1 | Navigate | {{STEP_1_DESC}} | ✅/❌/🔄 | {{MS}}ms | {{NOTES}} |
| 2 | Interact | {{STEP_2_DESC}} | ✅/❌/🔄 | {{MS}}ms | {{NOTES}} |
| 3 | Verify | {{STEP_3_DESC}} | ✅/❌/🔄 | {{MS}}ms | {{NOTES}} |
| ... | ... | ... | ... | ... | ... |

Result legend: ✅ = passed, ❌ = failed, 🔄 = auto-healed and retried successfully

### Auto-Healed Steps

For each step marked 🔄:

| Step | Original Failure | Root Cause | Auto-Heal Action | Retry Result |
|------|-----------------|------------|-----------------|--------------|
| {{STEP_#}} | {{FAILURE_DESC}} | {{ROOT_CAUSE}} | {{HEAL_ACTION}} | {{PASS/FAIL}} |

---

## Console Log

### Errors
```
{{ERROR_LINES}}
```

### Warnings
```
{{WARNING_LINES}}
```

### Info
```
{{INFO_LINES}}
```

---

## Network Summary

| # | Method | URL | Status | Duration | Notes |
|---|--------|-----|--------|----------|-------|
| 1 | GET | /api/products | 200 | 198ms | |
| 2 | POST | /api/cart | 201 | 312ms | |
| 3 | GET | /api/orders/4821 | 200 | 145ms | |

### Failed Requests

| Method | URL | Status | Error Body |
|--------|-----|--------|------------|
| {{METHOD}} | {{URL}} | {{STATUS}} | {{ERROR_BODY}} |

### Slow Requests (>1000ms)

| Method | URL | Duration | Impact |
|--------|-----|----------|--------|
| {{METHOD}} | {{URL}} | {{MS}}ms | {{IMPACT}} |

---

## Performance Metrics

| Metric | Value | Baseline | Status |
|--------|-------|----------|--------|
| TTI (Time to Interactive) | {{VALUE}}s | < 3s | ✅/❌ |
| FCP (First Contentful Paint) | {{VALUE}}s | < 1.5s | ✅/❌ |
| LCP (Largest Contentful Paint) | {{VALUE}}s | < 2.5s | ✅/❌ |
| CLS (Cumulative Layout Shift) | {{VALUE}} | < 0.1 | ✅/❌ |
| Total page load | {{VALUE}}s | < 5s | ✅/❌ |

---

## Screenshot Evidence

### Key Steps
- Step {{#}}: `screenshots/{{DATE}}-step-{{#}}.png` — {{DESC}}
- Step {{#}}: `screenshots/{{DATE}}-step-{{#}}.png` — {{DESC}}

### Failure Screenshots (if any)
- Step {{#}}: `screenshots/{{DATE}}-failure-step-{{#}}.png` — {{FAILURE_DESC}}

---

## Historical Comparison

_Compared with: `reports/e2e/{{PREV_DATE}}-{{PREV_TEST}}.md`_

| Metric | Previous | Current | Change |
|--------|----------|---------|--------|
| Pass rate | {{PREV_PASS}}/{{PREV_TOTAL}} | {{CUR_PASS}}/{{CUR_TOTAL}} | {{CHANGE}} |
| Avg response time | {{PREV_MS}}ms | {{CUR_MS}}ms | {{CHANGE}} |
| TTI | {{PREV_TTI}}s | {{CUR_TTI}}s | {{CHANGE}} |

### Regressions
- {{REGRESSION_ITEMS or "None"}}

### Improvements
- {{IMPROVEMENT_ITEMS or "None"}}

### Resolved Items
- {{RESOLVED_ITEMS or "None"}}

---

## Bug Reports (if any failures)

### Bug #1: {{SHORT_DESC}}

- **Severity**: Critical / High / Medium / Low
- **Root cause**: Frontend bug / Backend error / Network issue
- **Evidence**:
  - Console: `{{ERROR_LINE}}`
  - Network: `{{REQUEST_INFO}}`
  - Screenshot: `screenshots/{{FILE}}`
- **Suggested fix**: {{SUGGESTION}}
- **File/Location**: {{FILE_PATH}} (if known)

---

## Appendix

### Browser Environment
- Browser: {{BROWSER}} {{VERSION}}
- Viewport: {{WIDTH}}x{{HEIGHT}}
- User agent: {{UA}}
- MCP versions: Playwright {{PW_VER}}, DevTools {{DT_VER}}

### Configuration
- Base URL: {{BASE_URL}}
- Auth state: {{SAVED/RESTORED/FRESH}}
- Network mocking: {{ENABLED/DISABLED}}
