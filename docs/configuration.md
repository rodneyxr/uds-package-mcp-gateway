# MCP Gateway — Configuration

This UDS package wraps the upstream [Kuadrant MCP Gateway](https://github.com/Kuadrant/mcp-gateway)
Helm chart (`oci://ghcr.io/kuadrant/charts/mcp-gateway`, v0.7.0) and integrates it with UDS Core.

MCP Gateway is an **infrastructure controller**: the `mcp-controller` Deployment watches the
`mcp.kuadrant.io` CRDs and, when an `MCPGatewayExtension` targets a Gateway API `Gateway`, it
provisions a broker/router Deployment and injects Istio `EnvoyFilter`s to aggregate and route
Model Context Protocol (MCP) servers. It has no UI, no database, and no built-in authentication.

## Components

| Component | Image | Deployed by |
|-----------|-------|-------------|
| Controller | `ghcr.io/kuadrant/mcp-controller:v0.7.0` | Helm (this package) |
| Broker/router | `ghcr.io/kuadrant/mcp-gateway:v0.7.0` | the controller, at runtime |

Both images are mirrored by Zarf. The broker image is launched by the controller (via the
`RELATED_IMAGE_ROUTER_BROKER` env var); the `zarf-agent` webhook rewrites the broker pod's image
to the internal registry when the controller creates it.

## Config chart values (`chart/values.yaml`)

| Value | Default | Purpose |
|-------|---------|---------|
| `domain` | `###ZARF_VAR_DOMAIN###` | Cluster domain suffix (from Zarf `DOMAIN`) |
| `monitoring.enabled` | `true` | Create a `PodMonitor` for the controller's `:8082` metrics |
| `expose.enabled` | `false` | Expose the MCP data-path Service via the UDS tenant gateway |
| `additionalNetworkAllow` | `[]` | Escape hatch for extra `network.allow` rules |

## Upstream chart values

- `values/upstream-values.yaml` — image pins (controller + broker).
- `values/common-values.yaml` — `controller.enabled`, the upstream Gateway settings, and
  `mcpGatewayExtension.create=false` so the upstream chart does not own the extension object.
- `values/extension-values.yaml` — wrapper-owned `MCPGatewayExtension` settings. The wrapper
  chart creates this after the upstream controller/Gateway chart to avoid finalizer races during
  remove/redeploy cycles.

## Bundle overrides (`bundle/uds-bundle.yaml`)

Integration features are toggled via bundle overrides rather than chart defaults. Example to
enable the Gateway data path once Gateway API support is confirmed:

```yaml
packages:
  - name: mcp-gateway
    path: ../
    ref: dev
    flavor: upstream
    overrides:
      mcp-gateway:
        mcp-gateway:            # upstream chart
          values:
            - path: gateway.create
              value: true
            - path: mcpGatewayExtension.create
              value: false
        uds-mcp-gateway-extension:
          values:
            - path: managedMCPGatewayExtension.create
              value: true
        uds-mcp-gateway-config: # config chart
          values:
            - path: expose.enabled
              value: true
```

## UDS integration

- **Service mesh:** Istio ambient mode (`network.serviceMesh.mode: ambient`).
- **Network policies:** least-privilege `network.allow` — intra-namespace ingress/egress plus
  scoped KubeAPI egress for the controller (it reconciles cluster resources).
- **Monitoring:** `PodMonitor` scraping the controller's `/metrics` on `:8082`.
- **SSO:** none — MCP Gateway has no browser login.

See `chart/templates/uds-package.yaml` for the full `packages.uds.dev` CR.

## Upstream documentation

- Project: https://github.com/Kuadrant/mcp-gateway
- Chart: `oci://ghcr.io/kuadrant/charts/mcp-gateway`
