# Rollgate MCP Server

Manage Rollgate feature flags from Claude Code, Cursor or any other [MCP](https://modelcontextprotocol.io) client that starts a local server over stdio.

> Status: beta. Full guide, security notes and known limits: https://rollgate.io/docs/mcp

## Requirements

- Node.js 22 or newer.
- An owner or admin role in the Rollgate organization: the flag endpoints refuse plain members, and the MCP token has the same permissions as the account that created it.
- An MCP token, plus the UUIDs of the organization, project and environment to work on. The docs explain [where to find them](https://rollgate.io/docs/mcp).

## Quickstart

### 1. Generate an MCP token

Go to https://app.rollgate.io/settings?tab=mcp-tokens and create a token. It starts with `rgmcp_` and is shown only once, so copy it.

### 2. Configure your MCP client

#### Claude Code / Claude Desktop

```json
{
  "mcpServers": {
    "rollgate": {
      "command": "npx",
      "args": ["-y", "rollgate-mcp"],
      "env": {
        "ROLLGATE_API_KEY": "rgmcp_xxx...",
        "ROLLGATE_ORG_ID": "your-org-uuid",
        "ROLLGATE_PROJECT_ID": "your-project-uuid",
        "ROLLGATE_ENV_ID": "your-env-uuid"
      }
    }
  }
}
```

#### Other clients

Cursor, Continue, Cline and other MCP clients start the server the same way: the command `npx -y rollgate-mcp` with those four environment variables. Where the configuration file lives depends on the client, so check its MCP documentation.

### 3. Try a tool

In your MCP client, ask: "List my Rollgate feature flags." The model will call `list_feature_flags` and you'll see the results inline.

Write tools act at once on the environment they target, production included. While you try the server out, point `ROLLGATE_ENV_ID` at a non-production environment.

## Configuration

The server reads the env vars `ROLLGATE_API_KEY`, `ROLLGATE_API_URL`, `ROLLGATE_ORG_ID`, `ROLLGATE_PROJECT_ID` and `ROLLGATE_ENV_ID`. If you prefer a config file, it reads the first one it finds among:

1. `$ROLLGATE_MCP_CONFIG`
2. `~/.config/rollgate-mcp/config.json`
3. `~/.rollgate-mcp.json`

Env vars win over the file. Example config file:

```json
{
  "apiKey": "rgmcp_xxx...",
  "apiUrl": "https://api.rollgate.io",
  "organizationId": "...",
  "projectId": "...",
  "environmentId": "..."
}
```

`apiUrl` defaults to `https://api.rollgate.io`. The server refuses to start without a token, or with a key that does not start with `rgmcp_`.

## Tools

| Tool | Description |
|---|---|
| `list_feature_flags` | List the flags of the configured project, with id, key, name, type and tags. |
| `create_feature_flag` | Create a boolean, string, number or json flag, with optional category and tags. |
| `get_feature_flag` | Get a flag by id or key, optionally with its state in a given environment. |
| `update_feature_flag` | Update flag metadata (name, description, category, tags). |
| `delete_feature_flag` | Delete a flag. There is no undo. |
| `toggle_flag_in_environment` | Turn a flag on or off in one environment (`ROLLGATE_ENV_ID` unless another `environment_id` is given). |
| `set_flag_rollout` | Set enabled, rollout percentage, target users, targeting rules or default value in one environment. |
| `detect_existing_flag` | Return existing flags that may match a plain-language intent, so the assistant can reuse one instead of creating a duplicate. |

## Known limits (beta)

- The flag list returns the first 50 flags of the project. The API does not apply the search, tags and status filters yet, so `list_feature_flags` and `detect_existing_flag` both return that same first page, and `get_feature_flag` finds a flag by key only within it. In larger projects, use the flag id.
- One organization and project per configuration. The environment can be changed per call with `environment_id` on `get_feature_flag`, `toggle_flag_in_environment` and `set_flag_rollout`.
- No tools for projects, environments, segments, experiments or scheduled changes: those stay in the dashboard and the REST API.

## Development

```bash
npm install
npm run dev               # run from source with tsx
npm run build             # tsc to dist/
npm test                  # vitest; the integration tests are skipped without credentials
npm run test:integration  # needs ROLLGATE_API_KEY, ROLLGATE_ORG_ID, ROLLGATE_PROJECT_ID, ROLLGATE_ENV_ID
```

The integration tests create, toggle and delete a throwaway flag in the configured environment, so run them against a non-production one.

## License

MIT
