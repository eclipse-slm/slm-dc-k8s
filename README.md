# Eclipse SLM capability: Kubernetes cluster (kubeadm)

This repository is a deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm). It sets up a
highly available Kubernetes cluster with `kubeadm` (several control plane masters behind an HAProxy load balancer),
scales its workers up and down and deploys / undeploys services on it from Kubernetes manifest files. Instead of
installing a cluster, an existing Kubernetes cluster can be added by its kubeconfig (the INSTALL action can be skipped).

### Cluster member types

| Member type (inventory group) | Name in the SLM | Minimum number | Scalable |
|---|---|---|---|
| `k8s_master` | Control-Plane Master | 3 | no |
| `k8s_node` | Worker | 1 | yes |
| `haproxy` | External Proxy | 1 | no |

The first host of `k8s_master` initialises the cluster; the first host of `haproxy` is the control plane endpoint
(`<its default IPv4 address>:6443`).

### Actions

- **INSTALL** (`install.yml`, role `setup`), on Ubuntu 22.04 / 24.04 only (other distributions fail early with a clear
  message; the hosts must use cgroup v2; molecule scenario: Ubuntu 22.04):
  - masters and workers: Docker with the role `docker`
    ([eclipse-slm/slm-ansible-role-docker](https://github.com/eclipse-slm/slm-ansible-role-docker) 1.0.11), kernel
    modules `overlay` and `br_netfilter`, sysctl settings, swap disabled, `kubelet`, `kubeadm`, `kubectl` 1.36
    (`kubernetes_version`, latest patch release) from the apt repository `pkgs.k8s.io`; container runtime is containerd
    (package `containerd.io` 2.x from the Docker role; `/etc/containerd/config.toml` is rewritten from
    `containerd config default` with `SystemdCgroup = true` and the pause image of kubeadm as sandbox image, then
    containerd is restarted); `crictl` is configured for containerd,
  - `haproxy`: HAProxy as TCP load balancer on port 6443 for the API servers of all masters,
  - first master: `kubeadm init` (kubeadm config API `v1beta4`, control plane endpoint: the HAProxy host, pod CIDR
    `10.244.0.0/16`), Flannel v0.28.11 as pod network (VXLAN, UDP port 8472 must be open between all nodes), pods
    allowed on the masters, `krew` and `helm` (v4.3.2); the other masters join as control plane, the workers as nodes
    and are labelled `kubernetes.io/role=worker`. The Kubernetes Dashboard is no longer installed by default (see below).

  Join tokens and certificate keys are never logged (`no_log`). Result: the kubeconfig `/etc/kubernetes/admin.conf` of
  the first master as secret output `kube_conf` (`set_stats` key `slm_secret_outputs.kube_conf`); the SLM stores it in
  Vault (`resources/<clusterId>`).

  Skipping INSTALL (adding an existing cluster): the action is `skipable`; its config parameters `kubeconfig` (Kube
  Config) and `namespace` (Namespace) are then required and stored as secrets of the cluster.
- **UNINSTALL** (`uninstall.yml`): `kubeadm reset`, removes the pod network (interfaces `cni0` and `flannel.1`,
  `/etc/cni/net.d`, `/var/lib/cni`, `/run/flannel`; also the Weave Net interfaces and files of clusters installed by
  capability versions < 1.2.0), the Kubernetes packages, `~/.kube` and `/etc/kubernetes` on masters and workers; stops
  HAProxy and keepalived and removes both packages. iptables rules are not flushed (Docker on the same host owns rules
  too); a reboot removes the remaining rules of kube-proxy and the CNI.
- **SCALE_UP** (`scaleup.yml`): installs Docker and Kubernetes on the host in `scale_target`, joins it as worker and
  labels it.
- **SCALE_DOWN** (`scaledown.yml`): cordons, drains (`--ignore-daemonsets --delete-emptydir-data`) and deletes the node
  of the host in `scale_target` on the first master, then resets and uninstalls Kubernetes on it.
- **DEPLOY** (`deploy.yml`, role `use`): runs on `localhost` of the job and only talks to the Kubernetes API. Ensures the
  namespace and applies `manifest_file` in it.
- **UNDEPLOY** (`undeploy.yml`): deletes the objects of `manifest_file` from the namespace.

`scale_target` is the inventory group of the host that is added or removed by a scale job; it is also in `ssh` and in
the group of its member type. Scaling only applies to workers.

The capability supports the deployment type `KUBERNETES`. The cluster jobs use the connection type `ssh`, DEPLOY and
UNDEPLOY the connection type `http` of the cluster.

### Parameters

| Action | Variable | Description |
|---|---|---|
| DEPLOY, UNDEPLOY | `service_id` | Id of the service instance; namespace if the cluster has none |
| DEPLOY, UNDEPLOY | `manifest_file` | Content of the Kubernetes manifest file |
| DEPLOY, UNDEPLOY | `slm_secrets.refs.kubernetes_cluster` | Secret of the cluster (`resources/<clusterId>`): `kubeconfig` or `kube_conf`, optionally `namespace` |
| DEPLOY, UNDEPLOY | `slm_secrets.params.kubernetes_kubeconfig`, `slm_secrets.params.kubernetes_namespace` | Alternative to `kubernetes_cluster`; take precedence |

Defaults of the installation are in `roles/setup/defaults/main.yml` and can be overridden as extra vars:

| Variable | Default | Description |
|---|---|---|
| `kubernetes_version` | `1.36` | Kubernetes minor version (apt repository `pkgs.k8s.io/core:/stable:/v<version>`) |
| `kubernetes_sandbox_image` | `registry.k8s.io/pause:3.10.2` | Sandbox image of containerd, must match the pause image of kubeadm |
| `kubernetes_pod_network_cidr` | `10.244.0.0/16` | Pod CIDR of kubeadm and Flannel; must not overlap host networks or `10.96.0.0/12` |
| `kubernetes_flannel_version` | `v0.28.11` | Flannel release whose manifest is applied |
| `kubernetes_flannel_iface` | empty | Interface of flanneld between the nodes (default: the interface of the default route) |
| `k8s_dashboard_enabled` | `false` | Install the Kubernetes Dashboard (see below) |
| `helm_version` | `v4.3.2` | helm on the first master |

Kubernetes 1.36 is supported upstream until about mid 2027; when raising `kubernetes_version`, check the pause image
(`kubeadm config images list`) and the Flannel release. Clusters installed with an older capability version (Kubernetes
1.24, Weave Net) are not upgraded in place; uninstall and install them again.

**Kubernetes Dashboard**: the project is archived upstream (`kubernetes-retired/dashboard`, no longer maintained; upstream
recommends [Headlamp](https://github.com/kubernetes-sigs/headlamp)), and the Dashboard 2.x manifest installed by earlier
versions of this capability does not fit current Kubernetes versions. It is therefore disabled by default. With
`k8s_dashboard_enabled: true` its last release (Helm chart `7.14.0`, from the GitHub release of the archived repository)
is installed with helm into the namespace `kubernetes-dashboard`; use it at your own risk.

## Usage with Eclipse SLM

1. Import the capability in the SLM by repository URL and tag (*Resource Management → Capabilities → Import*), e.g.
   `https://github.com/eclipse-slm/slm-dc-k8s` and tag `1.2.0`. The SLM fills `repo` and `ref` of every action from
   this URL and tag and replaces `${capability.version}` in the image with the tag.
2. Create a cluster in the *Clusters* view of the SLM UI: choose the capability Kubernetes and assign at least 3
   resources as Control-Plane Master, 1 as Worker and 1 as External Proxy. Workers can be added and removed later
   (scale up / down). Or add an existing cluster with its kubeconfig and namespace.
3. Deploy service offerings of deployment type `KUBERNETES` on the cluster. Service Management passes the secret of the
   cluster as `slm_secrets.refs.kubernetes_cluster`.

The playbooks follow the contract of the SLM `ansible_service` (playbook contract `1.0`, see
`docs/development/playbook-migration.md` in the SLM repository). Cluster jobs target a plain list of resources
(`slm.resource_ids`); every cluster member is in the inventory group `ssh` and in the group of its member type. Nothing
is installed at job start.

## Usage without Eclipse SLM

The playbooks can be run with plain `ansible-playbook`. Inventory for the cluster jobs (`inventory.ini`), Ubuntu hosts
reachable as a user with `sudo`:

```ini
[k8s_master]
master-1 ansible_host=192.168.1.11
master-2 ansible_host=192.168.1.12
master-3 ansible_host=192.168.1.13

[k8s_node]
node-1 ansible_host=192.168.1.21

[haproxy]
proxy-1 ansible_host=192.168.1.30

# only for scaleup.yml / scaledown.yml: the worker to add or remove (also add it to k8s_node)
[scale_target]
# node-2 ansible_host=192.168.1.22

[ssh:children]
k8s_master
k8s_node
haproxy
scale_target

[all:vars]
ansible_user=ubuntu
```

`install.yml`, `uninstall.yml`, `scaleup.yml` and `scaledown.yml` need no extra vars. `deploy.yml` and `undeploy.yml`
run on `localhost` and need no inventory, only the extra vars (`vars.yml`):

```yaml
service_id: my-service
manifest_file: |
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: example
  data:
    key: value
slm_secrets:
  refs:
    kubernetes_cluster:
      kubeconfig: |
        apiVersion: v1
        kind: Config
        # ... content of the kubeconfig
      namespace: my-namespace   # optional, default: service_id
```

Dependencies, either

- installed locally:

  ```bash
  ansible-galaxy collection install -r collections/requirements.yml
  ansible-galaxy role install -r roles/requirements.yml
  pip install -r execution-environment/requirements.txt   # kubernetes, jmespath, ... for the controller
  ansible-playbook -i inventory.ini install.yml
  ansible-playbook deploy.yml -e @vars.yml
  ```

- or by running inside the execution environment image of the capability (working directory `/runner`, user
  `1000:0`, home `/home/runner`; the SSH keys must be readable by uid 1000):

  ```bash
  docker run --rm -v "$PWD:/runner/project" -v ~/.ssh:/home/runner/.ssh:ro \
    ghcr.io/eclipse-slm/ansible-ee-k8s:1.2.0 \
    ansible-playbook -i /runner/project/inventory.ini /runner/project/install.yml
  ```

The kubeconfig is returned by `install.yml` only as `set_stats` data, which plain `ansible-playbook` does not print.
Standalone, read it from the first master: `/etc/kubernetes/admin.conf` (readable by root; its server address is the
HAProxy host).

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-k8s`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM)
  and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-k8s:X.Y.Z`, the branch `main`
builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-k8s:${capability.version}`; the SLM replaces the placeholder with the imported tag, so
playbooks and image always have the same version.

ansible-core 2.22 requires **Python 3.9 or newer on the target hosts**; the supported Ubuntu 22.04 / 24.04 ship
Python 3.10 / 3.12. Capability versions up to 1.1.x run on the base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0`
(ansible-core 2.17).

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, collections, roles and Python packages the SLM runs them with
([eclipse-slm/slm#97](https://github.com/eclipse-slm/slm/issues/97)). The test image
`ghcr.io/eclipse-slm/ansible-ee-k8s:<tag>-molecule` is the execution environment plus molecule and the molecule drivers
(OpenStack, vSphere, docker), built by `.github/workflows/build-execution-environment.yml` next to the execution
environment (tag `X.Y.Z` -> `:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**VM tests on Jenkins** (`Jenkinsfile`, vSphere): one parallel branch per platform runs in the test image (as root) and

1. installs the test-only create/destroy role `molecule_vsphere`
   ([eclipse-slm/molecule_vsphere](https://github.com/eclipse-slm/molecule_vsphere)) from the root `requirements.yml`
   (nothing of the execution environment is installed at test time),
2. creates the VMs (8 VMs per platform: 1 HAProxy, 3 masters, 4 workers; one of them is the host added / removed by
   scale up / down) and runs install, scale up, scale down (role `setup`), deploy, undeploy (role `use`), uninstall as
   molecule scenarios `<step>-<platform>`,
3. destroys the VMs.

Image: `ghcr.io/eclipse-slm/ansible-ee-k8s:<tag>-molecule` for a tag build, `:main-molecule` for all other builds; the
job parameter / environment variable `MOLECULE_TEST_IMAGE` overrides it. Branch builds therefore use the execution
environment of `main`: a change of `execution-environment/` is tested on Jenkins only after its merge (the pull request
build of the image in GitHub Actions covers the image itself). Credentials: `VSPHERE_USER`, `VSPHERE_PASSWORD` (Jenkins
credential `jenkins_infra_account`) and `VSPHERE_HOSTNAME` (Jenkins environment), read by `molecule_vsphere`. Jenkins
does not report its results to GitHub.

There are **no container tests** in GitHub Actions for this capability: kubeadm with several masters and workers needs
several hosts with their own kernels (kernel modules `overlay` / `br_netfilter`, sysctl, swap, containerd with systemd
cgroups). Approach and limits: `ee/README.md` (section *Molecule tests*) in
[eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | Jenkins (vSphere VMs) | GitHub Actions (containers) |
|---|---|---|
| Ubuntu 24.04 | – (supported, no scenario yet) | – |
| Ubuntu 22.04 | ✓ template `ubuntu-22-04` | – |
| Ubuntu 18.04, 20.04, CentOS 7, 8 | – (not supported: system Python < 3.9; scenarios removed from the `Jenkinsfile`) | – |

## Compatibility

| SLM version | capability version | playbook contract | Kubernetes / CNI | notes |
|---|---|---|---|---|
| 1.3.0 | 1.0.0 | – | 1.24 / Weave Net | AWX based execution |
| 1.4.0 | – | – | – | not part of the default import |
| 1.5.0 | 1.1.0 | 1.0 | 1.24 / Weave Net | `ansible_service`; development import |
| 1.5.0 | 1.2.0 (planned) | 1.0 | 1.36 / Flannel | Kubernetes Dashboard optional (off); Ubuntu 22.04 / 24.04; ansible-core 2.22 |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): a capability
is compatible if its contract has the same major version as the one of the SLM and a minor version less than or equal
to it; the SLM rejects incompatible capabilities at import.

## License

MIT License, see [LICENSE](LICENSE).
