# Ansible Role: Graylog

Deploy a complete **Graylog 7.x** stack with GeoIP enrichment, pipeline rules, and pre-built dashboards.

## Stack

| Component | Version | Notes |
|-----------|---------|-------|
| MongoDB | 8.0 | Bookworm repo (Trixie not available) |
| Graylog Data Node | 7.1 | Embedded OpenSearch 2.19, auto TLS |
| Graylog Server | 7.1 | JVM heap configurable |
| MaxMind GeoLite2 | Latest | City + ASN, weekly auto-update |
| nginx | System | Reverse proxy port 80 -> 9000 |

## Features

### Pipeline Rules

Two pipeline rules are deployed and connected to the Default Stream:

**Firewall Log Processing** — parses iptables/nftables log messages:
- Extracted fields: `source_ip`, `destination_ip`, `destination_port`, `source_port`, `fw_rule`, `network_protocol`, `inbound_interface`
- GeoIP enrichment: `src_geolocation`, `src_country`, `src_city`, `src_as_org`, `src_as_number`

**DNS Log Processing** — parses BIND9 query logs:
- Extracted fields: `dns_client_ip`, `dns_client_port`, `dns_domain`, `dns_view`, `dns_query_type`, `dns_status`
- GeoIP enrichment: `dns_geolocation`, `dns_country`, `dns_city`, `dns_as_org`, `dns_as_number`
- Status detection: `SUCCESS`, `REFUSED`, `SERVFAIL`

### Dashboards (5)

| Dashboard | Widgets | Focus |
|-----------|---------|-------|
| Firewall GeoIP | 9 | World map, countries, ASN, rules, protocols |
| BIND DNS Operations | 12 | Query volume, types, views, GeoIP, refused |
| Web Traffic | 7 | Traefik, HAProxy, nginx, errors |
| Infrastructure & K3s | 8 | PVE events, K3s pods, facilities, levels |
| Security & WAF | 9 | ModSecurity, CrowdSec, blocked ports |

### GeoIP via Lookup Tables

The built-in GeoIP Resolver processor is **disabled** (unreliable with pipeline-created fields). Instead, the role creates:
- Data Adapters: `maxmind-city`, `maxmind-asn`
- Cache: `geoip-cache` (Guava, 10k entries, 60min TTL)
- Lookup Tables: `geoip-city`, `geoip-asn`
- Pipeline rules call `lookup()` for enrichment

## Requirements

- Debian Trixie (13) on Proxmox LXC (or bare metal)
- Outbound HTTPS access (for MaxMind DB download)
- Graylog preflight wizard completed (manual, first boot only)

### Vault Secrets

```yaml
vault_graylog_password_secret: "<random-string-64-chars>"
vault_graylog_root_password_sha2: "<sha256-of-admin-password>"
vault_graylog_root_password: "<admin-password-plaintext>"
vault_graylog_email_password: "<smtp-password>"
vault_maxmind_account_id: "<maxmind-account-id>"
vault_maxmind_license_key: "<maxmind-license-key>"
```

## Role Variables

```yaml
# versions
graylog_repo_version: "7.1"
graylog_mongodb_version: "8.0"

# identity
graylog_root_username: admin
graylog_root_email: "admin@example.com"
graylog_root_timezone: CET

# resources
graylog_datanode_heap: "1g"
graylog_server_heap: "2g"

# nginx
graylog_nginx_server_name: "graylog.example.com"

# email (optional)
graylog_email_enabled: false
graylog_email_hostname: "mail.example.com"

# GeoIP
graylog_geoip_db_dir: /usr/share/GeoIP

# dashboards to deploy (skip any by removing from list)
graylog_dashboards:
  - title: "Firewall GeoIP Dashboard"
    file: "firewall-geoip.json"
  - title: "BIND DNS Operations"
    file: "dns-operations.json"
  - title: "Web Traffic Dashboard"
    file: "web-traffic.json"
  - title: "Infrastructure & K3s Dashboard"
    file: "infrastructure.json"
  - title: "Security & WAF Dashboard"
    file: "security-waf.json"
```

## Usage

```yaml
- hosts: graylog
  roles:
    - role: graylog
      tags: [graylog]
```

Run with tags:
```bash
# Full deploy
ansible-playbook site.yml --tags graylog

# Only update pipelines and dashboards
ansible-playbook site.yml --tags graylog --start-at-task="Get existing pipelines"

# Only GeoIP + lookup tables
ansible-playbook site.yml --tags graylog --start-at-task="Install geoipupdate"
```

## Task Files

| File | Purpose |
|------|---------|
| `mongodb.yml` | MongoDB 8.0 repo + install + hold |
| `graylog_repo.yml` | Graylog APT repo via .deb package |
| `datanode.yml` | Data Node config, dirs, service |
| `graylog_server.yml` | Server config, JVM heap, service |
| `proxy_jvm.yml` | Import proxy CA into JVM keystores |
| `geoip.yml` | MaxMind DBs + Lookup Tables |
| `pipelines.yml` | Pipeline rules + stream connection |
| `dashboards.yml` | Dashboard deployment (idempotent) |
| `nginx.yml` | Reverse proxy |
| `iptables.yml` | NAT 514 -> 1514 (syslog) |

## Notes

- Dashboard deployment is **idempotent**: existing dashboards (matched by title) are not recreated
- Pipeline rules are **always updated** to ensure source drift correction
- The `proxy` variable (with `http_proxy`, `https_proxy`) must be defined for geoipupdate
- `vm.max_map_count=262144` must be set on the **Proxmox host** (not in the LXC)

## License

MIT

## Author

jbsky
