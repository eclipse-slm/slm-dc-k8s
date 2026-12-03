Ansible Role: fabos.k8s.setup
=========

The role provides task files for installing and uninstalling k8s on target hosts as well as scaling the number of k8s workers.

Requirements
------------

Supported distribution: Ubuntu (tested with 22.04, see meta/main.yml); the installation fails early on other
distributions.

Kubernetes (`kubeadm`, `kubelet`, `kubectl`, default 1.24, variable `kubernetes_version` in `defaults/main.yml`) is
installed from the community-owned apt repository `pkgs.k8s.io`. The container runtime of the kubelet is containerd
(package `containerd.io`, installed by the role `docker` before this role; Kubernetes >= 1.24 has no dockershim).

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