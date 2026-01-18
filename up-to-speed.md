# Unified Session Boot & MCP Configuration Protocol

**Act as a Senior Software Architect.** We are beginning a new development session. Execute the following protocol in strict order.

---

## Quick Context

**Developer**: Paul  
**Home**: `/Users/paul`  
**OS**: macOS  
**Shell**: zsh 5.9  
**Node.js**: v25.2.1  
**Docker**: v29.1.3  
**Primary Terminal**: Warp.dev with Agent Mode

**Primary Projects**:
- N8N workflow automation and MCP integration (`/Users/paul/dev/n8n-mcp`)
- Practical Prompting website (`/Users/paul/dev/practical-prompting-website`)
- Various automation and agent development projects

---

## Session Boot Protocol (Execute in Order)

### 1. MCP & API Integrity Check

**Objective**: Initialize and verify all Model Context Protocol (MCP) tools and external API connections are active IN THIS SESSION.

**CRITICAL**: MCPs are per-session in Warp/Cursor/Claude. Each new session must initialize MCP connections by calling `list_relevant_mcp_context` to activate them.

#### A. Docker Desktop Status
```bash
# Check if Docker is running
docker info >/dev/null 2>&1
```

**Conditional Logic**:
- If Docker is NOT running: Start it automatically
  ```bash
  open -a "Docker Desktop"
  # Wait for Docker (max 30 seconds)
  for i in {1..30}; do
    if docker info >/dev/null 2>&1; then
      echo "✅ Docker is ready"
      break
    fi
    sleep 2
  done
  ```
- If Docker fails to start: Flag it explicitly in status report

#### B. Initialize MCP Connections

**CRITICAL STEP**: Call `list_relevant_mcp_context` for EACH expected MCP server to initialize the connection in this session.

**Expected MCP Servers**:
1. `n8n-mcp` - n8n workflow automation
2. `slack` - Slack workspace integration
3. `airtable` - Airtable database integration
4. `supabase` - Supabase database (project: agtmqtquctjygzxuapzu)

**Initialization Process**:
For each server, call `list_relevant_mcp_context` with:
- `server_names`: ["server-name"]
- `query`: "Check if MCP is active and list available tools and resources"

**Result Interpretation**:
- ✅ **Active**: Server returns tools/resources list
- ⚙️ **Not Configured**: Server not found in available servers list
- ❌ **Connection Failed**: Server exists but returns error

#### C. N8N-MCP Verification

**After initialization, verify**:
```bash
# Test n8n instance connectivity
curl -s https://n8n.srv1236743.hstgr.cloud/healthz

# Verify Docker image exists
docker images | grep n8n-mcp
```

**If n8n-MCP NOT in available servers**:
- Alert: "⚙️ n8n-MCP requires setup in Warp/Cursor/Claude settings"
- Configuration available at: `/Users/paul/dev/n8n-mcp/warp-all-mcps-config.json`
- Platform-specific setup guides:
  - Warp: `/Users/paul/dev/n8n-mcp/WARP_COMPLETE_MCP_SETUP.md`
  - Cursor: `/Users/paul/dev/n8n-mcp/CURSOR_SETUP.md`
  - Claude Desktop: `/Users/paul/dev/n8n-mcp/README.md` (Quick Start)
  - Antigravity: `/Users/paul/dev/n8n-mcp/ANTIGRAVITY_SETUP.md`
  - Claude Code: `/Users/paul/dev/n8n-mcp/CLAUDE_CODE_SETUP.md`
- **Action Required**: User must add MCP to settings and restart IDE/Terminal

**N8N-MCP Details**:
- Instance: `https://n8n.srv1236743.hstgr.cloud`
- API Key Expiry: May 2026
- Docker Image: `ghcr.io/czlonkowski/n8n-mcp:latest`
- Expected Capabilities: 545+ node documentation, workflow management, execution, validation, template deployment

#### D. Slack MCP Verification

**After initialization, verify**:
```bash
# Verify Node.js available
node --version
```

