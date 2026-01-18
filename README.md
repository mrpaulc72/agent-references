# Agent References Directory

**Purpose:** Centralized documentation for AI-enabled development workflows, MCP configuration, and session continuity.

**Location:** `/Users/paul/dev 3/agent-references/`

---

## Quick Reference

| File | Purpose | When to Use |
|------|---------|-------------|
| `chat-recap-prompt.md` | Prompt for AI to auto-update session logs | Copy to IDE, runs every 5 messages |
| `chat-recap-template.md` | Template for `chat-recap.md` | Copy to project root when starting |
| `project-handoff-template.md` | Template for strategic project docs | Use at project milestones |
| `up-to-speed.md` | Full session boot protocol | Start of every AI session |
| `mcp-health-check.md` | Quick MCP verification | When MCPs not working |

---

## Documentation Categories

### 1. Session Continuity (NEW - 2026-01-18)

#### `chat-recap-prompt.md`
**What:** Universal prompt that tells AI to update `chat-recap.md` automatically  
**How:** Copy prompt to IDE, AI appends session entry every 5 messages  
**Why:** Prevents context/nuance loss when IDE restarts

**Quick Copy:**
```
Append to chat-recap.md with timestamp. Include: (1) Current goal, (2) Code changes, (3) Exact next step, (4) Gotchas. Keep under 400 words.
```

#### `chat-recap-template.md`
**What:** Shows ideal structure for cumulative session logs  
**How:** Copy to project root as `chat-recap.md`, AI auto-appends entries  
**Why:** Provides "war room notes" for AI to resume exactly where it left off

