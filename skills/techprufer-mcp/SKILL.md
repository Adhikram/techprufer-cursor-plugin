---
name: techprufer-mcp
description: >-
  Use TechPrufer MCP to tailor resumes and build profiles from Cursor.
  Trigger when the user mentions TechPrufer, /techprufer/tailor,
  /techprufer/build-profile, resume tailoring jobs, or PDF→profile builds.
---

# TechPrufer MCP

Server key **must** be `techprufer` so slash commands are `/techprufer/…`.

## Login (once)

```bash
npx techprufer-mcp login
```

Device-code flow opens the browser; credentials are stored locally. Do not ask the user for API keys.

## Slash commands

| Command | Use |
|---------|-----|
| `/techprufer/tailor` | Drain queued tailor jobs from techprufer.com |
| `/techprufer/build-profile` | Process queued PDF→profile jobs, or build from a local resume file |

Typing `/techprufer` lists both. Cursor may show `/user-techprufer/…` for user-scoped installs — same commands.

## Agent workflow

1. Confirm the user is logged in (`npx techprufer-mcp status` or MCP tool errors saying not logged in → run login).
2. For tailor queues: call the MCP tailor tools / follow `/techprufer/tailor`.
3. For profile builds: use `/techprufer/build-profile` with a local file path or pending site job.
4. Never invent JD text or profile JSON — pull from MCP / site queues.

## Env (optional)

- `TECHPRUFER_API_URL` — API base (default `https://techprufer.com`)
