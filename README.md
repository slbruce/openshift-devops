# openshift-devops

GitOps repository for standalone OpenShift cluster configuration via OpenShift GitOps (Argo CD) and ApplicationSets.

Each cluster runs its own Argo CD instance and syncs only its own tree under `clusters/<name>/`.

## Layout

```text
install/           Manual: OpenShift GitOps Operator + ArgoCD CR
bootstrap/         Manual once per cluster: root Application → appsets/<cluster>
appsets/           One ApplicationSet per cluster (git directory generator)
components/        Shared bases (operators + cluster-config)
  operators/         <product>/operator/
  cluster-config/    <feature>/instance/
clusters/          Thin per-cluster overlays (AppSet discovery roots)
  <cluster>/
    operators/         <product>/{operator,instance}/
    cluster-config/    <feature>/instance/   # refs components + patches
```

One AppSet per cluster watches `clusters/<name>/*/*/*` (both `operators/` and `cluster-config/`). Shared manifests live under `components/`; cluster folders are mostly `kustomization.yaml` + patches.

## Clusters

| Name | Bootstrap |
|------|-----------|
| prod | `bootstrap/prod.yaml` |
| nonprod | `bootstrap/nonprod.yaml` |
| lab | `bootstrap/lab.yaml` |

## Bootstrap (per cluster)

1. Apply `install/` (Operator, then Argo CD CR).
2. Set `REPO_URL` in bootstrap/appset manifests (search for `REPLACE_ME`).
3. Apply the matching bootstrap file, e.g. `oc apply -f bootstrap/prod.yaml`.

Adding a new leaf under `clusters/<name>/*/*/*` creates a new Application automatically. Put shared YAML in `components/`, then add a thin overlay folder for each cluster that should receive it.

## Sync waves (convention)

| Wave | Content |
|------|---------|
| 0 | `operators/*/operator` |
| 10 | Cluster fundamentals (`chrony`, `infra-nodes`, …) |
| 20 | `operators/*/instance` |
| 30 | Day-2 jobs (`etcd-backup`, …) |
