# UDS Package Plan — mcp-gateway

**Chart:** `oci://ghcr.io/kuadrant/charts/mcp-gateway`
**Version:** 0.7.0 (appVersion v0.7.0)
**Digest:** `sha256:ce4c44793faaf8d4f41fa026b660ba8a36fbb7ac37438a53886c80193c472458`
**Source:** https://github.com/Kuadrant/mcp-gateway

## Stage 1 — Chart Analysis

### App type
Kubernetes **infrastructure controller** (operator pattern) — "A Kubernetes gateway for
aggregating and routing Model Context Protocol (MCP) servers." This is **not** a web
application: there is no UI, no login, no database. It is a controller + dynamically-managed
broker/router that sits on the Gateway API data path.

### Architecture
- **mcp-controller** (Helm-deployed `Deployment`): watches the CRDs, reconciles desired
  state, **creates the broker-router Deployment itself** (not via Helm), and injects Istio
  `EnvoyFilter`s onto the target Gateway. Ports: health `8081`, metrics `8082`.
- **broker-router** (`mcp-gateway` image): deployed *dynamically by the controller* via the
  `RELATED_IMAGE_ROUTER_BROKER` env var — **not** a static Helm resource.

### Images (2)
| Image | Role | Deployed by |
|-------|------|-------------|
| `ghcr.io/kuadrant/mcp-controller:v0.7.0` | controller | Helm |
| `ghcr.io/kuadrant/mcp-gateway:v0.7.0` | broker-router | the controller (via env) |

> Both must be mirrored/pinned in `zarf.yaml`, even though the broker image is not in a Helm
> manifest. The controller must reference the mirrored path.

### CRDs (3) — `mcp.kuadrant.io/v1alpha1`
- `mcpgatewayextensions.mcp.kuadrant.io`
- `mcpserverregistrations.mcp.kuadrant.io`
- `mcpvirtualservers.mcp.kuadrant.io`

(Shipped in chart `crds/`. Helm installs but does not template these.)

### Dependencies
- **Gateway API CRDs** (`gateway.networking.k8s.io`): Gateway, HTTPRoute, ReferenceGrant.
- **Istio with Gateway API support** + a registered `istio` `GatewayClass` (controller emits
  `EnvoyFilter`s; broker routes via Gateway API). Provided by UDS Core's Istio — **must be
  verified at deploy time** (top risk).
- A Gateway API `Gateway` with a listener named `mcp` (chart can create one when
  `gateway.create=true`; default `false`).

### SSO candidates
**None.** The gateway has no browser login. MCP endpoints are consumed by machine clients.
SSO/Keycloak integration is not applicable to the gateway itself.

### Exposed ports / data path
- Controller: `8081` (health), `8082` (Prometheus metrics).
- Data path: Gateway listener on `8080`, publicHost `mcp.<domain>`, path `/mcp`.
- No ClusterIP Service for the controller; broker-router Service is created by the controller.

### Database / Monitoring / UI
- **Database:** none.
- **Monitoring:** controller exposes Prometheus metrics on `8082` → candidate for UDS
  `monitor` (ServiceMonitor/PodMonitor).
- **UI:** none.

## Key integration challenges (risks)
1. **Non-standard ingress.** UDS Core exposes apps via the Package CR `expose` block (Istio
   VirtualService on UDS gateways). mcp-gateway instead uses a Gateway API `Gateway` +
   controller-injected `EnvoyFilter`s. These models do not naturally compose; we must choose
   how the MCP endpoint reaches clients.
2. **`istio` GatewayClass must exist** in the UDS Core cluster — primary deploy-time risk.
3. **Broker image launched by the controller**, not Helm → must still be pinned and the
   controller pointed at the mirrored image.
4. **Broad cluster RBAC** for the controller (secrets/services/deployments across namespaces,
   envoyfilters, gateway resources).
5. **Pod security**: chart sets no securityContext → likely need overrides (non-root,
   read-only FS, drop caps) to satisfy UDS Pepr policies, or a justified exemption.

## Decisions (confirmed with user)
- **Namespace:** `mcp-gateway`
- **Gateway strategy:** target an existing UDS gateway. _Caveat to resolve in build:_ UDS
  Core ingress gateways are `networking.istio.io` Gateways, but `MCPGatewayExtension.targetRef`
  expects a Gateway API (`gateway.networking.k8s.io`) Gateway with a named listener. Likely
  need a thin Gateway API `Gateway` (gatewayClassName `istio`) fronting UDS; resolve empirically.
- **Monitoring:** enabled — UDS `monitor` entry for controller metrics (`:8082`).
- **SSO:** none (not applicable — infrastructure controller, no browser login).

## Stage 2 — Build capability summary

- **App name / namespace:** mcp-gateway / `mcp-gateway`
- **Flavors:** `upstream` (no hardened/unicorn images published upstream)
- **Images (pinned, mirrored):** `mcp-controller:v0.7.0` (Helm), `mcp-gateway:v0.7.0` (broker,
  controller-created — mirrored so the zarf-agent webhook rewrites the broker pod).
- **Data path:** controller → `MCPGatewayExtension` → Gateway API `Gateway` (class `istio`,
  in-namespace) → Istio auto-provisions `mcp-gateway-istio` gateway → `EnvoyFilter` injected →
  broker-router. Fronted externally by the UDS **tenant** gateway via `expose`
  (`mcp-gateway.<domain>`).
- **Expose:** `mcp-gateway.uds.dev` (tenant gateway → `mcp-gateway-istio` service :8080).
- **SSO:** none (infra controller; optional MCP OAuth would be via
  `MCPGatewayExtension.spec.oauthProtectedResource` → Keycloak realm issuer — future).
- **Database:** none.
- **Monitoring:** `PodMonitor` on controller `:8082` `/metrics`.
- **UI:** none.
- **Key functionality:** aggregates/routes MCP servers registered via `MCPServerRegistration`
  CRs; meta-tools (`discover_tools`/`select_tools`) enabled by default.

### Findings resolved during build (evidence-based)
1. **Root images + no chart securityContext** → UDS Core **Pepr mutates** pods to non-root
   (`runAsUser:1000`, drop ALL caps, no priv-esc). Controller and broker run fine non-root; no
   exemption needed for pod security.
2. **Gateway API present after all** — UDS Core (ambient, Istio 1.29.2) ships the full Gateway
   API CRD set and an accepted `istio` GatewayClass. (Initial "absent" reading was taken while
   the API server was momentarily down.)
3. **UDS gateways are Istio `Gateway` (networking.istio.io), not Gateway API** → can't be
   targeted by `MCPGatewayExtension.targetRef`. Resolution: provision an in-namespace Gateway
   API `Gateway` (class `istio`) and front it with the UDS tenant gateway via `expose`.
4. **Pepr blocked the auto-provisioned gateway pod** (`sidecar.istio.io/inject` label) →
   policy **`RestrictIstioTrafficOverrides`** (confirmed in uds-core `src/pepr/policies/istio.ts`).
   Resolution: user-approved scoped `Exemption` for `mcp-gateway-istio-*` pods.
5. **Extension `targetRef.namespace` must be explicit** — empty resolves to `""` not the
   release namespace; set to `mcp-gateway` (same ns → no ReferenceGrant).

### Build gate: MET
All pods Running + Ready (controller, gateway data-plane, broker-router); Package CR `Ready`;
`MCPGatewayExtension` `Ready=True`; Gateway `Programmed=True`; EnvoyFilter created;
`uds run test:all` passes.

