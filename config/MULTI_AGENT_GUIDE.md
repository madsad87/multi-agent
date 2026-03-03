# Multi-Agent Orchestrator Guide

**Version:** 1.0.0
**Last Updated:** 2026-02-26
**Location:** `~/.claude/agent_baseline.md`

## Overview

The Multi-Agent Orchestrator is a structured workflow system that breaks complex tasks into specialized roles. Each role has a defined schema for consistent, trackable output.

## Files

- **`~/.claude/agent_baseline.md`** — Core schemas and rules for all 5 roles
- **`~/.claude/CLAUDE.md`** — Global config with reference to baseline (auto-loaded)
- **`~/.claude/MULTI_AGENT_GUIDE.md`** — This usage guide

## The 5 Roles

### 🎯 Planner
**When to use:** Starting a new task, defining scope, identifying risks
**Output:** Goal, assumptions, numbered plan, files to touch, commands, acceptance criteria, risks

### ⚙️ Implementer
**When to use:** Making code changes, executing commands, creating files
**Output:** Changes made, files changed, diff summary, commands executed, notes/questions

### 🔍 Reviewer
**When to use:** Validating implementation, catching issues before testing
**Output:** Blocking issues, non-blocking improvements, security/safety, performance, required follow-ups

### 🧪 Tester
**When to use:** Running tests, validating functionality, diagnosing failures
**Output:** Tests added, tests run, results, failures + diagnosis, fix recommendations

### 📚 Doc
**When to use:** Creating documentation, usage examples, release notes
**Output:** README updates, usage examples, release notes, known limitations

---

## Usage Examples

### Example 1: Simple Bug Fix

**Round 1 - Planner:**
```
# 🎯 ROLE: Planner

Goal: Fix authentication redirect loop on logout

Assumptions:
- User is logged in
- Logout button triggers wp_logout() hook
- Redirect happens after logout

Plan (numbered):
1. Read current logout handler in functions.php
2. Check for redirect loops in wp_logout hook
3. Identify misconfigured redirect
4. Fix redirect logic
5. Test logout flow

Files to touch:
- wp-content/themes/custom-theme/functions.php

Commands to run:
- Read file
- Edit file
- Test logout manually

Acceptance criteria:
- Logout completes without redirect loop
- User lands on homepage after logout
- No PHP errors in debug log

Risks:
- May affect logged-in user sessions
- Could break other logout hooks

NEXT: Implementer | INPUT NEEDED: Approval to proceed with reading functions.php
```

**Round 2 - Implementer:**
```
# ⚙️ ROLE: Implementer

Changes made:
Fixed infinite redirect loop by removing duplicate wp_redirect() call in custom logout handler

Files changed:
- wp-content/themes/custom-theme/functions.php

Diff summary:
Line 234: Removed duplicate wp_redirect(home_url())
Line 236: Kept single redirect with exit

Commands executed:
- Read functions.php
- Edit functions.php (removed lines 234)

Notes / questions:
- Fixed the issue
- Should we add a filter for custom logout redirect URL?

NEXT: Reviewer | INPUT NEEDED: Review the fix for security and logic issues
```

**Round 3 - Reviewer:**
```
# 🔍 ROLE: Reviewer

Blocking issues:
None

Non-blocking improvements:
- Consider adding filter: apply_filters('custom_logout_redirect', home_url())
- Add comment explaining why redirect is necessary

Security / safety:
✅ No security issues
✅ Proper use of home_url() for redirect

Performance:
✅ No performance impact

Required follow-ups:
- Test with different user roles (admin, subscriber)
- Check multisite compatibility if applicable

NEXT: Tester | INPUT NEEDED: Run manual logout test with different user roles
```

---

### Example 2: New Feature Implementation

**Round 1 - Planner:**
```
# 🎯 ROLE: Planner

Goal: Add custom post type for "Case Studies" with archive and single templates

Assumptions:
- Using custom theme (not FSE)
- Need public post type with UI
- Requires archive page and single post view

Plan (numbered):
1. Register custom post type in functions.php
2. Create archive-case-studies.php template
3. Create single-case-studies.php template
4. Add rewrite rules and flush
5. Test archive and single views

Files to touch:
- wp-content/themes/custom-theme/functions.php
- wp-content/themes/custom-theme/archive-case-studies.php (new)
- wp-content/themes/custom-theme/single-case-studies.php (new)

Commands to run:
- Edit functions.php
- Create new template files
- Flush rewrite rules (wp rewrite flush via WP-CLI or visit Settings > Permalinks)

Acceptance criteria:
- Custom post type appears in admin
- Archive page displays at /case-studies/
- Single posts display with custom template
- No 404 errors

Risks:
- Rewrite rules may need manual flush
- Conflicts with existing plugins that register CPTs

NEXT: Implementer | INPUT NEEDED: Approval to create CPT and templates
```

