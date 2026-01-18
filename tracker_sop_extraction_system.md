# TRACKER PRODUCTS SOP EXTRACTION SYSTEM
**Version:** 1.0  
**Purpose:** Generate high-quality SOPs for Marketing Director transition  
**Compatible With:** Claude Code, Cursor, Claude Desktop  
**Last Updated:** January 15, 2026

---

## SYSTEM OVERVIEW

This file enables AI assistants to systematically extract and document Standard Operating Procedures (SOPs) from Tracker Products marketing operations. Drop this file into any project folder (N8N workflows, platform configurations, vendor relationships, etc.) and the AI will analyze the project, extract operational knowledge, and generate transition-ready documentation.

---

## PROJECT CONTEXT

### Company Background
- **Company:** Tracker Products (B2G SaaS - Evidence Management for Law Enforcement)
- **Primary Product:** SAFE (evidence tracking system)
- **Target Market:** Evidence Managers, Chiefs of Police, Sheriffs at agencies nationwide
- **Company Size:** 17 employees

### Transition Situation
**Current State:**
- Paul Chambers (Practical Prompting LLC) = Fractional CMO for 1 year
- Retainer: $2,500/week (20 hours), ends when new Marketing Director hired
- New Director: Expected hire ~February 1, 2026 (not yet hired)
- Transition Period: 1-2 weeks training overlap (Paul + Director co-pilot)
- Post-Handoff: Paul available for questions at $125/hour

**Critical Constraint:**
- Amy McCombie (Director of Operations) is budget-conscious
- Will likely end Paul's engagement once Director is trained
- All knowledge must be documented BEFORE handoff
- No second chances to capture institutional knowledge

### Key Stakeholders
- **Ben Townsend (CEO):** Final decision-maker, sensitive to AI buzzwords
- **Amy McCombie (Operations/Finance):** Controls billing, prefers audit-compliant docs
- **Nic Shafer (Sales Director):** Receives leads, depends on Sales Call Analyzer reports
- **New Marketing Director (TBD):** Must operate independently from Day 1

### Technology Ecosystem
| Platform | Purpose | Criticality |
|----------|---------|-------------|
| N8N | Automation (Sales Call Analyzer, lead routing) | CRITICAL - Pipeline breaks without it |
| Zoho CRM | Lead management, email sequences | CRITICAL - Lead flow depends on it |
| LinkedIn Campaign Manager | ABM campaigns (primary lead source) | CRITICAL - 10K+ impressions/cycle |
| ScoreApp | Quiz/scorecard hosting (Liability Scorecard) | HIGH - New lead channel launching Feb 1 |
| Tracker Nexus (Netlify) | Internal knowledge base (Next.js app) | HIGH - Central documentation hub |
| Gemini API | Powers Sales Call Analyzer | CRITICAL - Nic's coaching insights |
| Berelvant LLC (Agency) | White-label SEO/LinkedIn management | CRITICAL - $3,200/month vendor |