**Key Sections:**
- Active Goal (what we're doing RIGHT NOW)
- Code State (files modified, what works/doesn't)
- Immediate Next Step (exact next action)
- Nuances/Gotchas (bugs, workarounds, edge cases)

---

### 2. Project Documentation

#### `project-handoff-template.md`
**What:** Universal template for strategic project documentation  
**How:** Copy to project root as `project-handoff.md`, update at milestones  
**Why:** Provides "textbook" for understanding entire project

**Key Sections:**
- Technical Architecture
- Critical Fixes & Lessons Learned
- Deployment
- Known Issues

**Relationship to chat-recap.md:**
- `project-handoff.md` = Strategic, permanent, milestone-driven
- `chat-recap.md` = Tactical, cumulative, session-driven

---

### 3. MCP Configuration & Setup

#### `up-to-speed.md`
**What:** Comprehensive session boot protocol  
**When:** Start of every AI session in IDE  
**What It Does:**
1. Verifies Docker and MCP connections
2. Loads `chat-recap.md` (tactical context)
3. Loads `project-handoff.md` (strategic context)
4. Analyzes active files
5. Provides formatted status report

**MCP Servers Configured:**
- n8n-mcp (Docker-based workflow automation)
- slack (Practical Prompting workspace)
- airtable (database)
- supabase (database - project: agtmqtquctjygzxuapzu)

#### `mcp-health-check.md`
**What:** Quick MCP verification protocol  
**When:** MCPs not connecting or after IDE restart  
**What It Does:**
1. Checks Docker status
2. Verifies 4 MCP servers
3. Tests capabilities
4. Provides fix commands if needed

---

### 4. Specialized Guides

#### `tracker_sop_extraction_system.md`
**What:** System for converting raw information into SOPs  
**For:** Creating Tracker Nexus-ready documentation

#### `guide-to-configuring-slack-in-n8n.md`
**What:** Step-by-step Slack integration for n8n workflows  
**For:** Building Slack automations

#### `universal_architect_protocol.md`
**What:** Technical constraints and architectural rules  
**For:** Front-end and n8n automation projects

---

## Workflows

### Starting a New Project

1. **Copy templates to project root:**
   ```bash
   cp /Users/paul/dev\ 3/agent-references/chat-recap-template.md ./chat-recap.md
   cp /Users/paul/dev\ 3/agent-references/project-handoff-template.md ./project-handoff.md
   ```

2. **Configure AI IDE:**
   - Add `chat-recap-prompt.md` as custom instruction/command
   - Set to trigger every 5 messages

3. **Initialize session:**
   - Paste `up-to-speed.md` into AI chat
   - AI loads context and verifies MCPs

---

### Resuming After IDE Restart

1. **Run session boot:**
   ```
   Load context from chat-recap.md and project-handoff.md, then summarize current state and next steps.
   ```

2. **Or use full protocol:**
   - Paste `up-to-speed.md` for comprehensive MCP check + context load

---

### When MCPs Stop Working

1. **Quick check:**
   ```
   Run MCP health check: verify Docker is running, check all MCPs are connected (n8n-mcp, slack, airtable, supabase), test capabilities, and report status.
   ```

2. **Full protocol:**
   - Paste `mcp-health-check.md` into AI chat
   - Follow fix instructions provided

---

## Best Practices

### Chat Recap Updates
✅ **DO:**
- Update every 5 AI messages (automatic)
- Include exact next step with file/line numbers
- Document bugs/gotchas encountered
- Keep under 800 words per entry

❌ **DON'T:**
- Overwrite old entries (cumulative, not snapshot)
- Duplicate info from `project-handoff.md`
- Skip updates (you'll forget context)

### Project Handoff Updates
✅ **DO:**
- Update after major architectural changes
- Update after discovering critical bugs/fixes
- Update after completing significant features
- Update at deployment milestones

❌ **DON'T:**
- Update for minor code changes (use `chat-recap.md` instead)
- Duplicate session-specific info (belongs in `chat-recap.md`)

---

## File Relationships

```
┌─────────────────────────────────────────┐
│ START: up-to-speed.md                   │
│ (Session boot protocol)                 │
│ - Checks MCPs                           │
│ - Loads chat-recap.md ← TACTICAL        │
│ - Loads project-handoff.md ← STRATEGIC  │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ DURING: chat-recap-prompt.md            │
│ (Auto-update every 5 messages)          │
│ - Appends to chat-recap.md              │
│ - Records decisions, gotchas, next step │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ MILESTONE: project-handoff.md           │
│ (Update at major changes)               │
│ - Architecture decisions                │
│ - Deployment config                     │
│ - Critical lessons learned              │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ RESTART: AI reads both files            │
│ - chat-recap.md = "what we just did"    │
│ - project-handoff.md = "how it works"   │
└─────────────────────────────────────────┘
```

---

## Cross-IDE Compatibility

| IDE | Session Boot | Auto Chat-Recap | MCP Support |
|-----|--------------|-----------------|-------------|
| **Warp** | ✅ Paste `up-to-speed.md` | ✅ Use as saved command | ✅ Built-in |
| **Cursor** | ✅ Paste `up-to-speed.md` | ✅ Custom command | ✅ Via `~/.cursor/mcp.json` |
| **Claude Code** | ✅ Paste `up-to-speed.md` | ✅ Custom command | ✅ Via `claude` CLI |
| **Claude Desktop** | ✅ Paste `up-to-speed.md` | ⚠️ Manual only | ✅ Native |
| **Cline/Aider** | ✅ Paste `up-to-speed.md` | ✅ Custom command | ⚠️ Limited |

---

## Troubleshooting

### "chat-recap.md not updating automatically"
- **Cause:** AI not configured with auto-trigger
- **Fix:** Add `chat-recap-prompt.md` as custom instruction with "every 5 messages" rule

### "AI lost all context after restart"
- **Cause:** `chat-recap.md` doesn't exist or not being read
- **Fix:** Run `up-to-speed.md` protocol at session start

### "MCPs not connecting"
- **Cause:** Docker not running or IDE needs restart
- **Fix:** Run `mcp-health-check.md` protocol

### "chat-recap.md is too long (>5000 lines)"
- **Cause:** Cumulative entries over months
- **Fix:** Archive entries >30 days old to `chat-recap-archive-YYYY-MM.md`

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-01-18 | Initial creation with chat-recap and project-handoff templates |
| - | - | Updated `up-to-speed.md` and `mcp-health-check.md` with references |

---

## Quick Commands

```bash
# Copy templates to new project
cp "/Users/paul/dev 3/agent-references/chat-recap-template.md" ./chat-recap.md
cp "/Users/paul/dev 3/agent-references/project-handoff-template.md" ./project-handoff.md

# View all agent reference files
ls -lh "/Users/paul/dev 3/agent-references/"

# Check MCP status
claude mcp list

# Test n8n connectivity
curl -s https://n8n.srv1236743.hstgr.cloud/healthz
```

---

**Directory Owner:** Paul  
**Purpose:** Universal AI development workflow documentation  
**Platforms:** Warp, Cursor, Claude Code, Claude Desktop, Cline, Aider  
**Last Updated:** 2026-01-18
