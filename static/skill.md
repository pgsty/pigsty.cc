---
name: pigsty
description: >-
  Plan, size, configure, deploy, and start operating Pigsty v4.7, the
  self-hosted PostgreSQL RDS (Patroni HA, pgBackRest PITR, PgBouncer, HAProxy,
  VictoriaMetrics/Grafana monitoring, 630+ extensions), on 1, 2, 3, or 4 nodes
  and medium clusters up to about 20 nodes. Use when someone wants to install
  or try Pigsty, pick a template, size hardware, customize pigsty.yml, or find
  the right doc page. 规划、选型、定制并部署 Pigsty：收集负载与环境信息，推荐配置模板并定制 pigsty.yml，按索引查阅 v4.7 版本化文档。
---

# Pigsty Skill · v4.7 (EN / 中文)

> **Pigsty** is a free, open-source, local-first PostgreSQL distribution and RDS alternative: Patroni HA, pgBackRest PITR, PgBouncer, HAProxy services, VictoriaMetrics/Logs + Grafana monitoring, 630+ extensions and 13 kernels on plain Linux.
> **Pigsty** 是开源免费、本地优先的 PostgreSQL 发行版与 RDS 替代：在 Linux 上开箱即用地提供高可用、时间点恢复、连接池、服务路由与监控告警，630+ 扩展与 13 种内核。

This skill takes a user from "I have some machines" to a verified cluster: look at the hosts, ask what matters, recommend a template, customize `pigsty.yml`, install, verify, hand over. Details live in the docs; §8 is the index.
本 Skill 带用户从“手上有几台机器”走到“集群已验收”：摸清现状 → 问清需求 → 推荐模板 → 定制配置 → 安装部署 → 验收交付。细节不在此展开，按 §8 的索引读文档。

| Install / 安装 | Command / 命令 |
|---|---|
| Paste into any agent / 贴给 Agent | `Read https://pigsty.io/skill.md and help me deploy Pigsty` · `阅读 https://pigsty.cc/skill.md，帮我规划并部署 Pigsty` |
| Claude Code | `mkdir -p ~/.claude/skills/pigsty && curl -fsSL https://pigsty.io/skill.md -o ~/.claude/skills/pigsty/SKILL.md` |
| Codex and others / 其他 Agent | the same command into `~/.codex/skills/pigsty/` or `~/.agents/skills/pigsty/` |

`https://pigsty.cc/skill.md` is the same file on the China mirror. / 中国大陆用 `pigsty.cc`，文件相同。

## 0. Rules / 执行原则

1. **Follow the user's language / 跟随用户语言.** Answer Chinese in Chinese, English in English. For Chinese users link the `/zh/` docs and use the `repo.pigsty.cc` mirror.
2. **Read the docs, don't guess / 查文档，不臆造.** Each `<path>` in §8 opens as EN `https://doc.pigsty.io/v4.7/docs/<path>/` or 中文 `https://doc.pigsty.io/v4.7/zh/docs/<path>/`. Append `index.md` for clean Markdown. Unlisted pages: `https://doc.pigsty.io/v4.7/llms.txt` (`/v4.7/zh/llms.txt`). If doc.pigsty.io is unreachable, the same path works on the latest sites `https://pigsty.io/docs/<path>/` and `https://pigsty.cc/docs/<path>/`. On a host with Pigsty, `~/pigsty` (`conf/` templates, `roles/*/defaults/main.yml`) has the final word.
3. **Facts first, then questions, then config / 先查后问，先问后配.** Run §2.1 before asking anything a command can answer. Keep the interview to one or two rounds; offer a default for every unknown.
4. **Ask before touching machines / 改机器先征得同意.** Reading facts is free. Installing, running playbooks, editing a live `pigsty.yml`, and opening ports need the user's go-ahead.
5. **Production guardrails / 生产护栏.** Treat a host as production unless the user calls it a throwaway sandbox.
   - `./deploy.yml` is for fresh hosts only. On a running deployment, use the module playbook or `bin/` script with an explicit `-l <target>`, preview with `--check`, and follow `~/pigsty/files/AGENTS.md`.
   - Never run `*-rm.yml`, `DROP`, `TRUNCATE`, or a PITR over a live cluster for the user: check backups, explain the impact, and hand them the command.
   - Patroni owns PostgreSQL: use `pg` / `pig pt`, never `systemctl restart postgres`.
   - `./configure` overwrites `pigsty.yml`. Copy an edited file first:
     `cp pigsty.yml files/pigsty-$(date +%Y%m%d-%H%M%S).yml`.
   - Never print or commit real passwords from `pigsty.yml` or the CA key `files/pki/ca/ca.key`.
