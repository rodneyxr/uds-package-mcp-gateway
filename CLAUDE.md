# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **UDS (Universal Defense Stack) package** that wraps the [Kuadrant MCP Gateway](https://github.com/Kuadrant/mcp-gateway) — a Kubernetes controller for aggregating and routing Model Context Protocol (MCP) servers via the Gateway API and Istio. It has no UI, no database, and no SSO — it is purely infrastructure for routing MCP servers.

**Upstream chart:** `oci://ghcr.io/kuadrant/charts/mcp-gateway` (v0.7.0)

## Common Commands

All task orchestration uses the `uds` CLI (backed by `uds-common/v1.24.11` task libraries).

| Command | Purpose |
|---|---|
| `uds run default` | Full setup from scratch — creates k3d cluster + UDS Core, builds, deploys, tests |
| `uds run dev` | Iterate on an existing cluster — rebuild + redeploy (faster) |
| `uds run create-dev-package` | Build the Zarf package only |
| `uds run create-deploy-test-bundle` | Create, deploy, and test the bundle |
| `uds run test:all` | Run all health-check tests |
| `uds run test-install` | CI gate — install to a new cluster |
| `uds run test-upgrade` | CI gate — upgrade from the latest released version |

There is no Makefile, npm, or other build system — everything flows through the `uds` CLI via `tasks.yaml`.

## Architecture

### Component Lifecycle

Helm charts are deployed in strict order inside `common/zarf.yaml`:

1. **`chart/` (uds-mcp-gateway-config)** — UDS Package CR, PodMonitor, network policies, Istio gateway exemption
2. **upstream chart** (`oci://ghcr.io/kuadrant/charts/mcp-gateway`) — controller Deployment, Gateway API Gateway (class=istio), CRDs
3. **`chart-extension/` (uds-mcp-gateway-extension)** — MCPGatewayExtension CR (deployed *after* the controller to avoid finalizer races)

### Runtime Data Path

```
UDS tenant gateway (mcp-gateway.uds.dev:8080)
  ↓
mcp-gateway-istio Gateway (in-namespace Gateway API Gateway, class=istio)
  ↓
MCPGatewayExtension → broker-router Deployment
  ↑ dynamically launched by mcp-controller (via RELATED_IMAGE_ROUTER_BROKER)
```

### Key Design Decisions

- **Gateway strategy:** An in-namespace Gateway API Gateway (class=`istio`) is provisioned by the upstream chart, then fronted by the UDS tenant gateway via the Package CR `expose` block — UDS Core ingress gateways are not targeted directly.
- **Extension ownership:** The wrapper (`chart-extension/`) owns MCPGatewayExtension creation and deploys it *after* the upstream chart to prevent finalizer races on remove/redeploy.
- **Broker image pinning:** The broker (`ghcr.io/kuadrant/mcp-gateway:v0.7.0`) is launched at runtime by the controller, but is pinned in `zarf.yaml` so the zarf-agent webhook can rewrite its image reference in air-gapped environments.
- **Pepr exemption:** Gateway pods (`mcp-gateway-istio-*`) legitimately carry `sidecar.istio.io/inject=false` and need an exemption from the `RestrictIstioTrafficOverrides` Pepr policy (`chart/templates/istio-gateway-exemption.yaml`).
- **Pod security:** No `securityContext` overrides are needed; UDS Pepr mutates pods to non-root, which both the controller and broker tolerate.

### CRDs (provided by upstream chart)

- `mcpgatewayextensions.mcp.kuadrant.io/v1alpha1`
- `mcpserverregistrations.mcp.kuadrant.io/v1alpha1`
- `mcpvirtualservers.mcp.kuadrant.io/v1alpha1`

## Directory Layout

| Path | Role |
|---|---|
| `zarf.yaml` | Root Zarf package — flavor gates, image pins, DOMAIN variable |
| `common/zarf.yaml` | Component orchestration — Helm chart deployment order, post-deploy waits |
| `chart/` | UDS config chart — Package CR, PodMonitor, network policies, Pepr exemption |
| `chart-extension/` | Extension wrapper chart — MCPGatewayExtension CR |
| `values/` | Helm value overrides (`upstream-values.yaml`, `common-values.yaml`, `extension-values.yaml`) |
| `bundle/` | Test bundle definition and config |
| `tasks/` | Additional task definitions (health-check tests) |
| `docs/` | Configuration reference and architecture plan |

## Configuration

The primary configuration surface is `chart/values.yaml`:

| Value | Default | Purpose |
|---|---|---|
| `domain` | `###ZARF_VAR_DOMAIN###` | Cluster domain (injected from Zarf `DOMAIN` variable) |
| `monitoring.enabled` | `true` | Create PodMonitor for controller metrics |
| `expose.enabled` | `true` | Expose data-path via UDS tenant gateway |
| `istioGatewayExemption.enabled` | `true` | Exempt gateway pods from Pepr policy |
| `additionalNetworkAllow` | `[]` | Escape hatch for extra network rules |

See [`docs/configuration.md`](docs/configuration.md) for the full reference including upstream chart overrides and bundle-level configuration.

## Testing

Tests in `tasks/test.yaml` verify:
1. `mcp-gateway-controller` Deployment reaches `Available`
2. `MCPGatewayExtension` reaches `Ready`
3. `mcp-gateway` broker Deployment reaches `Available`

Tests are health-check style — they wait on Kubernetes conditions rather than exercising API endpoints.

## Release Process

Versions follow the pattern `<upstream-version>-uds.<patch>` (e.g., `0.7.0-uds.0`). The `releaser.yaml` is configured for Renovate to auto-bump when `ghcr.io/kuadrant/mcp-controller` publishes a new tag. Only the `upstream` flavor exists currently.