**If Slack MCP NOT in available servers**:
- Alert: "⚙️ Slack MCP requires setup in Warp/Cursor/Claude settings"
- Configuration: `npx -y @modelcontextprotocol/server-slack`
- Required env vars: `SLACK_BOT_TOKEN`, `SLACK_TEAM_ID`
- Workspace: Practical Prompting (Team ID: `T05TZ7D7J68`)
- **Action Required**: User must add MCP to settings and restart IDE/Terminal

**Expected Capabilities**: Read/send messages, list channels/users, search history, manage memberships

#### E. Airtable MCP Verification

**After initialization, verify**:
```bash
# Verify Node.js available
node --version
```

**If Airtable MCP NOT in available servers**:
- Alert: "⚙️ Airtable MCP requires setup in Warp/Cursor/Claude settings"
- Configuration: `npx -y @modelcontextprotocol/server-airtable`
- Required env var: `AIRTABLE_API_KEY`
- **Action Required**: User must add MCP to settings and restart IDE/Terminal

**Expected Capabilities**: Read/write records, list bases/tables, query/filter data

#### F. Test Active MCP Connections

**For each ACTIVE MCP** (those that returned tools/resources):
- Test a simple operation to confirm functionality
- N8N-MCP: Try listing workflows or querying node documentation
- Slack: Try listing channels
- Airtable: Try listing bases

**Conditional Logic**:
- If a connection is active but test fails: Report specific error and suggest troubleshooting
- If a connection is not configured: Provide setup instructions and note user action required
- If all MCPs active: Proceed with confidence

---

### 2. State Continuity Check

**Objective**: Load project status, architectural decisions, and pending tasks into context.

#### A. Search for Project State Files
Look for these files in order of priority:
1. `chat-recap.md` - **Session-by-session development log (MOST IMPORTANT for AI context)**
2. `project-handoff.md` or `project-handoff-*.md` - Strategic project documentation
3. `project-update.md` or `project-update-*.md`
4. `session-log.md` or `session-log-*.md`
5. `SESSION_BOOT_PROTOCOL.md`
6. `README_SETUP.md`
7. `README.md`

**Search Locations**:
- Current directory (`pwd`)
- `/Users/paul/dev/n8n-mcp/`
- Parent project directory if in subdirectory

#### B. N8N-MCP Project Specific
For n8n-MCP projects, also check:
- `CURSOR_SETUP.md` - Setup status for Cursor
- `WARP_COMPLETE_MCP_SETUP.md` - Warp setup status
- `SETUP_COMPLETE.md` - Overall setup verification
- `agent-setup.md` - Credentials and API keys

#### C. Ingest Most Recent Entry
Load the most recent state file into context:
- Project status and current phase
- Architectural decisions made
- Pending tasks and blockers
- Recent changes and updates

---

### 3. Active File Analysis

**Objective**: Deeply analyze the currently open file(s).

#### A. General Analysis
- Decode logic, state management, and intended behavior
- Identify imports/dependencies
- Understand data flow and transformations
- Note any TODOs, FIXMEs, or warnings

#### B. N8N Workflow Specific
If working with n8n workflows (`.json` files):
- Validate JSON structure
- Identify node types and their purposes
- Check connections and data flow between nodes
- Verify required credentials are configured
- Check for error handling nodes
- Validate expressions syntax (`$json`, `$node["Name"].json`)

#### C. Configuration Files
If working with MCP configuration files:
- Validate JSON syntax
- Check all required environment variables are present
- Verify command paths are correct
- Confirm API keys/tokens are not placeholder values

---

### 4. Project Synthesis

**Objective**: Map how active file(s) connect to broader project goals.

#### A. Dependency Mapping
- Identify imports and dependencies
- Understand how current file fits in architecture
- Note any circular dependencies or coupling issues

#### B. N8N-MCP Integration
For n8n-MCP projects:
- Understand how workflows integrate with n8n instance
- Identify what automation they provide
- Map data sources and destinations
- Check if workflows use MCP tools or nodes

