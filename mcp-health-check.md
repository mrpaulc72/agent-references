# MCP Health Check & Setup Protocol

Execute this MCP verification and setup protocol:

## 1. Docker Desktop Status
Check if Docker is running. If not, start it automatically:
```bash
docker info >/dev/null 2>&1 || open -a "Docker Desktop"
```
Wait up to 30 seconds for Docker to be ready.

## 2. MCP Server Health Check
Verify all four MCP servers are configured and connected:
- **n8n-mcp** (workflow automation)
- **slack** (workspace integration)
- **airtable** (database)
- **supabase** (database)

Run: `claude mcp list`

Expected result: All three servers show "✓ Connected"

## 3. If Any MCP Shows "Not Configured"
Add missing MCPs using these commands:

```bash
# N8N-MCP (Docker-based)
claude mcp add n8n-mcp \
  -e MCP_MODE=stdio \
  -e LOG_LEVEL=error \
  -e DISABLE_CONSOLE_OUTPUT=true \
  -e N8N_API_URL=https://n8n.srv1236743.hstgr.cloud \
  -e N8N_API_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkMTk1MDE5NS1iNTBiLTQ1NzEtOTRmNC1lYjU3NTU0MTEzY2IiLCJpc3MiOiJuOG4iLCJhdWQiOiJwdWJsaWMtYXBpIiwiaWF0IjoxNzY3NjU1NjQ0LCJleHAiOjE4MDMyODMyMDB9.-gJW_0EBIr-QFD7cwe3bG2FGKkdVVhKctZTF-YnffJI \
  -e N8N_MCP_TELEMETRY_DISABLED=true \
  -- docker run -i --rm --init ghcr.io/czlonkowski/n8n-mcp:latest

# Slack MCP
claude mcp add slack \
  -e SLACK_BOT_TOKEN=xoxb-YOUR-SLACK-BOT-TOKEN \
  -e SLACK_TEAM_ID=YOUR-TEAM-ID \
  -- npx -y @modelcontextprotocol/server-slack

# Airtable MCP
claude mcp add airtable \
  -e AIRTABLE_API_KEY=patYOUR-AIRTABLE-API-KEY \
  -- npx -y @felores/airtable-mcp-server

# Supabase MCP
claude mcp add supabase \
  -- npx -y mcp-remote https://mcp.supabase.com/mcp?project_ref=agtmqtquctjygzxuapzu
```

## 4. Verify Docker Container (N8N-MCP)
Check if n8n-mcp Docker container is running:
```bash
docker ps --filter "ancestor=ghcr.io/czlonkowski/n8n-mcp:latest"
```

If no container is running, the MCP will start one automatically on first use.

## 5. Verify MCP Capabilities
Test each active MCP with a simple operation:

**N8N-MCP** (if connected):
- Test: List available n8n workflows or query node documentation
- Verify: Can read/write workflows at https://n8n.srv1236743.hstgr.cloud
- Docker: Container should be running (check with `docker ps`)

**Slack MCP** (if connected):
- Test: List channels in Practical Prompting workspace (T05TZ7D7J68)
- Verify: Can read and send messages

**Airtable MCP** (if connected):
- Test: List available bases
- Verify: Can read/write records

**Supabase MCP** (if connected):
- Test: Query database connection
- Verify: Can read/write to project agtmqtquctjygzxuapzu

## 6. Status Report
Provide a formatted status report:

