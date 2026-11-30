# SLM Base-Config capability (slm-cc-base)

Installs / uninstalls the Prometheus `node_exporter` on a resource (role `node_exporter`).

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository):

* they target the inventory group `ssh`;
* the result is returned with `set_stats` as `service_meta: {node_exporter_port: "9100"}`; Resource Management
  registers / deregisters the Prometheus target (Consul) itself, the playbooks do not access Consul or Vault;
* nothing is installed at job start: the role of `roles/requirements.yml` is baked into the image
  `ghcr.io/eclipse-slm/ansible-ee-cc-base`.