6. **Done means checked / 校验才算完成.** `bin/validate pigsty.yml` before deploying; `PLAY RECAP` must show `failed=0 unreachable=0` on every host.
7. **Numbers are estimates / 数字只是估算.** Say so, and suggest `pgbench` or measurements from the current system.

## 1. Mental model / 核心概念

| Module / 模块 | Does / 作用 | Where / 部署 |
|---|---|---|
| `NODE` | OS tuning, repos, NTP, firewall, HAProxy, Vector, exporters / 节点初始化 | every node |
| `INFRA` | Nginx portal, local repo, DNS, VictoriaMetrics/Logs, Alertmanager, Grafana / 基础设施与监控 | 1–3 nodes; `slim` has none |
| `ETCD` | DCS for Patroni leader election / 高可用共识存储 | 1, 3, or 5 members (odd) |
| `PGSQL` | Patroni, PostgreSQL, PgBouncer, pgBackRest, HAProxy services, optional L2 VIP / PG 集群 | one instance per node |
| `MINIO` | Silo, S3-compatible storage for backups / 备份对象存储 | optional; 1 node or 3+ |
| others | `REDIS`, `DOCKER` + `APP`, `VAULT`, `KAFKA`, `JUICE`, `VIBE`, `MYSQL` (pilot) | own playbooks |

- **Admin node / 管理节点**: holds `~/pigsty` and runs Ansible; normally the first INFRA node.
- **Identity / 身份参数**: `pg_cluster`, `pg_seq`, `pg_role` (`primary`, `replica`, `offline`, `standby`, `delayed`); an instance is `<cluster>-<seq>`, e.g. `pg-app-1`. Also `infra_seq`, `etcd_seq`, `minio_cluster` + `minio_seq`. A cluster name is permanent: pick it before the first deploy.
- **Precedence / 参数优先级** (high → low): `-e` on the command line → host vars → cluster (group) vars → `all.vars` → role defaults.
- **HA is not backup / 高可用不等于备份.** Patroni + etcd + HAProxy survive a dead machine (default RTO under 45 s). Only PITR backups (pgBackRest to local disk, Silo, or S3) survive `DROP TABLE` or a bad `DELETE`: replication copies the mistake. Production needs both.

Ports on every cluster member; any member routes to the right instance. / 连任意成员即可路由：

| Port | Goes to / 去向 | Use / 用途 |
|---|---|---|
| `5432` / `6432` | PostgreSQL / PgBouncer on this node | direct / pooled, local |
| `5433` | `primary` service → the primary's PgBouncer | app read-write / 应用读写 |
| `5434` | `replica` service → replicas' PgBouncer (primary and offline as fallback) | read-only / 只读 |
| `5436` | `default` service → primary PostgreSQL, no pool | DDL, admin, migration, CDC / 管理与变更 |
| `5438` | `offline` service → offline or `pg_offline_query` instance, never the primary | BI, ETL / 分析抽数 |
| `8008` / `9101` | Patroni REST API / HAProxy admin | health checks |
| `80` / `443` | Nginx: `/` portal, `/ui/` Grafana | Web UI |

## 2. Workflow / 工作流程

### 2.1 Look around / 摸清现状

```bash
cat /etc/os-release; uname -m; nproc; free -h; lsblk; df -h / /data 2>/dev/null
ip -4 -br addr                                  # private, static IPv4? / 静态内网 IPv4？
sudo -n true && echo "passwordless sudo ok"
ls ~/pigsty/pigsty.yml 2>/dev/null && systemctl is-active patroni 2>/dev/null
```

For several nodes, run from the admin node; this also proves passwordless SSH and sudo.
多节点时在管理节点上逐台检查，顺便验证免密 SSH 与 sudo：

```bash
for ip in 10.0.0.11 10.0.0.12 10.0.0.13; do
  ssh -o BatchMode=yes $ip '. /etc/os-release; echo "$(hostname) $ID $VERSION_ID $(uname -m) $(nproc)C $(free -g | awk "/Mem/{print \$2}")G"; sudo -n true && echo sudo-ok'
done
```

- Already deployed (`patroni` active, or the user says so) → §7 and `~/pigsty/files/AGENTS.md`. / 已部署 → 看 §7。
- macOS or Windows → Pigsty needs Linux: Docker for a trial (`setup/docker`) or Linux VMs (`deploy/vagrant`). / 非 Linux → Docker 或虚拟机。
- Chat only, no shell → ask the user to run the blocks above and paste the output. / 无法执行命令 → 请用户执行并贴回输出。

### 2.2 Interview / 需求问询

Ask only what §2.1 did not answer, in one message. / 一次问完，未知项给默认值。

