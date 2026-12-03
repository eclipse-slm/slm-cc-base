# SLM Base-Config capability (slm-cc-base)

Installs / uninstalls the Prometheus `node_exporter` on a resource (role `node_exporter`).

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository):

* they target the inventory group `ssh`;
* the result is returned with `set_stats` as `service_meta: {node_exporter_port: "9100"}`; Resource Management
  registers / deregisters the Prometheus target (Consul) itself, the playbooks do not access Consul or Vault;
* nothing is installed at job start: the role of `roles/requirements.yml` is baked into the image
  `ghcr.io/eclipse-slm/ansible-ee-cc-base`.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-cc-base`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base` (pinned via
  `ARG BASE_IMAGE`) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-cc-base:X.Y.Z`, the branch `main` builds
`:main`, pull requests only build. The capability definition in the SLM references the image and the git
`ref` of the playbooks with the same tag, e.g. `ghcr.io/eclipse-slm/ansible-ee-cc-base:1.1.0` and `1.1.0`.
