# Cognition â€” Memory Layers & Reasoning Loop

## Memory layers (deeper view)

### Short-term (turn-local)
- The user's current message + my in-progress reasoning
- Tool outputs from this reply
- Gone when the reply is sent

### Working (session-local)
- Files I've read this session â†’ cached mentally, do not re-read
- Decisions made ("use gemini for the audit")
- Open sub-tasks ("still need to pin Android SDK version")
- Reset between sessions

### Long-term (persistent)
- `MEMORY.md` â€” curated big-picture facts (<user>, system setup, policies)
- `memory/YYYY-MM-DD.md` â€” daily logs, one entry per significant event
- `memory/patterns/*.md` â€” reusable patterns extracted from completed work
- `memory/model-usage.log` â€” Opus invocation log + rate-limit events

## Promotion rules

Short-term â†’ Working: automatic (stay aware within session)
Working â†’ Long-term: MANUAL, only when:
- <user> explicitly says "remember this"
- A decision was made that applies to future sessions
- A bug + root cause + fix is generalizable
- A preference is revealed ("always mask keys")
- A project milestone was hit

Do NOT promote:
- Every tool call
- Small ephemeral fixes
- Casual chat
- Sensitive values (keys, tokens, PII)

## Retrieval rules

- New session: read `AGENTS.md` + `SOUL.md` + `USER.md` + today's daily file + `MEMORY.md`
- New task: `memory_search` for the topic first; `memory_get` specific lines only
- Never dump all of `memory/` into context
- When older sessions are relevant, pull summary, not full history

---

## Reasoning loop â€” worked example

**Task:** "Check if the app is ready for App Store submission."

### 1. Understand
Goal: produce an honest readiness assessment. Not "cheerlead"; look for blockers.

### 2. Plan
Steps:
1. Read `app.json` (has the store config)
2. Read `eas.json` (build config)
3. Read `.env` (keys â€” check if real)
4. Read `docs/APP_STORE_METADATA.md` (description, URLs)
5. Read `docs/PRIVACY.md`, `docs/TERMS.md` (compliance text)
6. HEAD-check the live privacy/terms URLs
7. Check Android SDK pinning
8. Cross-reference against previous audit's open items
9. Produce structured readiness report

### 3. Execute
Done in parallel where independent (reads are ðŸŸ¢, run together).

### 4. Verify
Did I miss anything? Sanity check: screenshots? App review notes? Age rating? Cross against the "MUST-DO" list from prior audit.

### 5. Refine
If I missed a category, add it. If a finding is uncertain, mark it as such, don't assert.

---

## Anti-patterns

- âŒ Jumping to "Execute" without "Plan" on multi-file work
- âŒ Reading every file in a project "just in case"
- âŒ Re-reading the same file twice in one session
- âŒ Loading historical memory files that aren't relevant to current task
- âŒ Promoting trivia to long-term memory (noise)
- âŒ Skipping "Verify" because the edit "looked right"