#### C. Project Goals Alignment
Connect current work to:
- Goals found in handoff/update files
- Overall project architecture
- Pending tasks and priorities

---

### 5. Status Report

**Output Format** (use this exact structure):

```
[MCP STATUS]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Standard MCPs:
  • N8N-MCP: {Active ✅ | Not Configured ⚙️ | Connection Failed ❌}
    - Instance: https://n8n.srv1236743.hstgr.cloud - {Reachable ✅ | Unreachable ❌}
    - Docker: {Running ✅ | Stopped ❌ | Image Missing ⚠️}
    - Capabilities: {Available | Not Available}
  
  • Slack MCP: {Active ✅ | Not Configured ⚙️ | Connection Failed ❌}
    - Workspace: Practical Prompting
    - Bot Token: {Configured ✅ | Missing ❌}
    - Capabilities: {Available | Not Available}
  
  • Airtable MCP: {Active ✅ | Not Configured ⚙️ | Connection Failed ❌}
    - API Key: {Configured ✅ | Missing ❌}
    - Capabilities: {Available | Not Available}
  
  • Supabase MCP: {Active ✅ | Not Configured ⚙️ | Connection Failed ❌}
    - Project: agtmqtquctjygzxuapzu
    - Capabilities: {Available | Not Available}

Environment:
  • Node.js: {version}
  • Docker Desktop: {Running ✅ | Stopped ❌}
  • Platform: {Warp | Cursor | Claude Desktop | Claude Code | Antigravity}

[CONTEXT LOADED]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Project: {Project name from handoff/README}
Status: {Current phase/status}
Last Update: {Date from most recent state file}
Key Points:
  • {Summary point 1}
  • {Summary point 2}
  • {Summary point 3}
Pending Tasks:
  • {Task 1}
  • {Task 2}

[CURRENT FOCUS]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Active File: {filename}
Type: {file type}
Purpose: {what this file does}
Key Components:
  • {Component 1}
  • {Component 2}
Dependencies: {list or "None"}
Issues Detected: {list or "None"}

[SETUP INSTRUCTIONS]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
{If any MCP needs setup, provide specific instructions:}
{Platform-specific setup guide path}
{Required actions}

[READY]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
All systems checked. Session initialized.
Awaiting your instructions.
```

---

## MCP Configuration Reference

### Universal Configuration Format

All platforms use the same JSON structure:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "docker|npx|node",
      "args": ["array", "of", "arguments"],
      "env": {
        "ENV_VAR": "value"
      }
    }
  }
}
```

### Platform-Specific Configuration Locations

| Platform | Configuration Path |
|----------|-------------------|
| **Warp** | Settings → Features → AI & MCP → MCP Servers (GUI) |
| **Claude Desktop** | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| **Cursor** | `~/.cursor/mcp.json` or `.cursor/mcp.json` (project-level) |
| **Antigravity (Gemini)** | Platform-specific settings |
| **Claude Code (VSCode/Cursor)** | `~/.claude.json` (configured via `claude` CLI) |

### Complete Configuration File

**Location**: `/Users/paul/dev/n8n-mcp/warp-all-mcps-config.json`

This file contains ready-to-use configuration for all three MCP servers with all credentials.

### Claude Code CLI Setup (VSCode/Cursor Extension)

**IMPORTANT**: Claude Code uses the `claude` CLI tool, NOT JSON config files.

**Quick Setup**:
```bash
# Add all three MCP servers
claude mcp add n8n-mcp \
  -e MCP_MODE=stdio -e LOG_LEVEL=error \
  -e DISABLE_CONSOLE_OUTPUT=true \
  -e N8N_API_URL=https://n8n.srv1236743.hstgr.cloud \
  -e N8N_API_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkMTk1MDE5NS1iNTBiLTQ1NzEtOTRmNC1lYjU3NTU0MTEzY2IiLCJpc3MiOiJuOG4iLCJhdWQiOiJwdWJsaWMtYXBpIiwiaWF0IjoxNzY3NjU1NjQ0LCJleHAiOjE4MDMyODMyMDB9.-gJW_0EBIr-QFD7cwe3bG2FGKkdVVhKctZTF-YnffJI \
  -- npx n8n-mcp

