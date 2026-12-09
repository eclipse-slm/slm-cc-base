# SLM Base-Config capability (slm-cc-base)

Base configuration capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs the Prometheus
[`node_exporter`](https://github.com/prometheus/node_exporter) on a resource so that the SLM can monitor it.

## Description

The playbooks use the role [`node_exporter`](https://github.com/eclipse-slm/slm-ansible-role-node-exporter)
(version 1.0.1, see `roles/requirements.yml`). On the target host (Linux with systemd, `become` required) it

* creates the user `node_exporter`,
* downloads node_exporter 1.9.1 from GitHub to `/opt/node-exporter/`, choosing the build by CPU architecture
  (`amd64`, `arm64`, `armv7`, `armv6`, `386`; other architectures fail with a clear message),
* installs and starts the systemd service `node_exporter` and opens TCP port `9100` with iptables (and restarts
  `firewalld` on RedHat-family hosts).

| Action | Playbook | Connection | Parameters | Result |
|---|---|---|---|---|
| `INSTALL` | `install.yml` | `ssh` | none | `set_stats`: `slm_services` (node_exporter, interface `metrics`: http, 9100, `/metrics`, purpose `prometheus-metrics`) |
| `UNINSTALL` | `uninstall.yml` | `ssh` | none | none; stops the service, removes the firewall rule, the service file, `/opt/node-exporter/` and the user |

Both playbooks target the inventory group `ssh` and read no `slm` / `slm_secrets` variables. In the SLM, Resource
Management describes the reported `slm_services` in the Asset Interfaces Description of the resource (removed with the
capability), from which prometheus-aas takes the scrape target; the playbooks do not access Consul or Vault.

## Usage with Eclipse SLM

The capability is defined by `capability.json` in this repository. Import it in the SLM UI under *Resource Management →
Capabilities → Import* with the repository URL `https://github.com/eclipse-slm/slm-cc-base` and a tag (e.g. `1.1.0`);
it is also part of the default capabilities the SLM imports at startup. The SLM takes the git `ref` of the playbooks
from the imported tag and replaces `${capability.version}` in the image name with it, so the playbooks of tag `1.1.0`
run in `ghcr.io/eclipse-slm/ansible-ee-cc-base:1.1.0`.

## Usage without Eclipse SLM

The playbooks are plain Ansible playbooks. Put the target hosts into the group `ssh`:

```yaml
# inventory.yml
all:
  children:
    ssh:
      hosts:
        device1:
          ansible_host: 192.168.0.10
          ansible_user: admin
          # ansible_become_password: ...   (or run ansible-playbook with -K)
```

No extra vars are needed. Get the role in one of two ways:

1. Install it locally and run the playbooks:
   ```bash
   ansible-galaxy role install -r roles/requirements.yml -p roles
   ansible-playbook -i inventory.yml install.yml      # or uninstall.yml
   ```
2. Run inside the execution environment image of the capability, which already contains the role:
   ```bash
   docker run --rm -v "$PWD:/runner/project" -w /runner/project \
     -v ~/.ssh:/home/runner/.ssh:ro \
     ghcr.io/eclipse-slm/ansible-ee-cc-base:1.1.0 \
     ansible-playbook -i inventory.yml install.yml
   ```
   The image runs as user `1000:0` with home `/home/runner`; the mounted SSH key must be readable by uid 1000.

The result is reported with `set_stats` (`slm_services`, the services and their interfaces); `ansible-playbook` prints it with
`ANSIBLE_SHOW_CUSTOM_STATS=true`.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-cc-base`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-cc-base:X.Y.Z`, the branch `main`
builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-cc-base:${capability.version}`, i.e. with the tag the capability is imported from.

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, role and Python packages the SLM runs them with: the test image
`ghcr.io/eclipse-slm/ansible-ee-cc-base:<tag>-molecule` is the execution environment plus molecule (built by
`.github/workflows/build-execution-environment.yml` next to the execution environment: tag `X.Y.Z` ->
`:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**Container tests** (scenario `molecule/container`, workflow `.github/workflows/molecule.yml` with the shared workflow
`molecule-container-test.yml` of Eclipse SLM): on every pull request, on pushes to `main`, weekly (Monday 04:17 UTC,
to detect breakage from updated distribution images) and manually. One job per platform builds a privileged container
with systemd from the official distribution image and runs

1. `install.yml` (the `INSTALL` action),
2. verify: service `node_exporter` active as user `node_exporter`, metrics of node_exporter 1.9.1 on port 9100,
   iptables rule for port 9100,
3. `uninstall.yml` (the `UNINSTALL` action) and verify: port closed, service file, `/opt/node-exporter` and the user
   removed, iptables rule removed.

`molecule/container/prepare.yml` adds what a typical server has and the role expects: iptables, and firewalld (running)
on the RedHat family. Run it locally (Docker on a cgroup v2 host, the repository writable for uid 1000):

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v "$PWD:$PWD" -w "$PWD" -e MOLECULE_IMAGE=debian:13 -e MOLECULE_PLATFORM_NAME=debian13 \
  ghcr.io/eclipse-slm/ansible-ee-cc-base:main-molecule molecule test -s container
```

Containers share the kernel of the runner, so the firewall rule is only checked inside the container's network
namespace (no real firewall behaviour). Approach and limits: `ee/README.md` (section *Molecule tests*)
in [eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | GitHub Actions (containers) | Jenkins (VMs) |
|---|---|---|
| Ubuntu 26.04 | ✓ `ubuntu:26.04` | – |
| Ubuntu 24.04 | ✓ `ubuntu:24.04` | – |
| Ubuntu 22.04 | ✓ `ubuntu:22.04` | – |
| Ubuntu 20.04, 18.04 | – (end of life, systemd not reliable in containers on cgroup v2) | – |
| Debian 13 | ✓ `debian:13` | – |
| Debian 12 | ✓ `debian:12` | – |
| Debian 11 | – (end of life, systemd not reliable in containers on cgroup v2) | – |
| RHEL family 10 | ✓ `almalinux:10` | – |
| RHEL family 9 | ✓ `almalinux:9` | – |
| CentOS 7, 8 | – (end of life, systemd not reliable in containers on cgroup v2) | – |
| Windows | – (not supported by the capability) | – |

This repository has no `Jenkinsfile`, so there are no VM tests; `extensions/molecule/default` is an old VM scenario
(vSphere/KubeVirt, AWX era) that no pipeline runs. The capability repositories with a `Jenkinsfile` test older
distributions (Ubuntu 18.04-24.04, CentOS 7-10, Debian 11-13) on OpenStack VMs. The architectures other than
`amd64` (see [Description](#description)) are not tested.

## Compatibility

| SLM version | capability version | playbook contract | notes | automated tests |
|---|---|---|---|---|
| 1.3.0 | 1.0.0 | – | executed by AWX | – |
| 1.4.0 | 1.0.1 | – | executed by AWX | – |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service`, ansible-core 2.17 (`ansible-ee-base:1.0.0`) | – |
| 1.5.0 | `main` (next release) | 1.0 | executed by the `ansible_service`, ansible-core 2.22 (`ee-base:2.22-1`) | containers: Ubuntu 22.04/24.04/26.04, Debian 12/13, AlmaLinux 9/10 (see [Test matrix](#test-matrix)) |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.
