# Manual install (per cluster)

Apply in order. Do **not** manage these with ApplicationSets.

1. `oc apply -f subscription.yaml`
2. Wait until the OpenShift GitOps Operator is ready.
3. `oc apply -f argocd.yaml`
4. Wait until the Argo CD instance is available.
5. `oc apply -f argocd-controller-cluster-admin.yaml` — gives the application controller cluster-admin (needed to manage the cluster).
6. Apply the cluster bootstrap Application from `../bootstrap/`.
