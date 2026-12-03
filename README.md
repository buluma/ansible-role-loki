# Ansible role for Grafana Loki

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

## Vector and Grafana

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

## Smoke testing

Run [tests/converge.yml](tests/converge.yml) against a disposable systemd host with this checkout's parent on `ANSIBLE_ROLES_PATH`. The play checks `/ready` and can be rerun to check idempotence. Feed a line to Vector using [tests/fixtures/vector.yml](tests/fixtures/vector.yml), provision Grafana with [tests/fixtures/grafana.yml](tests/fixtures/grafana.yml), and query `{job="ansible-loki-smoke"}`. The fixtures use loopback and expect all three processes to share a network namespace.
