# Podman

Daemonless, rootless-capable container engine (written in Go, by Red Hat) to build, run & manage OCI containers/pods, with a CLI mostly compatible with Docker's.

## Quick Tips

* [Podman docs](https://docs.podman.io)
* Similar alternative = Docker (daemon-based)
* Docker-compatible CLI, so `alias docker=podman` usually works
* On Windows/macOS, containers run in a Linux VM (`podman machine`, via WSL 2 on Windows)

## Glossary

* **Daemonless** = no background service, each `podman` command forks containers directly as child processes (no single point of failure/root daemon)
* **Pod** = group of containers sharing namespaces (network, IPC…), same concept as Kubernetes pods
* **Quadlet** = declare containers/pods as systemd units (eg *.container* files) instead of running a daemon
* **Rootless** = containers run under a regular user (user namespaces), without root privileges

### Tools

* **Buildah** = tool to build OCI images (used by `podman build`)
* **Skopeo** = tool to inspect/copy images between registries

## CLI (`podman`)

* `build -t <name> .` = build image from a *Containerfile* (or *Dockerfile*)
* `generate kube <pod>` = export container/pod as Kubernetes YAML
* `kube play <file>` = run containers/pods from Kubernetes YAML
* `machine` = manage Linux VM used on Windows/macOS
  * `init` = create VM
  * `start`/`stop` = start/stop VM
* `ps` = list containers
  * `-a` = include stopped containers
* `pod` = manage pods
  * `create` = create a pod
  * `ps` = list pods
* `pull <image>` = download image
* `run <image>` = run container
  * `-d` = detached
  * `-p <host>:<container>` = publish port
  * `--rm` = remove container on exit
