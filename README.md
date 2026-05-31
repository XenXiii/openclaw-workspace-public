# OpenClaw Workspace (Public Mirror)

This is a **sanitized, shareable mirror** of an [OpenClaw](https://github.com/openclaw/openclaw) personal agent workspace.

It demonstrates how to structure an OpenClaw agent's:
- **Persona** (`IDENTITY.md`, `SOUL.md`)
- **Operating rules** (`AGENTS.md`)
- **User context** (`USER.md`)
- **Heartbeat behavior** (`HEARTBEAT.md`)
- **Local tool notes** (`TOOLS.md`)
- **Custom skills** (`skills/`)

## What's NOT here (intentionally)

The private workspace also contains:
- `MEMORY.md` and `memory/` — long-term curated memory + daily logs
- `.secrets/` — credentials and tokens
- `projects/` — actual project source code (lives in its own repos)
- Personal real-world context (name, handles, timezone, decisions, etc.)

All of the above is stripped or templated in this public mirror.

## Use this as a starting point

1. Install OpenClaw: <https://github.com/openclaw/openclaw>
2. Fork or clone this repo into your workspace directory
3. Customize `USER.md`, `IDENTITY.md`, and `SOUL.md` to match your persona
4. Add your own skills under `skills/`
5. Let the agent build its own `MEMORY.md` over time (keep it private!)

## License

This mirror is provided as a reference. The original `code-ops-v2`, `revenuecat`, and `agent-browser` skills retain their respective licenses.
