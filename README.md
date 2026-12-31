# knative-stack

A Crossplane Configuration package that deploys Knative Serving, Knative Eventing, and optional NATS JetStream on any Kubernetes cluster with Istio.

## Overview

`knative-stack` installs and configures a complete serverless platform:

- **Knative Operator** — manages the lifecycle of Knative components via Helm
- **Knative Serving** — autoscaling serverless workloads with Istio ingress, scale-to-zero, and revision management
- **Knative Eventing** — event-driven architecture with pluggable channels and brokers
- **NATS JetStream** (optional, enabled by default) — high-performance messaging backend for Knative Eventing channels

The stack assumes Istio is already installed (e.g. via [istio-stack](https://github.com/hops-ops/istio-stack)) and configures Knative to use it: Gateway API routes for ingress (net-gateway-api) and Istio ambient mode for mutual TLS. See [Istio ambient and mTLS](#istio-ambient-and-mtls).

Deletion protection (Usages) ensures correct teardown order: Serving/Eventing CRs are deleted before the Knative Operator that provides their CRDs.

## Prerequisites

- Crossplane installed in the cluster
- **Istio** installed (provides `security.istio.io` CRDs and ingress)
- Crossplane providers:
  - `provider-helm` (^v1)
  - `provider-kubernetes` (^v1)
- Crossplane function:
  - `function-auto-ready` (^v0)

## Quick Start

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Configuration
metadata:
  name: knative-stack
spec:
  package: ghcr.io/hops-ops/knative-stack:latest
```

```yaml
apiVersion: hops.ops.com.ai/v1alpha1
kind: KnativeStack
metadata:
  name: knative
  namespace: default
spec:
  clusterName: default
```

This minimal spec installs the Knative Operator, Knative Serving (with Istio ingress), Knative Eventing (with NATS channels), and a 3-node NATS JetStream cluster.

## The Journey

### Stage 1: Getting Started

Minimal configuration — everything uses sensible defaults. Serving and Eventing are both enabled, NATS provides the default channel backend, and Istio handles ingress.

```yaml
apiVersion: hops.ops.com.ai/v1alpha1
kind: KnativeStack
metadata:
  name: knative
  namespace: default
spec:
  clusterName: default
```

**What you get:**
- Knative Serving with Istio ingress, pod affinity/tolerations/topology spread enabled
- Knative Eventing with NATS JetStream as the default channel
- Revision garbage collection (max 10 non-active, retain 48h since creation)
- A `knative-local-gateway` for cluster-local service URLs
- Optionally, Istio ambient mTLS for Serving (`istio.ambient.enabled`, off by default)

### Stage 2: Production with TLS and Custom Domain

Add a hosted zone and cert-manager for automatic TLS on Knative services.

```yaml
apiVersion: hops.ops.com.ai/v1alpha1
kind: KnativeStack
metadata:
  name: knative
  namespace: default
spec:
  clusterName: production-cluster
  hostedZone: example.com
  certManager:
    enabled: true
  labels:
    team: platform
```

**What this adds:**
- All Knative services get `*.example.com` domain routing
- cert-manager automatically provisions TLS certificates via Let's Encrypt
- External domain TLS enabled on the Serving network config

### Stage 3: Customized Components

Override Helm values and Knative specs for specific requirements.

```yaml
apiVersion: hops.ops.com.ai/v1alpha1
kind: KnativeStack
metadata:
  name: knative
  namespace: default
spec:
  clusterName: production-cluster
  hostedZone: example.com
  certManager:
    enabled: true
  knativeServing:
    spec:
      config:
        gc:
          max-non-active-revisions: "20"
          retain-since-last-active-time: "48h"
  knativeEventing:
    spec:
      config:
        features:
          new-apiserversource-filters: enabled
  nats:
    values:
      config:
        jetstream:
          fileStore:
            pvc:
              size: 50Gi
```

### Serving or Eventing Only

Disable components you don't need:

```yaml
spec:
  clusterName: my-cluster
  knativeEventing:
    enabled: false
  nats:
    enabled: false
```

## Composed Resources

| Resource | Kind | Purpose |
|----------|------|---------|
| `knative-operator` | Helm Release | Installs the Knative Operator (manages Serving/Eventing CRDs) |
| `namespace-knative-serving` | Object (Namespace) | Creates the knative-serving namespace with `istio-injection: enabled` |
| `namespace-knative-eventing` | Object (Namespace) | Creates the knative-eventing namespace with `istio-injection: enabled` |
| `knative-serving` | Object (KnativeServing) | Deploys Knative Serving via the operator |
| `knative-serving-peer-auth` | Object (PeerAuthentication) | STRICT mTLS in the knative-serving namespace (when `istio.ambient.enabled` and `mtls: STRICT`) |
| `knative-local-gateway` | Object (Gateway) | Gateway for cluster-local Knative routes |
| `knative-local-gateway-params` | Object (ConfigMap) | Sets the cluster-local gateway's Service type (when `istio.clusterLocalGateway.serviceType` is set, Istio gateway class only) |
| `knative-eventing` | Object (KnativeEventing) | Deploys Knative Eventing via the operator |
| `nats` | Helm Release | Installs NATS JetStream cluster (3 replicas, 10Gi storage) |
| `usage-knative-serving` | Usage | Prevents operator deletion before KnativeServing cleanup |
| `usage-knative-eventing` | Usage | Prevents operator deletion before KnativeEventing cleanup |

## Spec Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `clusterName` | string | **required** | Target cluster name, used for provider config defaults |
| `hostedZone` | string | | DNS zone for Knative service domains (e.g. `example.com`) |
| `certManager.enabled` | bool | `false` | Enable cert-manager TLS integration |
| `certManager.issuerRef` | string | `letsencrypt-production` | ClusterIssuer reference |
| `labels` | map | `{}` | Labels merged with defaults on all resources |
| `istio.ambient.enabled` | bool | `false` | Enroll Knative Serving in Istio ambient |
| `istio.ambient.mtls` | string | `STRICT` | `STRICT` or `PERMISSIVE` for the knative-serving namespace, when ambient is enabled |
| `istio.clusterLocalGateway.serviceType` | string | | `ClusterIP` or `LoadBalancer` for the cluster-local gateway (`knative-local-gateway`); unset leaves Istio's default (LoadBalancer) |
| `managementPolicies` | string[] | `["*"]` | Crossplane management policies |
| `helmProviderConfigRef.name` | string | `<clusterName>` | Helm ProviderConfig name |
| `helmProviderConfigRef.kind` | string | `ProviderConfig` | ProviderConfig or ClusterProviderConfig |
| `kubernetesProviderConfigRef.name` | string | `<clusterName>` | Kubernetes ProviderConfig name |
| `kubernetesProviderConfigRef.kind` | string | `ProviderConfig` | ProviderConfig or ClusterProviderConfig |
| `knativeOperator.name` | string | `knative-operator` | Helm release name |
| `knativeOperator.namespace` | string | `knative-operator` | Namespace |
| `knativeOperator.values` | object | `{}` | Helm values merged with defaults |
| `knativeOperator.overrideAllValues` | object | | Replaces all defaults |
| `knativeServing.enabled` | bool | `true` | Install Knative Serving |
| `knativeServing.name` | string | `knative-serving` | KnativeServing resource name |
| `knativeServing.namespace` | string | `knative-serving` | Namespace |
| `knativeServing.spec` | object | *(see defaults)* | Spec merged with defaults |
| `knativeServing.overrideAllSpec` | object | | Replaces all spec defaults |
| `knativeEventing.enabled` | bool | `true` | Install Knative Eventing |
| `knativeEventing.name` | string | `knative-eventing` | KnativeEventing resource name |
| `knativeEventing.namespace` | string | `knative-eventing` | Namespace |
| `knativeEventing.spec` | object | *(see defaults)* | Spec merged with defaults |
| `knativeEventing.overrideAllSpec` | object | | Replaces all spec defaults |
| `nats.enabled` | bool | `true` | Install NATS JetStream |
| `nats.name` | string | `nats` | Helm release name |
| `nats.namespace` | string | `nats` | Namespace |
| `nats.values` | object | `{}` | Helm values merged with defaults |
| `nats.overrideAllValues` | object | | Replaces all defaults |

## Istio ambient and mTLS

Both settings are opt-in; a stack that sets neither behaves as before.

```yaml
spec:
  istio:
    ambient:
      enabled: true        # mtls defaults to STRICT
    clusterLocalGateway:
      serviceType: ClusterIP
```

With `istio.ambient.enabled: true` the stack:

- labels the `knative-serving` namespace `istio.io/dataplane-mode: ambient`, so the activator, autoscaler and controllers talk mTLS through ztunnel;
- labels the Knative webhook pods `istio.io/dataplane-mode: none`. The API server calls them from outside the mesh, and they already serve TLS;
- applies a `PeerAuthentication` with mode `STRICT` in `knative-serving` (set `istio.ambient.mtls: PERMISSIVE` to leave it out).

The stack does not touch the namespaces your Knative Services live in. To get mTLS for a service, enroll its namespace:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-apps
  labels:
    istio.io/dataplane-mode: ambient
---
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: strict
  namespace: my-apps
spec:
  mtls:
    mode: STRICT
```

Nothing changes in the Knative Service itself. Requests then travel:

| Hop | Protection |
|-----|------------|
| Client → external Gateway | TLS, when the Gateway listener has a certificate |
| Gateway → activator or pod | Istio mTLS (HBONE) |
| Activator → pod | Istio mTLS |
| Autoscaler → pod (metrics) | Istio mTLS |
| In-cluster client → `knative-local-gateway` | **Plaintext** |

Things to know:

- **Set `istio.clusterLocalGateway.serviceType: ClusterIP` unless you want a load balancer for cluster-local routes.** On a single-node cluster (k3s, OrbStack) the default LoadBalancer never gets an address and cluster-local URLs do not work.
- **Cluster-local URLs are not authenticated by the mesh.** `http://<svc>.<ns>.svc.cluster.local` goes to the `knative-local-gateway` pods, and Istio never captures gateway pods in ambient. Any pod in the cluster can call a Knative Service through that gateway, mesh member or not. STRICT stops direct calls to the pods and the activator, not calls through the gateway. Callers that need an encrypted hop should use the service's external HTTPS hostname.
- **Pods see the gateway or the activator as the caller**, never the original client. An `AuthorizationPolicy` on a Knative Service's namespace can restrict callers to those identities, but cannot tell end clients apart. Use request-level authentication (JWT) for that.
- **Scrapers outside the mesh** (Prometheus, for example) cannot reach `knative-serving` pods under STRICT. Enroll the scraper's namespace or set `istio.ambient.mtls: PERMISSIVE`.
- **Eventing and NATS are not enrolled.** Only Serving has been verified in ambient.
- **The CNI plugin must run before containers start.** If Istio's CNI plugin is installed in a directory the container runtime does not read, pods join the mesh a moment after they start, and under STRICT each cold start fails its first request with a 502. On k3s the directory is `/var/lib/rancher/k3s/data/cni`.

The stack defaults select the latest compatible Knative Serving and net-gateway-api patches. The operator requires their major and minor versions to match; their patch versions can differ. To upgrade an existing installation across multiple minor versions, explicitly set `knativeServing.spec.version` to each intermediate minor in turn. An older explicit Serving version selects the matching net-gateway-api version by default. When an intermediate release has different Serving and net-gateway-api patch versions, supply `knativeServing.spec.additionalManifests` with the corresponding net-gateway-api release URL. Remove both overrides after reaching the default versions.

## Serving Defaults

When not overridden, Knative Serving is configured with:

- **Ingress:** Istio (`istio.ingress.networking.knative.dev`)
- **Pod features:** affinity, securityContext, nodeSelector, tolerations, topologySpreadConstraints
- **GC:** max 10 non-active revisions, retain 48h since creation, 15h since last active
- **TLS:** enabled when `certManager.enabled: true`
- **Domain:** configured when `hostedZone` is set

## Eventing Defaults

When not overridden, Knative Eventing is configured with:

- **Istio integration:** enabled
- **Default channel:** NATS JetStream (when `nats.enabled: true`)

## Status

| Field | Type | Description |
|-------|------|-------------|
| `status.ready` | bool | Overall readiness (all components healthy) |

## Development

```bash
make render        # Render all examples
make validate      # Validate against XRD schema
make test          # Run unit tests
make e2e           # Run E2E tests
```
