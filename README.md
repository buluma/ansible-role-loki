# [Ansible role loki](#ansible-role-loki)

Single-node Grafana Loki on Linux with systemd

|GitHub|Issues|Pull Requests|Version|Downloads|
|------|------|-------------|-------|---------|
|[![github](https://github.com/buluma/ansible-role-loki/actions/workflows/molecule.yml/badge.svg)](https://github.com/buluma/ansible-role-loki/actions/workflows/molecule.yml)|[![Issues](https://img.shields.io/github/issues/buluma/ansible-role-loki.svg)](https://github.com/buluma/ansible-role-loki/issues/)|[![PullRequests](https://img.shields.io/github/issues-pr-closed-raw/buluma/ansible-role-loki.svg)](https://github.com/buluma/ansible-role-loki/pulls/)|[![Version](https://img.shields.io/github/release/buluma/ansible-role-loki.svg)](https://github.com/buluma/ansible-role-loki/releases/)|[![Ansible Role](https://img.shields.io/ansible/role/d/buluma/loki)](https://galaxy.ansible.com/ui/standalone/roles/buluma/loki/documentation)|

## [Example Playbook](#example-playbook)

This example is taken from [`molecule/default/converge.yml`](https://github.com/buluma/ansible-role-loki/blob/master/molecule/default/converge.yml). The Molecule workflow runs this scenario.

```yaml
---
- name: Run Loki convergence and readiness checks
  ansible.builtin.import_playbook: ../../tests/converge.yml
```

The machine needs to be prepared. In CI this is done using [`molecule/default/prepare.yml`](https://github.com/buluma/ansible-role-loki/blob/master/molecule/default/prepare.yml):

```yaml
---
- name: Prepare Molecule host
  hosts: all
  become: true
  gather_facts: false
  roles:
    - role: buluma.bootstrap
```

## Usage

Installs and manages a single Loki process on systemd Linux hosts (x86_64 and aarch64). The target needs access to GitHub release assets and a package repository providing `unzip`. The play needs gathered facts and root privileges.

Put this role on the playbook's roles path and invoke it by its checkout name.

```yaml
- hosts: loki
  become: true
  roles:
    - role: ansible-role-loki
```

| Variable | Default | Purpose |
| --- | --- | --- |
| `loki_version` | `3.7.11` | Loki release to download and verify against its upstream SHA-256 manifest. Binaries are retained under `/opt/loki/<version>`. |
| `loki_config_dir` | `/etc/loki` | Directory containing the managed `loki.yml`. |
| `loki_data_dir` | `/var/lib/loki` | Local data and working directory. |
| `loki_http_listen_address` | `127.0.0.1` | HTTP bind address. |
| `loki_http_port` | `3100` | HTTP port. |
| `loki_service_enabled` | `true` | Start the service on boot. |
| `loki_service_state` | `started` | Set to `started` or `stopped`. |
| `loki_config_overrides` | `{}` | Recursively overrides the Loki configuration. Lists replace the corresponding defaults. |

The default configuration uses TSDB schema v13 and filesystem storage with replication factor one. Retention is disabled by default, so logs accumulate on disk until you configure retention. Preserve the schema history and the data directory when updating an existing installation. Loki's default HTTP endpoint is unauthenticated and binds to loopback. For remote clients, use a private interface or a reverse proxy with authentication and TLS, and restrict access to the endpoint.

### Vector and Grafana

Point the Vector Loki sink at the Loki base URL. Vector supplies the push API path. With the standalone Vector role, add this sink to a YAML file in your `vector_config_template_path` and set `inputs` to your existing source or transform ID.

```yaml
sinks:
  loki:
    type: loki
    inputs:
      - application_logs
    endpoint: http://127.0.0.1:3100
    labels:
      job: application
    encoding:
      codec: text
```

With the standalone Grafana role, add a Loki data source using provisioning. Use a URL reachable from the Grafana server. Likewise, use a URL reachable from the Vector process in its sink configuration. Loopback works when the processes share the same host network namespace.

```yaml
grafana_use_provisioning: true
grafana_datasources:
  - name: Loki
    uid: loki
    type: loki
    access: proxy
    url: http://127.0.0.1:3100
```

Open Grafana Explore, select Loki, and run `{job="application"}` over a period containing logs from the Vector source. You can also query Loki directly.

```sh
curl -fsSG http://127.0.0.1:3100/loki/api/v1/query_range \
  --data-urlencode 'query={job="application"}'
```

### Smoke testing

Run [tests/converge.yml](tests/converge.yml) against a disposable systemd host with this checkout's parent on `ANSIBLE_ROLES_PATH`. The play checks `/ready` and can be rerun to check idempotence. Feed a line to Vector using [tests/fixtures/vector.yml](tests/fixtures/vector.yml), provision Grafana with [tests/fixtures/grafana.yml](tests/fixtures/grafana.yml), and query `{job="ansible-loki-smoke"}`. The fixtures use loopback and expect all three processes to share a network namespace.

## [Role Variables](#role-variables)

The default values for the variables are set in [`defaults/main.yml`](https://github.com/buluma/ansible-role-loki/blob/master/defaults/main.yml):

```yaml
---
loki_version: "3.7.11"
loki_config_dir: /etc/loki
loki_data_dir: /var/lib/loki
loki_http_listen_address: "127.0.0.1"
loki_http_port: 3100
loki_service_enabled: true
loki_service_state: started
loki_config_overrides: {}

loki_config_defaults:
  auth_enabled: false
  server:
    http_listen_address: "{{ loki_http_listen_address }}"
    http_listen_port: "{{ loki_http_port | int }}"
    grpc_listen_address: "127.0.0.1"
  common:
    instance_addr: "127.0.0.1"
    path_prefix: "{{ loki_data_dir }}"
    storage:
      filesystem:
        chunks_directory: "{{ loki_data_dir }}/chunks"
        rules_directory: "{{ loki_data_dir }}/rules"
    replication_factor: 1
    ring:
      kvstore:
        store: inmemory
  schema_config:
    configs:
      - from: "2024-01-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: index_
          period: 24h
```

## [Requirements](#requirements)

- pip packages listed in [requirements.txt](https://github.com/buluma/ansible-role-loki/blob/master/requirements.txt).


## [Context](#context)

This role is part of many compatible roles. Have a look at [the documentation of these roles](https://buluma.github.io/) for further information.

Here is an overview of related roles:

![dependencies](https://raw.githubusercontent.com/buluma/ansible-role-loki/png/requirements.png "Dependencies")

## [Compatibility](#compatibility)

The Molecule workflow targets these [container images](https://hub.docker.com/u/buluma):

|container|tags|
|---------|----|
|[EL](https://hub.docker.com/r/buluma/docker-molecule-images)|10, 9|
|[Debian](https://hub.docker.com/r/buluma/docker-molecule-images)|all|
|[Fedora](https://hub.docker.com/r/buluma/docker-molecule-images)|44, 43|
|[Ubuntu](https://hub.docker.com/r/buluma/docker-molecule-images)|all|

The minimum version of Ansible required is 2.19.

If you find issues, please register them on [GitHub](https://github.com/buluma/ansible-role-loki/issues).

## [License](#license)

[Apache-2.0](https://github.com/buluma/ansible-role-loki/blob/master/LICENSE).

## [Author Information](#author-information)

[buluma](https://buluma.github.io/)