claude mcp add slack \
  -e SLACK_BOT_TOKEN=xoxb-YOUR-SLACK-BOT-TOKEN \
  -e SLACK_TEAM_ID=YOUR-TEAM-ID \
  -- npx -y @modelcontextprotocol/server-slack

claude mcp add airtable \
  -e AIRTABLE_API_KEY=patYOUR-AIRTABLE-API-KEY \
  -- npx -y @felores/airtable-mcp-server

claude mcp add supabase \
  -- npx -y mcp-remote https://mcp.supabase.com/mcp?project_ref=agtmqtquctjygzxuapzu

# Verify
claude mcp list
```

**After Setup**: Restart Cursor/VSCode, then type `/mcp` in Claude Code

---

## MCP Server Details

### 1. N8N-MCP (Docker-based)

**Configuration**:
```json
{
  "n8n-mcp": {
    "command": "docker",
    "args": [
      "run", "-i", "--rm", "--init",
      "-e", "MCP_MODE=stdio",
      "-e", "LOG_LEVEL=error",
      "-e", "DISABLE_CONSOLE_OUTPUT=true",
      "-e", "N8N_API_URL=https://n8n.srv1236743.hstgr.cloud",
      "-e", "N8N_API_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkMTk1MDE5NS1iNTBiLTQ1NzEtOTRmNC1lYjU3NTU0MTEzY2IiLCJpc3MiOiJuOG4iLCJhdWQiOiJwdWJsaWMtYXBpIiwiaWF0IjoxNzY3MzkzMjg3LCJleHAiOjE3ODI4MDI4MDB9.7QvH2nyyJX45pBBG8Uhg07C2IQ7w_OLN6HvIGm9zCck",
      "-e", "N8N_MCP_TELEMETRY_DISABLED=true",
      "ghcr.io/czlonkowski/n8n-mcp:latest"
    ]
  }
}
```

**Test Command**:
```bash
echo '{"id": 1, "jsonrpc": "2.0", "method": "initialize", "params": {"protocolVersion": "2024-11-05", "capabilities": {}, "clientInfo": {"name": "test", "version": "1.0.0"}}}' | docker run -i --rm --init -e MCP_MODE=stdio -e N8N_API_URL=https://n8n.srv1236743.hstgr.cloud -e N8N_API_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkMTk1MDE5NS1iNTBiLTQ1NzEtOTRmNC1lYjU3NTU0MTEzY2IiLCJpc3MiOiJuOG4iLCJhdWQiOiJwdWJsaWMtYXBpIiwiaWF0IjoxNzY3MzkzMjg3LCJleHAiOjE3ODI4MDI4MDB9.7QvH2nyyJX45pBBG8Uhg07C2IQ7w_OLN6HvIGm9zCck ghcr.io/czlonkowski/n8n-mcp:latest
```

**Capabilities**:
- Query 545+ n8n node documentation
- Create, read, update, delete workflows
- Execute workflows programmatically
- Validate workflow JSON
- Deploy templates from n8n.io

**Requirements**: Docker Desktop must be running

### 2. Slack MCP (npx-based)

**Configuration**:
```json
{
  "slack": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-slack"],
    "env": {
      "SLACK_BOT_TOKEN": "xoxb-YOUR-SLACK-BOT-TOKEN",
      "SLACK_TEAM_ID": "YOUR-TEAM-ID"
    }
  }
}
```

**Capabilities**:
- Read and send messages in channels
- List channels and users
- Search message history
- Manage channel memberships
- Post replies and threads

**Requirements**: Node.js with npx

### 3. Airtable MCP (npx-based)

**Configuration**:
```json
{
  "airtable": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-airtable"],
    "env": {
      "AIRTABLE_API_KEY": "patYOUR-AIRTABLE-API-KEY"
    }
  }
}
```

**Capabilities**:
- Read and write Airtable records
- List bases and tables
- Query and filter data
- Update and create records

**Requirements**: Node.js with npx

---

## Environment Variables Reference

Stored in `~/.secrets/mcp.env` (auto-sourced in shell):

```bash
export N8N_API_URL="https://n8n.srv1236743.hstgr.cloud"
export N8N_API_KEY="YOUR-N8N-API-KEY"
export SLACK_BOT_TOKEN="xoxb-YOUR-SLACK-BOT-TOKEN"
export SLACK_TEAM_ID="YOUR-TEAM-ID"
export AIRTABLE_API_KEY="patYOUR-AIRTABLE-API-KEY"
```

---

## Troubleshooting Quick Reference

### Docker Issues
```bash
# Check Docker status
docker info

