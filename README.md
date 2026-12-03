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
| `INSTALL` | `install.yml` | `ssh` | none | `set_stats`: `service_meta: {node_exporter_port: "9100"}` |
| `UNINSTALL` | `uninstall.yml` | `ssh` | none | none; stops the service, removes the firewall rule, the service file, `/opt/node-exporter/` and the user |

Both playbooks target the inventory group `ssh` and read no `slm` / `slm_secrets` variables. In the SLM, Resource
Management registers / deregisters the Prometheus target (Consul) from the reported `service_meta`; the playbooks do not
access Consul or Vault.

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

The result is reported with `set_stats` (`service_meta.node_exporter_port`); `ansible-playbook` prints it with
`ANSIBLE_SHOW_CUSTOM_STATS=true`.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-cc-base`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (pinned via
  `ARG BASE_IMAGE`; the base image is versioned independently of the SLM) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-cc-base:X.Y.Z`, the branch `main`
builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-cc-base:${capability.version}`, i.e. with the tag the capability is imported from.

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | 1.0.0 | – | executed by AWX |
| 1.4.0 | 1.0.1 | – | executed by AWX |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.
