Ansible Role: fabos.k8s.setup
=========

The role provides task files for installing and uninstalling k8s on target hosts as well as scaling the number of k8s workers.

Requirements
------------

Supported distribution: Ubuntu 22.04 and 24.04 (cgroup v2, see meta/main.yml); the installation fails early on other
distributions.

Kubernetes (`kubeadm`, `kubelet`, `kubectl`, default 1.36, variable `kubernetes_version` in `defaults/main.yml`) is
installed from the community-owned apt repository `pkgs.k8s.io`. The container runtime of the kubelet is containerd
(package `containerd.io`, 2.x from download.docker.com, installed by the role `docker` before this role; Kubernetes >=
1.24 has no dockershim). The pod network is Flannel (`kubernetes_flannel_version`, pod CIDR
`kubernetes_pod_network_cidr`). The Kubernetes Dashboard is archived upstream and only installed if
`k8s_dashboard_enabled` is `true`.

Role Variables
--------------

No parameters required.

Dependencies
------------

None.

Example Playbook
----------------

See playbook files in root folder:

- install.yml
- uninstall.yml
- scaleup.yml
- scaledown.yml

License
-------

MIT

Author Information
------------------

Lukas Rauh - Fraunhofer IPA