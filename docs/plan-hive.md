# Hive demo repo

- We want to create a hive-demo github repository to demo hive functionality.
- Use the https://github.com/pieterv-icloud-com/opentelemetry-operator-demo.git repo as a template.
- The hive configuration is located at https://github.com/hivecommons/hive/tree/v5/src/deploy/k8s. - Use this to configure the argocd application.
- The hive-demo application and configurations should be called hive-demo.

## Plan

### Approach

Create `pieterv-icloud-com/hive-demo` from this repo as a GitHub template. Add an Argo CD `hive-demo` Application that pulls Hive directly from `hivecommons/hive` (`v5`, `src/deploy/k8s`) as a remote Kustomize source, not a vendored copy. Remove the OpenTelemetry demo stack. Rename everything to `hive-demo`.

### Confirmed decisions

- Repo creation: `gh repo create pieterv-icloud-com/hive-demo --template pieterv-icloud-com/opentelemetry-operator-demo`.
- Argo CD scope: new `environments/overlays/hive-demo` plus matching bootstrap entries in the new repo.
- Hive source: `repoURL: https://github.com/hivecommons/hive.git`, `targetRevision: v5`, `path: src/deploy/k8s`.
- Demo stack: excluded. OTel overlays, annotations, dashboards, and their bootstrap apps are not carried over.

### Files to change (hive-demo repo)

- `environments/bootstrap/local/argocd-applications.yaml`: replace the two `opentelemetry-operator-demo-*` Applications with one `hive-demo` Application (sync-wave 1, same `syncPolicy` and `CreateNamespace=true`).
- `environments/bootstrap/local/argocd-projects.yaml`: rename the AppProject to `hive-demo` and add `https://github.com/hivecommons/hive.git` to its allowed source repos.
- `environments/bootstrap/local/argocd-cm.yaml`, `argocd-credentials.yaml`: rename references and point the repo URL at `pieterv-icloud-com/hive-demo.git`.
- `environments/bootstrap/local/kustomization.yaml`: keep only the resources still in use.
- `environments/overlays/hive-demo/`: new overlay with the Hive Application wiring. Remove the OTel components in `environments/overlays/local/`.
- `environments/annotations/`: remove.
- `README.md`, `AGENTS.md`, `docs/architecture.md`, `justfile`: update for Hive demo scope and remove recipes for removed components.
- `secretspec.toml`, `kind-config.yaml`: keep if Hive needs them, otherwise trim.
- This file (`docs/plan-hive.md`): keep as the requirements record and mark it implemented when done.

### Todos

1. `create-repo`: create `pieterv-icloud-com/hive-demo` from the template.
2. `inspect-hive-manifests` (after create-repo): read `hivecommons/hive` v5 `src/deploy/k8s/kustomization.yaml` and its resources. Identify namespace, secret, PVC, RBAC, and node-prep requirements.
3. `argo-app-hive` (after inspect-hive-manifests): add the `hive-demo` Application with the remote Kustomize source and allow the source repo in the AppProject.
4. `prune-demo-stack` (after argo-app-hive): remove OTel overlays, annotations, dashboards, and bootstrap entries.
5. `rename-hive-demo` (after prune-demo-stack): rename remaining `opentelemetry-operator-demo` references.
6. `docs-update` (after rename-hive-demo): update README, AGENTS.md, architecture doc, and justfile.
7. `validate` (after rename-hive-demo): run `kustomize build` on bootstrap and overlay paths, and validate Application YAML.
8. `push-and-verify` (after validate and docs-update): commit, push, and confirm Argo CD syncs `hive-demo` on the kind cluster.

### Risks and notes

- Remote Kustomize requires the cluster to reach GitHub over HTTPS. `hivecommons/hive` must be public, or repo credentials must be added.
- Check Hive's `secret.yaml` and `namespace.yaml` for placeholder values before syncing. Do not commit real secrets.
- Keep the `$CLUSTER_BRANCH` and `$CLUSTER_ENVIRONMENT` substitutions, or replace them with concrete values in the new repo.
- A template-created repo is independent. Later changes to this repo do not propagate to hive-demo.