```
[MCP STATUS REPORT]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Docker Desktop: [Running/Started/Failed]
   └─ Container: [container_name] ([status])
   └─ Image: ghcr.io/czlonkowski/n8n-mcp:latest

✅ N8N-MCP: [Connected/Not Configured/Failed]
   └─ Mode: Docker (stdio)
   └─ n8n Instance: https://n8n.srv1236743.hstgr.cloud
   └─ Health Check: [200 OK/Failed]
   └─ Test Result: [Success/Failed]

✅ Slack MCP: [Connected/Not Configured/Failed]
   └─ Server: @modelcontextprotocol/server-slack
   └─ Workspace: Practical Prompting (T05TZ7D7J68)
   └─ Test Result: [Success/Failed]

✅ Airtable MCP: [Connected/Not Configured/Failed]
   └─ Server: @felores/airtable-mcp-server
   └─ Test Result: [Success/Failed]

✅ Supabase MCP: [Connected/Not Configured/Failed]
   └─ Mode: Remote MCP
   └─ Project: agtmqtquctjygzxuapzu
   └─ Project URL: https://agtmqtquctjygzxuapzu.supabase.co
   └─ Test Result: [Success/Failed]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CONFIGURATION STATUS]
✅ Claude Desktop Config: [Configured/Not Found]
   └─ Location: ~/Library/Application Support/Claude/claude_desktop_config.json
   └─ MCPs: n8n-mcp, slack, airtable, supabase

✅ Cursor Config: [Configured/Not Found]
   └─ Location: ~/.cursor/mcp.json
   └─ MCPs: [list configured MCPs]

✅ Warp Agent (claude CLI): [Active/Not Found]
   └─ MCPs: n8n-mcp, slack, airtable, supabase

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[READY] All systems operational. MCPs have full access to:
   - N8N Workflows (via Docker container)
   - Slack Workspace
   - Airtable Bases
   - Supabase Database
```

If any issues are found, report them with specific fix commands.

---

## Usage Instructions

**For Claude Code (in Cursor/VSCode):**
1. Open Claude Code chat
2. Copy and paste this entire file
3. Let Claude execute the protocol
4. Follow any fix instructions if issues are found

**For Quick Check:**
Just paste this one-liner:
```
Run MCP health check: verify Docker is running, check all MCPs are connected (n8n-mcp, slack, airtable, supabase), test capabilities, and report status. If any MCP is not configured, add it via claude CLI.
```

---

## Expected Outcomes

### All Systems Operational
- Docker Desktop: Running ✅
- All 4 MCPs: Connected ✅
- All capability tests: Passed ✅
- Ready for n8n workflow management, Slack messaging, Airtable operations, and Supabase database access

### Issues Detected
Claude will automatically:
1. Start Docker if not running
2. Add missing MCPs via `claude mcp add` commands
3. Provide specific troubleshooting steps
4. Ask you to restart IDE if configuration changed

---

## Quick Reference

**MCP Configuration Location:** `~/.claude.json`

**Manual Check Commands:**
```bash
# Check Docker
docker info

# Check n8n-mcp Docker container
docker ps --filter "ancestor=ghcr.io/czlonkowski/n8n-mcp:latest"

# List MCPs
claude mcp list

# Test n8n connection
curl -s -o /dev/null -w "%{http_code}" https://n8n.srv1236743.hstgr.cloud/healthz

# Get MCP details
claude mcp get n8n-mcp
claude mcp get slack
claude mcp get airtable
claude mcp get supabase
```

**If Restart Required:**
- Quit Cursor/VSCode completely (Cmd+Q)
- Reopen and start new Claude Code conversation
- MCPs will initialize automatically

---

## Related Documentation

**Session Continuity:**
- `chat-recap-prompt.md` - Automatic prompt for maintaining session context across AI restarts
- `chat-recap-template.md` - Template showing ideal chat-recap.md structure

**Project Documentation:**
- `project-handoff-template.md` - Universal template for project handoff documentation
- `up-to-speed.md` - Comprehensive session boot protocol

**Usage:**
1. Use `chat-recap-prompt.md` in your IDE to auto-update `chat-recap.md` every 5 messages
2. Reference `chat-recap.md` when resuming work after IDE restarts
3. Use `project-handoff-template.md` for milestone project documentation

---

**Version:** 1.2  
**Last Updated:** 2026-01-18  
**Compatible With:** Claude Code (Cursor/VSCode), Claude Desktop, Warp Agent Mode
