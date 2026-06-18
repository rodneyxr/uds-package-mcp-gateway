# UDS Package — MCP Gateway

A [UDS](https://uds.defenseunicorns.com/) package for the
[Kuadrant MCP Gateway](https://github.com/Kuadrant/mcp-gateway) — a Kubernetes controller that
aggregates and routes [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) servers
via the Gateway API and Istio.

## Overview

The `mcp-controller` watches the `mcp.kuadrant.io` CRDs and, given an `MCPGatewayExtension`
targeting a Gateway API `Gateway`, provisions a broker/router and injects Istio `EnvoyFilter`s
to expose an aggregated MCP endpoint. This package wraps that chart and integrates it with UDS
Core (ambient mesh, network policies, monitoring).

This is infrastructure: there is **no UI, no database, and no SSO**.

## Prerequisites

- [UDS Core](https://github.com/defenseunicorns/uds-core) running in the cluster
  (provides Istio + Pepr + monitoring).
- `uds`, `zarf`, `k3d`, and `docker` CLIs for local development.

## Quick start

```bash
# Full setup from scratch (creates k3d cluster + UDS Core, builds, deploys, tests)
uds run default

# Iterate on an existing cluster (rebuild + redeploy)
uds run dev
```

## Connecting MCP servers

Once deployed (with the Gateway data path enabled), register MCP servers by creating
`MCPServerRegistration` resources in the `mcp-gateway` namespace. See the
[upstream docs](https://github.com/Kuadrant/mcp-gateway).

## Configuration

See [docs/configuration.md](./docs/configuration.md) for values, bundle overrides, and UDS
integration details.

## Layout

| Path | Purpose |
|------|---------|
| `zarf.yaml` | Root Zarf package (flavor-gated, image pins) |
| `common/zarf.yaml` | Config chart + upstream chart |
| `chart/` | UDS config chart (`packages.uds.dev` CR, monitors) |
| `values/` | Helm value overrides |
| `bundle/` | UDS bundle definition |
| `tasks.yaml`, `tasks/` | Build / deploy / test tasks |

# Quick Test with CURL

```bash
curl -s -X POST https://mcp-gateway.uds.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"0.0.1"}}}' \
  | jq .
```

Initialize a session

```bash
SESSION=$(curl -si -X POST https://mcp-gateway.uds.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"0.0.1"}}}' \
  | grep -i "mcp-session-id" | awk '{print $2}' | tr -d '\r')
echo "Session: $SESSION"
```

List tools

```bash
curl -s -X POST https://mcp-gateway.uds.dev/mcp \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  | jq '.result.tools[] | {name, description}'
```

Call a tool (needs more testing)

```bash
curl -s -X POST https://mcp-gateway.uds.dev/mcp \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION" \
  -d '{
    "jsonrpc":"2.0",
    "id":3,
    "method":"tools/call",
    "params":{
      "name":"wiki_ask_question",
      "arguments":{
        "repoName":"Kuadrant/mcp-gateway",
        "question":"What is the MCPServerRegistration CRD used for?"
      }
    }
  }' | jq '.result.content[0].text'
```
