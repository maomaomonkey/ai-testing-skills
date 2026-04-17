# Autopsy Decision Matrix

Reference table for Phase 4 root cause classification. Walk through rows top-to-bottom; first matching pattern determines the branch.

## Classification Flow

```
Did any step fail?
  ├─ Yes → Run Phase 4.1 (Parallel Fault Collection)
  │        ↓
  │        Collect: snapshot + screenshot + console + network + JS errors
  │        ↓
  │        Match against this table (top to bottom):
  │        ↓
  │        Found match? → Execute auto-heal action → Phase 4.3 (breakpoint retry)
  │        No match? → Mark FAILED (unknown cause), collect full evidence
  │
  └─ No → Skip to Phase 5 (Report Generation)
```

## Decision Matrix

| # | Symptom Pattern | Evidence Required | Root Cause | Retry? | Auto-Heal Action |
|---|----------------|-------------------|------------|--------|-----------------|
| 1 | Console has JS error (TypeError, Unhandled Promise, ReferenceError, SyntaxError) AND all network requests returned 2xx | Console log shows error with stack trace; `get_network` shows all 2xx | **Frontend bug** | NO | Generate bug report: error type, stack trace line, file path (if available), suggested fix. Mark "FAILED (frontend bug)". |
| 2 | Network has 5xx response (500/502/503/504) AND Console is clean (no JS errors) | `get_network` shows 5xx; console empty or only info-level | **Backend error** | NO | Generate backend fault report: method, URL, status code, response body, request payload. Mark "FAILED (backend error)". |
| 3 | Network request shows timeout (no response within expected window) OR connection refused | `get_network` shows pending/timed-out request OR no request sent at all | **Network/Service down** | YES (1x) | Wait 3s, retry step. If still timeout → mark "FAILED (service unavailable)". |
| 4 | Target element ref NOT found in current snapshot BUT a semantically similar element IS present | `browser_snapshot` missing expected ref; `get_elements` shows element with different ref but same role/label | **Selector drift** | YES (1x) | Re-snapshot. Find replacement by semantic match (same role, similar label). Update ref. Retry step from breakpoint. |
| 5 | Page redirected to login URL OR response is 401/403 | Current URL is `/login` OR `get_network` shows 401/403 | **Session expired** | YES (full login) | Execute login flow (restore state if available, or full login). After successful login, retry from breakpoint. |
| 6 | Page structure visibly different from previous run (new elements, reorganized layout) BUT core functionality works | Snapshot shows different element tree; interaction succeeds with adjusted refs | **UI change** | YES (with new refs) | Record UI diff points. Use new refs to retry step. Mark "PASSED (auto-healed, UI changed)". Report what changed. |
| 7 | Element exists and is visible but interaction fails (click blocked by overlay, z-index issue, pointer-events: none) | `get_elements` shows element present; `browser_click` fails or times out | **UI blocking** | YES (1x with workaround) | Wait 2s, re-snapshot. Try keyboard nav (Tab + Enter). If overlay dismissible, close it first. If still blocked → mark "FAILED (UI blocking)". |
| 8 | Multi-step flow: earlier steps passed but page state is incorrect (missing data, wrong values, empty fields) | Snapshot shows unexpected state; console and network are clean | **State corruption** | NO | Collect full DOM + console + network. Diagnose what corrupted state between steps. Report with evidence. Mark "FAILED (state corruption)". |
| 9 | Multiple unrelated failures in the same test run (different root causes for different steps) | Steps 2, 5, 7 all fail with different patterns | **System-level issue** | NO | Stop testing. Report as system-level failure. Likely deployment issue or environment problem. |

## Auto-Heal Loop Detection

If auto-heal triggers more than 2 times for the SAME step:

```
Step 3 fails → auto-heal → retry → fails again → auto-heal → retry → fails again
→ STOP. Mark "FAILED (auto-heal loop detected)".
→ Report all collected evidence from each cycle.
→ Do NOT continue healing — the issue is not transient.
```

## Breakpoint Resume Rules

When retrying after auto-heal:

1. **Resume from the failed step**, NOT from Step 1
2. Re-execute only the failed step's actions (click, type, assert, etc.)
3. After the retried step passes, continue with the NEXT step in sequence
4. If the retried step fails again, mark as "FAILED" and proceed to Phase 5

**Exception**: If session expired (pattern #5) and full login is required, resume from the step that requires authentication (typically the first step after login).

## Evidence Collection Checklist (Phase 4.1)

On ANY failure, collect ALL of these in parallel:

- [ ] `browser_snapshot` — current DOM/accessibility tree state
- [ ] `take_screenshot` — visual capture of the page
- [ ] `browser_console_messages` — full console log (errors, warnings, info)
- [ ] `get_network` — all recent network requests with status codes and durations
- [ ] `evaluate("window.__error__ || document.documentElement.outerHTML.slice(0, 5000)")` — global error state or partial DOM
- [ ] `get_elements` — check if expected elements are present in the DOM

**Do NOT skip any of these.** Token cost is not a concern — completeness of diagnosis is the priority.
