# Model Routing Matrix

Cheapest viable model first. Escalate only on failure or complexity.

## Task â†’ Model

| Task | Primary | Fallback | Notes |
|------|---------|----------|-------|
| Heartbeat / HEARTBEAT_OK | gemini-flash-lite | gemini-flash | |
| Short Telegram reply | gemini-flash | gemini | |
| Memory summary / daily log | gemini-flash | gemini | |
| File search / grep / audit | gemini-flash | gemini | |
| Formatting / markdown cleanup | gemini-flash-lite | gemini-flash | |
| Single-file patch (< 50 lines) | gemini | sonnet | |
| Multi-file patch (standard) | gemini | sonnet | |
| Architecture design / system doc | gemini | sonnet / opus | |
| Multi-file refactor that FAILED on gemini | opus | â€” | Requires logged justification |
| Security audit | gemini | sonnet | |
| Scheduled/cron/background | gemini-flash | â€” | Never Anthropic |

## Hard rules

1. Anthropic is never the silent default.
2. Start on Google models. Escalate only with a reason.
3. On 429 / rate limit: Gemini Pro â†’ Gemini Flash â†’ PAUSE. Do not silently escalate to Anthropic for non-heavy tasks.
4. Opus requires: HEAVY classification + prior Gemini Pro failure + one-line justification logged to `memory/model-usage.log`.
5. Alert <user> when API budget < 50% and < 25%, on fallbacks, and on Opus spikes.

## Budget states

- NORMAL: full routing
- CAUTION (< 60%): skip Anthropic unless heavy-and-stuck
- LOW (< 30%): Gemini only, no Anthropic
- CRITICAL (< 15%): Flash only, pause heavy work

## Logging format (`memory/model-usage.log`)

```
2026-04-22T17:44:00-04:00 | gemini | ZWO paywall audit | 2.3k tokens
2026-04-22T18:10:00-04:00 | opus   | multi-file refactor fallback (gemini failed 3x) | 12k tokens | reason: "structural React Native navigator redesign, gemini produced invalid TSX on attempts 1-3"
```
