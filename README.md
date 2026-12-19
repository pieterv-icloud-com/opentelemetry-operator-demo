# OpenTelemetry Operator Demo

[![Open in Dev Container](https://img.shields.io/badge/VS%20Code-Open%20in%20Dev%20Container-blue?logo=visualstudiocode)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/pieterv-icloud-com/opentelemetry-operator-demo)

A local Kubernetes demo environment for exploring the [OpenTelemetry Operator](https://opentelemetry.io/docs/platforms/kubernetes/operator/) and
the [OpenTelemetry Demo](https://opentelemetry.io/docs/demo) application. The cluster and its add-ons are managed with
`kind`, Argo CD, Helm, and Kustomize. The observability stack includes
Prometheus/Grafana, Loki, Tempo, Pyroscope (fed by an eBPF profiler), and
Jaeger.

## Getting started

This setup uses rootful Podman on the host. Kernel symbol addresses are hidden
from rootless containers, which breaks the eBPF profiler (see
[opentelemetry-ebpf-profiler#2122](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/issues/2122)).

### Host setup (run on the host, not in the Dev Container)

1. **Install rootful Podman** and make sure it runs as root through systemd.

2. **Enable the system Podman API socket:**

   ```sh
   sudo systemctl enable --now podman.socket
   ```

   This creates `/run/podman/podman.sock`, which is owned by `root:root` by
   default.

3. **Create the `podman` group and add your user to it.** The Dev Container
   mounts the socket and runs as your user, so your user must be in the group
   that owns the socket:

   ```sh
   sudo groupadd --force podman
   sudo usermod -aG podman "$USER"
   ```

4. **Give the socket to the `podman` group.** Add an override to the socket
   unit:

   ```sh
   sudo systemctl edit podman.socket
   ```

   Add these lines in the editor that opens, then save and exit:

   ```ini
   [Socket]
   SocketGroup=podman
   SocketMode=0660
   ```

   Restart the socket and confirm the group:

   ```sh
   sudo systemctl restart podman.socket
   ls -l /run/podman/podman.sock
   ```

   The group column should show `podman`.

5. **Log out and back in.** Group membership is read at login, so the change
   does not apply to your current session until you do this. To check it, run
   `id -nG` and confirm `podman` is listed.

6. **Check that the API responds** as your user:

   ```sh
   podman --remote --url unix:///run/podman/podman.sock info >/dev/null && echo OK
   ```

   This needs the `podman` CLI on the host. If it is missing, skip this step
   and rely on the check in `cluster-create`.

The `cluster-create` recipe needs no other host changes. It adds its own
`iptables` rules through the socket, and those rules are not saved across
reboots. After a reboot, run `just cluster-create` again to recreate the
cluster and restore them.

Then open this repository and choose **Reopen in Container**, or **Rebuild
Container** if it is already open. The Dev Container mounts
`/run/podman/podman.sock`, and the `podman` group is added to the container
user through `--group-add=keep-groups`. The mounted socket grants control over
the host's containers, so only give this group to users you trust with root on
the host.

`cluster-create` ensures `kernel.kptr_restrict=1` is recorded in the dev
container's `/etc/sysctl.d/99-kptr-restrict.conf`. This does not change the host
kernel setting; the dev container cannot apply host-level sysctls. The eBPF
profiler Collector runs privileged with the host PID namespace so it can read
kernel symbol addresses.

Project tasks are available both as `just` recipes and as VS Code tasks. Run
them from the terminal with `just <task-name>`, or choose **Terminal > Run
Task** in VS Code. The `cluster-create` task runs `gh-auth`; if GitHub CLI
(`gh`) is not already authenticated, it starts `gh auth login` and configures
Git access. Cluster bootstrap uses the authenticated GitHub username and token
to create Argo CD repository credentials; do not add a token to repository
files.

Create the local cluster and bootstrap Argo CD by running `cluster-create`:

```sh
just cluster-create
```

The task checks the host Podman socket before deleting an existing cluster.
It then runs a privileged container on the host, through the rootful Podman
socket, to add `iptables` `FORWARD` accept rules for the kind bridge. This lets
nodes pull images when the host's default `FORWARD` policy is `DROP`. The
kubeconfig points at `https://host.containers.internal:6443`, the API server
port published on the host, so the dev container can reach the cluster.

Argo CD then deploys the applications defined under `environments/`. Its Git
source tracks the current branch by default (`CLUSTER_BRANCH`), so that branch
must be available in the configured Git remote for Argo CD to sync it.

## Accessing the demo site

Podman network addresses are not necessarily reachable from the host.
After ingress-nginx is deployed, forward its service from the Dev Container:

```sh
kubectl -n ingress-nginx port-forward svc/ingress-nginx-controller 8080:80
```

Add the following entry to your local machine's hosts file to access the demo
site at <http://otel-demo.local:8080>:

```text
127.0.0.1 otel-demo.local
```

On Linux and macOS, the hosts file is `/etc/hosts`. On Windows, it is
`C:\Windows\System32\drivers\etc\hosts`. Save the file with administrator
privileges if prompted.

> **Warning:** `cluster-create` runs `cluster-delete` first. It deletes an
> existing `kind` cluster with the configured name before creating it again.
> Kubernetes resources and data in that cluster will be lost.

## Project tasks

Each task is available as both a `just` recipe and a VS Code task. VS Code task
labels match the names below; to list recipes in the terminal, run `just
--list`.

| Task | Description |
| --- | --- |
| `gh-auth` | Check GitHub CLI authentication; start login and set up Git authentication if needed. |
| `cluster-create` | Recreate the `kind` cluster, start `cloud-provider-kind`, install Argo CD, and apply the bootstrap manifests. |
| `cluster-delete` | Stop the local cloud provider and delete the configured `kind` cluster. |
| `cluster-provider` | Start `cloud-provider-kind` for the configured cluster. |
| `cluster-argocd` | Print the initial Argo CD admin credentials and port-forward its UI to <http://localhost:8082>. |
| `cluster-grafana` | Print the Grafana credentials and port-forward Grafana to <http://localhost:3000>. |
| `cluster-jaeger` | Port-forward Jaeger to <http://localhost:16686>. |
| `cluster-load-generator` | Port-forward the OpenTelemetry Demo load generator to <http://localhost:8089>. |
| `cluster-flagd-ui` | Port-forward the feature-flag configurator to <http://localhost:4000>. |
| `cluster-k9s` | Open K9s for all namespaces. |

The port-forward recipes run in the foreground; leave their terminal sessions
running while using the corresponding UI. Stop a port-forward with `Ctrl+C`.

## Repository layout

- `environments/bootstrap/` — Argo CD configuration, project, repository
  credentials, and applications.
- `environments/overlays/` — Helm-backed infrastructure and demo applications.
- `environments/annotations/` — OpenTelemetry Collector configuration
  (including the eBPF profiler Collector), permissions, Jaeger configuration,
  and Grafana dashboards.
- [`docs/architecture.md`](docs/architecture.md) — telemetry data flow through
  the demo and observability stack.
- `kind-config.yaml` — Local Kubernetes cluster configuration.
- `justfile` — Setup, cluster lifecycle, and port-forward recipes.
- `secretspec.toml` — SecretSpec mappings for the Grafana credentials.
- `.mcp.json` — Grafana MCP server configuration.
- `.devcontainer/` — VS Code Dev Container tooling, initialization, and
  SecretSpec setup.
- `.github/` — Dependabot configuration for Dev Container updates and agent
  skills, including the Helm chart update checker.
- `.vscode/tasks.json` — VS Code tasks for the `just` recipes.
- `AGENTS.md` — Instructions for AI agents working in this repository.

## Cleaning up

Delete the local cluster when finished:

```sh
just cluster-delete
```
