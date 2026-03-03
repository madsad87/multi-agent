# Multi-Agent Quick Reference Card

**For Team Use - Print/Pin This**

---

## How to Activate

```
"Use multi-agent mode to [implement feature / fix bug / refactor code]"
```

---

## The 5 Roles (In Order)

| Role | Icon | What They Do | Output |
|------|------|--------------|--------|
| **Planner** | 🎯 | Designs solution | Goal, plan, files, risks |
| **Implementer** | ⚙️ | Writes code | Changes, diffs, commands |
| **Reviewer** | 🔍 | Checks quality | Issues, security, performance |
| **Tester** | 🧪 | Verifies it works | Tests run, results |
| **Doc** | 📝 | Updates docs | README, examples, notes |

---

## When Each Role Says "NEXT"

You can:
- ✅ **Approve:** "Go ahead" or just wait
- 🔄 **Revise:** "Change the plan to use X instead"
- ⏭️ **Skip:** "Jump to Tester"
- 🛑 **Stop:** "Stop after Review"

---

## Use Multi-Agent For:

✅ Features (3+ files)
✅ Refactoring
✅ Production code
✅ Anything needing tests

❌ Quick fixes (1-2 lines)
❌ Brainstorming
❌ Trivial updates

---

## Example Session

**You:** "Use multi-agent mode to add caching"

**Planner:** [Shows plan] → `NEXT: Implementer | INPUT NEEDED: Approval`

**You:** "Approved"

**Implementer:** [Writes code] → `NEXT: Reviewer | INPUT NEEDED: None`

**Reviewer:** [Checks code] → `NEXT: Tester | INPUT NEEDED: None`

**Tester:** [Runs tests] → `NEXT: Doc | INPUT NEEDED: None`

**Doc:** [Updates README] → `NEXT: COMPLETE`

---

## Benefits Checklist

After multi-agent session, you have:

- ✅ Reviewed plan (not just diving into code)
- ✅ Clear diff of what changed
- ✅ Code review findings
- ✅ Working tests
- ✅ Updated documentation
- ✅ Audit trail of decisions

---

## File Locations

**Core system:** `~/.claude/agent_baseline.md`
**WPXpert agents:** `~/.claude/agents/` (38 specialists)
**Documentation:** `~/.claude/MULTI_AGENT_GUIDE.md`

---

## Customize

Edit schemas: `~/.claude/agent_baseline.md`
Add your own roles or change existing ones!

---

## Questions?

See: `MULTI_AGENT_OVERVIEW.md` (full presentation)

**Remember:** 10% more time upfront → Hours saved in debugging
