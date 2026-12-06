# Karybase plugin for Codex

Connects [Codex](https://developers.openai.com/codex) (CLI, IDE extension, and the ChatGPT desktop app) to your
[Karybase](https://www.karybase.com) ERP organization through Karybase's remote
MCP server.

- **Read:** inventory and stock levels, suppliers, purchase orders, projects and
  Pages, and product sales.
- **Write:** keep project documentation in Karybase. Update project fields and
  parents, create subprojects, write descriptions and Pages, and link related
  work. Changes apply at once and each returns an undo ID; ask Codex to undo a
  change and it reverses it.

Access is limited to the one organization and the permissions you approve
when you sign in.

## Install

Add the marketplace and install the plugin:

```
codex plugin marketplace add Karybase/karybase-codex-plugin
```

Then open the plugin browser (`/plugins` in the Codex CLI, or the Plugins
Directory in the ChatGPT desktop app), choose the **Karybase** marketplace, and
install **karybase**. Sign in when prompted: your browser opens the Karybase
sign-in page. Pick the organization to connect and approve read and write
access.

### Manual setup (no plugin)

```
codex mcp add karybase --url https://api.karybase.com/mcp
codex mcp login karybase
```

`codex mcp login` requests the scopes Karybase advertises
(`karybase:read karybase:write offline_access`). The plugin adds the Karybase
workflow skills on top of this connection.

## What's included

| Path | Purpose |
| --- | --- |
| `.agents/plugins/marketplace.json` | Marketplace catalog with the `karybase` plugin |
| `plugins/karybase/plugin.json` | Plugin manifest (Agent Plugins format) |
| `plugins/karybase/mcp.json` | The `karybase` MCP server: `https://api.karybase.com/mcp`, Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration |
| `plugins/karybase/skills/` | Workflow skills: Karybase overview, inventory replenishment, purchase coverage, projects (including writing project docs) |

## Network and credentials

The plugin runs no local code. Codex connects to
`https://api.karybase.com/mcp` and signs in through `https://www.karybase.com`.
Access tokens expire after 15 minutes and refresh for 30 days. Scopes:
`karybase:read`, `karybase:write`, `offline_access`.

## Example prompts

- "Which Karybase inventory items are running low?"
- "Write up this change in the Runbook Page of the Docs project in Karybase."
- "Create a Karybase task under Website redesign for the auth migration and link it to the API project."

## Support

support@karybase.com · [Privacy policy](https://www.karybase.com/privacy-policy) ·
[Terms](https://www.karybase.com/terms-of-service)

This repository is published from the Karybase plugin sources; changes made
here directly are overwritten by the next release.
