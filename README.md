# REST Microservices App

## Kubernetes deployment

The [Kubernetes runbook](kubernetes/notes.md) covers deploying Auth, the OpenTelemetry Collector, Tempo, and MongoDB on the EC2 lab cluster.

For MongoDB, follow the [deployment and verification steps](kubernetes/notes.md#deploy-mongodb). They cover creating `mongo-secret`, applying the Service and StatefulSet, and checking Pod readiness, storage, and database authentication.
