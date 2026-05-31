# Status Report Templates

## Short (simple task)

```
âœ… STATUS
- Task: <what>
- Result: âœ…
- Files: <paths>
- Verification: <how>
- Next: <what's open, or "done">
```

## Extended (multi-file / audit / deploy)

```
STATUS REPORT
- Task:
- Objective:
- Result: âœ… / âš ï¸ / âŒ
- Issues Found:
- Root Cause:
- Fix Applied:
- Files touched:
- Verification:
- Model Used:
- Rate-Limit Impact:
- Security Notes:
- Gateway Status: (if relevant)
- Next Step:
```

## Sub-agent completion

When a sub-agent returns, summarize in THIS shape back to <user>:

```
ðŸ¤– SUBAGENT COMPLETE â€” <agent label>
- Scope: <what it was assigned>
- Result: âœ… / âŒ
- Output: <1-2 lines or file path>
- Tokens used: <approx>
- Next: <is there a follow-up subagent / human action>
```

## Failure

See `DEBUG_LOOP.md` for the `âŒ FAILURE REPORT` template.
