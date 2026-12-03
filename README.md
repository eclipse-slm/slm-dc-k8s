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
