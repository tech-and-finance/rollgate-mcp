# Changelog

## 0.2.1

- Metadata for the MCP Registry: `mcpName` in `package.json` and a `server.json` describing the npm package, its stdio transport and its environment variables.
- `glama.json` with the repository maintainers, for the Glama directory.
- No code changes. The server still reports version `0.2.0` in the MCP `initialize` response, because that string is set in `src/index.ts`.

## 0.2.0

- Eight tools: `list_feature_flags`, `get_feature_flag`, `create_feature_flag`, `update_feature_flag`, `delete_feature_flag`, `toggle_flag_in_environment`, `set_flag_rollout`, `detect_existing_flag`.
