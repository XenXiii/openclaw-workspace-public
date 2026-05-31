# Debug Loop â€” Worked Examples

The rule: max 3 attempts, then structured failure report.

## Example 1: TypeScript build error

Attempt 1:
- Detect: `TS2345: Argument of type 'string | undefined' is not assignable to parameter of type 'string'`
- Hypothesis: nullable value needs a default
- Fix: add `?? ''` at the call site
- Verify: `npx tsc --noEmit` â†’ âœ… passes â†’ DONE

## Example 2: Failing unit test, 3 attempts exhausted

Attempt 1:
- Error: `expected 200, got 404`
- Hypothesis: route path mismatch
- Fix: corrected `/api/daily` â†’ `/api/daily/:sign`
- Verify: still 404

Attempt 2:
- Hypothesis: test fixture uses wrong sign name
- Fix: `'Scorpio'` â†’ `'scorpio'` (lowercase)
- Verify: 500 now, different error

Attempt 3:
- Hypothesis: missing env var for content pool path
- Fix: set `CONTENT_POOL_PATH` in jest.setup.js
- Verify: still 500

â†’ STOP. Write failure report:
```
âŒ FAILURE REPORT
- Task: Get /api/daily/:sign integration test green
- What failed: jest test "returns horoscope for scorpio"
- Error (verbatim): "TypeError: Cannot read properties of undefined (reading 'horoscope')"
- Hypotheses tried:
  1. Route path â€” fixed path mismatch, moved to 500 error
  2. Sign casing â€” lowered case, still 500
  3. Missing env â€” added CONTENT_POOL_PATH, still 500
- Root cause suspicion: content pool JSON is missing the 'scorpio' key or loader is not finding the file at test time
- What I need from <user>: confirm the expected path of the content pool file in test env, OR run `ls` in CI to show what's on disk
```

## Anti-patterns to avoid

- âŒ Attempt 4, 5, 6 â€” shotgunning fixes wastes tokens
- âŒ Rewriting the whole file to "just make it work"
- âŒ Deleting the test to silence the failure
- âŒ Hiding errors with `try/catch` and an empty handler
- âŒ Guessing at the error without reading it verbatim
