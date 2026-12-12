# Notes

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
