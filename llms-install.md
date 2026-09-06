# Amazon Agent Atlas install notes for AI agents

Amazon Agent Atlas runs in the operator's own Kuudo deployment. This repository is a registry facade: metadata plus a catalog-only stub. Do not run this repository as the production server; it lists tools and refuses calls.

## Preferred setup: the operator's deployment

Ask the operator for the deployment hostname and a Kuudo API key, then configure:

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
