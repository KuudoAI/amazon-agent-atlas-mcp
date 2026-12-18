# Amazon Agent Atlas install notes for AI agents

This repository lists the Amazon Agent Atlas tools for inspection. The local stub refuses calls. Use a live connection to execute operations.

## Connect

### Managed MCP

Add `https://atlas.kuudo.com/mcp` as a remote HTTP server in your AI client. Approve Kuudo sign-in in the browser and choose the intended organization.
Ask for a source and verify the cited passage. Atlas retrieves knowledge without access to live Amazon accounts.

[Connection steps](https://www.kuudo.com/docs/managed-mcp/atlas/) · [Choose a workflow](https://www.kuudo.com/agents.md)


### Private Cloud

Use the deployment hostname and credentials from the operator's secure client settings.

```json
{
  "mcpServers": {
    "amazon-agent-atlas-mcp": {
      "url": "https://<your-host>/mcp",
      "headers": { "Authorization": "Bearer <your Kuudo API key>" }
    }
  }
}
```

Canonical product page: https://www.kuudo.com/features/agent-atlas/
Docs: https://www.kuudo.com/docs/amazon-agent-atlas/
Client quick starts: https://www.kuudo.com/docs/

## Local: inspect the catalog only

```bash
npm ci
node src/index.mjs
```

`tools/list` returns 4 catalog entries. Every `tools/call` returns `isError: true` with setup guidance.
