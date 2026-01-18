# Chat Recap Template

**This file shows the ideal structure for `chat-recap.md` in your projects.**

Copy this template to your project root as `chat-recap.md` and AI assistants will append session entries automatically.

---

# Chat Recap: [Project Name]

**Purpose:** Cumulative session log for seamless AI context restoration after restarts.  
**Related:** See `project-handoff.md` for architecture, deployment, and strategic context.  
**Last Updated:** [Auto-updated by AI]

---

## Session Entry: [YYYY-MM-DD HH:MM]

**Environment:**
- **IDE:** Cursor / Claude Code / Warp / etc.
- **Working Directory:** `/path/to/project`
- **Git Branch:** `feature/user-auth` (if applicable)
- **Last Commit:** `abc123f - Added login validation` (if applicable)

---

### 1. Active Goal
[One sentence describing what we're implementing RIGHT NOW]

**Example:**
> Implementing JWT-based authentication middleware for Express API endpoints.

---

### 2. Why It Matters
[Business/technical justification in 1-2 sentences]

**Example:**
> Current session management is stateless, causing security vulnerabilities. JWT tokens enable secure, scalable authentication across microservices without shared state.

---

### 3. Architectural Decisions

**Pattern Chosen:** [What approach we're using]  
**Why:** [Rationale]  
**Alternatives Rejected:** [What we didn't do and why]  
**Constraints:** [Technical or business limitations]

**Example:**
- **Pattern Chosen:** JWT stored in httpOnly cookies (not localStorage)
- **Why:** Protects against XSS attacks; refresh tokens in separate httpOnly cookie
- **Alternatives Rejected:** 
  - localStorage tokens: Vulnerable to XSS
  - Session-based auth: Doesn't scale across microservices
- **Constraints:** Must work with existing Express middleware; can't introduce Redis dependency yet

---

### 4. Code State

#### Files Modified
- `src/middleware/auth.ts` (NEW) - Lines 1-87
- `src/routes/api.ts` (MODIFIED) - Added auth middleware to lines 23, 45, 67
- `src/utils/jwt.ts` (NEW) - Lines 1-52
- `src/types/user.ts` (MODIFIED) - Added `AuthenticatedRequest` interface at line 34

#### What Works
- ✅ JWT generation and signing with RS256
- ✅ Token verification middleware correctly decodes claims
- ✅ Protected routes now return 401 for missing/invalid tokens

#### What Doesn't Work Yet
- ❌ Token refresh flow incomplete (refresh token validation pending)
- ❌ Error handling for expired tokens needs refinement
- ❌ Unit tests failing: `auth.test.ts` line 67 - mock clock issue

#### Partially Implemented
- ⚠️ Logout endpoint exists but doesn't invalidate refresh tokens yet
- ⚠️ Role-based authorization middleware sketched but not integrated

---

### 5. Immediate Next Step

**EXACT ACTION:** Add refresh token validation logic to `src/middleware/auth.ts` at line 88.

**Specifics:**
```typescript
// After line 87 in src/middleware/auth.ts
export const refreshTokenMiddleware = async (req: Request, res: Response, next: NextFunction) => {
  const refreshToken = req.cookies.refreshToken;
  if (!refreshToken) {
    return res.status(401).json({ error: 'Refresh token missing' });
  }
  
  try {
    const decoded = verifyToken(refreshToken, process.env.REFRESH_TOKEN_SECRET);
    // TODO: Check token against blacklist/database
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(403).json({ error: 'Invalid refresh token' });
  }
};
```

---

### 6. Nuances/Gotchas

#### Bugs Encountered
1. **Issue:** JWT verification threw "invalid signature" errors
   - **Cause:** Mixed up public/private key in `.env` (had them swapped)
   - **Fix:** Corrected `JWT_PUBLIC_KEY` and `JWT_PRIVATE_KEY` in `.env.example`
   - **Line:** `src/utils/jwt.ts:34`

2. **Issue:** Unit tests failing with "ReferenceError: Date is not defined"
   - **Cause:** `jest.useFakeTimers()` breaks JWT `exp` claim validation
   - **Workaround:** Using `jest.setSystemTime()` instead
   - **File:** `src/__tests__/auth.test.ts:12`

#### Edge Cases Discovered
- **Scenario:** User logs in twice from different devices
  - **Current Behavior:** Both sessions valid (multiple refresh tokens)
  - **Consideration:** May need token family/rotation strategy for security
  - **Decision:** Deferred to Phase 2 (noted in `project-handoff.md`)

#### Environment-Specific Issues
- **Local Dev:** JWT secrets in `.env` work fine
- **Staging:** Need to use AWS Secrets Manager (not implemented yet)
- **Blocker:** Deployment will fail without secret rotation strategy

#### Non-Obvious Dependencies
- **Critical:** `jsonwebtoken` library must be v9.0.0+ (v8.x has CVE-2022-23529)
- **Note:** Cookie parser middleware must be registered BEFORE auth middleware
- **Order Matters:** In `src/app.ts`, `app.use(cookieParser())` must precede `app.use('/api', authMiddleware)`

---

### 7. Context for AI Resume

#### Key Variables/State
- `JWT_PRIVATE_KEY`: RS256 private key (environment variable, not committed)
- `JWT_PUBLIC_KEY`: RS256 public key (environment variable)
- `ACCESS_TOKEN_EXPIRY`: 15 minutes
- `REFRESH_TOKEN_EXPIRY`: 7 days

#### Open Questions
1. Should we implement token blacklisting now or later? (Pending product team input)
2. Do we need role-based access control in this sprint? (Waiting on requirements clarification)
3. Should refresh token rotation be automatic or manual? (Security team reviewing)

#### Decisions Pending
- [ ] Finalize error response format (standardize across all auth endpoints)
- [ ] Confirm cookie `sameSite` attribute setting (`strict` vs `lax`)
- [ ] Decide on token refresh window (should we allow "graceful" expiry buffer?)

#### Related Files That Might Need Changes Next
- `src/routes/auth.ts` - Will need `/refresh` endpoint
- `src/models/User.ts` - May need `refreshTokens: string[]` field for tracking
- `src/__tests__/integration/auth.test.ts` - E2E tests for full auth flow
- `docs/API.md` - Authentication section needs updating with new endpoints

---

## Session Entry: [YYYY-MM-DD HH:MM]

[Next session entry appended here...]

---

## Session Entry: [YYYY-MM-DD HH:MM]

[And so on, cumulative entries...]

---

# Usage Notes

## For AI Assistants
- **When resuming:** Read ALL entries in reverse chronological order (newest first) to understand current state
- **When updating:** Append new entry at top (after header), don't overwrite old entries
- **Cross-reference:** If architectural questions arise, check `project-handoff.md` Section 2 (Technical Architecture)

## For Human Developers
- **Quick scan:** Read the most recent 2-3 entries to catch up
- **Debugging:** Search for specific bugs/gotchas mentioned in past entries
- **Onboarding:** Skim entries to understand "why things are the way they are"

## When to Archive
- When `chat-recap.md` exceeds 5000 lines, move entries older than 30 days to `chat-recap-archive-YYYY-MM.md`
- Keep most recent 30 days in main file for AI context window efficiency

---

**Template Version:** 1.0  
**Created:** 2026-01-18  
**For Use With:** Any AI-enabled IDE (Claude Code, Cursor, Warp, Cline, etc.)
