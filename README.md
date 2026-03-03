# Multi-Agent System - Team Reference

**Created:** 2026-03-03
**Purpose:** Team presentation and reference materials for multi-agent AI workflows

---

## 📁 Folder Structure

```
multi-agent/
├── README.md                    ← You are here
│
├── presentation/                ← Team presentation materials
│   ├── MULTI_AGENT_OVERVIEW.md          (Full presentation deck)
│   └── MULTI_AGENT_QUICK_REFERENCE.md   (Printable cheat sheet)
│
├── config/                      ← Configuration files
│   ├── agent_baseline.md                (5 core roles definition)
│   ├── MULTI_AGENT_GUIDE.md             (Usage documentation)
│   ├── RELEASE_NOTES_MULTI_AGENT.md     (Feature changelog)
│   └── CLAUDE_GLOBAL.md                 (Global instructions reference)
│
└── agents/                      ← Specialized agent definitions
    └── wpxpert/                         (38 WordPress diagnostic agents)
```

---

## 🎯 Quick Start

### For Team Presentation:
1. Open `presentation/MULTI_AGENT_OVERVIEW.md`
2. Present to team (30-minute format included)
3. Hand out `MULTI_AGENT_QUICK_REFERENCE.md` as cheat sheet

### To Understand the System:
1. Read `config/agent_baseline.md` (the 5 roles)
2. Read `config/MULTI_AGENT_GUIDE.md` (extended guide)
3. Browse `agents/wpxpert/` (specialized agents examples)

### To Implement in Your Project:
1. Copy `config/agent_baseline.md` to `~/.claude/agent_baseline.md`
2. Add reference in `~/.claude/CLAUDE.md`:
   ```markdown
   # Multi-Agent Orchestrator
   For detailed schemas, see: ~/.claude/agent_baseline.md
   ```
3. Use it: `"Use multi-agent mode to [task]"`

---

## 📖 Documentation Index

### Presentation Materials
- **MULTI_AGENT_OVERVIEW.md** - Full team presentation
  - What are multi-agent personas?
  - The 5 roles explained
  - Real-world example (RAG implementation)
  - Benefits vs traditional approach
  - When to use it
  - Team adoption guide

- **MULTI_AGENT_QUICK_REFERENCE.md** - One-page cheat sheet
  - How to activate
  - Role summary table
  - Quick example
  - Use case checklist

### Configuration Files
- **agent_baseline.md** - Core schema definitions (81 lines)
  - Planner schema
  - Implementer schema
  - Reviewer schema
  - Tester schema
  - Doc schema

- **MULTI_AGENT_GUIDE.md** - Extended usage guide
  - Best practices
  - Workflow patterns
  - Advanced usage

- **RELEASE_NOTES_MULTI_AGENT.md** - Feature changelog
  - What's new
  - Version history

- **CLAUDE_GLOBAL.md** - Reference copy of global config
  - Shows how multi-agent integrates
  - Example configuration

### Specialized Agents
- **agents/wpxpert/** - 38 WordPress specialist agents
  - 17 diagnostic agents
  - 9 build tools
  - 7 analysis agents
  - 5 workflow agents

---

## 🎭 The 5 Core Roles

| Role | Job | Output Format |
|------|-----|---------------|
| 🎯 Planner | Design solution | Goal, assumptions, plan, files, risks |
| ⚙️ Implementer | Write code | Changes, diffs, commands executed |
| 🔍 Reviewer | Check quality | Issues, security, performance notes |
| 🧪 Tester | Verify functionality | Tests run, results, failures |
| 📝 Doc | Update documentation | README, examples, release notes |

---

## 💡 Key Benefits

- ✅ **Quality Gates** - Can't skip review or testing
- ✅ **Clear Communication** - Standardized outputs
- ✅ **Transparency** - Know what happened in each phase
- ✅ **Best Practices** - Enforces professional workflow
- ✅ **Audit Trail** - Easy to track decisions and changes

---

## 🚀 Usage Examples

### Activate Multi-Agent Mode:
```
"Use multi-agent mode to implement [feature]"
```

### Example Session:
```
You: "Use multi-agent mode to add caching"

Planner: [Shows detailed plan]
NEXT: Implementer | INPUT NEEDED: Approval

You: "Approved"

Implementer: [Writes code, shows diffs]
NEXT: Reviewer | INPUT NEEDED: None

Reviewer: [Checks code, flags issues]
NEXT: Tester | INPUT NEEDED: None

Tester: [Runs tests, reports results]
NEXT: Doc | INPUT NEEDED: None

Doc: [Updates README]
NEXT: COMPLETE
```

---

## 📊 When to Use Multi-Agent

### ✅ Use it for:
- Complex features (3+ files)
- Refactoring
- Production code
- Anything requiring tests
- Team collaboration

### ❌ Don't use it for:
- Quick bug fixes (1-2 lines)
- Brainstorming
- Trivial updates
- Documentation-only changes

---

## 🔧 Customization

All roles are defined in `config/agent_baseline.md` and can be customized:
- Modify existing role schemas
- Add new roles
- Change output formats
- Adjust workflow

---

## 📞 Support & Questions

**Source Location:**
These files are copied from your working setup:
- Config: `~/.claude/`
- Project: `~/Desktop/projects/claude-projects/sentry-ai-log-parser/`

**For Updates:**
Re-copy from source locations to get latest versions.

**For Team:**
Use presentation materials in `presentation/` folder.

---

## 📝 Notes

**Current Setup:**
- Multi-agent system already active in your Claude Code
- 38 WPXpert agents deployed
- Two-tier system (general + specialized)

**Team Adoption:**
- Week 1: Try on one feature
- Week 2: Use for all medium+ tasks
- Week 3: Retrospective
- Week 4: Standard practice

---

**Last Updated:** 2026-03-03
**Version:** 1.0
**Maintained By:** Technical Solutions Team
