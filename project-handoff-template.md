# Project Handoff: [Project Name]

**Last Updated:** [YYYY-MM-DD]  
**Status:** [Active Development | Operational | Maintenance | Archived]  
**Repository:** [GitHub URL]  
**Live Deployment:** [Production URL or N/A]

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technical Architecture](#technical-architecture)
3. [Core Features](#core-features)
4. [File Structure](#file-structure)
5. [Critical Fixes & Lessons Learned](#critical-fixes--lessons-learned)
6. [Configuration](#configuration)
7. [Deployment](#deployment)
8. [Development Workflow](#development-workflow)
9. [Known Issues & Limitations](#known-issues--limitations)
10. [Future Considerations](#future-considerations)
11. [Change Log](#change-log)

---

## Project Overview

### What It Is
[2-3 sentence description of what the project does and its primary purpose]

**Example:**
> A React/TypeScript single-page application that calculates ROI for law enforcement agencies considering evidence management software. It provides real-time calculations, AI-powered insights, and ready-to-use proposal materials.

### Target User
[Who uses this and what their role/needs are]

**Example:**
> Evidence room managers, police chiefs, and agency decision-makers evaluating evidence management software investments.

### Origin & Context
[How the project started, why it exists, what problem it solves]

**Example:**
> The project was started to replace manual ROI calculations done in spreadsheets. Sales team needed a tool that prospects could use self-service to understand cost savings.

---

## Technical Architecture

### Technology Stack

| Technology | Version | Purpose | Why This Version |
|------------|---------|---------|------------------|
| [Framework] | [X.Y.Z] | [Role] | [Rationale] |
| [Library] | [X.Y.Z] | [Role] | [Rationale] |

**Example:**
| Technology | Version | Purpose | Why This Version |
|------------|---------|---------|------------------|
| React | 18.3.1 | UI framework | Not 19.x due to Recharts compatibility |
| TypeScript | 5.6.3 | Type safety | Latest stable for React 18 |
| Vite | 5.4.11 | Build tool | Fast HMR for development |
| Tailwind CSS | 3.x (CDN) | Styling | CDN for simplicity, custom brand colors |

### Architecture Decisions

**Pattern:** [Architecture pattern used - MVC, microservices, monolith, etc.]  
**Why:** [Rationale for this choice]  
**Trade-offs:** [What we sacrificed to get what we needed]

**Example:**
- **Pattern:** Single-page React app with client-side state management (no backend)
- **Why:** Simplicity, low hosting cost, no sensitive data processing
- **Trade-offs:** Can't persist user data between sessions, limited offline capability

### Key Dependencies

**Critical Libraries:**
- [Library name]: [What it does, why it's critical, what breaks without it]

**Example:**
- `@google/generative-ai`: Powers all AI features (narrative generation, objection handling). Without it, app works but lacks intelligent features.

---

## Core Features

### Feature 1: [Feature Name]
**Purpose:** [What it does]  
**Implementation:** [Key files/components]  
**Status:** [Complete | In Progress | Planned]

**Example:**
### Feature 1: ROI Calculator
**Purpose:** Real-time calculation of cost savings and time redeployed based on agency inputs  
**Implementation:** `utils/roiLogic.ts` (calculation engine), `components/ResultsDashboard.tsx` (display)  
**Status:** Complete

### Feature 2: [Feature Name]
[Continue pattern...]

---

## File Structure

```
project-root/
├── src/
│   ├── components/         # React components
│   │   ├── [Component].tsx # [What it does]
│   ├── utils/             # Business logic
│   │   └── [utility].ts   # [What it does]
│   ├── types.ts           # TypeScript interfaces
│   ├── constants.ts       # Configuration values
│   └── App.tsx            # Root component
├── public/                # Static assets
├── docs/                  # Reference documents
├── .env.example           # Environment variable template
├── package.json           # Dependencies
├── vite.config.ts         # Build configuration
├── project-handoff.md     # This file
└── chat-recap.md          # Session-by-session development log
```

**Key Files:**
- `[filename]`: [Purpose, what breaks without it, when to modify]

---

## Critical Fixes & Lessons Learned

### Technical Lessons

#### Lesson 1: [Title of Lesson]
**Problem:** [What went wrong]  
**Root Cause:** [Why it happened]  
**Solution:** [How we fixed it]  
**Prevention:** [How to avoid in future]

**Example:**
#### Lesson 1: Component Re-Creation Causing Input Focus Loss
**Problem:** Text input fields lost focus on every keystroke  
**Root Cause:** Component was defined inside parent component, recreated on every render  
**Solution:** Moved component definition outside parent scope  
**Prevention:** Always define components at module level, not inside other components

### UX/Design Lessons

[Similar structure for UX-related learnings]

### Integration Lessons

[Similar structure for API/external service learnings]

---

## Configuration

### Environment Variables

**Required:**
| Variable | Purpose | Example | Where to Get |
|----------|---------|---------|--------------|
| `[VAR_NAME]` | [Purpose] | `[Example]` | [Source] |

**Example:**
| Variable | Purpose | Example | Where to Get |
|----------|---------|---------|--------------|
| `VITE_GEMINI_API_KEY` | Google Gemini API | `AIza...` | https://aistudio.google.com/app/apikey |

**Optional:**
| Variable | Purpose | Default |
|----------|---------|---------|
| `[VAR_NAME]` | [Purpose] | `[Default]` |

### Configuration Files

**[config-file.json]**
```json
{
  // Example configuration with inline comments
}
```

**Purpose:** [What this config controls]  
**Critical Settings:** [Which values must be correct]

---

## Deployment

### Platform: [Platform Name]

**Status:** [Ready | In Progress | Needs Setup]

#### Quick Deploy
```bash
# Step-by-step deployment commands
[command 1]
[command 2]
```

#### Build Settings
- **Build Command:** `[command]`
- **Publish Directory:** `[directory]`
- **Environment Variables:** [List required vars]

#### Deployment Triggers
- [What triggers automatic deployment]
- [Manual deployment process]

### Common Deployment Errors

#### Error: "[Error Message]"
**Cause:** [Why this happens]  
**Fix:** [How to resolve]

**Example:**
#### Error: "Repository not found"
**Cause:** Using HTTPS URL without proper authentication  
**Fix:** Switch to SSH: `git remote set-url origin git@github.com:org/repo.git`

---

## Development Workflow

### Local Development

```bash
# Setup
npm install
cp .env.example .env
# Edit .env with your API keys

# Development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Testing Strategy

**Unit Tests:** [Location and how to run]  
**Integration Tests:** [Location and how to run]  
**E2E Tests:** [Location and how to run]

### Code Quality

**Linting:** `[command]`  
**Type Checking:** `[command]`  
**Formatting:** `[command]`

---

## Known Issues & Limitations

### Current Limitations
1. **[Limitation Name]**: [Description, workaround if any]
2. **[Limitation Name]**: [Description, workaround if any]

**Example:**
1. **No Persistence**: Inputs reset on page refresh (no localStorage implementation)
2. **Single Agency**: Cannot compare multiple agencies side-by-side

### Not Yet Implemented
- [ ] [Feature or capability]
- [ ] [Feature or capability]

### Technical Debt
- [Item requiring refactoring/improvement]
- [Item requiring refactoring/improvement]

---

## Future Considerations

### Potential Enhancements
1. **[Enhancement Name]**
   - **What:** [Description]
   - **Why:** [Business/technical value]
   - **Effort:** [Estimate]
   - **Priority:** [High | Medium | Low]

**Example:**
1. **PDF Export**
   - **What:** Generate downloadable reports with all ROI data
   - **Why:** Prospects want to share analysis with stakeholders
   - **Effort:** 3-5 days
   - **Priority:** High

### Scalability Considerations
[What needs to change if usage grows 10x, 100x]

### Maintenance Notes
[Recurring maintenance tasks, dependency updates to watch, etc.]

---

## Change Log

### [Version] - [YYYY-MM-DD]
**Focus:** [High-level summary of this release]

**Added:**
- [New feature or capability]

**Changed:**
- [Modified behavior or refactoring]

**Fixed:**
- [Bug fixes]

**Technical:**
- [Dependency updates, config changes]

**Example:**

### v1.2.0 - 2026-01-15
**Focus:** Granular staffing flexibility and supply cost simplification

**Added:**
- Dynamic staffing table supporting custom roles

**Changed:**
- Replaced 8 fixed staffing fields with array-based system
- Simplified supply cost inputs to annual totals

**Fixed:**
- Chart label cutoff issues
- Input focus loss on keystrokes

**Technical:**
- Refactored `roiLogic.ts` for dynamic staffing iteration
- Updated Gemini model from 1.5-flash to 2.0-flash

---

## Related Documentation

**In This Repository:**
- `README.md` - Quick start guide
- `chat-recap.md` - Session-by-session development notes
- `docs/` - Reference materials

**External Resources:**
- [Link to external documentation]
- [Link to design files]
- [Link to API documentation]

---

## Contact & Support

**Project Owner:** [Name, Email]  
**Technical Lead:** [Name, Email]  
**Documentation:** [Link to wiki/docs]  
**Issue Tracker:** [GitHub Issues URL or similar]

---

**Handoff Version:** 1.0  
**Template Created:** 2026-01-18  
**For Use With:** Developer-to-developer project transfers, AI onboarding, team documentation

---

## Usage Instructions

### For New Developers
1. Read **Project Overview** and **Technical Architecture** first
2. Review **Critical Fixes & Lessons Learned** to avoid past mistakes
3. Check **chat-recap.md** for recent development context
4. Run local setup per **Development Workflow**

### For AI Assistants
1. Ingest this file at session start for strategic context
2. Reference **File Structure** for navigation
3. Check **Known Issues** before suggesting changes
4. Consult **chat-recap.md** for tactical/session-specific details

### When to Update This File
- ✅ After major architectural changes
- ✅ After completing significant features
- ✅ After discovering critical bugs/fixes
- ✅ After deployment configuration changes
- ❌ Don't update for minor code changes (use `chat-recap.md` instead)
