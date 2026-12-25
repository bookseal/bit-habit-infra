# Reference only · inactive ArgoCD examples

Decision proposal for #3: keep manual deployment for the current single-node,
single-operator environment. A controller, separate authentication and ingress
add maintenance work. Repeating a reviewed apply restores declared fields at
deployment time, but drift can persist between deployments.

Both examples use the `.yaml.example` suffix so recursive Kubernetes manifest
discovery skips them. Never apply this folder as a live deployment. To try the
[walkthrough](../../docs/argocd-guide.md), copy the examples to an isolated
training cluster, review repository permissions, namespace, hosts and project
scope, then rename the copies. Do not reuse production secrets.

Reconsider when multiple operators need a shared audit trail, when drift
between releases causes outages, or when the cluster count grows.
