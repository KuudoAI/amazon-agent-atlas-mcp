# Amazon knowledge retrieval MCP server (Amazon Agent Atlas) by Kuudo

A retrieval layer your agent checks before it answers. It indexes Amazon operating knowledge across Ads, Seller Central, and Vendor Central.

[![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-8A2BE2?style=flat-square)](https://modelcontextprotocol.io/) [![Registry](https://img.shields.io/badge/MCP%20Registry-io.github.KuudoAI%2Famazon--agent--atlas--mcp-blue?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.KuudoAI%2Famazon-agent-atlas-mcp&version=latest) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE) [![Community](https://img.shields.io/badge/Kuudo-community-D97757?style=flat-square)](https://github.com/KuudoAI/community)

Product page: https://www.kuudo.com/features/agent-atlas/ · Docs: https://www.kuudo.com/docs/amazon-agent-atlas/ · Pricing: https://www.kuudo.com/pricing.md

## Connect

### Managed MCP

Add `https://atlas.kuudo.com/mcp` as a remote HTTP server in your AI client. Approve Kuudo sign-in in the browser and choose the intended organization.
Ask for a source and verify the cited passage. Atlas retrieves knowledge without access to live Amazon accounts.

[Connection steps](https://www.kuudo.com/docs/managed-mcp/atlas/) · [Choose a workflow](https://www.kuudo.com/agents.md)


Community uses [Managed MCP](https://www.kuudo.com/docs/managed-mcp/). Pro supports Managed MCP or Private Cloud.

### Private Cloud

Use the connection details from your Kuudo dashboard.

```json
{
  "mcpServers": {
    "amazon-agent-atlas-mcp": {
      "url": "https://<your-host>/mcp",
      "headers": {
        "Authorization": "Bearer <your Kuudo API key>"
      }
    }
  }
}
```

Replace `<your-host>` with the hostname of your deployment and the bearer value with your Kuudo API key.

A tool may document a provider credential of its own. That is separate from the bearer above, it belongs to the service the tool calls, and the tool's own entry says so.

## What this repository is

This repository holds registry metadata and a catalog-only stub. Live execution runs in your Kuudo deployment. The server source is not published. The stub in `src/` answers `tools/list` with the catalog below, serves the same catalog as one resource (`kuudo://catalog/tools.json`), offers one prompt (`connect`) carrying the setup guidance, and returns an error with that guidance on any call, so registries and clients can inspect the surface without any access to Amazon.

### Inspect the catalog locally with Docker

The image runs the same catalog-only stub over stdio. It is not the live server.

```bash
docker build -t amazon-agent-atlas-mcp .
docker run -i --rm amazon-agent-atlas-mcp
```

Point a client at it with a stdio entry:

```json
{
  "mcpServers": {
    "amazon-agent-atlas-mcp-catalog": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "amazon-agent-atlas-mcp"]
    }
  }
}
```

## Tools

4 tools, read from a running instance of this server. Four tools front the whole corpus: browse tags, search, read a schema, then run a chained call.

Each tool carries the argument schema the live server publishes, so a client can inspect the full call signature here before it connects to your deployment.

<details>
<summary>Every tool (4)</summary>

| Tool | Access | What it does |
| --- | --- | --- |
| `tags` | read | List available tool tags. Use to browse available tools by tag before searching. |
| `search` | read | Search for available tools by query. Returns matching tools ranked by relevance. |
| `get_schema` | read | Get parameter schemas for specific tools. Use after searching to get the detail needed to call a tool. |
| `execute` | write | Chain `await call_tool(...)` calls in one Python block and return the final value. Only `call_tool(tool_name: str, params: dict) -> Any` is available as an external function. Supported imports: asyncio, datetime, json, math, os, pathlib, re, sys, typing. Other standard-library and third-party imports, including collections, are unavailable in the sandbox. Use f-strings because str.format is unavailable. Limits: 10 seconds, 50,000,000 bytes of memory, and recursion depth 100. |

</details>

## Set up your client
- [Activepieces Run Agent: Connect a Private MCP Server](https://www.kuudo.com/docs/quick-start/activepieces/)
- [Google Antigravity MCP Setup for Amazon Accounts](https://www.kuudo.com/docs/quick-start/antigravity/)
- [ChatGPT Skills: Create, Test and Share a Workflow](https://www.kuudo.com/docs/quick-start/chatgpt-skills/)
- [Connect Your Amazon Accounts to ChatGPT](https://www.kuudo.com/docs/quick-start/chatgpt/)
- [Connect Your Amazon Accounts to Claude](https://www.kuudo.com/docs/quick-start/claude-ai/)
- [How to Use Claude Skills on the Web and Desktop](https://www.kuudo.com/docs/quick-start/claude-app-skills/)
- [Claude Code MCP for Amazon Seller, Vendor and Ads](https://www.kuudo.com/docs/quick-start/claude-code-mcp/)
- [Connect Claude Cowork to Amazon Ads and Seller Data](https://www.kuudo.com/docs/quick-start/claude-cowork-amazon/)
- [Create and Install Claude Code Skills](https://www.kuudo.com/docs/quick-start/claude-skills/)
- [Install Codex Skills for a Project or User](https://www.kuudo.com/docs/quick-start/codex-skills/)
- [Codex MCP Setup for Amazon Data in the CLI and IDE](https://www.kuudo.com/docs/quick-start/codex/)
- [Cursor MCP Setup for Amazon Tools in mcp.json](https://www.kuudo.com/docs/quick-start/cursor/)
- [Grok Bot MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/grok-bot/)
- [Hermes Agent MCP Setup for a Private Server](https://www.kuudo.com/docs/quick-start/hermes/)
- [How to Connect Amazon Ads to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-chatgpt/)
- [How to Connect Amazon Ads to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-claude/)
- [How to Connect Amazon Seller Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-chatgpt/)
- [How to Connect Amazon Seller Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-claude/)
- [How to Connect Amazon Vendor Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-chatgpt/)
- [How to Connect Amazon Vendor Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-claude/)
- [Lovable MCP Setup for Amazon Data](https://www.kuudo.com/docs/quick-start/lovable/)
- [Meta Muse MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/meta-muse/)
- [n8n MCP Client Tool Setup for Amazon Ads](https://www.kuudo.com/docs/quick-start/n8n/)
- [Connect NanoClaw to a Private MCP Server](https://www.kuudo.com/docs/quick-start/nanoclaw/)
- [Connect the OpenAI Responses API to Amazon MCP](https://www.kuudo.com/docs/quick-start/openai-api/)
- [OpenClaw MCP Setup for a Private Amazon Server](https://www.kuudo.com/docs/quick-start/openclaw/)
- [Connect Perplexity MCP to Amazon Accounts](https://www.kuudo.com/docs/quick-start/perplexity/)

## Reads, writes, approvals

Read tools are safe to call freely. Write tools do work inside your deployment and never change anything on Amazon. Each tool's access is recorded beside it in `tools.json`.

## Kuudo

- Website: https://www.kuudo.com/
- Docs: https://www.kuudo.com/docs/
- Guides: https://www.kuudo.com/guides/
- Community, bugs, and questions: https://github.com/KuudoAI/community
- Roadmap: https://github.com/orgs/KuudoAI/projects
- Machine-readable: https://www.kuudo.com/llms.txt · https://www.kuudo.com/pricing.md

Generated from KuudoAI/marketing. Do not edit by hand; changes are overwritten on the next sync.
