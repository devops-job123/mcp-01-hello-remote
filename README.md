# mcp-01-hello-remote

A minimal **remote MCP (Model Context Protocol) server** running on Cloudflare Workers (free tier).
Project 1 of a hands-on series for building production-relevant MCP skills.

**Live endpoint:** `https://mcp-01-hello-remote.am123ha45.workers.dev/mcp`

## What it does
Exposes two tools over Streamable HTTP:

| Tool | Purpose |
|---|---|
| `add` | Adds two numbers |
| `calculate` | add / subtract / multiply / divide (division by zero handled) |

## Architecture
MCP client (Claude, Cloudflare AI Playground, curl) -> HTTPS -> Cloudflare edge -> Worker (`src/index.ts`) -> tool -> response.
The server is **stateless**: no sessions and no stored data. Each request is self-contained, which matches the MCP 2026-07-28 specification.

## Run locally
```bash
npm install
npm run dev          # http://localhost:8787 (the port may differ)
```

## Test with curl
```bash
curl -s https://mcp-01-hello-remote.am123ha45.workers.dev/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Deploy
```bash
export CLOUDFLARE_API_TOKEN=...   # scoped API token, never commit it
npm run deploy
```

## Security notes
- **This server has NO authentication.** Anyone with the URL can call its tools.
  That is acceptable only because the tools are pure math and touch no data or secrets.
- Inputs are validated with Zod (typed schemas, enum for operations). Invalid input is rejected before the handler runs.
- CORS currently allows any origin (`*`). Restrict it for real services.
- Tool errors are returned with HTTP 200 and `isError: true`, so monitoring must inspect the response body, not only the status code.
- Planned: OAuth 2.1 (Project 3) and a minimal-permission deploy token (Project 4).

## What I learned
- How an MCP client lists and calls tools (JSON-RPC over HTTP), tested by hand with curl.
- Why tool descriptions matter: the model reads them to decide which tool to call.
- Deploying a Worker from a headless server with a scoped API token.

## Roadmap
1. Hello Remote MCP (this repo)
2. A real-world tool with secrets management
3. OAuth 2.1 authentication
4. Secure CI/CD, tests, SBOM
5. Containerized server on Kubernetes