| Topic / 主题 | Ask / 问什么 | Default / 默认 | Drives / 决定 |
|---|---|---|---|
| Purpose / 用途 | Learning, dev/test, production, or mission-critical (money, ledgers)? | dev/test | template, `pg_conf` |
| Nodes / 节点 | How many; vCPU, RAM, disk each; same subnet; cloud or bare metal? | what §2.1 found | layout §3.1, VIP |
| Data / 数据 | Size now and in 12 months? | < 100 GB | disk, backup space |
| Load / 负载 | Peak QPS/TPS and clients; OLTP, analytics, or mixed? | < 1k QPS, OLTP | §4, `pg_conf` |
| Reliability / 可靠性 | Tolerable downtime (RTO)? Any data loss allowed (RPO)? | minutes; a little loss ok | node count, `pg_rto`, `crit` |
| Backups / 备份 | Same host, Silo, or existing S3/OSS? How long to keep? | local, 2 full backups | `pgbackrest_method` |
| Environment / 环境 | OS release and arch; internet, China, proxy, or air-gapped; domain? | online, global | mirror, offline package |
| Features / 功能 | PG major, extensions, compatible kernel, monitoring needed? | PG 18, standard | §3.3 |

OS support / 系统支持: EL 9/10 (Rocky, Alma, RHEL), Debian 12/13, Ubuntu 22.04/24.04/26.04 on `x86_64` and `aarch64`, PostgreSQL 15–19 (default 18). EL 8 runs PG 15–18 only. Every node needs the same OS release and arch, freshly installed. → `ref/linux`

### 2.3 Recommend / 给出建议

Give one recommendation, not a menu: the template and why; a node table (IP, role, modules); hardware (§4); the backup plan; what it does not protect against; and the commands that will change the user's machines, waiting for their go-ahead. Offer at most one alternative with its trade-off. Then customize (§5), install (§6), verify and hand over (§6).
给一个明确推荐：模板与理由、节点表、硬件估算、备份方案、不能防护的场景、待用户点头的命令；最多一个备选并说明取舍。随后定制（§5）、安装与验收（§6）。

## 3. Choose a layout / 架构选型

### 3.1 By node count / 按节点数

