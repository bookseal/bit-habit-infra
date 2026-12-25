# Ingress metrics pilot

Use the existing Traefik Prometheus exporter as the first target and keep
Gatus for availability checks. The pilot counts traffic handled by Traefik.
It cannot measure application internals, calls that bypass ingress or users'
end-to-end latency.

1. Inspect the installed Traefik release. Enable its internal metrics
   entrypoint on 9100 with Prometheus service labels enabled and verify
   the **actual** pod label and port match the selector below. Never replace
   the cluster's Helm values with an example or expose this port publicly.
2. On a test cluster, inspect `kubectl diff -f pilot.yaml` and apply the
   reviewed objects. Confirm the metrics Service has endpoints and restrict
   access with the cluster's existing network policies. The pilot keeps six
   hours of ephemeral samples. A restart clears them.
3. Forward `kubectl -n kube-system port-forward svc/ingress-pilot 9090:9090`.
   In Prometheus, check `up{job="traefik"} == 1`, then inspect
   `count by (service) (traefik_service_requests_total)`. With multiple
   Traefik replicas use per-pod discovery instead of this single-node pilot.
4. Add the internal Prometheus URL
   `http://ingress-pilot.kube-system.svc:9090` to an existing Grafana, import
   `dashboard.json` and choose the source and an observed service. Generate
   test requests through ingress. Check rate, 5xx fraction and p50/p95/p99
   after two scrape intervals. Empty panels require verification of the
   histogram series and service labels. No traffic is not zero latency.
5. Remove the pilot with `kubectl delete -f pilot.yaml` after the trial.
   Node and pod saturation require separate kubelet and kube-state-metrics
   collection. This pilot grants no cluster read permissions.