---

### Example 3: Code Review Task

**Round 1 - Reviewer:**
```
# 🔍 ROLE: Reviewer

(Used when reviewing existing code without implementing)

Blocking issues:
- Line 45: SQL injection vulnerability - using $_GET['id'] directly in query
- Line 67: XSS vulnerability - echo $_POST['name'] without escaping

Non-blocking improvements:
- Line 12: Consider using wp_enqueue_script() instead of inline <script>
- Line 89: Function name too generic, should be prefixed
- Missing docblocks for all functions

Security / safety:
❌ CRITICAL: SQL injection at line 45
❌ HIGH: XSS at line 67
⚠️ MEDIUM: Nonce verification missing on form submission

Performance:
- Line 102: N+1 query pattern in loop
- Consider caching taxonomy terms (currently queried 50+ times)

Required follow-ups:
1. Fix SQL injection immediately (use $wpdb->prepare())
2. Fix XSS (use esc_html() or esc_attr())
3. Add nonce verification
4. Refactor loop to avoid N+1 queries

NEXT: Implementer | INPUT NEEDED: Fix blocking security issues first
```

---

## Workflow Patterns

### Pattern 1: Linear (Full Cycle)
```
Planner → Implementer → Reviewer → Tester → Doc
```
Best for: Complete feature development, well-defined tasks

### Pattern 2: Iterative (Fix Loop)
```
Planner → Implementer → Reviewer → Implementer → Tester
```
Best for: Bug fixes with multiple iterations

### Pattern 3: Review-First (Audit)
```
Reviewer → Planner → Implementer → Tester
```
Best for: Code audits, refactoring existing code

### Pattern 4: Test-Driven
```
Planner → Tester → Implementer → Tester → Doc
```
Best for: TDD workflow, critical features

---

## Activating Multi-Agent Mode

### Automatic (via CLAUDE.md)
The baseline is automatically referenced in `~/.claude/CLAUDE.md`, so it's available in every session.

### Manual Activation
Explicitly instruct Claude:
```
"Use multi-agent orchestrator mode. Start as Planner."
```

### Switching Roles Mid-Session
You can request role switches:
```
"Switch to Reviewer role and assess the code."
```

---

## Best Practices

### 1. Always Start with Planner (for new tasks)
- Define clear goals and acceptance criteria
- Identify risks upfront
- Get buy-in before implementation

### 2. Use Reviewer After Implementation
- Catch issues before testing
- Document non-blocking improvements for later
- Flag security/performance concerns

### 3. Tester Validates Real Behavior
- Don't skip testing
- Document what passed AND what failed
- Provide fix recommendations, not just "it failed"

### 4. Doc Completes the Cycle
- Update README/docs as you go
- Include usage examples
- Document known limitations

### 5. NEXT Format is Critical
```
NEXT: <Role> | INPUT NEEDED: <specific inputs>
```
This keeps the workflow explicit and trackable.

---

## Tips & Tricks

### Parallel Roles
You can run multiple agents in parallel:
```
"Run Reviewer on file A and Tester on file B in parallel"
```

### Role Shortcuts
- Quick review: "Review this code" (implicit Reviewer role)
- Quick test: "Test this function" (implicit Tester role)

### Hybrid Mode
You can mix multi-agent with normal conversation:
```
"Let's use Planner for this complex feature, but keep it casual for small tweaks."
```

### Skip Roles When Appropriate
Not every task needs all 5 roles. A simple file read doesn't need Planner → Implementer → Reviewer → Tester → Doc.

---

## Troubleshooting

### "Claude isn't following the schema"
- Explicitly say: "Use the Planner schema from agent_baseline.md"
- Check that CLAUDE.md reference is intact
- Reload session if needed

### "Too verbose for simple tasks"
- Multi-agent mode is for complex/structured work
- For quick tasks, use normal mode
- Or use lightweight roles (just Implementer + Reviewer)

### "Need to backtrack"
- You can go backwards: "Go back to Planner and revise the approach"
- Roles aren't strictly linear

---

