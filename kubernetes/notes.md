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
