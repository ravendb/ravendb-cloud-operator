# RavenDB Cloud Operator

Manage [RavenDB Cloud](https://cloud.ravendb.net) clusters as Kubernetes
objects. Create a cluster from a manifest, or take over one that already
exists, and get its URLs and client certificate in a Secret your applications
mount.

The clusters run in RavenDB Cloud. For RavenDB running on your own Kubernetes
nodes, see [ravendb-operator](https://github.com/ravendb/ravendb-operator).

## What the chart installs

- The operator `Deployment` and its `ServiceAccount`.
- The CRDs `CloudAccount`, `CloudCluster` and `CloudClusterRestart`
  (`cloud.ravendb.net/v1`).
- The operator's permissions: a `ClusterRole`, or a `Role` in one namespace
  when `watchNamespace` is set, and a `Role` for leader election.
- A metrics `Service`, when `metrics.enabled` and `metrics.service.enabled`
  are set.

The operator has no admission webhooks, so it needs no cert-manager.

## Prerequisites

- Kubernetes 1.29 or newer, and Helm.
- Outbound HTTPS from the operator to `api.cloud.ravendb.net`.
- A RavenDB Cloud API key, created in the portal under Account, API Keys.

## Installing

```bash
helm repo add ravendb-cloud-operator https://ravendb.github.io/ravendb-cloud-operator/helm
helm install ravendb-cloud-operator ravendb-cloud-operator/ravendb-cloud-operator \
  --namespace ravendb-cloud-operator-system --create-namespace
```

Add `--version` to pin a release. The chart pins the operator image of its own
release.

Where one namespace holds the accounts and clusters, keep the operator to it.
It then reads and writes Secrets in that namespace only:

```bash
helm install ravendb-cloud-operator ravendb-cloud-operator/ravendb-cloud-operator \
  --namespace ravendb-cloud-operator-system --create-namespace \
  --set watchNamespace=apps
```

## Values

| Value | Default | Does |
|---|---|---|
| `watchNamespace` | empty, every namespace | keep the operator to one namespace; its permissions follow |
| `rbac.scope` | empty, follows `watchNamespace` | force `cluster` or `namespace` permissions |
| `metrics.enabled` | `false` | serve metrics, over HTTPS with authentication by default |
| `logging.level` | `info` | `debug` adds every call to RavenDB Cloud |
| `imagePullSecrets` | none | pull from a private registry or a mirror |
| `extraEnv` | none | extra environment, such as a proxy |

[`values.yaml`](https://github.com/ravendb/ravendb-cloud-operator/blob/main/charts/ravendb-cloud-operator/values.yaml)
documents every value. Run one replica: with two, only one acts at a time and
the other stands by.

## A first cluster

Put the API key in a Secret, typed at a prompt so it stays out of shell history:

```bash
kubectl create namespace apps
read -rsp 'RavenDB Cloud API key: ' key && echo
printf 'apiVersion: v1\nkind: Secret\nmetadata: {name: ravendb-cloud-api-key, namespace: apps}\nstringData: {apiKey: "%s"}\n' "$key" |
  kubectl create -f -
unset key
```

Then an account and a cluster:

```yaml
apiVersion: cloud.ravendb.net/v1
kind: CloudAccount
metadata:
  name: ravendb-cloud
  namespace: apps
spec:
  apiKeySecretRef:
    name: ravendb-cloud-api-key
  defaults:
    provider: AWS
    region: eu-central-1
    allowedIPs: ["203.0.113.0/24"]   # the addresses your applications connect from
---
apiVersion: cloud.ravendb.net/v1
kind: CloudCluster
metadata:
  name: orders-dev
  namespace: apps
spec:
  accountRef:
    name: ravendb-cloud
  tier: Development
```

```
$ kubectl -n apps get cloudcluster
NAME         STATUS    CHANGES   TIER          REGION         NODES   AGE
orders-dev   Running   Applied   Development   eu-central-1   1       6m
```

The cluster's URLs and client certificate are in the Secret
`orders-dev-connection`. If a cluster named `orders-dev` already runs in the
account, the object takes it over instead of creating a second one, and only
observes it until the manifest claims it.

The cluster is billed until it is terminated, and deleting the object leaves
it running. [Deleting](https://github.com/ravendb/ravendb-cloud-operator/blob/main/docs/how-to-use/deleting.md)
covers both.

## Upgrading

Helm installs the CRDs from the chart once, and never upgrades them. Apply the
new ones yourself, then upgrade:

```bash
helm repo update ravendb-cloud-operator
helm show crds ravendb-cloud-operator/ravendb-cloud-operator --version <new> | kubectl apply --server-side -f -
helm upgrade ravendb-cloud-operator ravendb-cloud-operator/ravendb-cloud-operator --version <new> \
  --namespace ravendb-cloud-operator-system
```

## Uninstalling

`helm uninstall` removes the operator and leaves the CRDs and every object, so
an object deleted afterwards waits for an operator that is not coming. To
remove everything:

1. Delete the CloudClusters while the operator still runs. With
   `deletionPolicy: Retain`, the default, the clusters keep running.
2. Delete the CloudAccounts.
3. `helm uninstall ravendb-cloud-operator -n ravendb-cloud-operator-system`.
4. Delete the CRDs:
   `kubectl delete crd cloudaccounts.cloud.ravendb.net cloudclusters.cloud.ravendb.net cloudclusterrestarts.cloud.ravendb.net`.

## Documentation

- [How to use it](https://github.com/ravendb/ravendb-cloud-operator/tree/main/docs/how-to-use):
  installing, accounts, clusters, taking over, connecting an application,
  restarting a node, deleting, status and monitoring.
- [Examples](https://github.com/ravendb/ravendb-cloud-operator/tree/main/examples):
  a manifest for each.
- [SECURITY.md](https://github.com/ravendb/ravendb-cloud-operator/blob/main/SECURITY.md):
  the security model and the operator's permissions.