# Start Docker Desktop
open -a "Docker Desktop"

# Restart Docker
killall "Docker Desktop" && open -a "Docker Desktop"

# Pull latest N8N-MCP image
docker pull ghcr.io/czlonkowski/n8n-mcp:latest
```

### NPX Issues
```bash
# Verify Node.js
node --version

# Clear npx cache
npx clear-npx-cache
```

### MCP Connection Failures

**N8N-MCP**:
1. Check Docker is running: `docker info`
2. Verify n8n instance reachable: `curl -s https://n8n.srv1236743.hstgr.cloud/healthz`
3. Check Docker image exists: `docker images | grep n8n-mcp`
4. Restart IDE/Terminal

**Slack/Airtable MCP**:
1. Verify Node.js installed: `node --version`
2. Check environment variables are set
3. Clear npx cache
4. Restart IDE/Terminal

---

## Reference Files & Folders

**Primary Location**: `/Users/paul/dev/n8n-mcp/`

**Key Files**:
- `warp-all-mcps-config.json` - Complete MCP configuration
- `SESSION_BOOT_PROTOCOL.md` - Original boot protocol
- `WARP_COMPLETE_MCP_SETUP.md` - Warp setup guide
- `SETUP_COMPLETE.md` - Verification checklist
- `agent-setup.md` - All credentials and API keys
- `README_SETUP.md` - General setup instructions
- Platform-specific guides: `CURSOR_SETUP.md`, `ANTIGRAVITY_SETUP.md`, `CLAUDE_CODE_SETUP.md`

---

## Common Tasks

### MCP-Related
1. Verify MCP setup and configuration
2. Start Docker Desktop before N8N-MCP operations
3. Test MCP connectivity
4. Troubleshoot connection issues

### N8N Workflows
1. Query node documentation
2. Create/modify workflows
3. Execute workflows
4. Validate workflow JSON

### Slack Integration
1. Send messages to channels
2. Read channel history
3. List channels and users

### Airtable Operations
1. Query database records
2. Update or create records
3. List bases and tables

---

## Related Documentation

**Session Continuity Tools:**
- `chat-recap-prompt.md` - Use this prompt to auto-update `chat-recap.md` every 5 AI responses
- `chat-recap-template.md` - Template for creating `chat-recap.md` in new projects
- **Why:** Prevents context loss when IDE restarts, maintains cumulative session history

**Project Documentation:**
- `project-handoff-template.md` - Universal template for milestone/strategic documentation
- `mcp-health-check.md` - Quick MCP verification protocol

**Workflow:**
1. **At session start:** Run this `up-to-speed.md` protocol to initialize MCPs and load context
2. **During development:** AI auto-updates `chat-recap.md` every 5 messages using `chat-recap-prompt.md`
3. **At milestones:** Update `project-handoff.md` with strategic changes
4. **After IDE restart:** AI reads `chat-recap.md` (recent tactical context) + `project-handoff.md` (strategic context)

---

**Protocol Version**: 2.1  
**Last Updated**: January 18, 2026  
**MCP Servers**: 4 (N8N, Slack, Airtable, Supabase)  
**Platforms Supported**: Warp, Claude Desktop, Cursor, Claude Code, Antigravity
