# Chat Recap Update Prompt

**Use this prompt in any AI-enabled IDE (Claude Code, Cursor, Warp, etc.) to maintain session continuity across restarts.**

---

## The Prompt

```
Append to `chat-recap.md` (create if missing) with a timestamped session entry. This is a cumulative historical record showing project evolution.

**Timestamp:** [Current date/time]

Include:
1. **Active Goal:** What we're mid-implementation on RIGHT NOW (be specific)
2. **Why It Matters:** Business/technical justification (1-2 sentences)
3. **Architectural Decisions:** Any "why" behind the code—logic chosen, paths rejected, constraints identified, or patterns established
4. **Code State:** 
   - Files modified (with line numbers if relevant)
   - Functions/components created or changed
   - What works, what doesn't, what's partially implemented
5. **Immediate Next Step:** The EXACT next action (e.g., "Add error handling to `processData()` at line 47 in utils/api.ts")
6. **Nuances/Gotchas:** 
   - Bugs encountered and their fixes
   - Edge cases discovered
   - Environment-specific issues
   - Non-obvious dependencies or side effects
   - Workarounds that future developers need to know
7. **Context for AI Resume:**
   - Key variables/state to remember
   - Open questions or decisions pending
   - Related files that might need changes next

**Format:**
- Use markdown with clear heading hierarchy
- Keep under 800 words per entry
- Prioritize actionability over completeness
- Reference `project-handoff.md` for architecture/deployment context (don't duplicate it)

**Auto-detect IDE if possible** and include relevant context:
- **Cursor/Claude Code**: Include git branch, last commit message
- **Warp**: Include recent terminal commands (last 5 relevant ones)
- **General**: Current working directory, Node/Python version if relevant
```

---

## Automatic Update Trigger

**This prompt should run automatically:**
- **After every 5 AI responses** in the conversation
- **When explicitly requested** by user
- **Before major context switches** (changing files/features)

**Implementation:**
- In IDEs with custom instructions: Add this as a system rule
- In Cursor/Claude Code: Create a custom command/snippet
- In Warp: Use as a saved command or alias

---

## Why This Works

### Cumulative vs. Snapshot
- **Cumulative**: Shows project evolution, decision history, "why we tried X then switched to Y"
- Each entry builds on previous ones
- Historical context prevents re-making past mistakes

### Relationship to project-handoff.md
- **chat-recap.md** = Tactical, session-by-session log ("the war room notes")
- **project-handoff.md** = Strategic, milestone documentation ("the textbook")
- They reference each other but serve different audiences

### Cross-IDE Portability
- File-based (works everywhere)
- Markdown format (human and AI readable)
- No IDE-specific features required

---

## Quick Copy Prompt (Minimal Version)

```
Append to chat-recap.md with timestamp. Include: (1) Current goal, (2) Code changes, (3) Exact next step, (4) Gotchas. Keep under 400 words.
```

---

**Version:** 1.0  
**Last Updated:** 2026-01-18  
**Compatible With:** Claude Code, Cursor, Warp, Cline, Aider, Windsurf, any AI IDE
