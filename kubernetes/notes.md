# Notes

## Deploy Otel Collector

```
kubectl apply -f kubernetes/observability/otel-collector.yaml
```

```
kubectl -n observability rollout status deployment/otel-collector
kubectl -n observability get pods,services
kubectl -n observability logs -f deployment/otel-collector
```

### Configure the Docker Hub imagePullSecret

```
for namespace in auth-app event-app user-app post-app; do
  kubectl create namespace "$namespace" \
    --dry-run=client -o yaml |
    kubectl apply -f -

  kubectl create secret generic dockerhub-regcred \
    --namespace "$namespace" \
    --from-file=.dockerconfigjson="$HOME/.docker/config.json" \
    --type=kubernetes.io/dockerconfigjson \
    --dry-run=client -o yaml |
    kubectl apply -f -
done
```

## Auth app

### Create JWT secret

```
kubectl -n auth-app create secret generic auth-secret \
  --from-literal=JWT_SECRET='replace-with-a-strong-secret'
```

### Create namespace

```
kubectl apply -f kubernetes/namespaces.yaml
```

### Deploy auth app

```
kubectl apply -f kubernetes/auth-app
```

```
kubectl -n auth-app rollout status deployment/auth-app
kubectl -n auth-app port-forward service/auth-app 11000:11000
```

### Generate traffic

From another terminal:

```
curl http://localhost:11000/
```

The collector log should report received spans.

## Deploy Tempo and verify an Auth trace

Tempo runs as a single replica in `observability`. Its ClusterIP Service accepts OTLP gRPC on `4317` and serves the query API on `3200`. The lab uses a disk-backed `emptyDir` volume, so trace data is lost when the Tempo Pod is replaced.

From the repository root on EC2, check that `kubectl` is pointed at the lab cluster and deploy Tempo into the existing `observability` namespace.

```bash
kubectl config current-context
kubectl apply -f kubernetes/observability/tempo.yaml
kubectl -n observability rollout status deployment/tempo --timeout=180s
```

Apply the Collector config and restart the Deployment so it reads the updated ConfigMap. It will continue to report batches to the debug exporter and also send them to `tempo:4317`.

```bash
kubectl apply -f kubernetes/observability/otel-collector.yaml
kubectl -n observability rollout restart deployment/otel-collector
kubectl -n observability rollout status deployment/otel-collector --timeout=120s
```

Keep these port-forwards running in separate EC2 terminals.

```bash
kubectl -n auth-app port-forward service/auth-app 18000:11000
```

```bash
kubectl -n observability port-forward service/tempo 13200:3200
```

Send an Auth request with a fresh W3C `traceparent` header from another Bash session. The two random IDs are generated with `openssl`. Knowing the trace ID lets you pick your request out of the probe traffic.

```bash
trace_id=$(openssl rand -hex 16)
parent_span_id=$(openssl rand -hex 8)
curl -fsS http://127.0.0.1:18000/ \
  -H "traceparent: 00-${trace_id}-${parent_span_id}-01"
printf '\nTrace ID: %s\n' "$trace_id"

curl -fsS --retry 6 --retry-all-errors --retry-delay 2 \
  "http://127.0.0.1:13200/api/v2/traces/${trace_id}"
```

A successful lookup should return spans with the `auth-service` resource. The retries give the SDK and Collector time to export their batches.

To watch the Collector receive spans, run `kubectl -n observability logs -f deployment/otel-collector`. The default `basic` verbosity prints batch counts. To match the exact ID, temporarily set the debug exporter's verbosity to `normal`, reapply and restart the Collector, send a new request, and search its logs for that request's trace ID. Switch back to `basic` after the check.

When Grafana runs inside the cluster, use `http://tempo.observability:3200` as its Tempo data source URL. In Explore, select Tempo and paste the same trace ID into the Trace ID query.
