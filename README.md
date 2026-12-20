# Thai Cong Lap — Linux Systems Administrator · SRE · Cloud-DevOps

I operate self-hosted production Linux infrastructure (`laptc.cloud`), combining hardened Docker/Caddy edge networking, sub-200 MiB Prometheus/Grafana observability, HMAC-authenticated self-healing automation, 4-layer GPG disaster recovery (`RPO <= 24h`), and read-only L3 incident forensics.

- **Technical CV & 14 Bilingual Case Studies:** https://cv.laptc.cloud
- **SysAdmin / SRE Wiki (11 Bilingual Labs):** https://wiki.laptc.cloud
- **Ecosystem Control Plane & Live Telemetry:** https://laptc.cloud
- **Live Status & Canary Probes:** https://status.laptc.cloud/status

---

## Verified Production Metrics (`laptc.cloud`)

| Operational Pillar | Measured Production Reality |
| :--- | :--- |
| **Compute & Edge** | `14` core application containers + `5` observability containers behind `Caddy v2` (HTTP/3 QUIC, automatic TLS-ALPN-01, inode-safe reloads) |
| **Observability & Self-Healing** | Prometheus + Grafana + Alertmanager + cAdvisor + node_exporter running at **`~177 MiB` combined RAM** (zero public ports), paired with `Watchdog v3.2` (HMAC auth, IP allowlist, PocketBase circuit-breaker hook, custom `/metrics`) |
| **Backup & Disaster Recovery** | 4-Layer GPG AES-256 pipeline (`sqlite3.Connection.backup(pages=100)` + `PRAGMA quick_check`, MariaDB/PostgreSQL 16 dumps, daily off-site `RPO <= 24h`, GHCR Private, 6-role idempotent Ansible `restore_vps.yml`) |
| **L3 Forensics & Triage Speed** | `7` bilingual L3 RCA post-mortems (PHP-FPM OOM-Kill, Apache `:443` Default VHost scan cascade, Vite RCE/`NODE_OPTIONS`, WP `PharData` & webshell forensics) + read-only `diag.py` CLI executing in **`261 ms`** |

---

## Pinned Repositories

| Repository | Purpose | Core Stack |
| :--- | :--- | :--- |
| **[`vps-incident-diag`](https://github.com/spslabdevops-prog/vps-incident-diag)** | Zero-dependency read-only Linux VPS incident triage CLI (`261 ms` live run on 23 containers, `--format markdown --redact` & JSON, `7/7` unit tests) | Python 3 stdlib · Bash · Linux procfs/systemd |
| **[`laptc-infra-blueprint`](https://github.com/spslabdevops-prog/laptc-infra-blueprint)** | Sanitized production SRE blueprint: 6-role Ansible DR playbook, sub-200 MiB Prometheus/Grafana/Alertmanager stack, Watchdog v3.2 HMAC daemon & SQLite online backup API | Ansible · Prometheus · Grafana · Docker · Python |
| **[`laptc-wiki`](https://github.com/spslabdevops-prog/laptc-wiki)** | Bilingual VI/EN SysAdmin, Networking, Docker & L3 Incident Forensics Wiki (`54` MDX files / `77` static HTML pages, `11` hands-on labs, Mermaid diagrams & Pagefind) | Astro 7 · Starlight · Nginx 1.27 · GitHub Actions |

---

## Core Technical Stack

- **Linux & Edge:** Ubuntu 24.04 LTS, Caddy v2 (HTTP/3, TLS-ALPN-01, WAF rules), Nginx, Apache, UFW, Fail2ban, systemd
- **Containers & IaC:** Docker Compose, non-root `read_only: true` hardening, Ansible (6-role DR), GitHub Actions CI/CD
- **Observability:** Prometheus, PromQL (`predict_linear`), Alertmanager (Telegram `bot_token_file`), Grafana, cAdvisor, node_exporter, Uptime Kuma 2
- **Databases & DR:** SQLite WAL (`sqlite3.Connection.backup`, `PRAGMA wal_checkpoint(TRUNCATE)`), PostgreSQL 16, MariaDB 10.11, GPG AES-256, rclone 3-2-1
- **Scripting & Forensics:** Python 3, Bash, Node.js 22/24, read-only malware/log forensics
