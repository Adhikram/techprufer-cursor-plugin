# TechPrufer — Cursor plugin

Cursor Marketplace plugin that ships the [TechPrufer MCP](https://www.npmjs.com/package/techprufer-mcp): tailor resumes and build profiles from your AI tool.

Website: [techprufer.com](https://techprufer.com)

## What you get

- **MCP server** `techprufer` → `npx -y techprufer-mcp`
- Slash commands: `/techprufer/tailor`, `/techprufer/build-profile`
- Skill guidance so the agent knows when to use them

## Install

1. Install this plugin from the Cursor Marketplace (or load locally — see below).
2. Log in once:

```bash
npx techprufer-mcp login
```

3. Type `/techprufer` in Agent chat to list commands.

> Cursor may show `/user-techprufer/…` for user-scoped installs; same commands.

## Local development / test

```bash
# Clone
git clone https://github.com/Adhikram/techprufer-cursor-plugin.git

# Symlink into Cursor local plugins
mkdir -p ~/.cursor/plugins/local
ln -s "$(pwd)/techprufer-cursor-plugin" ~/.cursor/plugins/local/techprufer
```

Restart Cursor, then confirm the `techprufer` MCP server appears and run login.

## Structure

```text
.
├── .cursor-plugin/plugin.json   # Marketplace manifest
├── mcp.json                     # MCP server definition
├── assets/logo.svg              # 1:1 TechPrufer mark (SVG)
├── skills/techprufer-mcp/       # Agent skill
└── README.md
```

## Privacy

- No secrets in this repo. Auth is device-code login via `npx techprufer-mcp login`.
- Optional: `TECHPRUFER_API_URL` (default `https://techprufer.com`).

## License

MIT
