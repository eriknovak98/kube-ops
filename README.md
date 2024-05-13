kube-ops
========

Kubernetes operations (2024): one repo that holds
the whole cluster state, applied with argocd.

Layout
------
    helmfile.yaml         app-of-apps: lists apps
    apps/<name>/          one dir per app:
                          values.yaml + Chart
    cron/                 k8s cronjobs (certs,
                          backups, cleanup)
    manifests/            raw yaml (ingress,
                          networkpolicies)

Flow
----
    git push -> argocd sync -> helmfile rendered
    by the argocd helmfile plugin

No kubectl apply in CI: argocd is the single
writer. If it is not in argocd, it is not deployed.
