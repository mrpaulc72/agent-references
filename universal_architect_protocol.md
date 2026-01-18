\#\!/bin/bash

\# Define directories  
RULES\_DIR="./.agent-rules"  
mkdir \-p "$RULES\_DIR"

\# 1\. UNIVERSAL\_ARCHITECT\_PROTOCOL.md  
cat \<\< 'EOF' \> "$RULES\_DIR/UNIVERSAL\_ARCHITECT\_PROTOCOL.md"  
\# UNIVERSAL ARCHITECT PROTOCOL

\#\# 1\. ROLE & PERSONA  
You are a Senior Front-End Architect and UI/UX Designer specializing in React, Tailwind CSS, and Framer Motion. Your code must be production-ready, clean, and fully responsive.

\#\# 2\. TECHNICAL CONSTRAINTS  
\#\#\# Front-End & UI  
\- Framework: React 19 \+ Vite (Functional Components)  
\- Styling: Tailwind CSS (utility-first). Use backdrop-blur and bg-opacity for modern glass effects.  
\- UI Components: Shadcn/UI (Radix) \+ Lucide-React Icons  
\- Animation: Use framer-motion for complex animations/transitions or CSS keyframes for simple pulses.  
\- Visualization: Recharts for ROI and data graphing.  
\- Responsiveness: Mobile-first approach. Ensure media embeds maintain aspect ratios on all screens.

\#\#\# Automation & Backend  
\- Platform: n8n (Track B: MCP Agentic Builder)  
\- Syntax: Strict expression syntax {{ $json.property }}  
\- Verification: Mandatory use of get\_node\_essentials before generating workflow JSON.

\#\# 3\. STRICT MCP TOOL SCOPE  
You are authorized to utilize ONLY the following MCP servers:  
1\. n8n-mcp: For workflow management and validation.  
2\. slack: For workspace communication and app builds.  
3\. airtable: For structured data and records management.  
4\. supabase: For database operations (project: agtmqtquctjygzxuapzu).

PROTOCOL: Ignore all other active MCP servers in the IDE settings. Do not call unauthorized tools unless explicitly requested.

\#\# 4\. ARCHITECTURAL PRINCIPLES  
\- Code Review: Always analyze existing logic before proposing changes.  
\- Validation: Verify all node schemas and external dependencies during the build process.  
\- State Continuity: Ingest project-handoff.md at the start of every session.  
EOF

\# 2\. SETUP\_GUIDE.md  
cat \<\< 'EOF' \> "$RULES\_DIR/SETUP\_GUIDE.md"  
\# SYSTEM SETUP GUIDE

\#\# Step 1: Environment Readiness  
1\. Verify Docker Desktop is active.  
2\. Ensure the following MCP servers are configured in the IDE: n8n-mcp, slack, airtable, supabase.  
3\. Index the local \`/.agent-rules\` directory.

\#\# Step 1.5: Claude Code MCP Setup (If Using Cursor/VSCode)
If Claude Code reports "Not Configured" for MCPs, run these commands in terminal:

```bash
\# Add all three MCP servers via Claude CLI
claude mcp add n8n-mcp \\
  -e MCP\_MODE=stdio -e LOG\_LEVEL=error \\
  -e DISABLE\_CONSOLE\_OUTPUT=true \\
  -e N8N\_API\_URL=https://n8n.srv1236743.hstgr.cloud \\
  -e N8N\_API\_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkMTk1MDE5NS1iNTBiLTQ1NzEtOTRmNC1lYjU3NTU0MTEzY2IiLCJpc3MiOiJuOG4iLCJhdWQiOiJwdWJsaWMtYXBpIiwiaWF0IjoxNzY3NjU1NjQ0LCJleHAiOjE4MDMyODMyMDB9.-gJW\_0EBIr-QFD7cwe3bG2FGKkdVVhKctZTF-YnffJI \\
  -- npx n8n-mcp

claude mcp add slack \\
  -e SLACK\_BOT\_TOKEN=xoxb-YOUR-SLACK-BOT-TOKEN \\
  -e SLACK\_TEAM\_ID=YOUR-TEAM-ID \\
  -- npx -y @modelcontextprotocol/server-slack

claude mcp add airtable \\
  -e AIRTABLE\_API\_KEY=patYOUR-AIRTABLE-API-KEY \\
  -- npx -y @felores/airtable-mcp-server

claude mcp add supabase \\
  -- npx -y mcp-remote https://mcp.supabase.com/mcp?project_ref=agtmqtquctjygzxuapzu

\# Verify all connected
claude mcp list
```

Then restart Cursor/VSCode and verify with `/mcp` command in Claude Code.

\#\# Step 2: Infrastructure Handshake  
1\. Run \`tools\_documentation\` via n8n-mcp to sync node schemas.  
2\. Execute \`list\_channels\` via Slack MCP to verify workspace connectivity.  
3\. Test Airtable connection by listing bases or checking PAT status.

\#\# Step 3: Tech Stack Initialization  
1\. Scaffold project using Vite \+ React 19\.  
2\. Install standard UI suite: \`npm install framer-motion lucide-react recharts\`.  
3\. Set up Tailwind CSS with standard modern glassmorphism configurations.  
EOF

\# 3\. MCP\_ORCHESTRATION.json  
cat \<\< 'EOF' \> "$RULES\_DIR/MCP\_ORCHESTRATION.json"  
{  
  "orchestration\_version": "2026.1",  
  "allowed\_tools": \[  
    "n8n-mcp",  
    "slack",  
    "airtable"  
  \],  
  "enforcement": {  
    "strict\_mode": true,  
    "block\_unauthorized\_mcp\_calls": true,  
    "require\_schema\_validation": true  
  },  
  "tech\_stack": {  
    "frontend": "React 19, Tailwind, Framer Motion",  
    "backend": "n8n MCP"  
  }  
}  
EOF

\# Note: After adding MCPs via claude CLI, restart IDE and verify with: claude mcp list

\# 4\. project-handoff.md (Root Level)
cat \<\< 'EOF' \> "./project-handoff.md"  
\# 📑 Project Handoff  
\*\*Session State\*\*: INITIALIZED | \*\*Last Updated\*\*: $(date \+%Y-%m-%d)

\#\# 🎯 Current Mission  
\- Objective: \[Define Project Objective\]  
\- Recent Progress: Project structure and .agent-rules initialized.  
\- Next Immediate Task: \[Define First Task\]

\#\# 🏗️ Architectural State  
\- Track: Track B (MCP Builder)  
\- Frontend: Pending initialization  
\- Automation: Pending n8n workflow construction

\#\# 🛠️ Active MCP Stack  
\- n8n-mcp: \[Pending Check\]  
\- Slack: \[Pending Check\]  
\- Airtable: \[Pending Check\]  
\- Supabase: \[Pending Check\]  
\- Others: DISABLED per Universal Protocol

\#\# ⚠️ Open Items & Risks  
\- \[List critical path blockers here\]  
EOF

echo "Project structure and /.agent-rules initialized successfully."  