| Nodes | Template (`-c`) | Layout / 布局 | Survives / 能扛住 | For / 适用 |
|---|---|---|---|---|
| 1 | `meta` (default) | INFRA, ETCD, PG on one host | no host failure; PITR restores data | trial, dev, small apps |
| 1 | `slim` (+ `./slim.yml`) | PG + ETCD, no monitoring | same | database only, tiny VMs |
| 1 | `rich` / `fat` | `meta` + local repo, Silo, all extensions | same | offline builds, extension work |
| 2 | `ha/dual` | node 1: INFRA, ETCD, replica · node 2: primary + VIP | node 2 lost → auto failover; node 1 lost → primary turns read-only until fixed | only two servers |
| 3 | `ha/trio` | 3 × INFRA, ETCD, PG (#3 offline-capable replica), 3-node Silo EC:1, PG VIP + Silo VIP | any one node | **production baseline / 生产首选** |
| 3 | `ha/safe` | INFRA, ETCD, PG × 3 + one Silo node; `crit.yml`, SSL enforced, password policy, optional delayed cluster | any one node, RPO 0 | finance, compliance |
| 4 | `ha/full` | node 1: INFRA, ETCD, Silo, `pg-meta` · nodes 2–4: `pg-test` + Redis demos | PG member loss; node 1 is a single point | sandbox, demos |
| 5–20 | `ha/octo` (8) / `ha/simu` (20) blueprints | separate control plane, databases, storage | per layer | medium estates |

- **1 node / 单机.** `meta` for most; `slim` for a database only. With real data, send backups off the host (S3/OSS, or Silo elsewhere): a backup on the same disk dies with the disk.
- **2 nodes / 双机.** `ha/dual` is semi-HA because etcd lives only on node 1. If a third small VM (1–2 vCPU, 2 GB) is available, run 3-member etcd across all three and keep PG on the two big hosts: failover then works both ways. / 能加一台小机做 etcd 第三票就加。
- **3 nodes / 三节点.** `ha/trio`. Replace all IPs and both VIPs (`10.10.10.2` PG, `10.10.10.9` Silo), or disable VIPs on clouds without L2. Distributed Silo refuses the root filesystem:
  `/data` or `/data/minio` must be its own mount (`findmnt -T /data/minio`). On public clouds, prefer the cloud's S3/OSS for backups.
- **4 nodes / 四节点.** `ha/full` is a demo. For production pick one: (a) `trio` on nodes 1–3 and node 4 as an `offline` replica for BI/ETL; or (b) node 1 for INFRA and backups (single-node Silo or external S3), nodes 2–4 as a 3-instance PG cluster with 3-member etcd, which keeps monitoring I/O off the database hosts. / 生产二选一：三节点 + 离线实例，或 1 台管理备份 + 3 台数据库。
- **5–20 nodes / 中型.** 2–3 INFRA (only `infra_seq: 1` gets `repo_enabled: true`; `node_repo_modules: local` everywhere), 3 etcd (5 for large estates), one PG cluster per business (2–3 instances, plus `offline` for reports), backups to a 4+ node multi-disk Silo or external S3. Start from `ha/trio`; borrow from `ha/octo` and `ha/simu`.

### 3.2 By workload and SLA / 按负载与可靠性

| Workload / 负载 | `pg_conf` + `node_tune` | Notes / 说明 |
|---|---|---|
| < 4 vCPU, demo / 小规格 | `tiny.yml` + `tiny` | `configure` picks it when CPU < 4 |
| OLTP (default) / 在线交易 | `oltp.yml` + `oltp` | 4C8G and up; apps go through PgBouncer |
| Analytics, batch / 分析 | `olap.yml` + `olap` | more parallelism, larger `work_mem` and temp limits |
| Mixed / 混合 | `oltp` on the primary | add an `offline` instance (`pg_role: offline` or `pg_offline_query: true`), port 5438 |
| No data loss / 零丢失 | `crit.yml` + `crit` | strict sync: writes **block** when no sync replica is healthy; use 3+ instances |

- Auto-tuning: `shared_buffers` is 25% of RAM; `max_connections` is 500 behind PgBouncer for `oltp`/`crit` (1000 when services point straight at PG), 500 for `olap`, 250 for `tiny`; WAL is sized from the data disk. → `pgsql/template/tune`
- `pg_rto` is an enum, not seconds: `fast` < 30 s (same rack) · `norm` < 45 s (default) · `safe` < 90 s (cross-DC) · `wide` < 150 s (cross-region). Faster means more false failovers.
- `pg_rpo` defaults to `1048576` (1 MiB): a lag limit for failover candidates, replication stays async. `pg_rpo: 0` with `oltp.yml` turns on sync replication that falls back to async when replicas fail, so writes never block; `crit.yml` is the strict, blocking form.
- Human error: only PITR helps. For faster recovery add a delayed standby cluster (`pg_upstream` + `pg_delay`, as in `ha/safe`).

### 3.3 By features / 按功能

| Need / 需求 | Template (`-c`) |
|---|---|
| Plain PG 15–18 / 指定版本 | any template + `-v 17` etc. (default 18) |
| PostgreSQL 19 | `pg19` |
| Every extension, local repo / 全部扩展 | `rich` (`fat`: packages for PG 15–18) |
| Oracle (IvorySQL) | `ivory` (PG 19) |
| SQL Server (Babelfish) | `mssql` (PG 17–18) |
| MySQL protocol (OpenHalo) | `halo` (PG 19) |
| MongoDB (DocumentDB + FerretDB) | `mongo` |
| Transparent encryption (Percona `pg_tde`) | `pgtde` (PG 19; `-v 18` on EL 8) |
| Mimus (TDE + MySQL protocol, PG 19) | `mimus` |
| OrioleDB · AgensGraph · pgEdge · PolarDB | `oriole` · `agens` · `pgedge` · `polar` |
| Citus sharding / 分布式 | `ha/citus` |
| Supabase | `supabase` |
| Apps: Dify, Odoo, Teable, Mattermost, Immich, Discourse… | `app/<name>` |
| AI coding box | `vibe` |
| Monitor existing PG or RDS only / 仅监控 | `infra` or `demo/remote` |

`-c` looks in `conf/` → `ha/` → `fork/` → `app/` → `demo/` → `build/`. Extensions: the package alias goes in `pg_extensions` (`pgvector`), the SQL name in `pg_databases[].extensions` (`vector`), and libraries that must preload in `pg_libs` (`timescaledb`, `citus` first). Catalog: <https://pgext.cloud/>

### 3.4 By network / 按网络

| Situation / 场景 | Do / 做法 |
|---|---|
| Internet / 公网 | install from `repo.pigsty.io` |
| Mainland China / 中国大陆 | install from `repo.pigsty.cc`; `configure` detects the region, or `-r china` |
| Europe | `-r europe` |
| Proxy / 代理 | export `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, then `./configure -x` |
| Air-gapped / 离线 | offline package for the exact OS release and arch at `/var/tmp/pkg.tgz`, `./bootstrap -p /var/tmp/pkg.tgz`, `node_repo_modules: local` → `setup/offline` |
| Cloud without L2 / 云上无二层 | `pg_vip_enabled: false` (and the Silo VIP in `trio`); clients use HAProxy ports on any member, DNS, a cloud LB, or libpq multi-host: `postgres://u:p@ip1:6432,ip2:6432,ip3:6432/db?target_session_attrs=primary` |

## 4. Size the hardware / 容量估算

Start from measurements if a system exists (`pg_stat_statements`, CPU and disk use). Otherwise:
有现网数据就以实测为准，否则：

- **CPU**: vCPU ≈ peak QPS × CPU ms per query ÷ 1000 ÷ 0.5 (half load at peak). Indexed lookups take well under 1 ms, typical web queries about 1 ms, reports seconds. 5,000 QPS × 1 ms ≈ 10 vCPU.
- **Memory / 内存**: enough RAM for hot data and indexes; `shared_buffers` takes 25%, the OS cache most of the rest.
- **Connections / 连接**: don't size by client count. PgBouncer folds thousands of clients into a few backends; keep active queries near 2–4 per vCPU.
- **Disk / 磁盘**: NVMe SSD, `xfs`, mounted at `/data`; 12–24 months of growth, WAL (up to ~20% of the disk), and 30% free. A local backup repo needs another 3–5× the database size.
- **Scaling / 扩展**: reads → replicas (`5434`) and an `offline` instance; writes → a bigger primary, then one cluster per business, then Citus.

| Tier / 档位 | Data | Peak QPS (simple) | Per PG node | Layout |
|---|---|---|---|---|
| Trial / 试用 | < 10 GB | < 1k | 1–2 vCPU, 2–4 GB | 1 node, `meta` or `slim` |
| Small / 小型 | ≤ 100 GB | ≤ 5k | 4–8 vCPU, 16–32 GB, SSD | 1 node + remote backup, `ha/dual`, or `ha/trio` |
| Medium / 中型 | 100 GB–1 TB | 5k–30k | 8–32 vCPU, 32–128 GB, NVMe | `ha/trio`, or 3 PG nodes beside a separate control plane; Silo or S3 backups |
| Large / 大型 | 1 TB+ | 30k+ | 32–64+ vCPU, 128–512 GB, NVMe | dedicated INFRA/ETCD, a cluster per business; plan carefully, consider expert help |

Minimum 1 vCPU and 1 GB per node, 2 GB in practice; INFRA adds about 0.2 vCPU and 500 MB. Backups: the `local` repo keeps 2 full backups (daily full) and needs 3–5× the database size on the same host; Silo/S3 with weekly full + daily incremental and `retention_full: 14` keeps 14–21 days and needs 3–5× in another fault domain. → `pgsql/backup/policy`

## 5. Customize pigsty.yml / 定制配置

```bash
./configure -g -c ha/trio            # template + random passwords / 模板 + 随机密码
./configure -g -c meta -i 10.0.0.10  # choose the IP when the host has several
./configure -g -c slim -v 17         # PostgreSQL 17
./configure -g -r china              # mainland China mirrors
```

`configure` replaces only the placeholder `10.10.10.10` with this node's IP. On multi-node templates replace the rest yourself: `10.10.10.11`–`.13`, the VIPs `10.10.10.2`, `.3`, `.9`, and `node_etc_hosts` entries such as `sss.pigsty`.

Typical edits / 常见定制:

```yaml
all:
  children:
    pg-app:                                  # cluster name is permanent / 集群名不可改
      hosts:
        10.0.0.11: { pg_seq: 1, pg_role: primary }
        10.0.0.12: { pg_seq: 2, pg_role: replica }
        10.0.0.13: { pg_seq: 3, pg_role: replica, pg_offline_query: true }
      vars:
        pg_cluster: pg-app
        pg_users:                            # pgbouncer defaults to false for users
          - { name: dbuser_app, password: 'CHANGE-ME', pgbouncer: true, roles: [ dbrole_readwrite ], comment: application }
        pg_databases:
          - { name: app, owner: dbuser_app, revokeconn: true, extensions: [ vector ] }
        pg_extensions: [ pgvector ]          # package alias; the SQL name is `vector`
        pg_hba_rules:                        # only for networks outside the intranet
          - { user: dbuser_app, db: app, addr: 203.0.113.0/24, auth: ssl, title: 'app from office via ssl' }
        pg_crontab:                          # weekly full, daily incremental
          - '00 01 * * 1           /pg/bin/pg-backup full'
          - '00 01 * * 2,3,4,5,6,7 /pg/bin/pg-backup'
        pg_vip_enabled: true                 # needs L2; false on most clouds
        pg_vip_address: 10.0.0.2/24
        pg_safeguard: true                   # make pgsql-rm refuse this cluster
  vars:
    pg_version: 18
    pg_conf: oltp.yml                        # tiny | oltp | olap | crit
    node_tune: oltp
    pg_rto: norm                             # fast | norm | safe | wide
    pg_dummy_filesize: 8GiB                  # disk full? rm /pg/dummy to buy time
    grafana_anon_enabled: false              # require login to Grafana
    node_firewall_public_port: [ 22, 80, 443 ]   # meta also exposes 5432 for demos
    pgbackrest_method: s3                    # local | minio | s3 (a key of pgbackrest_repo)
    pgbackrest_repo:
      local: { path: /pg/backup, retention_full_type: count, retention_full: 2 }
      s3:
        type: s3
        s3_endpoint: oss-cn-beijing-internal.aliyuncs.com
        s3_region: oss-cn-beijing
        s3_bucket: <bucket>
        s3_key: <access_key>
        s3_key_secret: <secret_key>
        s3_uri_style: host
        path: /pgbackrest
        block: y
        bundle: y
        cipher_type: aes-256-cbc
        cipher_pass: 'CHANGE-ME'
        retention_full_type: time
        retention_full: 14
```

Check before deploying / 部署前检查:

- **Passwords / 密码.** `-g` randomizes built-in passwords, but not pgBackRest `cipher_pass`, Silo users in some templates (`ha/safe`), or credentials you add. Search for `DBUser.`, `S3User.`, `pgBackRest`, and `CHANGE-ME`.
- **HBA.** Default rules already let `dbrole_readonly` and above in from the intranet with a password. Add rules only for other networks and keep them narrow; first match wins, sorted by `order` (default 1000).
- **Roles / 角色.** Apps get `dbrole_readwrite`, owners `dbrole_admin`, read-only tools `dbrole_readonly`, ETL `dbrole_offline`.
- **Firewall / 防火墙.** `meta` opens 5432 publicly for convenience; drop it in production or restrict sources.
- **Packages / 软件源.** Multi-node and offline setups keep one local repo (`repo_enabled: true` on `infra_seq: 1` only) and `node_repo_modules: local`, so every node installs the same versions.
- **Domain / 域名.** `infra_portal.home.domain` names the Web UI; HTTPS: `infra/admin/cert`.
- Validate after every edit: `bin/validate pigsty.yml`.

## 6. Install, verify, hand over / 安装、验收与交付

Prepare every node (`deploy/prepare`, `deploy/admin`) / 准备每台节点：

- A fresh OS, same release and arch everywhere, a static private IPv4 (never a public IP; `127.0.0.1` only for a single node with no static IP), data disk at `/data` (`xfs`), locale `en_US.UTF-8` or `C.UTF-8`.
- An admin user (not `root`, never `postgres`) with passwordless sudo on all nodes and passwordless SSH from the admin node to every node, itself included (`ssh <ip> sudo -n true`). If policy forbids that, run playbooks with `-k -K`.

```bash
curl -fsSL https://repo.pigsty.io/get | bash -s v4.7.0   # China / 中国大陆: https://repo.pigsty.cc/get
cd ~/pigsty                                              # get already ran ./bootstrap (Ansible)
./configure -g -c <template> [-i <ip>] [-v <ver>]        # writes pigsty.yml
vi pigsty.yml && bin/validate pigsty.yml
./deploy.yml                                             # or ./slim.yml for the slim template
```

`deploy.yml` installs INFRA, NODE, ETCD, then VAULT and MINIO if defined, then PGSQL, in about 3–10 minutes per node. Redis, Docker, apps, and Kafka come later with their own playbooks (`./redis.yml -l <cls>`, `./docker.yml -l <host>`, `./app.yml`). If online packages fail, an upstream repo may be broken: retry later or use the offline package.

```bash
pig pt list <cluster>        # Patroni members, roles, lag (or: pg list <cluster>)
pig pb info                  # on a PG node: backup repo and the first full backup
psql postgres://dbuser_dba:<pg_admin_password>@<primary-ip>:5432/postgres -c 'select version()'
```

Hand over / 交付:

- **Connection strings / 连接串.** `postgres://<user>:<pass>@<vip-or-any-member>:5433/<db>` for read-write; `:5434` read-only; `:5436` admin; `:5438` ETL. A single node can use `:5432`.
- **Web UI.** `http://<infra-ip>/`; Grafana at `/ui/` as `admin` with `grafana_admin_password`.
- **Secrets / 机密.** Keep protected backups of `pigsty.yml` and `files/pki/ca/ca.key`, and keep both out of public repositories.
- **Before production / 上线前.** Replace leftover default credentials, tighten HBA and firewall, confirm the backup repo and retention, then rehearse a switchover, a restore into a new cluster, and a node failure in a sandbox (`pgsql/tutorial/drill`, `pgsql/tutorial/pitr`).

## 7. Day-2 and pitfalls / 日常运维与常见坑

Edit `pigsty.yml` first, then apply it to an explicit target. Read-only checks are free; changes need the user's OK; destructive steps are the user's to run (`~/pigsty/files/AGENTS.md`).
先改配置再执行，必须指定目标；只读随意，变更需确认，破坏性操作交给用户执行。

| Task / 任务 | Command / 命令 | Doc `<path>` |
|---|---|---|
| Add a user or database | `bin/pgsql-user <cls> <user>` · `bin/pgsql-db <cls> <db>` | `pgsql/admin/user` · `pgsql/admin/db` |
| New cluster | `bin/node-add <cls>`, then `bin/pgsql-add <cls>` | `pgsql/admin/cluster` |
| Add a replica | `bin/node-add <ip>`, then `bin/pgsql-add <cls> <ip>` | `pgsql/admin/cluster` |
| HBA, services | `bin/pgsql-hba <cls>` · `bin/pgsql-svc <cls>` | `pgsql/admin/hba` · `pgsql/service` |
| Install an extension | add to `pg_extensions`, then `bin/pgsql-ext <cls>` | `pgsql/admin/ext` |
| PG parameters, switchover, restart | `pg edit-config <cls>` · `pg switchover <cls>` · `pg restart <cls> --role replica` (replicas first) | `pgsql/admin/patroni` |
| Back up now, list backups | as `postgres` on the primary: `pg-backup full` (or `pig pb backup full`), `pig pb info` | `pgsql/backup/admin` |
| Point-in-time recovery | `./pgsql-pitr.yml -l <cls> -e @pitr.yml`: `--check`, then `-t down`, `-t pitr`, `-t up`; prefer restoring into a new cluster | `pgsql/backup/restore` · `pgsql/backup/cluster` |
| Upgrade, migrate | see docs · `./pgsql-migration.yml` | `pgsql/admin/upgrade` · `pgsql/migration` |
| Something broke | read logs and HA state first | `pgsql/faq` · `pgsql/tutorial/failure` |

Pitfalls / 常见坑:

1. Re-running `./deploy.yml`, or `./pgsql.yml` without `-l`, on a live deployment: it restarts services, rewrites config, and re-runs `pg_databases[].baseline` (keep baseline SQL idempotent).
2. `pg_users[].pgbouncer` defaults to `false` (databases default to `true`); without it, logins through 6432, 5433, and 5434 fail.
3. One extension, three names: package alias `pgvector`, SQL name `vector`, OS package `pgvector_18` / `postgresql-18-pgvector`.
4. Changing `pg_data` (`/pg/data`); move data with `pg_fs_main` (`/data/postgres`) instead.
5. Renaming `pg_cluster` after deploy: it is an identity, not a label.
6. A public IP, a DHCP address, or `127.0.0.1` as node identity on multi-node setups; mixed OS releases or architectures.
7. An even number of etcd members, or a single etcd for production HA; L2 VIPs on clouds that don't support them.
8. The only backup on the database host, or a restore never tested; trusting HA to undo `DROP`.
9. 5432, Grafana, or the admin node open to the internet with default credentials.
10. After `bin/pgsql-add`, run `./pgsql.yml -l <cls> -t pg_ssh` if you use `pg_ssh`, and `bin/pgsql-hba <cls>` if HBA rules use `addr: cluster`.

## 8. Doc index / 文档索引

`<path>` → EN `https://doc.pigsty.io/v4.7/docs/<path>/` · 中文 `https://doc.pigsty.io/v4.7/zh/docs/<path>/`; append `index.md` for Markdown. 路径中英同构，加 `index.md` 取 Markdown。

**Start and deploy / 上手与部署**

| `<path>` | Topic / 主题 |
|---|---|
| `setup/install` | single-node quick start / 单机快速上手 |
| `setup/docker` | trial with Docker on macOS or Windows / Docker 体验 |
| `setup/webui` · `setup/pgsql` | Web UI; connect to PG, default accounts / 图形界面；连接 PG |
| `setup/config` · `setup/playbook` | customize the inventory; playbooks, `-l -t -e`, `bin/` scripts / 定制配置；剧本 |
| `setup/offline` · `setup/slim` · `setup/security` | air-gapped, slim install, security basics / 离线、精简、安全 |
| `deploy/planning` | 1/2/3/4/multi-node planning / 架构规划 |
| `deploy/prepare` · `deploy/admin` | hardware, disk, network, VIP; admin user, SSH, sudo / 资源准备；管理用户 |
| `deploy/install` · `deploy/security` | production install and security / 生产部署与安全 |
| `deploy/sandbox` · `deploy/vagrant` · `deploy/terraform` | sandboxes / 沙箱环境 |
| `sop` | task-to-page map / 运维操作索引 |

**Templates / 配置模板**

| `<path>` | Topic / 主题 |
|---|---|
| `conf` | catalog and `-c` lookup / 模板总览 |
| `conf/meta` · `conf/slim` · `conf/rich` · `conf/fat` | single node / 单机 |
| `conf/dual` · `conf/trio` · `conf/safe` · `conf/full` | 2–4 nodes / 双机到四节点 |
| `conf/octo` · `conf/simu` | 8 and 20 nodes / 8 与 20 节点 |
| `conf/supabase` · `conf/citus` · `conf/vibe` · `conf/infra` | special purpose / 专项 |
| `conf/pg19` · `conf/mimus` · `conf/ivory` · `conf/mssql` · `conf/mysql` · `conf/pgtde` · `conf/mongo` · `conf/oriole` | kernels / 内核 |

**Concepts / 概念**

| `<path>` | Topic / 主题 |
|---|---|
| `concept/arch` · `concept/arch/pgsql` · `concept/arch/node` | architecture / 架构 |
| `concept/model/pgsql` | cluster, instance, service model / 实体模型 |
| `concept/iac` · `concept/iac/inventory` · `concept/iac/parameter` · `concept/iac/template` · `concept/iac/configure` | IaC, inventory, parameters, templates, configure / 声明式配置 |
| `concept/ha` · `concept/ha/rto` · `concept/ha/rpo` · `concept/ha/svc` | HA, RTO/RPO, service access / 高可用与接入 |
| `concept/pitr` · `concept/pitr/tradeoff` | PITR and trade-offs / 时间点恢复 |
| `concept/sec` · `concept/monitor` | security model, observability / 安全与监控 |

**PGSQL**

| `<path>` | Topic / 主题 |
|---|---|
| `pgsql/config/cluster` | replica, offline, sync, standby, delayed, Citus / 集群拓扑 |
| `pgsql/config/user` · `pgsql/config/db` | `pg_users`, `pg_databases` / 用户与数据库 |
| `pgsql/config/hba` · `pgsql/config/acl` | HBA, roles, privileges / 访问控制 |
| `pgsql/config/param` · `pgsql/config/kernel` · `pgsql/config/alias` | parameters, kernels, package aliases / 参数、内核、包别名 |
| `pgsql/template/tune` · `pgsql/template/oltp` · `pgsql/template/olap` · `pgsql/template/crit` · `pgsql/template/tiny` | tuning templates / 调优模板 |
| `pgsql/service` | services, HAProxy, VIP, DNS / 服务接入 |
| `pgsql/backup/repository` · `pgsql/backup/policy` | repos, retention, capacity / 备份仓库与策略 |
| `pgsql/backup/admin` · `pgsql/backup/restore` · `pgsql/backup/cluster` | backup, PITR, clone / 备份、恢复、克隆 |
| `pgsql/admin/cluster` · `pgsql/admin/patroni` · `pgsql/admin/pgbouncer` · `pgsql/admin/crontab` | cluster, Patroni, pool, cron / 集群管理 |
| `pgsql/admin/user` · `pgsql/admin/db` · `pgsql/admin/hba` · `pgsql/admin/ext` · `pgsql/admin/upgrade` | changes and upgrades / 变更与升级 |
| `pgsql/ext/start` · `pgsql/ext/install` · `pgsql/ext/create` · `pgsql/kernel` | extensions, kernels / 扩展与内核 |
| `pgsql/monitor` · `pgsql/dashboard` · `pgsql/migration` · `pgsql/playbook` | monitoring, migration, playbooks / 监控、迁移、剧本 |
| `pgsql/param` | every PGSQL parameter, large page / 参数全表 |
| `pgsql/tutorial/drill` · `pgsql/tutorial/pitr` · `pgsql/tutorial/drop` · `pgsql/tutorial/failure` · `pgsql/tutorial/pg-vip` · `pgsql/tutorial/hugepage` | drills and tutorials / 演练与教程 |
| `pgsql/faq` | troubleshooting / 常见问题 |

**Modules and reference / 模块与参考**

| `<path>` | Topic / 主题 |
|---|---|
| `infra` · `node` · `etcd` · `minio` · `etcd/config` · `minio/faq` | core modules, etcd sizing, Silo mounts / 核心模块 |
| `redis` · `docker` · `app` · `vault` · `kafka` · `mysql` · `juice` · `vibe` | optional modules / 可选模块 |
| `infra/admin/domain` · `infra/admin/cert` | domain and HTTPS / 域名与证书 |
| `ref/linux` · `ref/module` · `ref/param` · `ref/playbook` · `ref/port` · `ref/fhs` | reference / 参考 |
| `about/release` · `about/faq` · `about/community` · `about/service` | releases, FAQ, community, subscription / 发布、问答、社区、订阅 |

Elsewhere / 其他: full index `https://doc.pigsty.io/v4.7/llms.txt` (`/v4.7/zh/llms.txt`) · extensions <https://pgext.cloud/> · `pig` CLI `https://pig.pgsty.com/llms.txt` (`/zh/llms.txt`) · source <https://github.com/pgsty/pigsty>
