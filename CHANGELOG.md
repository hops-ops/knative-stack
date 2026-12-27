### What's changed in v1.9.0

* chore(deps): update helm release nats to v2.15.4 (#34) (by @renovate[bot])

  Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

* feat: opt-in Istio ambient mTLS for Knative Serving (#32) (by @patrickleet)

  * feat: Istio ambient mTLS for Knative Serving, ClusterIP local gateway

  Add spec.ambient (enabled, mtls). By default the knative-serving
  namespace is enrolled in ambient with a STRICT PeerAuthentication and
  the Knative webhook pods are kept out of the mesh. The local gateway
  becomes a ClusterIP Service on the Istio class and loses its listener
  hostname so short service hosts route.

  fix: keep composed resources rendered once they exist. A readiness
  gate dropped KnativeServing while the operator Release upgraded, which
  uninstalled Knative Serving.

  fix: pin the Serving version and the net-gateway-api manifest to one
  value. Operator 1.23.1 rejected the 1.21.0 manifest.

  Implements [[tasks/knative-ambient-gateway-api]]

  * refactor: nest ambient settings under spec.istio

  spec.ambient becomes spec.istio.ambient so the field says which mesh
  it configures. No behaviour change.

  Implements [[tasks/knative-ambient-gateway-api]]

  * feat: make Istio ambient and the ClusterIP local gateway opt-in

  istio.ambient.enabled now defaults to false, and the local gateway
  Service type is only set when istio.localGateway.serviceType is given.
  A stack that sets neither renders no new resources.

  Implements [[tasks/knative-ambient-gateway-api]]

  * refactor: rename istio.localGateway to istio.clusterLocalGateway

  "local" is Knative's word for cluster-local; on its own it reads as a
  hops-local setting.

  Implements [[tasks/knative-ambient-gateway-api]]


See full diff: [v1.8.0...v1.9.0](https://github.com/hops-ops/knative-stack/compare/v1.8.0...v1.9.0)
