# TypeDB Community Edition on Kubernetes

Plain, commented manifests that run a single TypeDB CE 3.15 server. It has persistent storage, health probes, the admin password in a Secret, and nightly VolumeSnapshot backups. Read the files and adapt them. This is a reference, not an operator. CE is one node with no failover. For high availability, use TypeDB Enterprise or TypeDB Cloud.

| File | Contents |
|---|---|
| `statefulset.yaml` | The server: image, flags, probes, resources, 10Gi volume |
| `service.yaml` | `typedb` (ClusterIP: 1729 gRPC, 8000 HTTP, 4104 metrics) and the StatefulSet's headless Service |
| `secret.yaml` | The admin password |
| `set-password.yaml` | One-shot Job that rotates `admin` from the default password to the Secret's |
| `snapshot.yaml` | Nightly CronJob that snapshots PVC `data-typedb-0` |

## Prerequisites

The cluster needs Kubernetes 1.27 or later, a CSI driver that supports snapshots, the snapshot CRDs and controller (`kubectl get crd volumesnapshots.snapshot.storage.k8s.io`), and a default `VolumeSnapshotClass`. Most managed clusters provide all of these. If yours has no default class, annotate one with `snapshot.storage.kubernetes.io/is-default-class: "true"`, or set `volumeSnapshotClassName` in `snapshot.yaml`.

## Quick start

1. Set a password in `secret.yaml`.
2. Apply the manifests and wait for Ready:

```sh
kubectl apply -f kubernetes/
kubectl rollout status statefulset/typedb
kubectl wait --for=condition=complete job/typedb-set-password
```

## Connect

In the cluster, use `typedb.<namespace>.svc:1729` for drivers and Console, or `:8000` for HTTP. From your machine, port-forward first with `kubectl port-forward svc/typedb 1729 8000`:

```sh
curl -i localhost:8000/health                # 204
curl localhost:8000/v1/version               # {"distribution":"TypeDB CE","version":"3.15.0"}
curl -X POST localhost:8000/v1/signin -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<your password>"}'
```

## Configuration

Set server options as flags in the container `args` in `statefulset.yaml`. The flag names follow `config.yml`. Memory is governed by `--storage.rocksdb.cache-size` (default `1gb`) and `--storage.rocksdb.write-buffers-limit` (default `512mb`). The memory limit must be at least cache + write buffers, plus overhead dependent on the expected workload. These manifests allow 2 GiB of overhead, which gives 4Gi with the defaults. To turn off anonymous usage reporting, add `--diagnostics.reporting.metrics=false` and `--diagnostics.reporting.errors=false`.

## Password

TypeDB starts with `admin` / `password`. The `typedb-set-password` Job waits for the server, then changes the password to the Secret's value and verifies it. It is idempotent: if the Secret's password already works, it exits 0. Until the Job completes, the default password is valid. That window lasts a few seconds after the pod is Ready, and only from inside the cluster. The password is stored on the data volume, so restored snapshots keep the rotated password. To change it later, use Console or `PUT /v1/users/admin`, then update the Secret to match.

## Backup and restore

`snapshot.yaml` creates `data-typedb-0-<UTC timestamp>` every night at 03:00 UTC. To take one now, run `kubectl create job --from=cronjob/typedb-snapshot snap-now`. Snapshots are crash-consistent: the server is not paused, and on restore it recovers from its write-ahead log. Restore a snapshot only with the same storage backend and the same TypeDB version. To restore:

```sh
kubectl scale statefulset/typedb --replicas=0
kubectl delete pvc data-typedb-0
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: data-typedb-0}
spec:
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 10Gi}}
  dataSource: {apiGroup: snapshot.storage.k8s.io, kind: VolumeSnapshot, name: <snapshot>}
EOF
kubectl scale statefulset/typedb --replicas=1
```

Old snapshots are not deleted. Prune them with `kubectl delete volumesnapshot <name>`, or use SnapScheduler or Velero for retention. To move data between TypeDB versions or clusters, or into TypeDB Cloud, use Console's `database export` and `database import` instead.

## Upgrading

Take a snapshot, change the image tag in `statefulset.yaml`, and `kubectl apply`. To roll back, restore the snapshot with the old tag.

## Monitoring

Prometheus metrics are served at `:4104/diagnostics` without authentication. The pod has `prometheus.io/*` annotations for annotation-based scraping. With Prometheus Operator, add a ServiceMonitor that selects `app.kubernetes.io/name: typedb` and scrapes port `diagnostics` at path `/diagnostics`.

## Exposing externally

These manifests do not expose TypeDB outside the cluster. To do so, turn on TLS with the `--server.encryption.*` flags, because credentials are otherwise sent in plaintext. Then add a Service of `type: LoadBalancer` for ports `grpc` and `http`. This creates a TCP load balancer, which passes gRPC and HTTP through unchanged. Don't expose `diagnostics`, which has no authentication.
