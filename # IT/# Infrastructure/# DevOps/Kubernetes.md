# Kubernetes

Kubernetes (K8s) is an open-source production-grade orchestrating platform for placing & executing (not necessarily Docker) containers, enabling availability/flexility/scalability.
Based on an internal Google product called Borg open-sourced in 2014.

## Quick Tips

* Kubernetes is mature in Linux, less mature in Windows
* Can run on-premise, in public cloud or in a hybrid environment
* A CronJob has no container (hence no shell), but can be triggered manually (which creates a Job and a Pod)
* Implement Progressive Delivery via tools like Argo Rollouts or Flagger that automatically roll back if error rates spike
* Drawbacks = complexity (distributed system requires expertise to setup/operate), costs (high upfront cost, requires minimum level of resources to run & support all its features)
* Some complexity can be offloaded to a managed Kubernetes cloud service (eg Microsoft AKS, Amazon EKS, Google GKE) to avoid handling underlying infrastructure & expertise (eg setting up control plane, scaling, maintenance)

### Resources

* [Roadmap](https://roadmap.sh/kubernetes)
* [Tutorials](https://kubernetes.io/docs/tutorials) = includes a Basics in-depth interactive tutorial
* [Kelsey Hightower: Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
* [Microsoft Learn: What is Azure Kubernetes Service (AKS)?](https://learn.microsoft.com/en-us/azure/aks/what-is-aks)
* [Microsoft Learn: Introduction to Kubernetes](https://learn.microsoft.com/en-us/training/modules/intro-to-kubernetes)
* [Microsoft Learn: Core concepts for Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/aks/core-aks-concepts)
* [Microsoft Learn: Introduction to Azure Kubernetes Service](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-kubernetes-service)
* [Microsoft Learn: Quickstart: Deploy an Azure Kubernetes Service cluster using Azure portal](https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-portal)

## [Glossary](https://kubernetes.io/docs/reference/glossary)

* **Cluster** = a set of (worker) machines (ie nodes) that run containerized applications
* **ConfigMap** = API object to store non-confidential data in key-value pairs, consumed by pods as environment variables, CLI arguments, configuration files in a volume
* **Container Runtime** = runs containers effectively by managing their execution & lifecycle (pulls images from registry, start/stops containers, manages their resources)
* **Container Runtime Interface** (CRI) = main gRPC protocol for communication between kubelet & container runtime (implemented nnatively by eg containerd & CRI-O)
* **Container Storage Interface** (CSI) = standard API letting external storage systems (eg cloud provider disks, NFS) expose volumes to Kubernetes as drivers, without needing their code baked into K8s core
* **Control Plane** = central control system for nodes in a cluster, which creates/manages pods
  * **API Server** = primary interface between control plane & rest of cluster, and allows clients (admin UI & CLI) to interact with control plane & submit requests to manage cluster
    * **API Resource** = anything that can be created/managed through API server, as a resource type with its own schema
    * **API Group** = namespacing mechanism grouping related API Resources/versions (eg `apps/v1`, `batch/v1`, `networking.k8s.io/v1`), letting each evolve independently
      * **Core (Legacy) API Group** = the group with no name, served at `/api/v1` instead of `/apis/<group>/<version>` (eg Pod, Service, ConfigMap, Secret, Namespace, Node, PersistentVolume, PersistentVolumeClaim)
    * **Built-in Resource** = resource type shipped natively with Kubernetes & understood by every cluster out of the box, whether in the core group or a named one (eg Deployment, Job, Ingress are built-in but not in the core group) — as opposed to Custom Resource Definitions (CRD) which extend the API with new resource types
  * **Controller Manager** = runs controllers managing cluster state
    * **Deployment Controller** = manages rolling update & rollback of deployments
    * **Ingress Controller** = software that reads ingress resources & implements routing (eg *Traefik*, *Nginx Ingress Controller*)
    * **Replication Controller** = ensures designed number of pod replicas are running
* **CronJob** = a built-in K8s workload resource that creates/starts jobs on a repeated schedule
* **Deployment** = API object that manages a set of (replicated) Pods to run an application workload, usually one that doesn't maintain state (can be configured programmatically via Helm charts)
* **Dockershim** = was a translation layer built into kubelets that converted CRI calls into Docker API calls
* **etcd** = distributed key-value store to store all cluster (persistent) state, used by API server & other control plane components to store/retrieve cluster information
* **Horizontal Pod Autoscaling** = scale horizontally as neded by adding more nodes to a cluster
* **Ingress** = API object/resource acting like a reverse proxy/router deciding where (ie which service) to send inbound external HTTP requests based on rules traffic (host or path-based routing, TLS/SSL termination, à la YARP)
* **Kube** = informal shorthand for a cluster, a component or Kubernetes itself
* **kube-proxy** = network proxy that runs on each worker node to route traffic to correct pods, and provides load-balancing to make sure traffic is evenly distributed across pods
* **Kubelet** = daemon/Worker running on every worker node that ensures containers assigned to that node (described in PodSpecs) are running/healthy as K8s expects
  * They communicate with control plane to receive instructions on desired pods state
* **Kubernetes API** = application that serves functionality through a RESTful interface & stores cluster state
* **Namespace** = a way to divide cluster resource between teams or environments
* **Node** = (physical or virtual) machine/server in cluster that has daemons/services to host pods
* **Object** = an API entity/resource representing cluster state (or "record of intent")
  * Can be created via a declarative (YAML/JSON) manifest/configuration file that control plane will work to ensure it exists or imperatively (via `kubectl` commands), or via custom controllers/Helm charts
* **Orchestrator** = manages lifecycle & locations of various containers, with error control & restart capabilities (eg Azure Fabric Service, Docker Swarm, Kubernetes, Mesosphere)
* **PersistentVolume** (PV) = core API resource representing an actual piece of storage in the cluster (eg a cloud disk, NFS share), provisioned either statically by an admin or dynamically via a StorageClass, with a lifecycle independent of any pod
* **PersistentVolumeClaim** (PVC) = core API resource that is a user's request for storage (size, access mode, optional StorageClass), which gets bound 1:1 to a matching PV and is mounted into a pod like a Volume
* **Pod** = smallest & simplest deployable unit in a node, a shared (network namespace/IP address, storage volumes, lifecycle) execution context for a set of 1 upto N running containers
* **PodSpec** = specification within a pod manifest that defines containers/volumes/runtime configuration for that pod
* **Recreate** = another deployment strategy, which kills everything then start new pods
* **Replica** = running copy/duplicate of a pod (set) ready to go live at any given time that ensures high availability/scalability/fault tolerance/rolling updates/efficient resources distribution across nodes
* **ReplicaSet** = set of replicas
* **Rolling Update** = default deployment strategy that incrementally replaces old pods with new ones, ensuring an application remains available throughout update process
* **Scheduler** = schedules/makes decision about placing pods onto worker nodes in cluster according to available resources (eg current load)
* **Scheduling** = assigning a pod to a specific node in cluster
* **Secret** = stores sensitive information (eg passwords, OAuth tokens, SSH keys) in etcd (**unencrypted**) by default
  * **secretKeyRef** = field (under `env[].valueFrom` or `envFrom[].secretRef` in a PodSpec) that injects a single key from a Secret as a container's environment variable, instead of hardcoding the value in the manifest
* **Self-Healing** = auto-renew dead nodes
* **Service** = stable network endpoint (IP address & DNS name, with load balancing) for reaching (a logical set of) pods even as underlying pods are created/destroyed/rescheduled
  * **ClusterIP** = (default) exposeos service on internal IP within cluster (only reachable from inside cluster)
  * **ExternalName** = maps service to DNS name rather than a selector (acting as a CNAME record)
  * **LoadBalancer** = provisions an external load balancer (in cloud environments) that routes traffic to service
  * **NodePort** = exposes service on each node's IP at a static port (accessible from outside cluster via `<NodeIP>:<NodePort>`)
* **Service Mesh** = infrastructure layer that handls service-to-service communication and provides features like traffic management, observability, mutual TLS (eg Istio, Linkerd)
* **Volume** = directory containing data, accessible to containers in a pod to access/share data via filesystem

### Tools

* **Azure Kubernetes Service** (AKS) = Microsoft's managed Kubernetes service
* **ArgoCD** = blue-green
* **Argo Rollouts** = Kubernetes controller that provides advanced progressive deployment strategies (canary, blue-green), replacing standard Deployment resource with custom Rollout resource
* **containerd** = high-level container runtime (but lower-level daemon compared to Docker) that manages container lifecycle & sits between orchestrator & low-level runtimes (eg runc)
* **CRI-O** = lightweight container runtime built specifically for Kubernetes implementing CRI with minimal overhead
* **Flagger** = Kubernetes operator for progressive delivery, working alongside standard Deployments & manages canary resources automatically
* **kind** (Kubernetes in Docker) = primarily designed for testing Kubernetes itself, but may be used for local development or CI
* **Kustomize** = similar to Helm
* **Helm** = package manager & template engine for K8s (see [Helm](Helm.md))
* **Minikube** = cross-platform tool for running Kubernetes locally
* **Rancher** = open-source Kubernetes-as-a-service (eg to pilot AKS) management platform/GUI/API (on-prem, edge or cloud), with cluster lifecycle management, RBAC (role-based access control) & authentication, centralized upgrades
* **Spinnaker** = blue-green

## CLI (`kubectl`)

CLI for communicating with a cluster's control plane using Kubernetes API.

* `apply -f configmap.yaml` = deploy a configuration to a cluster so it matches its description
* `create` = create a resource imperatively (fails if it already exists, unlike `apply`)
  * `-f <file>` = create from a manifest file
  * `-n <namespace>` = namespace of a resource
  * `--dry-run=client -o yaml` = print generated manifest without creating it (handy to bootstrap a YAML file)
  * `deployment <name> --image=<image>` = create a Deployment running a given image
  * `secret generic <name> --from-literal=<key>=<value>` = create a Secret from a key/value pair
* `describe` = show detailed state of a resource, including its recent events
  * `pod <pod>` = describe a pod (eg status, restarts, probes, events)
    * `-n <namespace>` = namespace of a pod
  * `node <node>` = describe a node (eg capacity, allocated resources, conditions, pods running on it)
* `drain <node>` = evicts (ie rescheduled to other nodes if there are replicas) all pods from it so node can be taken offline for maintenance/upgrade/decommissioning/OS update
* `edit <resource> <name>` = open a live resource's manifest in default editor (`KUBE_EDITOR`/`EDITOR` env var), changes are applied on save/quit
  * `-n <namespace>` = namespace of a resource
* `exec <pod> -- <command>` = run a command inside a pod's container (eg `exec -it <pod> -- sh` for an interactive shell)
  * `-c <container>` = target container (defaults to first one in multi-container pods)
  * `-i` = keep stdin open
  * `-n <namespace>` = namespace of a pod
  * `-t` = allocate a TTY
* `get` = list resources
  * `pods` = list pods
    * `-A` = all namespaces
    * `-n <namespace>` = restrict to a given namespace
    * `-o wide` = add extra columns (eg pod IP, node it runs on)
    * `--field-selector spec.nodeName=<node>` = keep only pods running on a given node
  * `events` = list events
    * `-n <namespace>` = restrict to a given namespace
    * `--sort-by=.lastTimestamp` = order chronologically (most recent last), useful to troubleshoot scheduling/startup failures
* `logs <pod>` = print a pod's container logs
  * `-n <namespace>` = namespace of the pod
  * `--previous` = logs of the previous (eg crashed) container instance
  * `| Select-String <text>` = filter log lines containing text (PowerShell)
* `rollout` = manage rollouts of a resource (eg Deployment)
  * `restart deployment <deployment>` = restart all pods belonging to a Deployment
  * `undo deployment <deployment>` = roll back a previous rollout
* `top pod` = show pods CPU/memory usage (requires Metrics Server)
  * `-n <namespace>` = restrict to a given namespace
