# fincore-gitops (Argo CD)

The desired state of everything inside the `aks-fincore` cluster. If it isn't
in this repo, it shouldn't be in the cluster, and the next rebuild will prove it.

## How the cluster reads this repo

```
Terraform (20-gitops-bootstrap) creates one Application: root
  root watches argocd/  (recursively)
    argocd/projects/*.yaml   AppProjects: who may deploy what, where
    argocd/apps/*.yaml       Applications: "apply this folder to that namespace"
      platform  ->  platform/          namespaces, gateway, guardrails
      (yours)   ->  apps/fincore-web/overlays/<env>
```

This is the app-of-apps pattern: one Application whose job is to create the
other Applications. Adding an app means committing a file, never running a command.

## Ownership

| Path | Owner | Notes |
| --- | --- | --- |
| `argocd/projects/` | Platform | Team boundaries |
| `platform/` | Platform | Cluster-wide building blocks |
| `apps/<app>/` | The app's team | Manifests and per-environment overlays |

## Rules

1. Every change is a pull request, and the `validate` check must pass.
2. `kubectl` is for reading and debugging. Changes made with it are drift,
   and self-heal will undo them.
3. Image tags are immutable git SHAs. Never `latest`.

## First-time setup

Replace `YOUR_GITHUB_USER` in `argocd/` with your GitHub username:

```bash
grep -rl YOUR_GITHUB_USER argocd | xargs sed -i "s/YOUR_GITHUB_USER/<your-user>/g"
```
