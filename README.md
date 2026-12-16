# Fixture Claude plugin

This repository holds Fixture's plugin for Claude. The plugin is in [`fixture-crm/`](fixture-crm/); its README is what the Claude directory shows.

Anthropic's directory scans only `fixture-crm/`. Keep CI, tests, and maintainer notes outside that folder.

## Releasing

The directory follows the `stable` branch, and every commit on it becomes a new plugin version. Merge changes to `main` as usual. To release:

1. Raise `version` in `fixture-crm/.claude-plugin/plugin.json` on `main`.
2. Run `pnpm dlx @anthropic-ai/claude-code plugin validate fixture-crm` and fix every finding.
3. Merge `main` into `stable`.

The skills call tools on Fixture's MCP server at `https://api.fixture.app/api/mcp`. When a tool name or action changes there, update the skills in the same release.

## Gemini CLI

`gemini-extension.json` at the repository root makes the same MCP server installable as a Gemini CLI extension:

```sh
gemini extensions install https://github.com/fixture-inc/claude-plugin
```

The Gemini CLI gallery finds it through the `gemini-cli-extension` topic on this repository. It is outside `fixture-crm/`, so Anthropic's directory ignores it.
