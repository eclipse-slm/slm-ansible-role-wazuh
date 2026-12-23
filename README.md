# Wazuh Ansible Role

An Ansible role for installing and removing Wazuh backends and agents.

The role supports two service types:

- `backend`: deploys the Wazuh single-node Docker Compose stack.
- `agent`: removes the key of an earlier installation that the manager does not know (with API user), installs the Wazuh agent package from the Wazuh APT repository, in the version of the manager (`fabos_wazuh_agent_version`, default: the version of `fabos_wazuh_backend_version` / `fabos_wazuh_default_version` without `v`; a newer agent is downgraded). Wazuh does not support agents that are newer than the manager.

The service type and desired state are required on every invocation.

## Requirements

Ansible 2.21 or newer is recommended. The role uses the following collections:

- `community.docker`
- `kubernetes.core` (used by the Molecule KubeVirt test setup)
- `ansible.posix`

Install the declared dependencies with:

```bash
ansible-galaxy install -r requirements.yml
```

Backend hosts require Docker Engine and the Docker Compose v2 plugin. The agent installation currently targets Debian-based hosts with `apt` and `systemd`; it installs `python3-debian`, which `deb822_repository` needs on the target, before adding the Wazuh repository. A failing `apt update` (for example a third-party repository with a missing GPG key) only produces a warning; the installation fails only if the Wazuh agent package cannot be installed.

## Role Variables

### Required variables

| Variable | Allowed values | Description |
| --- | --- | --- |
| `fabos_wazuh_service` | `backend`, `agent` | Selects the Wazuh component to manage. |
| `fabos_wazuh_service_state` | `present`, `absent` | Installs or removes the selected component. |

The role fails early if either variable contains an unsupported value.

### Agent variables

| Variable | Default | Description |
| --- | --- | --- |
| `fabos_wazuh_manager_ip` | No default | Wazuh manager address. Required when installing an agent. |
| `fabos_wazuh_manager_port` | `1514` | Manager listening port passed to the agent package installer. |
| `fabos_wazuh_agent_labels` | `{}` | Mapping of label keys to values written to `ossec.conf`. |
| `fabos_wazuh_manager_api_username` / `fabos_wazuh_manager_api_password` | unset | User of the Wazuh manager API. If both are set, the role checks after the start that the agent is in the agent list of the manager and registers it again if not (clears `client.keys`, restarts the agent). Without them the check is skipped. The API is called from the controller; if it is not reachable from there or does not accept the user, the role only warns and skips the check. |
| `fabos_wazuh_manager_api_port` | `55000` | Port of the manager API (queried from the controller). |
| `fabos_wazuh_agent_registration_attempts` | `3` | Number of registration attempts before the role fails. |
| `fabos_wazuh_agent_registration_check_retries` / `_delay` | `6` / `5` | Retries and delay (seconds) of the agent list query per attempt. |
| `fabos_wazuh_default_agent_config_dir` | `/var/ossec/etc` | Directory containing the agent configuration. |

### Backend variables

| Variable | Default | Description |
| --- | --- | --- |
| `fabos_wazuh_backend_version` | `v4.14.6` | Wazuh Docker repository tag to deploy. |
| `fabos_wazuh_compose_project_name` | `wazuh` | Docker Compose project name. |
| `fabos_wazuh_default_compose_ports` | `[]` | Optional list of port mappings with `container_port` and `exposed_port` keys. |
| `fabos_wazuh_backend_monitord_keep_log_days` | `1` | Number of days of manager logs retained by `monitord`. |
| `fabos_wazuh_default_dashboard_base_url` | `""` | Optional Wazuh dashboard base path. |
| `fabos_wazuh_default_dashboard_tls_enabled` | `false` | Whether dashboard TLS should remain enabled. |

### Backend storage variables

The upstream single-node stack keeps indexed data forever, turns off the indexer's disk watermarks and lets Docker logs grow without limit, so a busy backend can fill the host disk quickly. The role ships safer defaults:

