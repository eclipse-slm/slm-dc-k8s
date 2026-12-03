# Ansible Collection - fabos.k8s

Documentation for the collection.

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository) and install nothing at job start; the collections, the role `docker` and the Python packages are baked into
the image `ghcr.io/eclipse-slm/ansible-ee-k8s` (`collections/requirements.yml`, `roles/requirements.yml`):

* Cluster jobs (`install.yml`, `uninstall.yml`, `scaleup.yml`, `scaledown.yml`) target a plain list of resources
  (`slm.resource_ids`). Each cluster member is in the inventory group of its member type (`k8s_master`, `k8s_node`,
  `haproxy`) and in `ssh`; the first host of `k8s_master` initialises the cluster. In scale jobs the host to add or
  remove is additionally in the group `scale_target`; the existing members only are in their member type groups.
* `install.yml` returns the kubeconfig of the new cluster as secret output `kube_conf` (`slm_secret_outputs`). Join
  tokens and certificate keys are never logged (`no_log`).
* `deploy.yml` / `undeploy.yml` run on `localhost` and talk to the Kubernetes API. They expect `service_id` and
  `manifest_file` as variables and the cluster access as `slm_secrets.refs.kubernetes_cluster` (keys `kubeconfig` or
  `kube_conf`, optionally `namespace`) or as `slm_secrets.params.kubernetes_kubeconfig` / `kubernetes_namespace`.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-k8s`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base` (pinned via
  `ARG BASE_IMAGE`) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-k8s:X.Y.Z`, the branch `main` builds
`:main`, pull requests only build. The capability definition (`capability.json`) references the image and the git
`ref` of the playbooks with the same tag, e.g. `ghcr.io/eclipse-slm/ansible-ee-k8s:1.1.0` and `1.1.0`.
