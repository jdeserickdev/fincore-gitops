# apps/

Application manifests, one folder per app, each with a `base/` and one
overlay per environment:

```
apps/fincore-web/
  base/                 what every environment shares
  overlays/dev/         what makes dev dev
  overlays/staging/
  overlays/prod/
```

Nothing here is applied directly. The GitOps engine is told which overlay to
apply for which environment (see the README at the repo root).