### Strategic Priorities
**What's Working (Don't Break):**
- LinkedIn ABM campaigns (primary lead source)
- Sales Call Analyzer (Nic's weekly coaching reports)
- Proof-point driven content (8,500+ Evidence Manager reach)

**Active Projects:**
- Liability Scorecard (launching Jan 31) - automated lead qualification
- Post-Scorecard Email Sequence (4-email nurture)
- Forest Park Case Study (95% → 30% capacity story)

---

## SOP QUALITY STANDARDS

### Stranger Test
**Critical Rule:** Could someone with ZERO context understand and execute this procedure?

Good SOP:
```
Step 3: Open N8N dashboard at https://n8n.tracker.practicalprompting.app
Click "Sales Call Analyzer" workflow
Check "Last Execution" status - should show green checkmark within last 24 hours
```

Bad SOP:
```
Step 3: Check the automation
```

### Required SOP Components

**1. PURPOSE SECTION**
- What does this accomplish?
- Why does it exist?
- What breaks if this isn't done?

**2. PREREQUISITES**
- Required access/credentials
- Knowledge needed
- Tools/platforms required
- Dependencies on other systems

**3. PROCESS STEPS**
- Numbered, sequential steps
- Specific URLs, button names, field labels
- Screenshots/diagrams where helpful
- Estimated time per step

**4. DECISION POINTS**
- Where judgment is required
- "If X, then Y" scenarios
- When to escalate
- Edge cases and exceptions

**5. TROUBLESHOOTING**
- Common error messages and fixes
- "It's not working" diagnostic tree
- Emergency contacts
- Workarounds for known issues

**6. SUCCESS CRITERIA**
- How do you know it worked?
- What should you see/receive?
- Verification checklist

**7. FREQUENCY & TIMING**
- Daily? Weekly? Monthly? Ad-hoc?
- Best time to execute (if relevant)
- Dependencies on other tasks

**8. RELATED RESOURCES**
- Links to other SOPs
- Vendor documentation
- Training videos (Loom/Guidde)
- Tracker Nexus knowledge base articles

---

## SOP EXTRACTION METHODOLOGY

### Phase 1: Discovery (Ask These Questions)

When analyzing a project, systematically extract:

**System Understanding:**
1. What is the primary purpose of this system/process?
2. What would break if this stopped working?
3. Who depends on the output?
4. How often does this run/need attention?

**Current State:**
5. What files/folders contain the core logic?
6. What are the key configuration points?
7. Are there hardcoded values that might need updating?
8. What external services does this connect to?

**Failure Modes:**
9. What are the most common errors?
10. How do you know when something is broken?
11. What's the emergency fix procedure?
12. Who gets alerted when failures occur?

**Operational Knowledge:**
13. What manual interventions are sometimes needed?
14. What "everybody just knows" information isn't documented?
15. What workarounds exist for known limitations?
16. What gotchas should someone avoid?

**Credentials & Access:**
17. What login credentials are needed?
18. Where are API keys/secrets stored?
19. What permissions are required?
20. How do you regenerate credentials if needed?

### Phase 2: Structure Extraction

Based on project type, identify:

**For N8N Automations:**
- Workflow trigger (webhook, schedule, manual)
- Node sequence and logic flow
- External API calls and credentials
- Error handling and retry logic
- Output destination (where does data go?)
- Monitoring and alerting setup

**For Platform SOPs (Zoho, ScoreApp, LinkedIn):**
- Login URL and credentials location
- Common tasks and navigation paths
- Configuration points that might need adjustment
- Integration points with other systems
- Reporting/analytics location
- Troubleshooting common issues

**For Vendor Relationships (Berelvant, NLC):**
- Primary contacts and communication channels
- Scope of work and deliverables
- Billing cycle and approval process
- Request/feedback protocols
- Escalation procedures
- Monthly review/reporting cadence

**For Strategic Context:**
- Historical decisions and rationale
- What was tried and failed (lessons learned)
- What's working well (protect this)
- Future opportunities not yet pursued
- Known issues and current workarounds

### Phase 3: Documentation Generation

Create SOP using this template:

```markdown
# SOP: [Process/System Name]

**Version:** 1.0  
**Last Updated:** [Date]  
**Owner:** Paul Chambers → [New Marketing Director]  
**Criticality:** [CRITICAL / IMPORTANT / NICE-TO-HAVE]  
**Frequency:** [Daily / Weekly / Monthly / Ad-hoc]  
**Estimated Time:** [X minutes/hours]

---

## Purpose

[2-3 sentences: What this accomplishes and why it matters]

**What Breaks If This Isn't Done:**
[Specific consequences - be direct]

---

## Prerequisites

**Access Required:**
- [ ] Platform login: [URL]
- [ ] Credentials location: [Where stored]
- [ ] Permissions needed: [Specific role/access level]

**Knowledge Required:**
- [ ] Understanding of [specific concept]
- [ ] Familiarity with [related system]

**Tools Needed:**
- [ ] [Tool name] - [Purpose]

---

## Process Steps

### Step 1: [Action Name]
**Time:** ~[X] minutes

[Detailed instructions with specific clicks, URLs, button names]

**What You Should See:**
[Expected result/confirmation]

---

### Step 2: [Next Action]
**Time:** ~[X] minutes

[Continue pattern...]

---

## Decision Points

### Decision Point 1: [Scenario]
**If [condition]:**
- Action: [What to do]
- Rationale: [Why]

**If [alternate condition]:**
- Action: [Different path]
- Rationale: [Why]

---

## Troubleshooting

### Issue: [Common Problem]
**Symptoms:** [How you know this is the issue]  
**Cause:** [Why this happens]  
**Fix:** [Step-by-step resolution]  
**Prevention:** [How to avoid in future]

---

## Success Criteria

After completing this process, verify:
- [ ] [Specific outcome 1]
- [ ] [Specific outcome 2]
- [ ] [Confirmation you should see]

---

## Emergency Contacts

**If This Breaks:**
1. **First Contact:** [Name] - [Role] - [Contact method]
2. **Escalation:** [Name] - [Role] - [Contact method]
3. **Vendor Support:** [If applicable]

---

## Related SOPs
- [Link to related SOP 1]
- [Link to related SOP 2]

---

## Training Resources
- **Loom Video:** [URL or "To be recorded"]
- **Tracker Nexus Article:** [URL or "To be created"]
- **Vendor Documentation:** [URL if applicable]

---

## Revision History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | Paul Chambers | Initial documentation |

---

## Notes for New Marketing Director

[Paul's insider knowledge that doesn't fit elsewhere - tips, context, history]
```

---

## USAGE INSTRUCTIONS BY ENVIRONMENT

### Using in Claude Code (Terminal-Based AI Assistant)

**Setup:**
1. Add this file to project root: `SOP_EXTRACTION_SYSTEM.md`
2. Navigate to project directory in terminal

**Invocation:**
```bash
# Start Claude Code in your project directory
claude code

# Then in Claude Code chat:
"I need to extract an SOP from this project. Please read the SOP_EXTRACTION_SYSTEM.md file, then analyze all files in this directory and generate a complete SOP following the template provided."
```

**What Claude Code Will Do:**
- Read this system file for context
- Scan project files and folders
- Extract code logic, configurations, API calls
- Identify dependencies and integrations
- Generate SOP with actual file paths, function names, specific implementation details

**Best For:**
- N8N workflow documentation (code-based automations)
- Custom scripts and tools
- API integrations
- Technical system documentation

---

### Using in Cursor (IDE AI Assistant)

**Setup:**
1. Add this file to project root: `SOP_EXTRACTION_SYSTEM.md`
2. Open project in Cursor

**Invocation:**
Method 1 - Chat Panel:
```
@SOP_EXTRACTION_SYSTEM.md Please analyze this project and generate an SOP for [specific system/workflow]. Include all relevant code references and configuration details.
```

Method 2 - Composer (Multi-file context):
```
Cmd+I (Mac) or Ctrl+I (Windows)

"Using the SOP_EXTRACTION_SYSTEM.md as a guide, create a comprehensive SOP for [system name]. Include references to all relevant files in this project."
```

**What Cursor Will Do:**
- Read system file and entire codebase
- Identify key files and functions
- Extract configuration variables
- Document code flow and logic
- Generate SOP with inline code snippets and file references

**Best For:**
- Complex codebases with multiple files
- Web applications (Tracker Nexus documentation)
- Platform integrations with custom code
- Systems requiring detailed technical understanding

---

### Using in Claude Desktop (Web Interface)

**Setup:**
1. Create a new chat or use existing Tracker project
2. Upload this file as document

**Invocation:**
```
I've uploaded the SOP_EXTRACTION_SYSTEM.md file. 

I need to document [specific process/system]. Here's the context:
- System: [Name]
- Purpose: [What it does]
- Platform: [Where it lives - N8N, Zoho, etc.]
- Current access: [How to access it]

Please generate a complete SOP following the template in the system file.
```

**Interview Approach for Non-Code SOPs:**
Claude will ask discovery questions like:
- "Walk me through this process step-by-step"
- "What happens when X goes wrong?"
- "Who do you contact if this breaks?"
- "What manual workarounds exist?"

Answer these questions, and Claude will convert your knowledge into structured SOP format.

**Best For:**
- Platform SOPs (Zoho, ScoreApp, LinkedIn - UI-based systems)
- Vendor relationship protocols (Berelvant, NLC)
- Strategic context documentation
- Process documentation (no code involved)

---

## SOP TYPES & SPECIFIC GUIDANCE

### Type 1: N8N Automation SOP

**Critical Elements:**
- Workflow URL (https://n8n.tracker.practicalprompting.app/workflow/[ID])
- Trigger description (webhook, schedule, manual)
- Node-by-node logic explanation
- API credentials location (Gemini API key, Zoho tokens, etc.)
- Error notification setup (who gets alerts?)
- Manual override procedures
- Testing protocol (how to verify it's working)

**Common Issues to Document:**
- API rate limits and handling
- Webhook failures and regeneration
- Credential expiration and renewal
- Data format mismatches
- Downstream system failures (what to do when Zoho is down)

**Example Section:**
```markdown
## Monitoring Workflow Health

**Daily Check (2 minutes):**
1. Open N8N dashboard: https://n8n.tracker.practicalprompting.app
2. Navigate to "Sales Call Analyzer" workflow
3. Check "Last Execution" timestamp - should be within last 24 hours
4. Verify execution status: Green checkmark = success, Red X = failure
5. If failure, click execution to see error details

**Weekly Check (5 minutes):**
1. Review "Executions" history tab
2. Look for patterns: Are same errors recurring?
3. Check Gemini API usage at https://aistudio.google.com/app/apikey
4. Verify API calls haven't exceeded 90% of quota
```

---

### Type 2: Platform Administration SOP

**Critical Elements:**
- Login URL and credential storage location
- Primary navigation paths for common tasks
- Configuration points that might need adjustment
- Integration settings with other systems
- Where to find reports/analytics
- Export procedures (data backup)
- User management (if applicable)

**Common Tasks to Document:**
- How to add/edit content
- How to download leads or data
- How to troubleshoot integration breaks
- How to interpret dashboard metrics
- How to adjust settings safely

**Example Section:**
```markdown
## ScoreApp: Downloading New Leads

**Frequency:** Daily (check for new completions)

**Steps:**
1. Login at https://scoreapp.com
   - Credentials in Master Reference Sheet Tab 1
2. Click "Liability Scorecard" from dashboard
3. Navigate to "Results" tab
4. Look for new completions (highlighted in blue)
5. For each new completion:
   - Click "View Details"
   - Note prospect name, agency, score tier (Critical/Vulnerable/Optimized)
   - Export as CSV: Results > Export > "Last 7 Days" > Download
6. Import CSV to Zoho CRM:
   - Zoho > Leads > Import > Select file
   - Map fields: Name→Name, Email→Email, Agency→Company
   - Assign to: Nic Shafer's team rotation

**What You Should See:**
- New leads appear in Zoho CRM within 5 minutes
- Lead status automatically set to "Scorecard - Needs Qualification"
- First email in nurture sequence triggers within 1 hour
```

---

### Type 3: Vendor Relationship SOP

**Critical Elements:**
- Primary contact information
- Communication protocols (email, Slack, scheduled calls?)
- Scope of work and deliverables
- How to request work or changes
- How to provide feedback
- Billing cycle and invoice approval process
- Escalation procedures
- Monthly review cadence

**White-Label Specificity (Berelvant):**
- Document that vendor does NOT contact Tracker directly
- All communication flows through Paul → Berelvant → output → Paul → Tracker
- White-label report delivery process
- How to add context before forwarding to Tracker leadership

**Example Section:**
```markdown
## Berelvant LLC: Monthly Workflow

**Primary Contact:** Renzo Proano (renzo@berelvant.com)

**Communication Protocol:**
- **Email:** Primary method for non-urgent requests
- **Slack:** Used for quick clarifications (if channel exists)
- **Monthly Call:** First Tuesday of month, 2pm ET
- **CRITICAL RULE:** Berelvant NEVER contacts Tracker directly without Paul's permission

**Monthly Deliverables (Received by 5th of month):**
1. LinkedIn Campaign Performance Report (white-labeled)
2. SEO monitoring summary
3. Website analytics overview
4. Recommended optimizations

**Your Process:**
1. Receive white-labeled reports from Renzo
2. Review for accuracy and relevance
3. Add Tracker-specific context:
   - How metrics tie to sales pipeline
   - Strategic rationale for decisions
   - Recommendations priority ranking
4. Forward contextualized report to Ben/Amy by 8th of month

**How to Request Work:**
1. Email Renzo with specific request
2. Include context: Why this is needed, deadline, success criteria
3. CC: paul@practicalprompting.com (for tracking)
4. Confirm receipt within 24 hours
5. Renzo provides timeline estimate
6. Work delivered as white-labeled output

**Escalation:**
- If deliverables late: Email Renzo, CC Paul
- If quality issues: Slack message for quick fix, email for documentation
- If scope concerns: Schedule call to discuss (don't resolve via email)
```

---

### Type 4: Strategic Context SOP

**Critical Elements:**
- Historical context (why things are the way they are)
- What's working well (protect these systems)
- What failed and why (lessons learned)
- Known issues and current workarounds
- Future opportunities not yet pursued
- Political/relationship context

**Tone:** Less procedural, more narrative. This is institutional knowledge.

**Example Section:**
```markdown
## What's Working Well - DON'T BREAK THIS

### LinkedIn ABM Campaigns (PROTECT)
**Why This Matters:**
- PRIMARY lead source (12,400 impressions last cycle)
- Targets 500+ Evidence Managers monthly
- Feeds qualified prospects to Nic's SDRs
- ROI: $5K-7K/month spend → 10-15 qualified appointments

**What Makes It Work:**
1. Hyper-targeted audience (Evidence Manager title + agency size filters)
2. Proof-point driven creative (Forest Park 95%→30%, Omaha 400K items)
3. Berelvant manages daily optimization (bid adjustments, creative refresh)
4. Nic's SDRs contact leads within 24 hours of engagement

**RED FLAGS - If You See These, STOP:**
- Audience size drops below 200 (targeting too narrow)
- Cost-per-click exceeds $15 (bid too high)
- Impressions under 8K per 2-week cycle (reach declining)
- Leads not routing to Zoho automatically (integration broken)

**What NOT To Do:**
- ❌ Don't pause campaigns to "save money" - pipeline dies
- ❌ Don't change targeting drastically - takes 2-3 weeks to re-optimize
- ❌ Don't "improve" creative without testing - current creative is proven
- ❌ Don't shift budget to experimental channels - this is the workhorse

**Context:** We tried webinars (2023) and industry podcasts (2024). Both failed to generate qualified pipeline. LinkedIn ABM is the only digital channel that consistently delivers. Protect it.

---

## What Failed and Why - DON'T REPEAT THIS

### Failed Experiment 1: Webinar Series (Q2 2023)
**What We Did:**
- Monthly webinars on evidence management best practices
- Promoted via email and social
- Average attendance: 15-20 people per webinar

**Why It Failed:**
- Evidence Managers don't have time for hour-long sessions
- Too educational, not enough solution focus
- Recording views were minimal (5-10 views total)
- Zero pipeline generation

**Lesson Learned:** Target audience prefers asynchronous, on-demand content (case studies, short videos) over live events.

**Don't Try This Again Unless:** You have a co-marketing partner who brings large audience and shares lead costs.

---

### Failed Experiment 2: Industry Podcast Sponsorship (Q3 2024)
**What We Did:**
- Sponsored 6 episodes of law enforcement podcast
- $3,000 total spend
- 30-second ad reads + link in show notes

**Why It Failed:**
- Attribution impossible - no way to track if listeners converted
- Audience too broad (patrol officers, not Evidence Managers)
- Zero inquiries mentioning podcast
- No lift in website traffic during campaign

**Lesson Learned:** Podcast sponsorship requires longer commitment (12+ months) to build brand recognition. Too expensive for test phase.

**Don't Try This Again Unless:** You have budget for 12-month commitment AND can get host-read testimonial (more credible than ad read).
```

---

## OUTPUT SPECIFICATIONS

### File Naming Convention
```
sop_[system]_[platform]_[date].md

Examples:
- sop_n8n_sales_call_analyzer_20260115.md
- sop_zoho_lead_management_20260115.md
- sop_berelvant_vendor_protocol_20260115.md
- sop_strategic_context_what_works_20260115.md
```

### Storage Locations

**Final SOPs Go To:**
1. **Tracker Nexus** (Primary): `/knowledge-base/sops/[category]/`
   - Categories: automations, platforms, vendors, strategic-context
2. **Master Reference Sheet** (Secondary): Link to Tracker Nexus location in relevant tabs
3. **Project Folder** (Backup): Keep markdown file in project root for version control

**Loom Videos Go To:**
1. **Loom Library:** Organized by category
2. **Linked From:** Tracker Nexus SOP articles (embedded)
3. **Listed In:** Master Reference Sheet Tab 3 (Monthly Recurring Tasks)

---

## QUALITY CHECKLIST

Before considering an SOP complete, verify:

- [ ] **Stranger Test:** Could someone with zero context follow this?
- [ ] **URLs Included:** All login pages, dashboard links specified
- [ ] **Credentials Located:** Where passwords/API keys are stored
- [ ] **Screenshots/Diagrams:** Added where UI navigation is complex
- [ ] **Error Scenarios:** Common failures documented with fixes
- [ ] **Success Criteria:** Clear "how do I know it worked?" section
- [ ] **Emergency Contacts:** Who to call when things break
- [ ] **Timing Specified:** How long this takes, when to do it
- [ ] **Dependencies Noted:** What must happen first, what this enables
- [ ] **Loom Video Planned:** Script prepared or video recorded
- [ ] **Tracker Nexus Location:** Where this will live in knowledge base
- [ ] **Ben-Safe Language:** No AI buzzwords, no prompt scaffolding

**Final Test:**
Print the SOP. Hand it to someone unfamiliar with the system. Can they execute it without asking you questions? If no, revise.

---

## SPECIAL CONSIDERATIONS FOR TRACKER

### Ben's AI Sensitivity
**CRITICAL:** SOPs that Ben will see must avoid:
- AI buzzwords: "agentic," "prompt engineering," "LLM," "Claude," "ChatGPT"
- Implementation details: "I used Claude to generate this"
- Prompt scaffolding: "Here's the prompt I used"

**Good phrasing:** "Automated analysis system processes call recordings"  
**Bad phrasing:** "AI agent uses LLM to analyze transcripts via prompt engineering"

If SOP is for internal use only (Director won't show Ben), technical detail is fine.

### Audit-Compliant Documentation (Amy)
SOPs must support audit trail for billing:
- Time estimates for each task
- Frequency clearly stated
- Dependencies documented
- Enables completion reports to show work done

### Sales Enablement Focus (Nic)
SOPs that affect Nic's workflow must emphasize:
- Lead quality and qualification criteria
- Timing (when do leads hit his pipeline?)
- What information he receives (agency name, pain point, score)
- How to escalate if leads aren't routing properly

---

## ONGOING MAINTENANCE

**After Handoff:**
- New Director updates SOPs as processes evolve
- Version history tracks changes
- Paul available at $125/hour for questions about undocumented edge cases
- Loom videos can be re-recorded if major process changes occur

**Review Cadence:**
- Monthly: Quick scan of SOPs - still accurate?
- Quarterly: Deeper review - what's changed in platforms/systems?
- Annually: Full audit - retire outdated SOPs, identify gaps

---

## ACTIVATION PROTOCOL

When you (AI assistant) encounter this file in a project, follow this protocol:

1. **Read this entire file first** to understand context and standards
2. **Scan the project directory** to understand what you're documenting
3. **Ask clarifying questions** using the Discovery phase questions
4. **Extract tacit knowledge** - what's not written but "everybody knows"
5. **Generate SOP** using the provided template
6. **Apply quality checklist** before delivering final output
7. **Specify next steps** - Loom video script, Tracker Nexus location, etc.

**Your Goal:** Create documentation so complete that if Paul disappeared tomorrow, the new Marketing Director could maintain operations without interruption.

---

## CONTACT FOR QUESTIONS

**During Transition Period:**
- Paul Chambers: paul@practicalprompting.com
- Available for SOP clarification questions
- Billable at $125/hour post-handoff

**After Handoff:**
- New Marketing Director inherits SOP maintenance
- Can contact Paul for undocumented edge cases
- Should update SOPs in Tracker Nexus as processes evolve

---

**END OF SOP EXTRACTION SYSTEM**

Drop this file into any project folder and invoke your AI assistant to generate comprehensive, transition-ready documentation following Tracker's quality standards.