| Variable | Default | Description |
| --- | --- | --- |
| `fabos_wazuh_backend_indexer_retention` | `"7d"` | Age after which indices matching the retention patterns are deleted by an ISM policy. Use day units, because Wazuh creates daily indices. Set to `""` to stop managing retention. |
| `fabos_wazuh_backend_indexer_retention_index_patterns` | `wazuh-alerts-*`, `wazuh-archives-*`, `wazuh-monitoring-*`, `wazuh-statistics-*` | Index patterns the retention policy applies to. New and existing indices are both attached. |
| `fabos_wazuh_backend_indexer_retention_policy_id` | `fabos-wazuh-retention` | ISM policy name. |
| `fabos_wazuh_backend_indexer_disk_threshold_enabled` | `true` | Turns on disk-based shard allocation in the indexer (upstream: `false`). |
| `fabos_wazuh_backend_indexer_disk_watermark_low` | `"85%"` | Low disk watermark. |
| `fabos_wazuh_backend_indexer_disk_watermark_high` | `"90%"` | High disk watermark. |
| `fabos_wazuh_backend_indexer_disk_watermark_flood_stage` | `"95%"` | At this level indices become read-only, so the disk does not fill completely. The indexer lifts the block once usage falls below the high watermark. |
| `fabos_wazuh_backend_docker_log_max_size` | `"50m"` | Maximum size of one Docker `json-file` log file per backend container. |
| `fabos_wazuh_backend_docker_log_max_file` | `3` | Number of rotated Docker log files kept per backend container. |
| `fabos_wazuh_backend_log_alert_level` | `3` | Lowest alert level that is logged and indexed. Raising it (for example to `5` or `7`) cuts alert volume a lot. |
| `fabos_wazuh_backend_indexer_url` | `https://localhost:<9200 or mapped port>` | Indexer API URL used to manage the retention policy. |
| `fabos_wazuh_backend_indexer_username` / `_password` | `admin` / `SecretPassword` | Indexer API credentials. |

The retention policy is applied through the indexer REST API after the stack has started, and is skipped in check mode.

The backend uses these default locations:

- Downloaded Wazuh Docker repository: `/tmp/wazuh`
- Compose files: `/opt/wazuh/docker-compose`
- Wazuh configuration: `/opt/wazuh/config`

Additional defaults are defined in [`defaults/main.yml`](defaults/main.yml).

## Examples

### Install a backend

```yaml
---
- name: Install Wazuh backend
  hosts: wazuh_backend
  become: true
  vars:
    fabos_wazuh_service: backend
    fabos_wazuh_service_state: present
    fabos_wazuh_backend_version: v4.14.6
    fabos_wazuh_compose_project_name: wazuh
  roles:
    - fabos.wazuh
```

To expose the dashboard on a host port other than `5601`, configure a mapping such as:

```yaml
fabos_wazuh_default_compose_ports:
  - container_port: 5601
    exposed_port: 5443
```

### Install an agent

```yaml
---
- name: Install Wazuh agent
  hosts: wazuh_agents
  become: true
  vars:
    fabos_wazuh_service: agent
    fabos_wazuh_service_state: present
    fabos_wazuh_manager_ip: 192.0.2.10
    fabos_wazuh_manager_port: 1514
    fabos_wazuh_agent_labels:
      environment: test
      owner: security
  roles:
    - fabos.wazuh
```

### Remove a service

Set `fabos_wazuh_service_state` to `absent` while keeping the appropriate service type:

```yaml
fabos_wazuh_service: agent
fabos_wazuh_service_state: absent
```

Removing a backend stops and removes the Compose workloads and removes the role-managed Compose directory. Removing an agent removes the `wazuh-agent` package.

## Testing

The repository uses Molecule. Activate the project test environment and install dependencies first:

```bash
source ~/.venv/molecule/bin/activate
ansible-galaxy install -r requirements.yml
```

Run the complete default scenario with:

```bash
molecule test
```

Available scenarios include:

- `default`
- `install-wazuh-backend`
- `install-wazuh-agent-ubuntu-24`
- `install-wazuh-full`
- `uninstall-wazuh-agent`
- `uninstall-wazuh-backend`

To run one scenario, use `molecule -s <scenario> test`. For a quick syntax check, use:

```bash
molecule -s <scenario> syntax
```

## Dependencies

The role does not declare Galaxy role dependencies in `meta/main.yml`. The development and Molecule setup downloads `fabos.molecule_kubevirt` and `eclipse-slm.docker` from the roles listed in [`requirements.yml`](requirements.yml).

## License

The role metadata currently contains a placeholder license value. Confirm the intended project license before publishing the role.

## Author

Benjamin Goetz, Fraunhofer IPA
