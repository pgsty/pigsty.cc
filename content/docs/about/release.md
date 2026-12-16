---
title: 发布注记
weight: 160
description: Pigsty 历史版本发布说明
icon: fa-solid fa-clipboard-list
categories: [参考]
---

最新稳定版 [**Pigsty v4.7.0**](#v470) 于 2026-12-16 正式发布。可在 [**GitHub**](https://github.com/pgsty/pigsty/releases/tag/v4.7.0) 下载源码包、14 份离线包和 SHA-256 校验清单，也可按平台选择 [**国内镜像**](/docs/setup/offline/)。

|      版本       |  发布日期  | 摘要                                                                     |                                         发布页面                                          |
|:---------------:|:----------:|--------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------:|
| [v4.7.0](#v470) | 2026-12-16 | PG19 稳定，Mimus 内核，637 扩展，VAULT 模块，安全加固 | [v4.7.0](https://github.com/pgsty/pigsty/releases/tag/v4.7.0) |
| [v4.6.0](#v460) | 2026-11-13 | VAULT 密钥管理、MySQL 8.4 重构、PG 18.7、625 个扩展与基础设施升级        |               [v4.6.0](https://github.com/pgsty/pigsty/releases/tag/v4.6.0)               |
| [v4.5.0](#v450) | 2026-08-15 | Silo、Kafka、MySQL、Valkey、575 个扩展与安全编排改进                     |               [v4.5.0](https://github.com/pgsty/pigsty/releases/tag/v4.5.0)               |
| [v4.4.0](#v440) | 2026-07-10 | PG 19 beta 支持，531 个扩展，内核更新与 Pig CLI 改进                     |               [v4.4.0](https://github.com/pgsty/pigsty/releases/tag/v4.4.0)               |
| [v4.3.0](#v430) | 2026-05-01 | 510 扩展，Infra / PGSQL / 内核包批量更新，Ubuntu 26 支持                 |               [v4.3.0](https://github.com/pgsty/pigsty/releases/tag/v4.3.0)               |
| [v4.2.2](#v422) | 2026-03-23 | Insforge 应用自建，Infra 包批量更新，新增 pdu，pgdog，tigerfs            |               [v4.2.2](https://github.com/pgsty/pigsty/releases/tag/v4.2.2)               |
| [v4.2.1](#v421) | 2026-03-06 | 移除 PG13 支持，新增扩展，问题修复                                       |               [v4.2.1](https://github.com/pgsty/pigsty/releases/tag/v4.2.1)               |
| [v4.2.0](#v420) | 2026-02-28 | 例行小版本更新，六大 PG 内核集中更新                                     |               [v4.2.0](https://github.com/pgsty/pigsty/releases/tag/v4.2.0)               |
| [v4.1.0](#v410) | 2026-02-12 | 大小版本更新支持，Agent-Native CLI，默认防火墙安全策略收紧               |               [v4.1.0](https://github.com/pgsty/pigsty/releases/tag/v4.1.0)               |
| [v4.0.0](#v400) | 2026-01-28 | Victoria 可观测性，安全加固，JUICE/VIBE 模块，容器支持，Apache-2.0       |               [v4.0.0](https://github.com/pgsty/pigsty/releases/tag/v4.0.0)               |
| [v3.7.0](#v370) | 2025-12-02 | PG18 成为默认，437 个扩展，EL10 与 Debian13 支持，PGEXT.CLOUD            |               [v3.7.0](https://github.com/pgsty/pigsty/releases/tag/v3.7.0)               |
| [v3.6.1](#v361) | 2025-08-15 | 例行 PG 小版本更新，PGDG 中国区域镜像，EL9，D13 存根                     |               [v3.6.1](https://github.com/pgsty/pigsty/releases/tag/v3.6.1)               |
| [v3.6.0](#v360) | 2025-07-30 | pgactive，MinIO / ETCD 改进，安装简化，配置梳理                          |               [v3.6.0](https://github.com/pgsty/pigsty/releases/tag/v3.6.0)               |
| [v3.5.0](#v350) | 2025-06-16 | PG18 beta，421 扩展，监控升级，代码重构                                  |               [v3.5.0](https://github.com/pgsty/pigsty/releases/tag/v3.5.0)               |
| [v3.4.1](#v341) | 2025-04-05 | OpenHalo & OrioleDB，MySQL 兼容，pgAdmin 改进                            |               [v3.4.1](https://github.com/pgsty/pigsty/releases/tag/v3.4.1)               |
| [v3.4.0](#v340) | 2025-03-30 | 备份改进，自动证书，AGE，Ivory 全平台，本地化，架构与参数改进            |               [v3.4.0](https://github.com/pgsty/pigsty/releases/tag/v3.4.0)               |
| [v3.3.0](#v330) | 2025-02-24 | 404 扩展，扩展目录，App 剧本，Nginx 定制，DocumentDB 支持                |               [v3.3.0](https://github.com/pgsty/pigsty/releases/tag/v3.3.0)               |
| [v3.2.2](#v322) | 2025-01-23 | 390扩展，Omnigres 支持，Mooncake，Citus13 与 PG17 支持                   |               [v3.2.2](https://github.com/pgsty/pigsty/releases/tag/v3.2.2)               |
| [v3.2.1](#v321) | 2025-01-12 | 350扩展，Ivory4，Citus 强化，Odoo 模板                                   |               [v3.2.1](https://github.com/pgsty/pigsty/releases/tag/v3.2.1)               |
| [v3.2.0](#v320) | 2024-12-24 | 扩展管理 CLI，Grafana 强化，ARM64 扩展补完                               |               [v3.2.0](https://github.com/pgsty/pigsty/releases/tag/v3.2.0)               |
| [v3.1.0](#v310) | 2024-11-24 | PG 17 升默认大版本，配置简化，Ubuntu24 与 ARM 支持，Supabase，MinIO 改进 |               [v3.1.0](https://github.com/pgsty/pigsty/releases/tag/v3.1.0)               |
| [v3.0.4](#v304) | 2024-10-30 | PG 17 扩展，OLAP 全家桶，pg_duckdb                                       |               [v3.0.4](https://github.com/pgsty/pigsty/releases/tag/v3.0.4)               |
| [v3.0.3](#v303) | 2024-09-27 | PostgreSQL 17，Etcd 运维优化，IvorySQL 3.4，PostGIS 3.5                  |               [v3.0.3](https://github.com/pgsty/pigsty/releases/tag/v3.0.3)               |
| [v3.0.2](#v302) | 2024-09-07 | 精简安装模式，PolarDB 15支持，监控视图更新                               |               [v3.0.2](https://github.com/pgsty/pigsty/releases/tag/v3.0.2)               |
| [v3.0.1](#v301) | 2024-08-31 | 例行问题修复，Patroni 4支持，Oracle 兼容性改进                           |               [v3.0.1](https://github.com/pgsty/pigsty/releases/tag/v3.0.1)               |
| [v3.0.0](#v300) | 2024-08-25 | 333个扩展插件，可插拔内核，MSSQL，Oracle，PolarDB 兼容性                 |               [v3.0.0](https://github.com/pgsty/pigsty/releases/tag/v3.0.0)               |
| [v2.7.0](#v270) | 2024-05-20 | 扩展大爆炸，新增20+强力扩展插件，与多款 Docker 应用                      |               [v2.7.0](https://github.com/pgsty/pigsty/releases/tag/v2.7.0)               |
| [v2.6.0](#v260) | 2024-02-28 | PG 16 作为默认大版本，引入 ParadeDB 与 DuckDB 等扩展                     |               [v2.6.0](https://github.com/pgsty/pigsty/releases/tag/v2.6.0)               |
| [v2.5.1](#v251) | 2023-12-01 | 例行小版本更新，PG16 重要扩展支持                                        |               [v2.5.1](https://github.com/pgsty/pigsty/releases/tag/v2.5.1)               |
| [v2.5.0](#v250) | 2023-09-24 | Ubuntu/Debian 支持：bullseye, bookworm, jammy, focal                     |               [v2.5.0](https://github.com/pgsty/pigsty/releases/tag/v2.5.0)               |
| [v2.4.1](#v241) | 2023-09-24 | Supabase/PostgresML 支持与各种新扩展：graphql, jwt, pg_net, vault        |               [v2.4.1](https://github.com/pgsty/pigsty/releases/tag/v2.4.1)               |
| [v2.4.0](#v240) | 2023-09-14 | PG16，监控 RDS，服务咨询支持，新扩展：中文分词全文检索/图/HTTP/嵌入等    |               [v2.4.0](https://github.com/pgsty/pigsty/releases/tag/v2.4.0)               |
| [v2.3.1](#v231) | 2023-09-01 | 带 HNSW 的 PGVector，PG 16 RC1, 文档翻新，中文文档，例行问题修复         |               [v2.3.1](https://github.com/pgsty/pigsty/releases/tag/v2.3.1)               |
| [v2.3.0](#v230) | 2023-08-20 | 主机 VIP, ferretdb, nocodb, MySQL 存根，CVE 修复                         |               [v2.3.0](https://github.com/pgsty/pigsty/releases/tag/v2.3.0)               |
| [v2.2.0](#v220) | 2023-08-04 | 仪表盘 & 置备重做，UOS 兼容性                                            |               [v2.2.0](https://github.com/pgsty/pigsty/releases/tag/v2.2.0)               |
| [v2.1.0](#v210) | 2023-06-10 | 支持 PostgreSQL 12 ~ 16beta                                              |               [v2.1.0](https://github.com/pgsty/pigsty/releases/tag/v2.1.0)               |
| [v2.0.2](#v202) | 2023-03-31 | 新增 pgvector 支持，修复 MinIO CVE                                       |               [v2.0.2](https://github.com/pgsty/pigsty/releases/tag/v2.0.2)               |
| [v2.0.1](#v201) | 2023-03-21 | v2 错误修复，安全增强，升级 Grafana 版本                                 |               [v2.0.1](https://github.com/pgsty/pigsty/releases/tag/v2.0.1)               |
| [v2.0.0](#v200) | 2023-02-28 | 架构大升级，兼容性、安全性、可维护性显著增强                             |               [v2.0.0](https://github.com/pgsty/pigsty/releases/tag/v2.0.0)               |
| [v1.5.1](#v151) | 2022-06-18 | Grafana 安全性修复                                                       |               [v1.5.1](https://github.com/pgsty/pigsty/releases/tag/v1.5.1)               |
| [v1.5.0](#v150) | 2022-05-31 | Docker 应用程序支持                                                      |               [v1.5.0](https://github.com/pgsty/pigsty/releases/tag/v1.5.0)               |
| [v1.4.1](#v141) | 2022-04-20 | 错误修复 & 英文文档完整翻译                                              |               [v1.4.1](https://github.com/pgsty/pigsty/releases/tag/v1.4.1)               |
| [v1.4.0](#v140) | 2022-03-31 | MatrixDB 支持，分离 INFRA/NODES/PGSQL/REDIS 模块                         |               [v1.4.0](https://github.com/pgsty/pigsty/releases/tag/v1.4.0)               |
| [v1.3.0](#v130) | 2021-11-30 | PGCAT 重整 & PGSQL 增强 & Redis Beta 支持                                |               [v1.3.0](https://github.com/pgsty/pigsty/releases/tag/v1.3.0)               |
| [v1.2.0](#v120) | 2021-11-03 | 默认 PGSQL 版本升级至 14                                                 |               [v1.2.0](https://github.com/pgsty/pigsty/releases/tag/v1.2.0)               |
| [v1.1.0](#v110) | 2021-10-12 | 主页，JupyterLab, PGWEB, Pev2 & pgbadger                                 |               [v1.1.0](https://github.com/pgsty/pigsty/releases/tag/v1.1.0)               |
| [v1.0.0](#v100) | 2021-07-26 | v1 正式版，监控系统重整                                                  |               [v1.0.0](https://github.com/pgsty/pigsty/releases/tag/v1.0.0)               |
| [v0.9.0](#v090) | 2021-04-04 | Pigsty 图形界面，命令行界面，日志集成                                    |               [v0.9.0](https://github.com/pgsty/pigsty/releases/tag/v0.9.0)               |
| [v0.8.0](#v080) | 2021-03-28 | 服务置备，定制对外暴露的数据库服务                                       |               [v0.8.0](https://github.com/pgsty/pigsty/releases/tag/v0.8.0)               |
| [v0.7.0](#v070) | 2021-03-01 | 仅监控部署，监控现有 PostgreSQL 实例                                     |               [v0.7.0](https://github.com/pgsty/pigsty/releases/tag/v0.7.0)               |
| [v0.6.0](#v060) | 2021-02-19 | 架构增强，将 PG 与 Consul 解耦                                           |               [v0.6.0](https://github.com/pgsty/pigsty/releases/tag/v0.6.0)               |
| [v0.5.0](#v050) | 2021-01-07 | 支持在配置中定义业务数据库/用户                                          |               [v0.5.0](https://github.com/pgsty/pigsty/releases/tag/v0.5.0)               |
| [v0.4.0](#v040) | 2020-12-14 | 支持 PostgreSQL 13，添加官方文档                                         |               [v0.4.0](https://github.com/pgsty/pigsty/releases/tag/v0.4.0)               |
| [v0.3.0](#v030) | 2020-10-22 | 虚拟机置备方案正式定稿                                                   |               [v0.3.0](https://github.com/pgsty/pigsty/releases/tag/v0.3.0)               |
|     v0.2.0      | 2020-07-10 | PG 监控系统第六版正式发布                                                | [v0.2.0](https://github.com/pgsty/pigsty/commit/385e33a62a19817e8ba19997260e6b77d99fe2ba) |
|     v0.1.0      | 2020-06-20 | 在生产仿真测试环境中验证通过                                             | [v0.1.0](https://github.com/pgsty/pigsty/commit/1cf2ea5ee91db071de00ec805032928ff582453b) |
|     v0.0.5      | 2020-08-19 | 离线安装模式：无需互联网访问即可交付                                     | [v0.0.5](https://github.com/pgsty/pigsty/commit/0fe9e829b298fe5e56307de3f78c95071de28245) |
|     v0.0.4      | 2020-07-27 | 将 Ansible 剧本重构为 Role                                               | [v0.0.4](https://github.com/pgsty/pigsty/commit/90b44259818d2c71e37df5250fe8ed1078a883d0) |
|     v0.0.3      | 2020-06-22 | 接口设计改进                                                             | [v0.0.3](https://github.com/pgsty/pigsty/commit/4c5c68ccd57bc32a9e9c98aa3f264aa19f45c7ee) |
|     v0.0.2      | 2020-04-30 | 首次提交                                                                 | [v0.0.2](https://github.com/pgsty/pigsty/commit/dd646775624ddb33aef7884f4f030682bdc371f8) |
|     v0.0.1      | 2019-05-15 | 概念原型                                                                 |   [v0.0.1](https://github.com/Vonng/pg/commit/fa2ade31f8e81093eeba9d966c20120054f0646b)   |
{.full-width-full .release-index .wide .expand}


------

## v4.7.0 {#v470}

Pigsty **v4.7.0**（2026-12-16）将 **PostgreSQL 19** 纳入稳定仓库。新集群仍默认安装 **PostgreSQL 18**，本次发布基线为 **18.7**。要使用 PG19，可直接选用 [**`pg19` 模板**](/docs/conf/pg19/)。已有集群升级 Pigsty 时，请在清单中保留原来的 `pg_version`。

[**下载**](https://github.com/pgsty/pigsty/releases/tag/v4.7.0) · [**发布博客**](/blog/pigsty/v4.7/) · [**安装指南**](/docs/deploy/install/) · [**源码比较**](https://github.com/pgsty/pigsty/compare/v4.6.0...v4.7.0) · [**English**](https://pigsty.io/docs/about/release/#v470)

[**版本亮点**](#v470-highlights) · [**参数与模板**](#v470-params) · [**升级说明**](#v470-upgrade) · [**已知限制**](#v470-limits) · [**部署验证**](#v470-validation) · [**PGSQL 软件包**](#v470-pgsql-packages) · [**INFRA 软件包**](#v470-infra-packages)

**版本亮点**
{#v470-highlights}

- **PostgreSQL 19 与 Mimus。** 新增 [**Mimus 19**](/docs/pgsql/kernel/mimus/)，可在同一数据库中使用 MySQL 协议和透明加密。IvorySQL、OpenHalo 和 Percona TDE 模板默认切至 PG19，pgEdge 补齐 PG19。原生 PG14 仓库和包组退役。 [**内核与平台**](#v470-kernels)
- **637 个已打包扩展中，563 个支持 PG19。** 与 v4.6.0 相比，新增 12 个扩展，120 个既有扩展更新了版本。重点更新包括 pgvector 1.0.0、Citus 15.0.0、TimescaleDB 2.32.3、DocumentDB 1.2 和 VectorChord 1.5.0。 [**扩展与仓库**](#v470-packages)
- **时间点恢复。** `pgsql-pitr.yml` 锁定备份集和时间线，确认 WAL 回放到指定目标后才将主库交还 Patroni。从库可并行重新加入集群。Mimus 和 Percona TDE 支持加密 WAL 的归档与恢复。 [**数据库运维**](#v470-operations)
- **TLS、SSH 与门户证书。** PG18+ 支持混合后量子密钥交换。新建 SSH 密钥使用 ECDSA P-384，节点管理员之间默认关闭 SSH 互信。公网门户改用 lego v5+ 签发和续期证书。 [**门户与节点**](#v470-infra)
- **VAULT 与 Kafka。** 基于 OpenBao 的 VAULT 模块转为正式支持。Kafka 4.4 的动态 KRaft 集群在扩容和滚动重启前逐节点检查控制器多数派与副本状态。 [**模块变更**](#v470-modules)
- **监控与告警。** 更新 68 套 Grafana 仪表盘和 8 份 Victoria 规则文件，现有 791 条记录规则和 81 条告警。PG Exporter 1.8.0 配合新增的备库断流告警，帮助区分复制中断与复制延迟。 [**监控与动态清单**](#v470-monitor)
- **安装与离线交付。** 新增 Keycloak 单节点模板，精简默认包组。PG18 的 14 份离线包每份为 1.48–1.72 GiB，校验清单改用 SHA-256。 [**应用与离线包**](#v470-delivery)

**PostgreSQL 与兼容内核**
{#v470-kernels}

原生 PostgreSQL 的版本基线为 **15.20、16.16、17.12、18.7 和 19.0**。EL9/10、Debian 12/13 和 Ubuntu 22.04/24.04/26.04 支持 PG15–19，EL8 支持 PG15–18，均覆盖 x86_64 与 ARM64。清单指定大版本，实际安装的小版本由所选仓库决定。

除原生 PostgreSQL 外，Pigsty 还提供 [**13 种内核与方案**](/docs/pgsql/kernel/)，包括 10 个内核分支和 Supabase、Citus、DocumentDB 三种方案。

| 清单 | 默认版本 | 选择与兼容性 |
|:---|:---|:---|
| [`meta`](/docs/conf/meta/) / [`pg19`](/docs/conf/pg19/) | PG 18.7 / PG 19.0 | `pg19` 从稳定的 `pgsql` 仓库安装内核、PostGIS、pgvector 和 pg_repack，在 `meta` 库创建 `postgis` 和 `vector`。 |
| [`fork/mimus`](/docs/conf/mimus/) | Mimus 19.0.2 / PG19 | 新增 `pg_mode: mimus`，安装到 `/usr/mimus-19`。EL9/10 和上述 Debian、Ubuntu 平台均提供 `mimus` 和含 17 个扩展包的 `mimus-extra`。示例在同一库启用 `pg_tde` 2.3.0 和 `pg_mysql` 1.0，MySQL 监听 `127.0.0.1:3306`。 |
| [`fork/ivory`](/docs/conf/ivory/) | IvorySQL 6.0 / PG19 | 预加载 `liboracle_parser` 和 `ivorysql_ora` 1.1。EL8 也提供 PG19 包。`-v 18` 可选 IvorySQL 5.6，配套包内含 pgvector 1.0.0 和 PGroonga 4.1.1。另补齐 PG15、16、17 的 2.3、3.4、4.6 版。 |
| [`fork/halo`](/docs/conf/mysql/) | OpenHalo 19.0.0 / PG19 | EL9/10 和上述 Debian、Ubuntu 平台从 PG14 迁至 `openhalodb-19`，安装目录改为 `/usr/halo-19`。模板预加载 `aux_mysql` 2.0 并在 `postgres` 库创建该扩展，MySQL 客户端通过 3306 端口连接。 |
| [`fork/pgtde`](/docs/conf/pgtde/) | Percona 19.0.1 / PG19 | PG19 配套 `pg_tde` 2.3.0，PG18 配套 `pg_tde` 2.2.2。EL8 须显式指定 `-v 18`，使用 18.6 系列包，其他平台提供 Percona 18.7.1。 |
| [`fork/mssql`](/docs/conf/mssql/) | Babelfish 6.2.0 / PG18 | `-v 17` 可选 Babelfish 5.7.0。优先匹配的 TDS MD5 规则仅用于 `mssql` 库，其他库仍优先使用 SCRAM。PG19 的 7.0.0-alpha1 仅作预览。 |
| [`ha/citus`](/docs/conf/citus/) | PG18 | PG15 使用 Citus 13.6.0，PG16 使用 14.4.1，PG17–19 使用 15.0.0。HA 模板从本地仓库安装对应大版本的包，`demo/kernel` 中的 Citus 示例改用 PG19。 |
| [`fork/mongo`](/docs/conf/mongo/) | PG18 | DocumentDB 后端升级至 1.2，支持 PG16–19，EL8 最高支持 PG18。 |
| [`fork/pgedge`](/docs/conf/pgedge/) | PG18 | 新增 `pgedge-19`。PG15–19 均配套 Spock 5.0.15，启用 LLVM JIT。 |
| [`fork/polar`](/docs/conf/polar/) | PolarDB 17.12.1.0 / PG17 | 基于 PG17.12，下架旧版 `polardb` 17.9.1.0。新集群使用 16 MiB WAL 段，备份时启用 WAL 切换。 |
{.full-width .wide .expand}

Mimus、IvorySQL 和 pgEdge 的 PG19 模板使用内核自带的 `REPACK`，默认省略 `pg_repack`。OrioleDB 1.10.3（PG16–18）、AgensGraph 2.18.6.1 / 2.17.0 和 Cloudberry 2.2.0 仍可选。

- **选择版本。** `fork/pgsql` 和 `fork/pgedge` 默认使用 PG18，可选 PG15–19。`fat`、`rich`、`docker`、`supabase`、`demo/demo` 和 `demo/saas` 新增 `-v 19` 支持。`vibe` 依赖 Apache AGE，仍限 PG15–18。`app/jumpserver` 要求 PG16+。`demo/kernel` 不接受 `-v`，也不支持 EL8 默认配置。
- **生成清单。** `configure` 先核对系统与模板支持的 PG 大版本，再探测 SSH 与 IPv4 地址。`-s` 跳过主机探测，仍检查模板支持范围。`fork/mssql` 会同步更新全局和集群大版本，`fork/polar` 解除对 `C.UTF-8` 的限制。`fat` 默认缓存 PG15–18、PolarDB 17 和 IvorySQL 18/19，选择 PG19 时再补充对应的包。
- **校验清单。** `configure` 会拒绝与模板内其他主机重复的管理地址。若已安装 PyYAML，脚本会调用 `bin/validate` 检查重复键和托管 PG 集群的主库数量。写入或校验失败时保留原文件。`-v` 和 `-x` 兼容 BSD/GNU 的 `sed`、`awk` 和大小写代理变量。非交互 SSH 检查使用 `-n` 保留标准输入，`build/*` 模板可省略目录前缀。

[**配置生成**](/docs/concept/iac/configure/) · [**清单模板**](/docs/conf/) · [**内核矩阵**](/docs/pgsql/kernel/)

**扩展与软件仓库**
{#v470-packages}

[**PGEXT 1.11.2**](https://github.com/pgsty/pgext/releases/tag/v1.11.2) 收录 2,956 个扩展，其中 [**637 个已打包**](/ext/list/)。73 个随 PostgreSQL contrib 提供，其余扩展对应 466 个独立包族。PG18 支持 629 个，PG19 支持 563 个。各平台的实际供应情况见 [**扩展矩阵**](https://pgext.cloud/matrix)。可在目标主机上运行 `pig ext avail` 核对可用包。

对比 [**PIG 1.11.0**](https://github.com/pgsty/pig/blob/v1.11.0/cli/ext/assets/extension.csv) 与 [**PIG 1.14.1**](https://github.com/pgsty/pig/blob/v1.14.1/cli/ext/assets/extension.csv) 随附的扩展目录，已打包扩展从 625 个增至 637 个，非 contrib 独立包族从 457 个增至 466 个。其中新增的 **12 个扩展** 涵盖执行计划、运维、检索和数据类型。

- **执行计划。** PG19 自带的 [`pg_plan_advice`](/ext/e/pg_plan_advice/) 描述和约束执行计划，[`pg_stash_advice`](/ext/e/pg_stash_advice/) 按查询 ID 保存并应用计划建议。[`pg_plan_guard`](/ext/e/pg_plan_guard/) 检测计划变化。
- **数据库运维。** [`pg_promise_guard`](/ext/e/pg_promise_guard/) 检查未生效的约束、无效索引和已禁用的触发器，[`pg_lock_tree`](/ext/e/pg_lock_tree/) 1.5.2 展示锁等待树，[`aiven_extras`](/ext/e/aiven_extras/) 1.1.22 允许普通用户执行部分受限操作，[`pgq_node`](/ext/e/pgq_node/) 管理级联 PgQ 节点。
- **检索与分析。** [`bm25_native`](/ext/e/bm25_native/)（`pgx-bm25` 1.0.1）提供 BM25/BM25F 索引，[`pg_pinecone`](/ext/e/pg_pinecone/) 0.15.0 提供兼容 Pinecone 的检索接口，[`pg_lake_spatial`](/ext/e/pg_lake_spatial/) 为 pg_lake 增加地理空间格式与函数。
- **数据类型。** [`iban`](/ext/e/iban/) 校验国际银行账户号码，[`postcode`](/ext/e/postcode/) 支持英国邮编校验、索引与前缀查询。

**随 PostgreSQL 和 PGDG 更新的扩展**

- PG19 的 contrib 更新了 `btree_gin`（1.3 → 1.4）、`btree_gist`（1.8 → 1.9）、`pg_buffercache`（1.6 → 1.7）、`pg_stat_statements`（1.12 → 1.13）和 `postgres_fdw`（1.2 → 1.3）。其他 PG 大版本沿用各自的扩展版本。
- PIG 1.14.1 目录还记录了 `pg_hint_plan` 1.9.0（PG19）、`hypopg` 1.4.6、`pg_squeeze` 1.9.6、`pgrouting` 4.0.3、`orafce` 4.17.3、`mysql_fdw` 2.10.0、`tds_fdw` 2.0.6 和 `db2_fdw` 19.0.0（RPM）。

**扩展升级注意事项**
{#v470-extension-upgrade}

- **Citus 和 TimescaleDB。** `citus` 和 `citus_columnar` 缺少 `14.3-1 → 15.0-1` 的直接升级脚本。TimescaleDB 2.32.2 起要求 PG16.16、17.12 或 18.7 及以上小版本。PG19 的 2.32.3 仍属实验性支持，PG15 对应 2.28.5。EL8 的 PG16–18 和 PG15 分别保留 2.32.2 和 2.28.3。
- **向量与全文检索。** 更新 pgvector 1.0.0 软件包后，逐库更新 `vector` 扩展。VectorChord 从 1.3.0 升至 1.5.0 须先经过 1.4.0。`pg_search` 从 0.26.6 升至 0.28.0 时，先升级从库，再重建向量索引。
- **分析与数据湖。** `pg_lake` 软件包升级至 3.7.5，SQL 版本仍为 3.7，须同步更新 `pgduck_server` 和已安装的 `pg_lake_spatial`。`pg_mooncake` 0.3.5 依赖 `pg_duckdb` 1.2.3+。`pg_ducklake` 1.1.0 已加入 14 个平台的 `pg19-olap` 包组。PG19 上建议与 `pg_duckdb` 分实例运行。
- **升级脚本。** `mobilitydb_datagen`、`edtf_postgres`、`pg_strict` 和 PL/JS 的部分版本缺少直接升级脚本。升级前请核对 [**PGSQL 软件包更新**](#v470-pgsql-packages) 中列出的起止版本。

**仓库与包组**

- **仓库优先级。** EL8/9/10 的 NODE 仓库定义依次为 `pigsty-local`（1）、`pigsty-pgsql`（10）、`pigsty-infra`（20）、PGDG common 和稳定大版本（40）。REPO 角色单独生成的本地文件源沿用 DNF 默认值。EPEL 排除 `pgbouncer`，安装和缓存均优先选用 PGDG 包。
- **仓库定义。** 移除 `pgdg14`、`pgdg14-nonfree` 和 `pgdg-beta`，新增 `pgdg19` 和 EL9/10 x86_64 的 `pgdg19-nonfree`。内置 ClickHouse 服务端源 `click` 和别名 `clickhouse` 退役，部署服务端需自配源。`pg_clickhouse` 扩展仍可安装。 [**PGSQL 仓库**](/docs/repo/pgsql/)
- **默认包组。** `node-package2` 加入 WireGuard 工具 `wg`，`node-package3` 移除 `flamegraph`。`pgsql-utility` 移除 `pgbadger`、`pgFormatter` 和 `timescaledb-event-streamer`，并修正 RPM 别名 `pgformatter: pgFormatter`。INFRA 默认用 `lego` 替换 Certbot，将 `openbao`、`kes`、`juicefs`、`duckdb`、`vray` 移至可选的 `infra-extra`。
- **按需安装。** `pgrouting`、`mobilitydb`、`pgroonga`、`omnigres`、`plruby`、`postgresql_faker`、`pgpdf`、`postgresbson`、`pg_snakeoil`、`mysql_fdw` 和 `firebird_fdw` 移出默认分类包组，仍可按包名单独安装。
- **包别名。** 新增 `ivorysql18`、`ivorysql19`、`openhalo19` 和 `openhalodb`。PG19 补齐 Citus、PL/JS、tds_fdw 等别名，全文检索组加入 `pg_search`。Debian 和 Ubuntu 补齐 jsquery、PL/Lua、PL/Profiler、pgpool 和 `pg_failover_slots` 的 PG19 映射。 [**包别名**](/docs/pgsql/config/alias/)

[**PGSQL 软件包更新（512 项）**](#v470-pgsql-packages) · [**INFRA 软件包更新（102 项）**](#v470-infra-packages)

**PostgreSQL 置备、复制与连接**
{#v470-operations}

- **用户与数据库。** 可写实例在同一事务中创建角色、修改属性和授予成员资格，任一步出错都会回滚。移动数据库表空间时先连接维护库，完成后再切回目标库。 [**用户管理**](/docs/pgsql/admin/user/) · [**数据库配置**](/docs/pgsql/config/db/)
- **PgBouncer。** 初始化连接池的查询失败时，可改用配置的数据库超级用户重试。`pgb-user` 以 `pg_dbsu` 身份运行，核对 `/etc/pgbouncer`（`0750`）、认证文件和锁文件（`0600`）的属主后，持锁原子替换认证文件。刷新任务隐藏口令并清理未修改的 56 字节上游示例。启动和重载均通过 `/run/postgresql` 下的 Unix 套接字执行 `pg_isready`。显式设置空 `pg_listen` 时，PgBouncer 只监听 Unix 套接字，PostgreSQL 回退到 `127.0.0.1`。
- **按标签执行。** 修复动态 `include_tasks` 的标签传递，涉及 `pgsql.yml` 的 `pg_provision`、`pgsql-monitor.yml` 的 `pg_exporters`、`pgsql-rm.yml` 的 `pg_monitor` 和 `pgsql-db.yml` 的 `postgres`、`grafana`、`unregister`。
- **Citus。** 初始化、用户和数据库置备时，通过 `PGOPTIONS` 关闭当前会话的 DDL 传播，各组独立应用清单，避免协调节点与工作节点并发修改。`pg-pass-add` 将业务账号口令同步到所有分片成员的 `.pgpass`。Patroni 改用独立的 `/pg/conf/pgpass`，避免覆盖业务配置。修复 `patronictl pause` 的系统用户和分组选择。 [**Citus**](/docs/pgsql/kernel/citus/)
- **监听地址。** IvorySQL、OpenHalo 和 Babelfish 的兼容协议地址随 [`pg_listen`](/docs/pgsql/param/#pg_listen) 展开 `${ip}`、`${lo}` 和 `${vip}`，生成 YAML 时为地址加引号。`pg_parameters` 中的显式设置优先。
- **实例参数。** [`pg_parameters`](/docs/pgsql/config/param/) 可在全局、集群和实例三级（`G/C/I`）设置。生成 `postgresql.auto.conf` 时跳过 `listen_addresses` 和 `null` 值，自动转义反斜杠、单引号和换行。`search_path`、`shared_preload_libraries` 等列表参数仍兼容旧清单中的单引号。
- **清单校验。** `bin/validate` 支持拆分或合并的 Citus 拓扑、主机级 VIP、数字端口、PG16+ 成员授权对象、对象式 `schemas`、`pg_users.state`、`expire_at: 'infinity'` 和数据库的 `state`、`is_template`、`strategy`、`locale_provider` 字段。校验时区分布尔值与整数，检查主机变量映射，并按继承后的 `pg_role` 和 `pg_seq` 确认每个物理集群恰有一个主库且序号唯一。
- **TLS 与健康检查。** [`pg_sans`](/docs/pgsql/param/#pg_sans) 可为成员证书追加 DNS 名、IPv4 和 IPv6 地址。证书自动覆盖专用 HAProxy 节点及其 VIP。HAProxy 使用 `/etc/pki/ca.crt` 校验所有 Patroni HTTPS 健康检查，并修复了 Rocky Linux 9 开启 SELinux Enforcing 时的重载问题。
- **密钥交换。** PG18+ 的 [`pg_ssl_groups`](/docs/pgsql/param/#pg_ssl_groups) 默认为 `auto`。在 EL 9.7+/10.1+、Debian 13+、Ubuntu 26.04+ 等使用 OpenSSL 3.5+ 的系统上，原生 PostgreSQL 和 Citus 自动启用混合 ML-KEM 密钥交换，组列表为 `?X25519MLKEM768/?X25519:prime256v1:secp384r1`。可选 `pqtls`、`nist` 或自定义组列表，`default` 保留 PostgreSQL 内置组。PG17 及以下版本和 Greenplum 忽略该参数。
- **逻辑解码与 WAL。** 四套 Patroni 引导模板将 `output_plugin_libraries` 从 3 项扩至 12 项，新增 `wal2mongo`、`decoder_raw`、`decoderbufs`、`pglogical_output`、`pgactive`、`spock_output`、`pgmqtt`、`kafgres` 和 `pg_squeeze`。第三方插件仍需安装对应包。PolarDB 备份期间设置 `polar_enable_switch_wal_in_backup=on` 和 `polar_skip_padding_zero_wal_pages=off`。 [**PostgreSQL 参数**](/docs/pgsql/config/param/) · [**PolarDB**](/docs/pgsql/kernel/polardb/)
- **查询统计。** 新集群默认对 [**监控用户**](/docs/pgsql/monitor/#监控用户) `dbuser_monitor` 设置 `pg_stat_statements.track = 'none'`，避免采集 SQL 占用 `pg_query` 的 128 个名额。已有集群需单独设置并重新连接。

**备份与时间点恢复**

- **初始备份。** 创建 stanza 失败时跳过本机首备。任一步失败，`pg_done` 都会显示 `[WARN]` 和 [**重试命令**](/docs/pgsql/backup/admin/#启用备份)。启用 `pg_pitr.backup` 时，剧本在暂停 Patroni 前检查主库上的 `<data>-backup`，路径已存在就提前退出。
- **恢复目标。** `pgsql-pitr.yml` 通过 `pg-recovery`、`pg-pitr-backup` 和 `pg-clone-replica` 分阶段执行恢复。剧本校验十进制事务 ID 的格式和范围，以及 LSN 的完整格式。恢复时锁定备份集和目标时间线，通过 `/pg/tmp/recovery.log` 核对 WAL 回放进度。若还原提前退出，剧本报告原始错误。若未到达指定目标，剧本停止切换。交接时检查 Patroni 的 `/primary`、SQL 可写性和主锁。 [**时间点恢复**](/docs/pgsql/backup/restore/)
- **从库重新加入。** 新增 `pg_pitr.replica`（`preserve`、`delta`、`basebackup`）和 `pg_pitr.repo_shared`。仓库有兼容的备份链时，主库在新时间线上创建增量备份，从库可并行执行 `--delta --type=standby`。没有兼容链或选择 `basebackup` 时，从库通过流复制从新主库克隆。仓库校验失败会中止恢复。
- **加密与归档。** pgBackRest 对 `agens`、`pgtde` 和 `mimus` 使用 `checksum-page=n`。AgensGraph 会在 `base/` 中存储内核元数据，后两个内核可写入加密数据页。为 Percona TDE 和 Mimus 建副本时，Patroni 通过 `/pg/bin/pg-tde-basebackup` 根据源库 WAL 密钥历史选择 `fetch` 或 `stream`。启用 [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal) 后，归档前解密 WAL，恢复时重新加密。**请先保护备份仓库。** 普通主从集群启用共享仓库后，从库可通过 `archive-get` 补取缺失的 WAL。 [**备份机制**](/docs/pgsql/backup/mechanism/)

**门户、节点与容器**
{#v470-infra}

- **公网证书。** Nginx 使用 lego v5+ 通过 HTTP-01 签发证书。公网域名默认按小写域名分组，多个门户共用 `acme` 组名即可申请多域名 SAN 证书。设置 `acme: false` 可跳过签发。内部 `*.pigsty`、`.alt`、非公网后缀和已提供 `cert`、`key` 的门户会自动跳过。IPv4 SAN 使用 `-checkip` 校验。 [**证书配置**](/docs/infra/admin/cert/)
- **部署与续期。** `/etc/nginx/link-cert` 持锁部署证书，检查新的 Nginx 工作进程是否启动，失败时回滚。`lego.timer` 每天检查两次本机已签发的证书。全部证书组部署成功后，角色尝试停用主机级 Certbot 定时器和钩子。`nginx_clean` 和 `nginx_firewall` 已从 `nginx_config` 中拆出。 [**INFRA 角色**](https://github.com/pgsty/pigsty/blob/v4.7.0/roles/infra/README.md)
- **门户与日志。** [**反向代理门户**](/docs/infra/admin/portal/) 新增 `overwrite_forwarded_headers` 和 `proxy_read_timeout`，默认分别为 `false` 和 120 秒。Nginx 错误日志移至 `/var/log/nginx/error.log`，适配 SELinux 和 logrotate，Vector 不再将其作为访问日志采集。重载时保留有效的 `/run/nginx.pid`，HTTPS 重定向使用自定义 `nginx_port`。中英文门户支持明暗主题切换，门户和 Grafana 按安装版本打开模块手册和 PITR 章节。
- **SSH 与 sudo。** `bootstrap` 复用已有的无口令密钥。控制机、节点管理员和 PostgreSQL 系统用户新建密钥时统一使用 ECDSA P-384（`~/.ssh/id_ecdsa`）。[`node_admin_ssh_exchange`](/docs/node/param/#node_admin_ssh_exchange) 默认关闭，控制机通过 `node_admin_pk_current` 和 `node_admin_pk_list` 的单向登录不受影响。Redis 系统用户不再生成闲置密钥。NODE 通过 `Defaults !fqdn` 停用 sudo 的 FQDN 查询，避免等待 DNS 响应。
- **数据库系统用户。** [`pg_dbsu_ssh_exchange`](/docs/pgsql/param/#pg_dbsu_ssh_exchange) 仍默认为 `true`。`pg_ssh` 按集群成员在本机批量写入 `authorized_keys`，设置 `.ssh` 和 `.ssh/config` 的属主及权限（`0700` 和 `0600`）。`bin/pgsql-add` 和 `pgsql.yml` 在扩容时提示交换公钥。
- **DNS。** [`dns_upstreams`](/docs/infra/param/#dns_upstreams) 可显式指定 dnsmasq 上游，配置在写入前校验。Debian 13 和 Ubuntu 等系统会从 `nsswitch.conf` 移除 `resolve [!UNAVAIL=return]`，使用 systemd-resolved 的实际上游替代 `127.0.0.53/54`，解决单标签主机名解析失败与转发回环。
- **Docker 与代理。** [`docker_firewall_backend`](/docs/docker/param/#docker_firewall_backend) 在 EL10+ 默认选择 `nftables`，适配缺少 `xt_addrtype` 的精简镜像。角色将 `net.ipv4.ip_forward=1` 写入 `/etc/sysctl.d/99-z-pigsty-docker.conf`，切换后重置 Docker 遗留的 iptables/ip6tables `FORWARD DROP` 策略。节点包缓存刷新和原生 MySQL 的 RPM、DEB 安装均使用 `proxy_env`。

**VAULT、Kafka 与其他模块**
{#v470-modules}

- **VAULT 正式支持。** OpenBao 直接监听 `0.0.0.0:8200`，采用 systemd `Type=notify`。角色清理 v4.6.0 占用该端口的 `vault.cfg`。[`demo/vault`](/docs/conf/vault/) 在管理节点和三个 Raft 成员上分别配置 `127.0.0.1:18200` 代理，只转发到活跃成员。二层 VIP 可选，新增 `VaultVipDown` 告警。 [**VAULT**](/docs/vault/)
- **初始化与退役。** 管理令牌临时写入 tmpfs 上的 `/run/.pigsty-bao-token`（`0600`），在 `always` 块中清理。`vault.prom` 权限设为 `0644`，`bao.sh` 优先使用 `/etc/pki/ca.crt`。初始化会识别中断并校验 JSON 和 `root_token`，引导完成后可离线保管 `init.json`。成员通过预检后依次执行 `remove-peer`。整群移除前，`bin/vault-rm` 要求确认集群名、校验所有成员的 32 字节 `unseal.key`、提示下游依赖并收回最终快照。`--check` 也校验密钥，`-t vault_data` 同样执行移除前检查。
- **单节点透明加密。** `deploy.yml` 完成数据库部署后，单独运行 `vault.yml` 部署 OpenBao。Mimus 和 Percona 单机模板可再用 [`pgsql-tde.yml`](/docs/pgsql/admin/tde/) 配置密钥和指定用户的表加密默认值。WAL 加密需单独启用、重启并验证。
- **Kafka 4.4。** `node.yml` 合并加入集群与滚动重启的检查流程。系统比较 `ExecMainStartTimestamp` 和配置文件的 `mtime`，判断是否需要重启。`kafka_restart=true` 可请求全集群滚动重启。重启前按有效 `minISR` 核对控制器多数派与 broker 状态。若 `RF > 1` 且静态 `min.insync.replicas >= RF` 等条件导致操作无法继续，剧本以退出码 3 提前结束。 [**Kafka 剧本**](/docs/kafka/playbook/)
- **Kafka 认证。** 管理通道复用活跃 broker 槽位，控制器 mTLS 证书按集群隔离（`CN=pigsty-kafka-<cluster>`），采集器通过 `SASL_USER_PASSWORD` 接收口令。退役的备用槽位通过轮换密钥规避 `KAFKA-20774`。遇到冲突的 `secrets.yml` 时停止执行，`--add-scram` 仅用于首次引导控制器。
- **Kafka 资源与退役。** `-t kafka_provision` 可单独应用 Topic、用户、ACL 和配额变更。声明用户时省略 `acls` 会撤销受管授权。修复分离控制器的默认复制因子、Topic 正则转义、Java 属性的 `\uXXXX` 编码、EL8 Python 3.6 兼容性和 `kafka-rm.yml --check`。局部清盘前须完成有序退役，不能用 `--skip-tags kafka_retire` 跳过。 [**移除剧本**](/docs/kafka/playbook/#kafka-rmyml)
- **JuiceFS。** 移除 `ansible-core 2.16` 断言和 `expand_argument_vars` 依赖，恢复对 EL9、Debian 12 及 Ansible 2.9+ 控制端的支持。`juice_split_args` 保留格式化选项中的空格与字面 `$VARS`。角色校验挂载与缓存路径，隐藏环境文件差异，按实例检查和清理挂载。卸载失败时保留配置以便重试。 [**JuiceFS**](/docs/juice/admin/)
- **Silo。** 创建用户失败时跳过该用户的策略绑定，任一步失败都会报告错误。内嵌 Console 按 `minio_cluster` 筛选指标。单节点 Compose 入口为 `app/silo/`，原生部署和备份仓库由 MINIO 模块管理。 [**Silo**](/docs/minio/)

**监控与动态清单**
{#v470-monitor}

- **Grafana 13.4.0。** 更新全部 68 套仪表盘的面板元数据。HAProxy 路由矩阵按服务和后端展示 `UP` 状态。告警计数取所选时段结束时的状态，已恢复的告警可在历史图中查看。PGSQL 仪表盘增加 Mimus 和 Greenplum 识别与配色，`bin/kernel-gfmap.py` 统一同步内核及版本映射。新增 [`grafana_anon_enabled`](/docs/infra/param/#grafana_anon_enabled) 控制匿名访问。
- **面板与日志。** 修复多实例表关联、VIP 和多挂载点聚合、PGCAT 下钻、扩展目录与告警链接。原始日志面板用 `_time` 保留事件时间，统一使用 VictoriaLogs 数据源，修复 LogsQL 多选与全选筛选。PG 面板按实例块大小计算 I/O，修正检查点、锁等待、复制延迟、Patroni 领导锁与 PgBouncer 状态显示。
- **Victoria 规则。** 更新 etcd、infra、kafka、mysql、node、pgsql、redis 和 vault 的规则。现有 **776 条静态记录规则、15 条存活记录规则和 81 条告警**。修正 PG16–19 的 `pg:ins:buf_write_rate1m` 和节点的 `node:ins:sched_timeslices_rate1m`，Kafka 偏移量速率改用 `deriv()`。`PgbouncerDown` 和 `PgbouncerExporterDown` 分别指明连接池和采集器故障。 [**监控体系**](/docs/concept/monitor/)
- **备库断流。** 无法确认流复制状态时，`pg_lag` 返回 `NaN`。已配置上游且可连接的托管备库连续一分钟没有处于流复制状态的 WAL 接收进程时，触发 `PostgresReceiverDown`。发送端的 `PostgresReplicationBreak` 使用 `changes_prometheus`，首次采集下游连接数时不再误报。PGSQL 告警增至 17 条。
- **PG Exporter 1.8.0。** 随节点部署的 PostgreSQL 采集模板面向 PG15–19，含 73 项查询。远程 PostgreSQL/RDS 模板保留 PG10+ 分支，共 84 项。PgBouncer 模板含 13 项，覆盖至 1.26 的统计字段。 [**采集器索引**](/docs/pgsql/metric/) · [**PG Exporter 手册**](https://exp.pgsty.com/zh/docs/)
- **数据源和 ETCD。** INFRA 和 PGSQL 通过 Ansible `uri` 调用各 INFRA 节点本机的 Grafana API，按名称删除并重新注册数据源，隐藏请求内容。删除时接受 `404`，创建时接受 `200` 或 `201`。同时属于 `infra` 和 `etcd` 组时，`env_etcd` 保留已有的 `/etc/profile.d/etcdctl.sh`。成员端点和认证环境通过 [`etcd_conf`](/docs/etcd/admin/) 刷新。
- **动态清单。** `pigsty.inventory` 能为空库和无主机的组生成有效清单，已有 CMDB 可单独迁移这个视图。通过 `files/cmdb.sql` 初始化的 `pigsty.pg_instance` 按全局、组、主机的顺序解析 `pg_cluster`、`pg_seq`、`pg_role`、`pg_offline_query`、`pg_weight` 和 `pg_upstream`。 [**CMDB**](/docs/concept/iac/cmdb/)

**应用、平台与离线交付**
{#v470-delivery}

- **应用安装。** 新增 [**Keycloak 26.8.2**](/docs/app/keycloak/) 单节点模板。全新安装 Keycloak 或 Supabase 时，`configure -g` 生成专用凭据。内置模板带有 `.env` 且清单指定了覆盖项时，`app_install` 一次写入合并后的配置。只修改清单指定的键可单独运行 `app_config`。
- **Supabase。** `self-hosted/v0.8.6` 默认通过同机 Nginx 提供 HTTPS 入口，网关端口只绑定回环地址，默认关闭公开注册。`conf/supabase.yml` 新增 EL10 和 Debian 13 支持。新安装预加载 `supabase_vault` 0.3.2+，取代已弃用的 `pgsodium`。两者共用 `/pg/bin/pg-getkey`（`0750`）和 `/pg/conf/pg.key`（`0600`），已有节点上的旧密钥文件保持不变。`files/supabase.sql` 同步上游 17.6.1.136 的 Vault 迁移，收回默认角色在 `vault` 模式上的权限，避免 `dbrole_readonly` 读取解密后的机密。新版同时移除单独的 `files/supabase-0.8.2.sql`。 [**Supabase 内核配置**](/docs/pgsql/kernel/supabase/)
- **其他应用。** Dify 从 1.19.0 升至 1.20.0，配套 plugin daemon 0.6.15-local 和 sandbox 0.2.15，插件调试端口默认只绑定回环地址。Immich v3 模板按 3.4.2 更新 Valkey 9 镜像摘要。Hindsight 1.3.0 使用容器内的 Python 探测 API 与 UI。补充 InsForge 2.3.5 启动校验记录，修正 Discourse 角色授权对象校验。[**JumpServer**](/docs/app/jumpserver/) 升至 v5.2.1-ce，[**Registry**](/docs/app/registry/) 升至 3.1.4。 [**应用目录**](/docs/app/)
- **VIBE。** 安装 `claude-code` 前先卸载旧 `claude` 包。默认关闭厂商遥测和错误报告，清单含 INFRA 组时才注入 Victoria OTLP。修复列表合并、`uv` 探测、code-server 与 JupyterLab 检查模式和口令输出脱敏。 [**VIBE 配置**](/docs/vibe/config/)
- **Linux 与云镜像。** 推荐基线为 Rocky Linux 9.9 / 10.3、Debian 12.15 / 13.8 和 Ubuntu 22.04.5 / 24.04.5 / 26.04.1。Terraform 更新八个云供应商的镜像选择，按实例规格和架构选择 Debian 镜像。阿里云和 Vagrant 同步更新 Rocky Linux 镜像，云端 SSH 示例与校验样例统一为 RSA-4096。 [**Linux 支持**](/docs/ref/linux/) · [**Terraform**](/docs/deploy/terraform/)
- **Docker 镜像。** Pigsty 容器将 Debian 13.8 基础镜像固定到摘要。默认构建下载并校验 **PIG 1.13.0** 的 SHA-256，该版本内嵌 632 个扩展条目，其中 557 个标注支持 PG19。需要 [**PIG 1.14.1**](https://pig.pgsty.com/zh/release/pig-1.14.1/) 的 637 项目录时，构建镜像可指定 `PIG_VERSION=1.14.1`。 [**Docker 构建**](/docs/setup/docker/)
- **离线包与缓存。** `conf/build/oss.yml` 替代 `conf/build/dev.yml`，覆盖 EL9/10、Debian 12/13 和 Ubuntu 22.04/24.04/26.04。单仓库缓存由 SOW 通过 `--trim` 和 `--protect` 裁剪可选包，保留清单显式请求的包。多仓库打包跳过裁剪。`cache_info` 为输出目录中的 `*.tgz` 生成内容相同的 `SHA256SUMS` 和 `checksums`，支持在控制机上用 `--skip-tags always` 跳过构建机事实收集，直接重算校验清单。 [**离线安装**](/docs/setup/offline/)
- **安装与下载。** `bin/install` 和 `bin/get-pkg` 仅在下载成功且文件非空时替换目标归档。首次安装和重跑时均检查 `bootstrap` 是否可执行及源码版本是否匹配，仓库和软件包操作失败时返回错误。新建 `/data` 和 `/data/nginx` 时指定 `0755`，保证 `umask 077` 下 Nginx 仍可访问，已有目录的权限保持不变。
- **脚本与手册。** `bin/node-add`、`bin/node-rm`、`bin/etcd-add` 和 `bin/etcd-rm` 拒绝空选择器并去掉前导逗号。`bin/etcd-rm` 整群移除限定到 etcd 组。修正 Makefile 的 `add_ds`、`pg_rm_pkg` 和 `copy-src-*` 目标，更新 32 个角色手册、顶层剧本标签和工具链说明。安装、缓存、容器与签名工作流切换到 4.7，CI 更新至 CodeQL 4.39.5 和 cosign-installer 4.1.4（Cosign 2.5.2）。
- **运维指南。** 发布版运维指南由 `files/AGENTS.md` 打包到 `pigsty/AGENTS.md`。`make release-dba` 可打包 5 项 Codex/Claude 运维技能和 Claude 命令。

**参数与模板变更**
{#v470-params}

公共 CMDB 参数从 **399 项增至 406 项**，新增 12 项，退役 5 项。Git 仓库有 **54 份独立模板**，标准源码包排除构建专用的 `conf/build/oss.yml`，包含 **53 份独立模板**。`conf/app/supa.yml` 是指向 `supabase.yml` 的兼容入口，不重复计数。

| 变更 | 参数或模板 | 默认值与行为 |
|:---|:---|:---|
| 新增 · INFRA | [`acme_sign`](/docs/infra/param/#acme_sign)、[`acme_curve`](/docs/infra/param/#acme_curve)、[`acme_options`](/docs/infra/param/#acme_options) | 公网证书自动签发默认关闭，密钥类型默认为 `ec384`，附加选项默认为空。 |
| 新增 · INFRA | [`dns_upstreams`](/docs/infra/param/#dns_upstreams)、[`grafana_anon_enabled`](/docs/infra/param/#grafana_anon_enabled) | dnsmasq 上游默认为 `[]`。Grafana 匿名访问默认为 `true`，`ha/safe` 设为 `false`。 |
| 新增 · PGSQL | [`pg_sans`](/docs/pgsql/param/#pg_sans)、[`pg_ssl_groups`](/docs/pgsql/param/#pg_ssl_groups) | 成员证书额外 SAN 默认为 `[]`，PG18+ 的 TLS 密钥交换组默认为 `auto`。 |
| 新增 · PGSQL | [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal) | 默认 `false`。控制 Percona TDE 和 Mimus 的 WAL 归档解密与恢复加密。WAL 加密本身需另行启用。 |
| 新增 · PGSQL | [`pg_secret_key`](/docs/pgsql/param/#pg_secret_key)、[`pg_getkey_script`](/docs/pgsql/param/#pg_getkey_script) | 集群根密钥未指定时回退到 `sha256(pg_cluster)`。后者指定 `/pg/bin/pg-getkey` 的模板路径。 |
| 新增 · DOCKER | [`docker_firewall_backend`](/docs/docker/param/#docker_firewall_backend) | 默认 `auto`，EL10+ 选用 `nftables`。 |
| 新增 · VAULT | [`vault_audit_retention`](/docs/vault/param/#vault_audit_retention) | 默认保留 7 份按日轮转的审计日志。 |
| 退役 · INFRA | `certbot_sign`、`certbot_email`、`certbot_options` | 兼容旧开关 `certbot_sign`、门户字段 `certbot` 和标签 `nginx_certbot`。旧邮箱和命令行选项不会自动传给 lego。 |
| 退役 · PGSQL | `pgsodium_key`、`pgsodium_getkey_script` | 迁至 `pg_secret_key` 和 `pg_getkey_script`。未设置新密钥时仍可读取旧 `pgsodium_key`。 |
| 默认值 | [`node_admin_ssh_exchange`](/docs/node/param/#node_admin_ssh_exchange)、[`claude_package`](/docs/vibe/param/#claude_package) | 节点管理员 SSH 互信由 `true` 改为 `false`。Claude 默认包名由 `claude` 改为 `claude-code`。 |
| 默认值 | [`kafka_rm_data`](/docs/kafka/param/#kafka_rm_data) | 由 `true` 改为 `null`。整组移除默认删除数据，单成员退役默认保留数据。 |
| 行为变更 | `pg_mode`、`pg_parameters`、`pg_role` | 新增 `mimus` 模式。实例参数支持全局、集群与实例三级设置。`pg_role` 移除隐式默认值，允许继承。 |
| 行为变更 | `pg_listen`、`pg_pitr` | 空监听地址使 PgBouncer 仅使用 Unix 套接字。恢复参数新增 `replica` 和 `repo_shared`。 |
| 新增模板 | [`demo/vault`](/docs/conf/vault/)、[`fork/mimus`](/docs/conf/mimus/)、[`app/keycloak`](/docs/conf/keycloak/) | 分别提供 VAULT 四节点示例、Mimus 19 和 Keycloak 单节点示例。 |
| 退役模板 | `app/silo`、`build/dev` | 单节点 Silo 使用 `app/silo/`，原生部署使用 MINIO 模块。离线包构建改用 `build/oss`。 |
| 模板变更 | `demo/vault`、`demo/minio`、`demo/mysql` | 均设为 `repo_enabled: false`，节点直接使用 `node,infra,pgsql` 上游源，MySQL 示例另加 `mysql` 源。 |
{.full-width .wide .expand}

**升级到 v4.7.0**
{#v470-upgrade}

从 v4.6.0 升级时，先保留现有清单、密钥和备份，按下表核对涉及的组件。修改清单后运行 `bin/validate <inventory>`，检查参数和集群拓扑。

| 使用场景 | 升级时要做的事 |
|:---|:---|
| PostgreSQL 大版本 | 显式保留 `pg_version`。原生 PG14 仓库和 `pg14-*` 包组已退役。跨大版本或更换内核时，请单独安排 [**数据库迁移**](/docs/pgsql/admin/upgrade/)。 |
| 兼容内核与备份 | Mimus 内核和已安装的配套组件须在同一次包管理事务中升级。`agens`、`pgtde` 和 `mimus` 切换到 `checksum-page=n` 后，先在主库执行一次全量备份。 |
| 现有集群的 TLS 和逻辑解码 | 通过 Patroni DCS 更改 `ssl_groups` 或 `output_plugin_libraries`。混用 OpenSSL 3.0 和 3.5 时，选择所有成员均支持的组，例如 `nist`。修改 `pg_sans` 后使用原 CA 重签并重载证书。 |
| `pg_parameters` | 还原手工预转义的普通标量，例如将 `O''Brien` 改为 `O'Brien`，手工加倍的反斜杠也改回原值。列表参数可保留原有的 PostgreSQL 单引号。检查各层参数映射、键名、非标量值和 NUL 字节。 [**实例参数**](/docs/pgsql/config/param/) |
| 扩展 | 先确认目标 PG 大版本和小版本，再核对软件包版本、SQL 升级脚本和索引重建要求。重点检查 Citus、TimescaleDB、VectorChord 和 `pg_search`。 [**扩展升级注意事项**](#v470-extension-upgrade) |
| Supabase | 保留原 [**根密钥**](/docs/pgsql/param/#pg_secret_key)，自定义脚本迁至 `pg_getkey_script`。先备份业务库和日志库，Realtime 和 Logflare 启动时会执行单向迁移。核对网关端口和独立门户配置。 [**升级现有部署**](/docs/app/supabase/#升级现有部署) |
| JumpServer | 使用隔离作业时，先迁移到独立执行器。 [**JumpServer**](/docs/app/jumpserver/) |
| 公网门户证书 | 沿用原证书组名。新配置使用 `acme`、`acme_sign` 和 `nginx_acme`。按 lego 语法迁移 Certbot 选项。同机还有其他 Certbot 站点时，先安排独立续期。 |
| 签发与续期 | 单节点执行 `make cert`。多节点指定承接 TCP 80 验证流量的节点，运行 `./infra.yml -i pigsty.yml -l <ip> -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true`。检查线上证书和 `lego.timer`，并将证书分发到其他 TLS 入口。 |
| SSH 互信 | 需要管理员互信时显式设置 `node_admin_ssh_exchange: true`。保留已有 RSA 密钥和已授权公钥。只有旧 RSA 密钥的 PG 集群先运行 `./pgsql.yml -l <cls> -t pg_dbsu_create,pg_ssh`。后续扩容需要交换公钥时，对完整集群运行 `./pgsql.yml -l <cls> -t pg_ssh`。 |
| PGSQL VIP | `pg_vip_interface: auto` 在 `--check` 下也会探测网卡。`vip-manager.yml` 移除动态时间戳，相同配置重复渲染时文件不变。 |
| VAULT | 从客户端检查原 VIP 的 `/v1/sys/health?standbyok=true`，确认旧 `vault.cfg` 已清理。 |
| Kafka | 缩容前迁空待退役成员的所有副本，每次退役一个成员，默认保留数据。故障替换前先隔离旧机，再加 `-e kafka_replace=true`。整组下线须指定精确组名，默认清空数据。 |
| DNS 与 Docker | 依赖 systemd-resolved 分域路由的节点可用 `node_dns_method: none` 保留原配置。EL10 切换 nftables 前核对 Docker Engine 29+、Swarm 状态和自定义 `DOCKER-USER` 规则。Swarm 部署继续使用 iptables。 |
| CMDB | 按 [**视图迁移说明**](https://github.com/pgsty/pigsty/blob/v4.7.0/files/migration/cmdb-inventory/README.md) 先保存回滚 SQL，再迁移 `pigsty.inventory`。 |
| 远程监控 | 远程 PG10–13 升级订阅采集模板前，授予监控用户 `pg_catalog.pg_subscription.oid` 的列级读取权限。 [**远程监控授权**](/docs/pgsql/monitor/) |
| PIG 仓库与目录 | 备份修改过的本地目录文件，以使用缓存的账号执行 `pig repo reload` 和 `pig ext reload`。用 `pig repo add pgsql -u` 重写仓库定义。APT 有重叠的模块应一次添加。在线 PIG 源使用发布方签名密钥。 [**PIG 1.12 兼容性变更**](https://pig.pgsty.com/zh/release/pig-1.12.0/#upgrade) |
| PIG 自动化 | 按名运行 `pig repo rm` 需加 `-y`。多 stanza 的恢复、PITR、过期清理和删除脚本显式传入 `-s NAME`。`pig do` 的 `pgsql-rm`、`pgmon-rm`、`node-rm` 和 `redis-rm` 需确认，自动化脚本先用 `--plan` 核对范围。`--xid` 使用无前导零的十进制数。 [**PIG 1.13.0**](https://pig.pgsty.com/zh/release/pig-1.13.0/#upgrade) · [**PIG 1.14.1**](https://pig.pgsty.com/zh/release/pig-1.14.1/) |
| 离线安装 | 源码包和离线包的 Pigsty 版本须一致，系统小版本与 CPU 架构须匹配制包环境。分别核对两个归档的 SHA-256。仅下载所需平台包和源码包时，运行 `sha256sum --check --ignore-missing SHA256SUMS`，确认两个文件均通过校验。 [**离线安装与校验**](/docs/setup/offline/) |
{.full-width .wide .expand}

**已知限制与切换前检查**
{#v470-limits}

- **逻辑迁移。** 停止源端写入，等订阅追平后再核对序列。`copy-diff` 的两个新会话都可能在查询 `currval()` 时报错，空输出相同也会漏报差异。`copy-seq` 可能跳过重置过的序列。逐条检查 `last_value`、`is_called` 和递增方向，在隔离环境验证目标端首笔写入。 [**迁移注意事项**](/docs/pgsql/migration/)
- **写入口。** HAProxy 重载、重启或调整成员后，健康检查收敛前，新建写连接可能连到从库。通过业务入口持续新建连接并验证事务提交，同时记录只读错误 `25006` 和连接失败。主库与对象存储 VIP 共用宿主机时，分别演练断电后的写入和归档读取，按实测恢复时间安排切换。
- **表空间。** 移动数据库表空间前排空目标库连接，完成后查询 `pg_database.dattablespace` 核对实际表空间。
- **备份与恢复。** 大版本升级后，旧的 `initial.done` 可能让新集群跳过首备。显式执行全备，核对数据库系统标识，并在隔离环境试恢复。迁移备份仓库时保留旧仓，确认目标时间线所需的 WAL 和历史文件齐全。恢复后结合本次日志和目标前后的业务记录确认恢复边界，再开放写流量。 [**恢复流程**](/docs/pgsql/backup/restore/)

<a id="v470-preview"></a>

**部署验证**
{#v470-validation}

- **12 月 8 日，部署和恢复。** 验收覆盖 EL9/10、Debian 12/13 和 Ubuntu 22.04/24.04/26.04 的 x86_64 与 ARM64。14 台主库各完成 512 笔事务，共 7,168 笔。每台主库的 pgBackRest 增量备份均在独立目录中恢复到指定的具名恢复点，恢复实例只包含该点之前写入的测试行。
- **12 月 11 日，内核版本。** 在 Rocky Linux 10.3 和 Debian 13.8 的 x86_64 与 ARM64 上执行 `SELECT version();`，核对了 10 个分支的 25 个内核包和原生 PostgreSQL 15–19。当次验证的 Mimus 为 19.0.1，后续仓库版本更新到 19.0.2。 [**内核版本核验记录**](/docs/pgsql/kernel/#版本)

**PGSQL 软件包更新**
{#v470-pgsql-packages}

从 [**v4.6.0**](#v460)（2026-11-13）到 **v4.7.0**（2026-12-16），[**RPM 日志**](https://doc.pgext.cloud/zh/release/rpm/) 和 [**DEB 日志**](https://doc.pgext.cloud/zh/release/deb/) 共记录 6 个批次，分别有 615 条和 582 条变更。按包名合并后共 **512 项**，包括兼容内核、扩展、工具和依赖库。Docker 和 Nginx 的上游包在备注中单独标明。 [**跳至 INFRA 软件包**](#v470-infra-packages)

- 旧版本取本期首次变更前的版本，新版本取本期最后一次记录的版本。新增或补包的旧版本、下架包的新版本用「—」表示。新旧版本相同时，备注说明平台覆盖、重建、打包变更或暂缓支持的原因。
- RPM 与 DEB 版本不同时分行列出。「仅 RPM」或「仅 DEB」表示本期只有该格式的日志记录了变更。可选包、仅有构建配方和暂缓发布的包均按日志列出，具体可用性请查 [**扩展矩阵**](https://pgext.cloud/matrix)。
- TimescaleDB 按 PG 大版本分行标注，并用 [**PIG 1.14.1 的包矩阵**](https://github.com/pgsty/pig/blob/v1.14.1/cli/ext/assets/extension.csv) 补充 PG16–19 的版本。Mimus 19 和配套包均为本期新增，17 个外部扩展已用 19.0.2 SDK 重建。

| 软件包 | 旧版本 | 新版本 | 备注 |
|:---|:---:|:---:|:---|
| [`acdat`](/ext/e/acdat/) | `0.1.1` | `0.1.1` | 新增 PG19 支持 |
| [`address_standardizer`](/ext/e/address_standardizer/) | `3.7.0` | `3.7.0` | 新增 PG19 支持，由 PGDG 提供 |
| [`addressing_dictionary`](/ext/e/addressing_dictionary/) | `1.1` | `1.1` | 新增 PG19 支持 |
| [`age`](/ext/e/age/) | RPM `1.8.0-1`<br>DEB `1.7.0` | RPM `1.8.0-2`<br>DEB `1.8.0` | PG18 双架构。RPM 将位码并入主包，DEB 的 PG17 包保留 1.7.0 |
| [`aggs_for_arrays`](/ext/e/aggs_for_arrays/) | `1.3.3` | `1.3.3` | 新增 PG19 支持 |
| [`aggs_for_vecs`](/ext/e/aggs_for_vecs/) | `1.4.1` | `1.4.1` | 适配 PG19 的 `numeric` 运算 |
| `apache-arrow` | `25.0.1` | `26.0.1` | 仅 DEB。更新运行库与开发包，保留 ABI 25 运行库。Debian 12 保留 Arrow 24 |
| [`argm`](/ext/e/argm/) | `1.1.1` | `1.1.1` | 新增 PG19 支持 |
| `arrow` | `25.0.1` | `26.0.1` | 仅 RPM。Arrow 与 Arrow Compute 升至 ABI 2600 |
| [`asn1oid`](/ext/e/asn1oid/) | `1.6-2` | `1.6-3` | 仅 RPM。新增 PG19 支持，位码并入主包 |
| [`aws_s3`](/ext/e/aws_s3/) | `0.0.1` | `0.0.1` | 新增 PG19 支持 |
| `babelfish-17` | `5.7.0-1` | `5.7.0-3` | PG17.11，依赖同版 `-core` 包 |
| `babelfish-18` | `6.2.0-1PGSTY` | `6.2.0-4` | PG18.6，依赖同版 `-core` 包。TDS 支持 PG18 默认 TLS 组，EL8 重启前须从 `ssl_tls13_ciphers` 移除 TLS 1.2 套件 |
| `babelfish-19` | — | `7.0.0~alpha1-2` | PG19.0 移植预览版，含 `babelfishpg_common` 和 `babelfishpg_tsql`，依赖同版 `-core` 包。`fork/mssql` 仍使用 PG17/18 |
| [`block_copy_command`](/ext/e/block_copy_command/) | `0.1.5-1` | `0.1.5-4` | 使用 pgrx 0.20.1 重建 |
| [`cat_tools`](/ext/e/cat_tools/) | `0.4.0` | `0.4.0` | 新增 PG19 支持 |
| `cgal54` | `5.4.2` | `5.4.2` | 仅 RPM。停用 EL8 配方目标 |
| [`chkpass`](/ext/e/chkpass/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`citus`](/ext/e/citus/) | `14.3.0` | `15.0.0` | PG17–19 用 15.0.0。PG15 从 13.5.0 升至 13.6.0，PG16 从 14.3.0 升至 14.4.1。`citus` 和 `citus_columnar` 缺少 `14.3-1 → 15.0-1` 升级脚本 |
| [`codesystem`](/ext/e/codesystem/) | `0.2.1` | `0.2.1` | 仅 RPM。适配 PG19 的 C11 编译 |
| [`colnames`](/ext/e/colnames/) | `1.7.1` | `1.7.1` | 新增 PG19 支持 |
| [`column_encrypt`](/ext/e/column_encrypt/) | `4.0` | `4.0` | 新增 PG19 支持 |
| `containerd.io` | `2.4.2-3` | `2.4.2-4` | 独立的 `docker` 上游仓库 |
| [`count_distinct`](/ext/e/count_distinct/) | `3.0.2` | `3.0.2` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`credcheck`](/ext/e/credcheck/) | `6.0` | `6.0` | 仅 RPM。新增 PG19 支持，由 PGDG 提供 |
| `cri-dockerd` | RPM `0.3.14`<br>DEB `0.3.16` | `0.3.26` | RPM 更新 EL8 并新增 EL9（x86_64），DEB 覆盖 Debian 12 和 Ubuntu 22.04/24.04 |
| [`cron_utils`](/ext/e/cron_utils/) | `0.1.0` | `0.1.0` | 新增 PG19 支持 |
| [`cryptint`](/ext/e/cryptint/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`currency`](/ext/e/currency/) | `0.0.6` | `0.0.6-2` | `pg_currency` 沿用原 Git 快照，DEB 版本排序低于旧 `+git` 包 |
| [`data_historization`](/ext/e/data_historization/) | `1.1.0` | `1.1.0` | 新增 PG19 支持 |
| [`datasketches`](/ext/e/datasketches/) | `1.7.0` | `1.7.0` | 新增 PG19 支持，C++14 编译 |
| [`db2fce`](/ext/e/db2fce/) | RPM `0.0.17`<br>DEB — | `0.0.17` | 新增 PG19 支持，DEB 补齐架构无关包 |
| [`db_migrator`](/ext/e/db_migrator/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`dbt2`](/ext/e/dbt2/) | `0.62.0` | `0.62.0` | 新增 PG19 支持。EL 的 PG17–19 包由 PGDG 提供 |
| [`ddl_historization`](/ext/e/ddl_historization/) | `1.0.0` | `1.0.0-2` | 新增 PG19 支持，沿用原快照。DEB 版本排序低于旧 `+git` 包 |
| [`ddlx`](/ext/e/ddlx/) | `0.31` | `0.32` | 新增 PG19 支持，DDL 排除内部触发器 |
| [`ddsketch`](/ext/e/ddsketch/) | `1.0.1` | `1.0.1` | 新增 PG19 支持 |
| [`decoder_raw`](/ext/e/decoder_raw/) | `1.0` | `1.0.0-1` | 新增 PG19 支持，沿用解码插件快照 |
| [`decoderbufs`](/ext/e/decoderbufs/) | `3.7.0` | `3.8.0.Beta1` | PGDG 更新 PG15–18 RPM 和 PG15–19 DEB。PG19 的 PGSTY RPM 为 3.7.1，需登记逻辑解码插件。DEB 控制文件仍为 0.1.0 |
| `docker-buildx-plugin` | `0.38.1` | `0.39.1` | 独立的 `docker` 上游仓库 |
| `docker-ce` | `29.9.2` | `29.9.3` | 独立的 `docker` 上游仓库 |
| `docker-ce-cli` | `29.9.2` | `29.9.3` | 独立的 `docker` 上游仓库 |
| `docker-ce-rootless-extras` | `29.9.2` | `29.9.3` | 独立的 `docker` 上游仓库 |
| `docker-compose-plugin` | `5.7.0` | `5.7.2` | 独立的 `docker` 上游仓库 |
| [`documentdb`](/ext/e/documentdb/) | `1.0` | `1.2` | 含 `documentdb_core` 和 `documentdb_extended_rum`，支持 PG16–19。RPM 的 PG15 仅提供扩展，DEB 在 PG18+ 内置 RUM |
| [`duckdb_fdw`](/ext/e/duckdb_fdw/) | `2.0.2-1` | `2.0.2-2` | PG15–19，随 DuckDB 2.0.1 重建 |
| `duckdb_fdw_14` | — | — | 仅 RPM。EL9/10 因缺少依赖下架 |
| [`edtf_postgres`](/ext/e/edtf_postgres/) | `1.3.2` | `2.0.4` | PG15–19，2.0 调整日期边界。缺少从 2.0.1 升级的 SQL 脚本 |
| [`emaj`](/ext/e/emaj/) | `5.0.1` | `5.0.1` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`encsearch`](/ext/e/encsearch/) | `0.1.1-1` | `0.1.1-2` | 仅 RPM。使用 pgrx 0.20.1 重建 |
| [`etcd_fdw`](/ext/e/etcd_fdw/) | `0.0.1` | `0.0.1` | 使用 pgrx 0.20.1 重建 |
| [`external_file`](/ext/e/external_file/) | `1.2` | `1.2` | 新增 PG19 支持 |
| [`faker`](/ext/e/faker/) | `0.5.3` | `0.5.3` | 仅 DEB。新增 PG19 支持 |
| [`fbsql`](/ext/e/fbsql/) | `0.1.0` | `0.1.0` | PG16–19 |
| [`firebird_fdw`](/ext/e/firebird_fdw/) | `1.4.2` | `1.4.2` | 新增 PG19 支持 |
| [`first_last_agg`](/ext/e/first_last_agg/) | RPM `0.1.4`<br>DEB — | RPM `0.1.4`<br>DEB `0.1.4-2` | 新增 PG19 支持，DEB 补包的版本排序低于旧快照 |
| [`floatfile`](/ext/e/floatfile/) | `1.3.1` | `1.3.1` | 新增 PG19 支持 |
| [`floatvec`](/ext/e/floatvec/) | `1.1.1` | `1.1.1` | 新增 PG19 支持 |
| [`fsm_core`](/ext/e/fsm_core/) | `1.1.0` | `1.4.2` | PG15–19，依赖 `pg_cron`。1.4.0 起采用 AGPL-3.0-only，附 `1.4.1 → 1.4.2` 升级脚本 |
| `gdal38` | `3.8.5` | `3.8.5` | 仅 RPM。停用 EL8 配方目标 |
| [`geoip`](/ext/e/geoip/) | `0.4.0` | `0.4.0-2` | 新增 PG19 支持，沿用原快照。DEB 版本排序低于旧 `+git` 包 |
| `graphblas` | `10.5.2` | `10.5.3` | LAGraph、OneSparse 依赖库 |
| `groonga` | RPM `16.1.5`<br>DEB `16.1.3` | RPM `16.1.9-1`<br>DEB `16.1.8` | 配套 MeCab 和 Arrow 26。EL9/10 使用 16.1.9，Debian 12 保留 16.0.5 |
| `groonga-bin` | — | `16.0.5-1` | 仅 DEB。Debian 12 命令行工具 |
| `groonga-token-filter-stem` | — | `16.0.5-1` | 仅 DEB。Debian 12 词干过滤器 |
| [`h3`](/ext/e/h3/) | `4.5.0` | `4.5.0` | PG17–19，新增 PG19 支持 |
| `haproxy` | `3.4.7` | `3.4.9` | 修复 HTTP/3 崩溃与 HTTP/2 连接泄漏。OpenSSL 兼容构建需在 `global` 中配置 `limited-quic` 才能启用 QUIC |
| [`hashtypes`](/ext/e/hashtypes/) | `0.1.5` | `0.1.5` | 适配 PG19 的变长数据接口 |
| [`hdfs_fdw`](/ext/e/hdfs_fdw/) | `2.3.3` | `2.4.0` | 仅 DEB。PG15–19，Debian 与 Ubuntu |
| [`hdr_histogram`](/ext/e/hdr_histogram/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| `hunspell_*` | `1.0` | `1.0` | 10 种词典新增 PG19 支持 |
| [`hydra`](/ext/e/columnar/) | `1.1.2-1` | `1.1.2-2` | 重建 PG15–16 的 `columnar`，RPM 将位码并入主包 |
| [`iban`](/ext/e/iban/) | — | `1.2.0` | PG15–18，支持校验和验证的 IBAN 类型 |
| [`icu_ext`](/ext/e/icu_ext/) | `1.11.0` | `1.11.0` | 仅 RPM。新增 PG19 支持，由 PGDG 提供 |
| [`imgsmlr`](/ext/e/imgsmlr/) | `1.0` | `1.0.0-1` | 新增 PG19 支持，沿用同一 Git 快照 |
| [`index_advisor`](/ext/e/index_advisor/) | `0.2.1` | `0.2.1` | 新增 PG19 支持 |
| [`is_jsonb_valid`](/ext/e/is_jsonb_valid/) | `0.1.4` | `0.1.4` | 新增 PG19 支持 |
| [`istore`](/ext/e/istore/) | `0.1.12` | `0.1.12` | 新增 PG19 支持 |
| `ivorysql-15` | — | `2.3-1` | PG15.3，含 PL/iSQL 与 orafce 3.18。RPM 覆盖 EL9/10 |
| `ivorysql-16` | — | `3.4-1` | PG16.4，RPM 覆盖 EL9/10 |
| `ivorysql-17` | — | `4.6-1` | PG17.6，RPM 覆盖 EL9/10 |
| `ivorysql-18` | `5.6-1` | `5.6-2` | PG18.6，RPM 本批更新 EL9/10 |
| `ivorysql-18-contrib` | RPM `5.6-1PGSTY`<br>DEB `5.6` | RPM `5.6-6`<br>DEB `5.6-4` | 内含 pgvector 1.0.0、PGroonga 4.1.1，修复 PostGIS 栅格问题。EL9/10 使用 Groonga 16.1.9 重建 |
| `ivorysql-19` | — | `6.0-2` | PG19.0，内核和私有 libpq 位于 `/usr/ivory-19`。PG18 保留 5.6 |
| [`jdbc_fdw`](/ext/e/jdbc_fdw/) | `0.5.0` | `0.5.0` | 应用 PG19 兼容补丁 |
| [`jev`](/ext/e/jev/) | `0.2.1` | `0.2.1` | 新增 PG19 支持，补齐 PG18 双架构软件包 |
| [`jsonschema`](/ext/e/jsonschema/) | `0.1.11-1` | `0.1.11-2` | 使用 pgrx 0.20.1 重建 |
| [`jsquery`](/ext/e/jsquery/) | — | `1.2-1` | 仅 RPM。EL9/10 新增 PG19，上游提交 f43eabd |
| [`kafgres`](/ext/e/kafgres/) | `0.3.2` | `0.3.3` | PG15–19，适配 PG19 逻辑解码 |
| [`kafka_fdw`](/ext/e/kafka_fdw/) | `0.0.3` | RPM `0.0.3-3`<br>DEB `0.0.3-2` | 适配 PG19 的 tuplestore，沿用原快照。DEB 版本排序低于旧 `+git` 包 |
| `keepalived` | `2.4.3-1` | `2.4.3-3` | 仅 RPM。EL9.9/10.3，PGDG 修订 3 |
| `lagraph` | `1.2.2` | `1.2.2` | 随 GraphBLAS 10.5.3 重建 |
| [`lead`](/ext/e/tin/) | `1.0.6-1` | `1.0.6-2` | PG17–19，适配 PG19 规划器钩子 |
| `libduckdb` | `1.5.5` | `1.5.6` | 等待上游调试符号，1.5.6 暂缓发布 |
| `libpgfeutils15` | `15.19` | `15.20` | 仅 RPM。更新前端静态库 |
| `libpgfeutils16` | `16.15` | `16.16` | 仅 RPM。更新前端静态库 |
| `libpgfeutils17` | `17.11` | `17.12` | 仅 RPM。更新前端静态库 |
| `libpgfeutils18` | `18.6` | `18.7` | 仅 RPM。更新前端静态库 |
| [`libx509pq`](/ext/e/libx509pq/) | `1.3` | `1.3` | 新增 PG19 支持 |
| [`log_fdw`](/ext/e/log_fdw/) | `1.5` | `1.5` | 新增 PG19 支持 |
| [`logerrors`](/ext/e/logerrors/) | `2.1.5` | `2.1.6` | 仅 DEB。新增 PG19 支持 |
| [`logical_ddl`](/ext/e/logical_ddl/) | `0.1.0` | `0.1.0` | 应用 PG19 兼容补丁 |
| [`login_hook`](/ext/e/login_hook/) | `1.9` | `1.9` | 新增 PG19 支持 |
| [`lolor`](/ext/e/lolor/) | `1.2.3` | `1.2.3` | 随 pgEdge 15–18 重建 |
| [`lower_quantile`](/ext/e/lower_quantile/) | `1.0.3` | `1.0.3` | 新增 PG19 支持 |
| [`macavity`](/ext/e/macavity/) | `0.2.0` | `0.2.1` | 适配 PG19 服务端头文件 |
| [`md5hash`](/ext/e/md5hash/) | `1.0.1` | `1.0.1` | 新增 PG19 支持 |
| [`mimeo`](/ext/e/mimeo/) | `1.5.1` | `1.5.1` | 仅 RPM。新增 PG19 支持 |
| `mimus-19` | — | `19.0.2-10` | PG19.0，启用 io_uring。修复 Babelfish 独立建索引与 `pg_dump` 选择性导出，内核与已安装的配套包须在同一事务中升级 |
| `mimus-19-anon` | — | `3.4.0-10` | 数据脱敏 |
| `mimus-19-babelfish` | — | `7.0.0-10` | T-SQL 与 TDS 协议，修复映射登录时的 guest 成员清理 |
| `mimus-19-contrib` | — | `19.0.2-10` | Mimus 19.0.2 配套的 PostgreSQL contrib 模块 |
| `mimus-19-credcheck` | — | `6.0-10` | 凭据策略 |
| `mimus-19-cron` | — | `1.6.8-10` | 定时任务 |
| `mimus-19-dev` | — | `19.0.2-10` | 仅 DEB。头文件和 PGXS，RPM 包名为 `mimus-19-devel` |
| `mimus-19-devel` | — | `19.0.2-10` | 仅 RPM。头文件和 PGXS，DEB 包名为 `mimus-19-dev` |
| `mimus-19-documentdb` | — | `1.2-10` | MongoDB 兼容扩展，修复逻辑备份 |
| `mimus-19-lolor` | — | `1.2.3-10` | 大对象逻辑复制 |
| `mimus-19-mysql` | — | `1.0-10` | `pg_mysql` 1.0，修复 `UPDATE` 赋值顺序和影响行数 |
| `mimus-19-pg-stat-monitor` | — | `2.4.1-10` | SQL 统计 |
| `mimus-19-pgaudit` | — | `19.0-10` | 审计日志 |
| `mimus-19-pgtde` | — | `2.3.0-10` | TDE 备份、回退与升级工具 |
| `mimus-19-postgis` | — | `3.7.0-10` | 几何与拓扑 |
| `mimus-19-set-user` | — | `4.3.0-10` | 角色切换审计 |
| `mimus-19-snowflake` | — | `2.6.1-10` | 雪花 ID |
| `mimus-19-spock` | — | `5.0.15-10` | 多主复制。快照过期可能导致扩容失败，DEB 还需注意节点清理阻塞 |
| `mimus-19-vchord` | — | `1.5.0-10` | VectorChord 向量索引 |
| `mimus-19-vector` | — | `1.0.0-10` | pgvector 向量检索 |
| `mimus-19-wal2json` | — | `2.7-10` | 逻辑解码输出 JSON |
| [`mobilitydb`](/ext/e/mobilitydb/) | `1.3.1` | `1.3.3-2` | PG15–19，补充许可声明。`mobilitydb_datagen` 缺少 `1.3.2 → 1.3.3` 升级脚本 |
| [`mongo_fdw`](/ext/e/mongo_fdw/) | `5.5.3` | RPM `5.5.3`<br>DEB `5.6.0` | 新增 PG19 支持。RPM 的 libmongoc 2 兼容旧 EJSON，DEB 补齐 PG15–19。PIG 1.14.1 目录中两者均为 5.6.0 |
| [`multicorn`](/ext/e/multicorn/) | `3.2` | `3.2-2` | 仅 DEB。修复 PG19 的 Python 初始化问题，PG15–19 需配套安装同版 `python3-multicorn` |
| `mysqlcompat` | `0.0.7` | `0.0.7` | 仅 DEB。SQL 配方，仅 resolute 有 PG14–18 包 |
| `nginx` | `1.31.8` | `1.31.10` | 独立的 `nginx` 上游仓库，主线版 |
| `nginx-module-acme` | `1.31.8+0.4.1` | `1.31.10+0.4.2` | 独立的 `nginx` 上游仓库，匹配 Nginx 构建版本 |
| [`nominatim_fdw`](/ext/e/nominatim_fdw/) | `2.3` | `2.3` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`numeral`](/ext/e/numeral/) | `1.3-6` | `1.3-7` | 仅 RPM。新增 PG19 支持，位码并入主包 |
| [`oai_fdw`](/ext/e/oai_fdw/) | `1.16.0` | `1.16.0` | 新增 PG19 支持 |
| [`odbc_fdw`](/ext/e/odbc_fdw/) | `0.6.1` | `0.6.1` | 仅 DEB。新增 PG19 支持 |
| [`omni_*`](/ext/e/omni/) | RPM `20250120` / `20250507` / `20251108`<br>DEB `20250120` / `20251108` | `20260212` | Omnigres，PG15–18。PG19 等待反解析器移植 |
| [`omnisketch`](/ext/e/omnisketch/) | `1.0.2` | `1.0.2` | 适配 PG19 的服务端头文件 |
| [`onesparse`](/ext/e/onesparse/) | `1.0.0` | `1.0.0` | GraphBLAS 10.5.3、LAGraph 1.2.2 |
| [`online_advisor`](/ext/e/online_advisor/) | `1.0` | `1.0` | PG15–18，暂缓支持 PG19 |
| `openhalodb-18` | `18.6` | `18.6.1` | 仅 RPM 配方，含 aux_mysql 1.9 |
| `openhalodb-19` | — | `19.0.0-2` | PG19.0，含 `aux_mysql` 2.0。覆盖 EL9/10 和 5 个 Debian、Ubuntu 发行版 |
| `orioledb-16` | `1.10.3-1` | `1.10.3-3` | PG16.15，使用同版 SDK 重建 |
| `orioledb-17` | `1.10.3-1` | `1.10.3-3` | PG17.11，使用同版 SDK 重建 |
| `orioledb-18` | `1.10.3-1` | `1.10.3-3` | PG18.6，使用同版 SDK 重建 |
| [`pagevis`](/ext/e/pagevis/) | `0.1` | `0.1` | 新增 PG19 支持 |
| [`parray_gin`](/ext/e/parray_gin/) | `1.5.0` | `1.5.0` | 新增 PG19 支持 |
| [`passwordcheck_cracklib`](/ext/e/passwordcheck_cracklib/) | `3.2.1` | `3.2.1` | 新增 PG19 支持 |
| [`passwordpolicy`](/ext/e/passwordpolicy/) | `2.0.6` | `2.0.6` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| `pdu` | `3.0.25.12` | `3.0.25.12-2` | PG15–18 命令行工具。沿用原快照，DEB 版本排序低于旧 `+git` 包 |
| `percona-telemetry-agent` | `1.0.3` | — | 撤包 |
| [`periods`](/ext/e/periods/) | RPM `1.2.3`<br>DEB — | `1.2.3` | 新增 PG19 支持，DEB 补包 |
| [`permuteseq`](/ext/e/permuteseq/) | `1.2.2` | `1.2.2` | 适配 PG19 的元组头文件 |
| [`pg4ml`](/ext/e/pg4ml/) | `2.0` | `2.0` | 新增 PG19 支持 |
| [`pg_accumulator`](/ext/e/pg_accumulator/) | `1.2.0` | `1.2.0` | 新增 PG19 支持 |
| [`pg_acl`](/ext/e/acl/) | `1.0.4` | `1.0.4` | 新增 PG19 支持 |
| `pg_adhoc` | `19.0` | `19.1` | 仅 RPM。PG18–19，依赖同版 `pg_filedump`，PG19 使用静态链接 |
| [`pg_agent_gate`](/ext/e/pg_agent_gate/) | `0.4.1` | `0.4.5` | PG18–19，使用 pgrx 0.20.1 构建 |
| [`pg_ai_query`](/ext/e/pg_ai_query/) | `0.1.1` | `0.1.1` | 修复 EL9/10 的 PG19 构建，Debian 13 和 Ubuntu 24.04/26.04 新增 PG19 包 |
| [`pg_anon`](/ext/e/anon/) | `3.3.2-1` | `3.4.0` | PG15–19，按上游 3.4 升级指南重建 `anon` |
| [`pg_arraymath`](/ext/e/arraymath/) | `1.1` | `1.1.0-1` | 新增 PG19 支持，沿用同一 Git 快照 |
| `pg_ash` | `1.2` | `2.0` | 扩展名为 `ash`。旧包为 1.2，1.5 仅有 PG19 配方。RPM 改用 noarch 包，DEB 扩展到 PG19 和更多发行版 |
| [`pg_auditor`](/ext/e/pg_auditor/) | `0.3` | `0.3.0-1` | 新增 PG19 支持，沿用同一 Git 快照 |
| [`pg_auth_mon`](/ext/e/pg_auth_mon/) | `5.0` | `5.0` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_background`](/ext/e/pg_background/) | `2.0.4` | `2.0.5` | 新增 PG19 支持，报告登记 PID 前退出的情况。RPM 由 PGDG 提供 |
| [`pg_base36`](/ext/e/base36/) | `1.1.1` | `1.1.1` | 新增 PG19 支持 |
| [`pg_base58`](/ext/e/pg_base58/) | `0.0.1-2` | RPM `0.0.1-5`<br>DEB `0.0.1-6` | 使用 pgrx 0.20.1 重建 |
| [`pg_base62`](/ext/e/base62/) | `0.0.1` | `0.0.1` | 新增 PG19 支持 |
| [`pg_bestmatch`](/ext/e/pg_bestmatch/) | `0.0.2-1` | RPM `0.0.2-4`<br>DEB `0.0.2-5` | 使用 pgrx 0.20.1 重建 |
| [`pg_bigm`](/ext/e/pg_bigm/) | `1.2` | `1.2` | PG15–19，11 月 18 日版。RPM 由 PGDG 提供 |
| [`pg_bikram_sambat`](/ext/e/pg_bikram_sambat/) | `0.1.0` | `0.1.0` | 新增 PG19 支持 |
| [`pg_biscuit`](/ext/e/biscuit/) | `3.1.0` | `3.1.1` | PG16–19，按上游清单安装 SQL |
| [`pg_bulkload`](/ext/e/pg_bulkload/) | `3.1.23` | `3.1.23` | PG15–18，暂缓支持 PG19 |
| [`pg_byteamagic`](/ext/e/byteamagic/) | `0.2.4` | `0.2.4` | 新增 PG19 支持 |
| [`pg_bzip`](/ext/e/bzip/) | `1.0.0` | `1.0.0` | 适配 PG19 的变长属性头文件 |
| [`pg_cardano`](/ext/e/pg_cardano/) | `1.2.0-1` | `1.3.0` | PG15–19，支持 Cardano 交易解码 |
| [`pg_cheat_funcs`](/ext/e/pg_cheat_funcs/) | `1.0` | `1.0` | PG15–18，暂缓支持 PG19 |
| [`pg_checksums`](/ext/e/pg_checksums/) | `1.4` | `1.4` | 新增 PG19 支持，由 PGDG 提供 |
| [`pg_circuit`](/ext/e/pg_circuit/) | `0.1.0` | `0.1.0` | PG16–18，同版包摘要变化 |
| [`pg_cjk_parser`](/ext/e/pg_cjk_parser/) | `0.1.0` | `0.1.0` | PG15–18，暂缓支持 PG19 |
| [`pg_clickhouse`](/ext/e/pg_clickhouse/) | `0.11.1` | `0.11.1` | 新增 PG19 支持 |
| [`pg_column_tetris`](/ext/e/pg_column_tetris/) | `0.1.0` | `0.1.0` | 新增 PG19 支持 |
| [`pg_command_fw`](/ext/e/pg_command_fw/) | `0.1.0-1` | `0.1.0-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_convert`](/ext/e/convert/) | `0.1.0-1` | `0.1.0-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_cooldown`](/ext/e/pg_cooldown/) | `0.1` | `0.1` | 新增 PG19 支持 |
| [`pg_country`](/ext/e/country/) | `0.0.4` | `0.0.4` | 新增 PG19 支持 |
| [`pg_crash`](/ext/e/pg_crash/) | `0.3` | `0.3` | 新增 PG19 支持 |
| [`pg_csv`](/ext/e/pg_csv/) | `1.0.2` | `1.0.2` | 仅 RPM。新增 PG19 支持，由 PGDG 提供 |
| [`pg_curl`](/ext/e/pg_curl/) | `2.5.0` | `2.5.0` | 新增 PG19 支持 |
| [`pg_datasentinel`](/ext/e/pg_datasentinel/) | `1.0` | `1.0` | PG15–18，PG19 测试失败 |
| [`pg_dbms_errlog`](/ext/e/pg_dbms_errlog/) | `2.4` | `2.4` | 仅 DEB。新增 PG19 支持 |
| [`pg_dbms_job`](/ext/e/pg_dbms_job/) | `2.0` | `2.1` | 仅 DEB。PG15–19，修复 worker 计数和调度器恢复 |
| [`pg_dbms_lock`](/ext/e/pg_dbms_lock/) | `2.0` | `2.0` | 仅 DEB。新增 PG19 支持 |
| [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata/) | `1.0.0` | `1.1.0` | 新增 PG19 支持，处理枚举和重载 DDL。PGDG 提供 PG15/18/19 的 RPM |
| [`pg_describe`](/ext/e/pg_describe/) | `1.0.0` | `1.0.0` | 适配 PG19 的 tuplestore 接口 |
| [`pg_dirtyread`](/ext/e/pg_dirtyread/) | `2.8` | `2.8` | 仅 RPM。新增 PG19 支持 |
| [`pg_disorder`](/ext/e/pg_disorder/) | `0.1.0` | `0.1.0` | 应用 PG19 兼容补丁 |
| [`pg_dispatch`](/ext/e/pg_dispatch/) | `0.1.5` | `0.1.5` | 新增 PG19 支持，EL9/10 覆盖两种架构 |
| [`pg_drop_events`](/ext/e/pg_drop_events/) | `0.1.0` | `0.1.0` | 新增 PG19 支持 |
| [`pg_duckdb`](/ext/e/pg_duckdb/) | `1.2.0` | `1.2.3` | PG15–19，内嵌 DuckDB 2.0.1。新增外部服务器 `duckdb`，`duckdb.json` 更名为 `duckdb.any_json` |
| [`pg_ducklake`](/ext/e/pg_ducklake/) | `1.0.3-1` | `1.1.0` | 新增 PG19 支持。在 PG19 上建议与 `pg_duckdb` 分实例运行 |
| [`pg_durable`](/ext/e/pg_durable/) | `0.2.9-1` | `0.2.9-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_duration`](/ext/e/pg_duration/) | `1.0.2` | `1.0.2` | PG17–19 |
| [`pg_ecdsa`](/ext/e/pguecc/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pg_emailaddr`](/ext/e/emailaddr/) | RPM `0-3`<br>DEB `0` | RPM `0-4`<br>DEB `0` | 新增 PG19 支持，RPM 将位码并入主包 |
| [`pg_enigma`](/ext/e/pg_enigma/) | `0.5.0-1` | `0.5.0-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_envvar`](/ext/e/envvar/) | `1.0.1` | `1.0.1` | 新增 PG19 支持 |
| [`pg_eviltransform`](/ext/e/pg_eviltransform/) | `0.0.7` | `0.0.9` | PG15–19，pgrx 0.20.1 |
| [`pg_explain_ui`](/ext/e/explain_ui/) | `0.0.2-4` | `0.0.2-5` | 使用 pgrx 0.20.1 重建 |
| [`pg_extra_time`](/ext/e/pg_extra_time/) | `2.1.0` | `2.1.0` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_fact_loader`](/ext/e/pg_fact_loader/) | RPM —<br>DEB `2.0.1-1` | RPM `2.0.1`<br>DEB `2.0.1-3` | PG15–19，架构无关的 SQL 包。EL9/10 补包 |
| [`pg_failover_slots`](/ext/e/pg_failover_slots/) | `1.2.1` | RPM `1.2.1-2`<br>DEB `1.2.1` | EL9/10 补齐 PG19 复制槽 API 适配包。DEB 的 PG19 包由 PGDG 提供 |
| `pg_filedump` | `19.0` | `19.1` | 仅 RPM。新增空闲空间映射和可见性映射选项 `-F`、`-V` |
| [`pg_financial`](/ext/e/financial/) | `1.0.1` | `1.0.1` | 新增 PG19 支持 |
| [`pg_fio`](/ext/e/fio/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pg_fkpart`](/ext/e/pg_fkpart/) | `1.7.0` | `1.7.0` | 仅 DEB。新增 PG19 支持 |
| [`pg_flight_recorder`](/ext/e/pgfr_record/) | `2.32.1` | `2.32.1` | 新增 PG19 支持 |
| [`pg_fsql`](/ext/e/pg_fsql/) | `1.1.0` | `1.1.0` | 新增 PG19 支持 |
| [`pg_fts`](/ext/e/pg_fts/) | `1.16.0` | `1.18.7` | PG17–19，修复大范围 BM25 布尔过滤。从 1.18.6 升级无需重建索引 |
| [`pg_geohash`](/ext/e/pg_geohash/) | RPM `1.0-4`<br>DEB `1.0` | RPM `1.0-5`<br>DEB `1.0` | 新增 PG19 支持，RPM 将位码并入主包 |
| [`pg_grammar_guard`](/ext/e/pg_grammar_guard/) | `0.4.9` | `0.5.0` | PG15–19（EL8 最高 PG18） |
| [`pg_graphql`](/ext/e/pg_graphql/) | `1.6.3-1` | `1.6.3-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_gzip`](/ext/e/gzip/) | `1.1.1` | `1.1.1` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_hashids`](/ext/e/pg_hashids/) | `1.3` | `1.3` | 新增 PG19 支持 |
| [`pg_hashlib`](/ext/e/hashlib/) | `1.1` | `1.1` | 新增 PG19 支持 |
| [`pg_html5_email_address`](/ext/e/pg_html5_email_address/) | `1.2.3` | `1.2.3` | 新增 PG19 支持 |
| [`pg_http`](/ext/e/http/) | `1.7.2` | `1.7.2` | 新增 PG19 支持，由 PGDG 提供 |
| [`pg_icu_parser`](/ext/e/pg_icu_parser/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`pg_idkit`](/ext/e/pg_idkit/) | `0.4.0-1` | `0.4.0-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_improv`](/ext/e/pg_improv/) | `0.14.0-1` | `0.15.0` | 上游支持 PG19 |
| [`pg_incremental`](/ext/e/pg_incremental/) | `1.6.1` | `1.6.1` | PG16–19 |
| [`pg_integrity_checksums`](/ext/e/pg_integrity_checksums/) | `2.2.0` | `2.9.2` | 部分 XML 和索引校验值有变 |
| [`pg_isok`](/ext/e/pg_isok/) | `1.4.1` | `1.4.1` | 新增 PG19 支持 |
| [`pg_ivm`](/ext/e/pg_ivm/) | `1.17` | `1.17` | 新增 PG19 支持，由 PGDG 提供 |
| [`pg_jieba`](/ext/e/pg_jieba/) | `2.0.1` | `2.0.1` | 新增 PG19 支持 |
| [`pg_jobmon`](/ext/e/pg_jobmon/) | `1.4.1` | `1.4.1` | 仅 DEB。新增 PG19 支持 |
| [`pg_json_diff`](/ext/e/pg_json_diff/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pg_jsonschema`](/ext/e/pg_jsonschema/) | RPM `0.3.4`<br>DEB `0.3.4-1` | RPM `0.3.4`<br>DEB `0.3.4-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_kazsearch`](/ext/e/pg_kazsearch/) | `2.3.0-1` | `2.3.0-2` | PG16–19，pgrx 0.20.1 |
| [`pg_kpart`](/ext/e/pg_kpart/) | `1.0` | RPM `1.0`<br>DEB `2.0` | 适配 PG19 规划器钩子。DEB 升至 2.0，PIG 1.14.1 目录也已列出 2.0 的 RPM |
| [`pg_kv`](/ext/e/pg_kv/) | `0.1.0-1` | `0.1.0-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_lake`](/ext/e/pg_lake/) | `3.6.0` | `3.7.5` | PG16–19，8 个扩展的 SQL 版本升至 3.7。同步更新 `pgduck_server` 和已安装的 `pg_lake_spatial` 子包。`pg_lake_benchmark` 仅提供源码 |
| [`pg_later`](/ext/e/pg_later/) | `0.4.0-1` | `0.5.0` | PG15–19。EL9/10 下架缺少依赖的 PG13 包 |
| [`pg_lease`](/ext/e/pg_lease/) | `0.1.0` | `0.1.0` | 仅 RPM。新增 PG19 支持 |
| [`pg_lexo`](/ext/e/pg_lexo/) | `0.6.1-1` | `0.6.1-2` | PG16–19，pgrx 0.20.1 |
| [`pg_lion`](/ext/e/pg_lion/) | `0.3.0` | `0.3.0` | PG16–19 |
| [`pg_liquid`](/ext/e/pg_liquid/) | `0.1.7` | `0.1.7` | 新增 PG19 支持 |
| [`pg_living_assertions`](/ext/e/pg_living_assertions/) | `0.5.10` | `0.5.12` | PG15–19（EL8 最高 PG18） |
| [`pg_local_cache`](/ext/e/pg_local_cache/) | `3.1.0` | `3.1.1` | PG15–19（EL8 最高 PG18） |
| [`pg_math`](/ext/e/pg_math/) | `1.1.0` | `1.1.0` | 新增 PG19 支持 |
| [`pg_mentat`](/ext/e/pg_mentat/) | `1.20.0` | `1.22.0` | 使用 pgrx 0.20.1 重建 |
| [`pg_meta`](/ext/e/meta/) | `0.4.0` | `0.4.0` | 新增 PG19 支持 |
| [`pg_mockable`](/ext/e/pg_mockable/) | `1.1.0` | `1.1.0` | 新增 PG19 支持 |
| `pg_mon` | `1.0` | `1.0` | 仅 DEB 配方，PG15–16 |
| [`pg_money`](/ext/e/pg_money/) | `0.3.0-1` | `0.3.0-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_mooncake`](/ext/e/pg_mooncake/) | `0.3.0` | `0.3.5` | PG15–19，依赖 `pg_duckdb` 1.2.3+ 和扫描器 0.0.6。镜像支持 `COPY TO` |
| [`pg_nanotime`](/ext/e/pg_nanotime/) | `0.3.0` | `0.4.0` | PG17–19（EL8 最高 PG18），升级保留纳秒精度 |
| [`pg_net`](/ext/e/pg_net/) | RPM `0.20.5` / `0.9.2`<br>DEB `0.20.5` / `0.9.2-1` | RPM `0.20.5` / `0.9.2`<br>DEB `0.20.5` / `0.9.2-2` | 新增 PG19 支持。EL9 和 Ubuntu 22.04 使用 0.9.2 系列，EL10 和其余 DEB 平台使用 0.20.5 |
| [`pg_noset`](/ext/e/noset/) | `0.3.0` | `0.3.0` | 新增 PG19 支持 |
| [`pg_oidc_validator`](/ext/e/pg_oidc_validator/) | `1.1.0` | `1.1.0` | 仅 DEB。PG18–19，适配 jammy C++ 工具链 |
| [`pg_oidc_validator_rust`](/ext/e/oidc_validator/) | `0.1.0-2` | `0.1.0-3` | PG18–19，pgrx 0.20.1 |
| [`pg_opencc`](/ext/e/opencc/) | `0.1.0` | `0.1.0` | 新增 PG19 支持 |
| [`pg_orca`](/ext/e/pg_orca/) | `1.0.0` | `1.1.0` | PG18–19，修正 Xerces 与优化器 |
| [`pg_orphaned`](/ext/e/pg_orphaned/) | `1.0` | `1.0.0-1` | 新增 PG19 支持，沿用同一 Git 快照 |
| [`pg_parquet`](/ext/e/pg_parquet/) | `0.5.1` | `0.6.2` | PG15–19，使用 pgrx 0.20.1 构建 |
| [`pg_partman`](/ext/e/pg_partman/) | `5.5.0` | `5.5.1` | 新增 PG19 支持，修复分区锁等待 |
| [`pg_pathcheck`](/ext/e/pg_pathcheck/) | `0.9.1` | `0.9.1` | PG17–18，改用 PGSTY 标识 |
| [`pg_permissions`](/ext/e/pg_permissions/) | `1.4.1` | `1.6` | 新增 PG19 支持，权限视图纳入 PUBLIC |
| [`pg_pinecone`](/ext/e/pg_pinecone/) | — | `0.15.0` | PG17–19，支持 EL9/10、Debian 12/13 和 Ubuntu 22.04/24.04/26.04 的两种架构。须先启用 `vector` |
| [`pg_pinyin`](/ext/e/pg_pinyin/) | `0.0.8` | `0.0.10` | pgrx 0.20.1，最低 PG 版本为 15.20、16.16、17.12、18.7、19.0 |
| [`pg_plan_filter`](/ext/e/plan_filter/) | `1.0.0` | `1.0.0` | 适配 PG19 的规划器钩子 |
| [`pg_plan_guard`](/ext/e/pg_plan_guard/) | — | `1.2.0` | PG19，利用 `pg_plan_advice` 检测执行计划变化 |
| [`pg_policy`](/ext/e/pg_policy/) | `0.1.0` | `0.1.0` | 新增 PG19 支持 |
| [`pg_polyline`](/ext/e/pg_polyline/) | `0.0.1-1` | RPM `0.0.1-5`<br>DEB `0.0.1-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_prefix`](/ext/e/prefix/) | `1.2.11` | `1.2.11` | 仅 RPM。新增 PG19 支持，由 PGDG 提供 |
| [`pg_prioritize`](/ext/e/prioritize/) | — | `1.0.4` | 仅 DEB。PG19 补包，修复 README 冲突 |
| [`pg_profile`](/ext/e/pg_profile/) | `4.16` | `4.16` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_projection`](/ext/e/pg_projection/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`pg_promise_guard`](/ext/e/pg_promise_guard/) | — | `0.2.12` | PG15–19，检查未生效的约束、无效索引和已禁用的触发器 |
| [`pg_protobuf`](/ext/e/pg_protobuf/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pg_qos`](/ext/e/qos/) | `1.1.0` | RPM `1.1.0-2`<br>DEB `1.1.0` | 适配 PG19，SQL 版本为 1.1。RPM 移除多余的 PGXS RUNPATH，兼容 EL10 |
| [`pg_query_rewrite`](/ext/e/pg_query_rewrite/) | `0.0.5` | `0.0.5` | PG15–18，暂缓支持 PG19 |
| [`pg_random`](/ext/e/random/) | `2.0.0` | `2.0.0` | 新增 PG19 支持 |
| [`pg_rational`](/ext/e/pg_rational/) | `0.0.3` | `0.0.3` | 仅 RPM。新增 PG19 支持 |
| [`pg_readme`](/ext/e/pg_readme/) | `0.7.1` | `0.7.1` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_readonly`](/ext/e/pg_readonly/) | `1.0.6` | `1.0.6` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_redis_pubsub`](/ext/e/redis/) | `0.0.1` | `0.0.1` | 新增 PG19 支持 |
| [`pg_regresql`](/ext/e/pg_regresql/) | `2.1.0` | `2.2.1` | PG15–19，恢复统计，PG19 钩子 |
| [`pg_relation_sql`](/ext/e/pg_relation_sql/) | `0.2.2` | `0.2.2` | 新增 PG19 支持 |
| [`pg_relusage`](/ext/e/pg_relusage/) | `1.0.2` | `1.0.2` | 新增 PG19 支持 |
| [`pg_render`](/ext/e/pg_render/) | `0.1.3-1` | `0.1.4` | PG15–19 |
| [`pg_retry`](/ext/e/pg_retry/) | `1.0.0` | `1.0.0` | PG17–19 |
| [`pg_rewrite`](/ext/e/pg_rewrite/) | `2.2` | `2.2` | 新增 PG19 支持，由 PGDG 提供 |
| [`pg_roaringbitmap`](/ext/e/roaringbitmap/) | `1.3.0` | `1.3.0` | 新增 PG19 支持，由 PGDG 提供 |
| [`pg_roast`](/ext/e/pg_roast/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pg_rrf`](/ext/e/pg_rrf/) | `0.0.3-1` | `0.0.3-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_rrule`](/ext/e/pg_rrule/) | `0.3.0` | `0.3.0` | 仅 RPM。新增 PG19 支持 |
| [`pg_rusage`](/ext/e/pg_rusage/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pg_savior`](/ext/e/pg_savior/) | `0.1.0` | `0.1.0` | 应用 PG19 兼容补丁 |
| [`pg_schedoc`](/ext/e/schedoc/) | `0.0.2` | `0.0.2-2` | 新增 PG19 支持，沿用原快照。DEB 版本排序低于旧 `+git` 包 |
| `pg_schedoc_13` | — | — | 仅 RPM。EL9/10 因缺少依赖下架 |
| [`pg_search`](/ext/e/pg_search/) | `0.26.6` | `0.28.0` | 新增 PG19 支持。跨 0.27.0 升级时先升级从库，再重建向量索引。EL8 从 0.26.6 升级 |
| [`pg_semver`](/ext/e/semver/) | `0.42.0` | `0.43.0` | 新增 PG19 支持，由 PGDG 提供，升级前校验 SemVer |
| [`pg_session_jwt`](/ext/e/pg_session_jwt/) | `0.5.0-1` | `0.5.0-3` | 使用 pgrx 0.20.1 重建 |
| [`pg_similarity`](/ext/e/pg_similarity/) | RPM `1.0`<br>DEB — | `1.0` | 适配 PG19 的 8 位类型，DEB 补包 |
| [`pg_slug_gen`](/ext/e/pg_slug_gen/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`pg_smtp_client`](/ext/e/pg_smtp_client/) | `0.2.1-1` | `0.2.1-4` | 使用 pgrx 0.20.1 重建 |
| [`pg_snakeoil`](/ext/e/pg_snakeoil/) | `1.4` | `1.4` | 仅 RPM。新增 PG19 支持，由 PGDG 提供 |
| [`pg_sorted_heap`](/ext/e/pg_sorted_heap/) | `0.14.0` | `0.14.0` | PG16–18，暂缓支持 PG19。DEB 改用 PGSTY 标识 |
| [`pg_sqlog`](/ext/e/pg_sqlog/) | `1.7` | `1.7.0-1` | 新增 PG19 支持，沿用同一 Git 快照 |
| [`pg_stat_backtrace`](/ext/e/pg_stat_backtrace/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`pg_stat_ch`](/ext/e/pg_stat_ch/) | `0.4.0` | `0.4.3` | PG16–19，SQL 版本为 0.4，修复错误事件采集和队列锁崩溃 |
| [`pg_stat_monitor`](/ext/e/pg_stat_monitor/) | `2.4.0` | `2.4.1` | 按需生成计划文本。RPM 补齐 PG18–19，DEB 新增 PG19 支持 |
| [`pg_stat_plans`](/ext/e/pg_stat_plans/) | `2.1.1` | `2.1.1` | PG16–19 |
| [`pg_stat_tcpinfo`](/ext/e/pg_stat_tcpinfo/) | `1.1` | `1.1` | 新增 PG19 支持，由 PGDG 提供 |
| [`pg_statecharts`](/ext/e/pg_statecharts/) | `0.1.0` | `0.2.0` | PG16–19，含 pg_statecharts_dev |
| [`pg_statement_rollback`](/ext/e/pg_statement_rollback/) | `1.6` | `1.6` | 应用 PG19 兼容补丁 |
| [`pg_statkit`](/ext/e/pg_statkit/) | `1.1.0-1` | `1.1.0-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_statvfs`](/ext/e/pg_statvfs/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pg_statviz`](/ext/e/pg_statviz/) | `1.2.1` | `1.2.1` | 新增 PG19 支持，DEB 由 PGDG 提供 |
| [`pg_stl`](/ext/e/pg_stl/) | `1.0.0` | `1.0.0` | 适配 PG19 的元组头文件 |
| [`pg_store_plans`](/ext/e/pg_store_plans/) | `1.10` | `1.10` | PG15–18，暂缓支持 PG19 |
| [`pg_strict`](/ext/e/pg_strict/) | `1.0.5-1` | `1.1.0` | PG15–19（EL8 最高 PG18），缺少从 1.0.5 升级的 SQL |
| [`pg_strom`](/ext/e/pg_strom/) | `3.5` | `6.1-2PGSTY` | 仅 RPM。EL9/10 x86_64，PG15–18，依赖 CUDA 13.1 和 Arrow 23。EL10 下架缺少依赖的 PG14 包 |
| [`pg_summarize`](/ext/e/pg_summarize/) | `0.0.1-6` | `0.0.1-7` | 使用 pgrx 0.20.1 重建 |
| [`pg_synonym`](/ext/e/pg_synonym/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`pg_table_range`](/ext/e/pg_table_range/) | `0.1.2-1` | `0.1.2-2` | 仅 RPM。PG16–19，pgrx 0.20.1 |
| [`pg_task`](/ext/e/pg_task/) | `3.0.0` | `3.0.0` | 新增 PG19 支持 |
| [`pg_text_semver`](/ext/e/pg_text_semver/) | `1.2.1` | `1.2.1` | 新增 PG19 支持 |
| [`pg_textsearch`](/ext/e/pg_textsearch/) | `1.5.1` | RPM `1.5.1`<br>DEB `1.6.1` | PG17–19。PGDG RPM 在 12 月 9 日为 1.6.0，PIG 1.14.1 目录中 RPM 和 DEB 均为 1.6.1 |
| [`pg_tiktoken`](/ext/e/pg_tiktoken/) | RPM `0.0.1`<br>DEB `0.0.1-1` | RPM `0.0.1-6`<br>DEB `0.0.1-5` | 使用 pgrx 0.20.1 和原快照构建，DEB 版本排序低于旧 `+git` 包 |
| [`pg_tiktoken_c`](/ext/e/pg_tiktoken_c/) | `1.1` | `1.1` | 新增 PG19 支持 |
| `pg_timeit` | `1.0` | `1.0` | 仅 DEB。PG19 仅配方，包限 PG12–17 amd64 |
| [`pg_timeseries`](/ext/e/timeseries/) | `0.2.1` | `0.2.1` | 新增 PG19 支持 |
| [`pg_tle`](/ext/e/pg_tle/) | `1.5.3` | `1.5.3` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_tokenizer`](/ext/e/pg_tokenizer/) | `1.1.0` | `1.3.0` | 缓存提速，原生 tsvector |
| [`pg_tracing`](/ext/e/pg_tracing/) | `0.1.3` | `0.1.3` | PG15–18，暂缓支持 PG19 |
| [`pg_track_optimizer`](/ext/e/pg_track_optimizer/) | `0.9.2` | `0.9.2` | PG17–18，暂缓支持 PG19。DEB 改用 PGSTY 标识 |
| [`pg_tre`](/ext/e/pg_tre/) | `4.6.2` | `4.6.7` | PG17–19，修复索引漏查 |
| [`pg_trickle`](/ext/e/pg_trickle/) | `0.108.3-1` | `0.108.3-2` | PG18–19，pgrx 0.20.1 |
| [`pg_try_cast`](/ext/e/pg_try_cast/) | `1.0.0` | `1.0.0` | PG16–19 |
| [`pg_ttl_index`](/ext/e/pg_ttl_index/) | `3.0.0` | `3.0.0` | 新增 PG19 支持 |
| [`pg_turbovec`](/ext/e/pg_turbovec/) | `2.15.0` | `2.17.1` | PG15–19，修复索引事务与崩溃恢复，支持索引过滤列。从 2.16.4 升至 2.17.0 可保留索引 |
| [`pg_typeid`](/ext/e/typeid/) | `0.4.1-1` | `0.4.1-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_tzf`](/ext/e/tzf/) | `0.3.1-1` | `0.4.0` | PG15–19 |
| [`pg_uint128`](/ext/e/uint128/) | `1.2.0` | `1.4.0` | PG15–19，修复运算符交换子 |
| [`pg_upless`](/ext/e/pg_upless/) | `0.0.3` | `0.0.3` | 新增 PG19 支持 |
| [`pg_uri`](/ext/e/uri/) | `1.20251029` | `1.20251029` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_utl_smtp`](/ext/e/pg_utl_smtp/) | RPM `2.0`<br>DEB `2.0.0` | RPM `2.0`<br>DEB `2.0.0` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pg_uuid_v8`](/ext/e/pg_uuid_v8/) | `1.1.0` | `1.1.0` | 新增 PG19 支持 |
| [`pg_uuidv7`](/ext/e/pg_uuidv7/) | `1.7.0` | `1.7.0` | 仅 DEB。新增 PG19 支持。PIG 1.14.1 目录版本为 1.8.0 |
| [`pg_variables`](/ext/e/pg_variables/) | `1.2.5-1` | RPM `1.2.5-2PGSTY`<br>DEB `1.2.5-3` | 修复记录复制和 EL8 宏。PG15–18 更新至 1.2.5-2，另补齐 PG19 的 RPM 和 DEB |
| [`pg_vault`](/ext/e/supabase_vault/) | `0.3.2` | `0.3.2` | 新增 PG19 支持 |
| [`pg_vault_tde`](/ext/e/pg_vault_tde/) | `1.7.2` | `1.7.2` | EL9/10 同版本换包，DEB 拆分打包文件 |
| [`pg_vectorize`](/ext/e/vectorize/) | `0.27.1-1` | `0.27.1-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_vectorsearch`](/ext/e/pg_vectorsearch/) | `0.1.0` | `0.2.0` | PG18–19，无版本号库名 |
| [`pg_wait_sampling`](/ext/e/pg_wait_sampling/) | `1.1.11` | `1.1.11` | 仅 RPM。新增 PG19 支持，由 PGDG 提供 |
| [`pg_warren`](/ext/e/pg_warren/) | `0.8.0-1` | `0.8.0-2` | 使用 pgrx 0.20.1 重建 |
| [`pg_weighted_statistics`](/ext/e/weighted_statistics/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`pg_when`](/ext/e/pg_when/) | `0.1.10` | `0.1.11` | 使用 pgrx 0.20.1 重建 |
| [`pg_xenophile`](/ext/e/pg_xenophile/) | `0.8.3` | `0.8.3` | 新增 PG19 支持 |
| [`pg_xxhash`](/ext/e/xxhash/) | `0.0.1` | `0.0.1` | 新增 PG19 支持 |
| [`pg_zstd`](/ext/e/zstd/) | `1.1.2` | `1.1.2` | 新增 PG19 支持 |
| [`pgactive`](/ext/e/pgactive/) | `2.1.9` | `2.1.10` | 新增 PG19 支持，需 11 月 PG 安全更新 |
| [`pgaudit`](/ext/e/pgaudit/) | `1.6.3` / `1.7.1` | `1.7.2` | 仅 RPM。PG15 更新到 1.7.2，停用 PG14。PG16–19 由 PGDG 提供，PG19 对应 19.0 |
| [`pgautofailover`](/ext/e/pgautofailover/) | `2.2` | `2.2` | 仅 RPM。PG18，暂缓支持 PG19 |
| [`pgbouncer_fdw`](/ext/e/pgbouncer_fdw/) | `1.4.0` | `1.4.0` | 仅 DEB。新增 PG19 支持 |
| [`pgbson`](/ext/e/pgbson/) | `2.2.0` | RPM `2.2.0-2PGSTY`<br>DEB `2.2.0` | 新增 PG19 支持。PG15–18 的 RPM 分别链接 libbson 1（EL9）和 2（EL10）。EL10 下架缺少依赖的 PG14 包 |
| [`pgcalendar`](/ext/e/pgcalendar/) | `1.1.0` | `1.1.0` | 新增 PG19 支持，EL9/10 覆盖两种架构 |
| [`pgclone`](/ext/e/pgclone/) | `4.4.2` | RPM `4.10.0`<br>DEB `4.10.0-2` | 新增 PG19 支持，重启 PostgreSQL 后再升级扩展。EL8 更新 PG15–18，DEB 补充 JIT 包版本约束 |
| [`pgcollection`](/ext/e/collection/) | `2.1.3` | `2.1.3` | 新增 PG19 支持 |
| `pgcopydb` | `0.18` | `0.18` | RPM 新增 PG19 支持并使用静态前端库。DEB 隔离克隆测试，匹配 PostgreSQL 工具 |
| [`pgcozy`](/ext/e/pgcozy/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pgcryptokey`](/ext/e/pgcryptokey/) | `0.85` | `0.85` | 新增 PG19 支持 |
| [`pgdd`](/ext/e/pgdd/) | `0.6.1-1` | `0.6.1-4` | PG15–19，使用 pgrx 0.20.1 构建。DEB 排除源码自带的软件包 |
| [`pgdisablelogerror`](/ext/e/pgdisablelogerror/) | `1.0` | `1.0` | 仅 DEB。新增 PG19 支持 |
| `pgdog` | `0.1.63` | `0.1.68` | 连接池新增 `SHOW CONNECTED_CLIENTS`，修复非 ASCII 参数处理 |
| `pgedge-15` | `15.19` | `15.20-2` | Spock 5.0.15，LLVM JIT |
| `pgedge-16` | `16.15` | `16.16-2` | Spock 5.0.15，LLVM JIT |
| `pgedge-17` | `17.11` | RPM `17.12-3PGSTY`<br>DEB `17.12-2` | Spock 5.0.15，LLVM JIT。RPM 兼容 `lolor_17`、`snowflake_17` 和 `spock_17` 包名 |
| `pgedge-18` | `18.6` | `18.7-2` | Spock 5.0.15，LLVM JIT |
| `pgedge-19` | — | `19.0-1` | 新增 PG19.0，含 Spock 5.0.15。RPM 覆盖 EL9/10 |
| [`pgelog`](/ext/e/pgelog/) | `1.0.2` | RPM `1.0.2-2PGSTY`<br>DEB `1.0.2` | 新增 PG19 支持，EL9/10 使用 `pg_variables_19` 重建 noarch 包 |
| [`pgexporter_ext`](/ext/e/pgexporter_ext/) | `0.2.5` | `0.2.5` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pgextwlist`](/ext/e/pgextwlist/) | `1.20` | `1.20` | 新增 PG19 支持，由 PGDG 提供 |
| [`pgfaceting`](/ext/e/pgfaceting/) | `0.2.0` | `0.2.0` | 仅 RPM。新增 PG19 支持，由 PGDG 提供 |
| [`pgfincore`](/ext/e/pgfincore/) | `1.4.0` | `1.4.0` | 新增 PG19 支持，由 PGDG 提供 |
| [`pggraph`](/ext/e/graph/) | `1.2.1-1` | `1.2.1-2` | 使用 pgrx 0.20.1 重建 |
| [`pghydro`](/ext/e/pghydro/) | `6.6` | RPM `6.6-3`<br>DEB `6.6-2` | 新增 PG19 支持，源码标签 v.7.1 |
| [`pgjq`](/ext/e/pgjq/) | `0.1.0` | `0.1.0` | RPM 覆盖 PG15–17，DEB 覆盖 PG15–18。暂缓支持 PG19 |
| [`pgjwt`](/ext/e/pgjwt/) | `0.2.0` | `0.2.0` | 新增 PG19 支持 |
| [`pgl_ddl_deploy`](/ext/e/pgl_ddl_deploy/) | `2.2.1` | `2.2.1` | 新增 PG19 支持，由 PGDG 提供 |
| [`pglinter`](/ext/e/pglinter/) | `2.0.0-1` | `2.0.0-3` | 使用 pgrx 0.20.1 重建 |
| [`pglite_fusion`](/ext/e/pglite_fusion/) | `0.0.7` | `0.0.8` | 使用 pgrx 0.20.1 重建 |
| [`pglock`](/ext/e/pglock/) | `1.0.0` | `1.0.0` | 新增 PG19 支持，EL9/10 覆盖两种架构 |
| [`pglogical_ticker`](/ext/e/pglogical_ticker/) | `1.4.1` | `1.4.1` | 新增 PG19 支持，RPM 同时覆盖 PG15–17，DEB 由 PGDG 提供 |
| [`pgmb`](/ext/e/pgmb/) | `1.0.0` | `1.0.0` | 新增 PG19 支持 |
| [`pgmemcache`](/ext/e/pgmemcache/) | `2.3.0` | `2.3.0` | 仅 RPM。PG15/19 配方，EL 由 PGDG 供包 |
| [`pgmemento`](/ext/e/pgmemento/) | `0.7.4` | `0.7.4` | 新增 PG19 支持 |
| [`pgmeminfo`](/ext/e/pgmeminfo/) | `1.0.1` | `1.0.1` | 新增 PG19 支持 |
| [`pgml`](/ext/e/pgml/) | `2.10.0` | `2.10.0` | 仅 RPM。停用 PG14，保留 PG15–17 |
| [`pgmnemo`](/ext/e/pgmnemo/) | `0.21.0` | `0.21.0` | PG17–19 |
| [`pgmonitor`](/ext/e/pgmonitor/) | `2.2.0` | `2.2.0` | 新增 PG19 支持 |
| [`pgmp`](/ext/e/pgmp/) | `1.0.6` | `1.0.6` | 新增 PG19 支持，DEB 由 PGDG 提供 |
| [`pgmq`](/ext/e/pgmq/) | `1.13.1` | `1.13.2` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pgmqtt`](/ext/e/pgmqtt/) | `0.5.1-1` | `0.5.1-2` | 使用 pgrx 0.20.1 重建 |
| [`pgnodemx`](/ext/e/pgnodemx/) | `2.0.1` | RPM `2.0.1-2`<br>DEB `2.0.1` | 适配 PG19 的 tuplestore 接口。EL9/10 的 PG19 包补充 PostgreSQL 许可证 |
| [`pgpcre`](/ext/e/pgpcre/) | `0.20190509` | `0.20190509` | 仅 RPM。EL9 新增 PG19 支持，PCRE1 |
| [`pgpdf`](/ext/e/pgpdf/) | `0.1.0` | `0.1.0` | 适配 PG19 的 Datum 指针 |
| [`pgpool`](/ext/e/pgpool_adm/) | `4.7.3` | `4.7.4` | PGDG 提供 PG15–19 包，修复 `pgpool_regclass` 在 PG19 的编译问题。SQL 版本仍为 `pgpool_adm` 1.6、[`pgpool_recovery`](/ext/e/pgpool_recovery/) 1.4、`pgpool_regclass` 1.0 |
| [`pgproto`](/ext/e/pgproto/) | `0.5.0` | `0.5.0` | 新增 PG19 支持 |
| [`pgq`](/ext/e/pgq/) | `3.5.2` | `3.5.3` | PGDG 提供 PG15–19 包，为定义者权限函数设置 `search_path`。逐库更新 `pgq`，另行升级 `pgq_node` |
| [`pgq_node`](/ext/e/pgq_node/) | — | `3.5.1` | 仅 RPM。依赖同一 PG 大版本的 `pgq`。EL9/10 更新至 3.5.1，为定义者权限函数设置 `search_path`。EL8 RPM 和 PGDG DEB 保留 3.5 |
| [`pgqr`](/ext/e/pgqr/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pgrdf`](/ext/e/pgrdf/) | `0.6.40-1` | `0.6.41` | 重复导入时对三元组去重 |
| [`pgroonga`](/ext/e/pgroonga/) | `4.1.0` | RPM `4.1.1-2`<br>DEB `4.1.1` | 含 `pgroonga_database`。EL9/10 使用 Groonga 16.1.9，DEB 使用 16.1.8 和 Arrow 26，Debian 12 保留 16.0.5 和 Arrow 24 |
| [`pgs3`](/ext/e/pgs3/) | `0.1.1-1` | `0.1.2` | PG17–19 |
| [`pgsentinel`](/ext/e/pgsentinel/) | `1.5.2` | `1.5.2` | 新增 PG19 支持，由 PGDG 提供 |
| [`pgsmcrypto`](/ext/e/pgsmcrypto/) | `0.1.1-1` | `0.1.1-4` | 使用 pgrx 0.20.1 重建 |
| [`pgsodium`](/ext/e/pgsodium/) | `3.1.11` | `3.1.11` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pgsparql`](/ext/e/sparql/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`pgsphere`](/ext/e/pg_sphere/) | RPM `1.5.2`<br>DEB — | `1.5.2` | 新增 PG19 支持，DEB 补包包含 HEALPix |
| [`pgspider_ext`](/ext/e/pgspider_ext/) | `1.3.0` | `1.3.0` | 应用 PG19 兼容补丁 |
| [`pgsql_tweaks`](/ext/e/pgsql_tweaks/) | `1.1.0` | `1.1.0` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`pgsqlmock`](/ext/e/pgsqlmock/) | `1.0.1` | `1.0.1` | 新增 PG19 支持 |
| `pgtde-18` | `18.6` | `18.7-5` | Percona 18.7.1，`pg_tde` 2.2.2。拆分 `-core` 和 `-core-contrib`，EL8 为 18.6-3 |
| `pgtde-18-contrib` | `18.6` | `18.7-5` | 含 pgvector 1.0.0，修复 PostGIS 栅格问题（CVE-2026-144604、CVE-2026-144605）。EL8 为 18.6-3 |
| `pgtde-19` | — | `19.0-5` | Percona 19.0.1，`pg_tde` 2.3.0。拆分 `-core` 和 `-core-contrib` |
| `pgtde-19-contrib` | — | `19.0-5` | 含 PostGIS 3.7.0 和 pgvector 1.0.0，修复栅格问题（CVE-2026-144604、CVE-2026-144605） |
| [`pgtelemetry`](/ext/e/pgtelemetry/) | `1.7` | `1.7` | 新增 PG19 支持 |
| [`pgtt`](/ext/e/pgtt/) | `4.6` | `4.6` | 新增 PG19 支持，由 PGDG 提供 |
| [`pguint`](/ext/e/uint/) | `1.20260630` | `1.20260630` | 新增 PG19 支持 |
| [`pgunit`](/ext/e/unit/) | `7.10` | `7.10` | 新增 PG19 支持。PIG 1.14.1 目录中 `unit` 为 7.11 |
| [`pgvector`](/ext/e/vector/) | `0.8.7` | `1.0.0` | PGDG 提供 PG15–19 包。须逐库更新 `vector` 扩展。HNSW 默认启用迭代扫描，IVFFlat 默认探测 `sqrt(lists)` 个列表 |
| [`pgvectorscale`](/ext/e/vectorscale/) | `0.9.1` | `0.9.1` | 仅 RPM。停用 PG14，保留 PG15–18 |
| [`pgwasm`](/ext/e/pgwasm/) | `0.1.0-1` | `0.1.0-2` | 使用 pgrx 0.20.1 重建 |
| [`pgx_ulid`](/ext/e/pgx_ulid/) | `0.2.3-1` | `0.3.1` | PG15–19（EL8 最高 PG18），0.3.1 补齐从 0.2.3 和 0.3.0 升级的 SQL |
| [`pgxicor`](/ext/e/xicor/) | `0.1.1` | `0.1.1` | 应用 PG19 兼容补丁 |
| `pgzint` | `0.2.0` | `0.2.0` | 仅 DEB 配方，trixie/resolute PG15–18 |
| [`pldebugger`](/ext/e/pldbgapi/) | `1.10` | `1.11` | 补齐 PG19，PG15–18 由 PGDG 提供 |
| [`pljs`](/ext/e/pljs/) | `1.0.5` | `1.0.7` | 新增 PG19 支持，修复 QuickJS 的 Unicode 规范化。DEB 由 PGDG 提供，1.0.7 缺少从 1.0.6 升级的 SQL 脚本 |
| [`pllua`](/ext/e/pllua/) | `2.0.12` | `2.0.12-1` | 仅 RPM。EL9/10 新增 PG19 包，含 `plluau` 和两项 hstore 转换 |
| [`plpgsql_check`](/ext/e/plpgsql_check/) | `2.10.16` | `2.11.0` | PGDG 新增 PG19 支持。PIG 1.14.1 目录已列出包版本 2.12.1，SQL 版本为 2.12 |
| [`plpgsql_wrap`](/ext/e/plpgsql_wrap/) | `1.0` | `1.0` | 仅 DEB。新增 PG19 支持 |
| [`plphp`](/ext/e/plphp/) | `2.6` | `2.6` | 新增 PG19 支持，EL9/10 嵌入 PHP 8.1+，DEB 适配 tuplestore 接口 |
| [`plprofiler`](/ext/e/plprofiler/) | — | `4.2.5-1` | 仅 RPM。EL9/10 新增 PG19，含上游共享内存修复 |
| [`plproxy`](/ext/e/plproxy/) | `2.12.0` | `2.12.0` | 新增 PG19 支持，由 PGDG 提供 |
| [`plprql`](/ext/e/plprql/) | `18.0.2-1` | `18.0.2-2` | 使用 pgrx 0.20.1 重建 |
| [`plr`](/ext/e/plr/) | `8.4.8.10` | `8.4.8.11` | PGDG 新增 PG19 支持。PIG 1.14.1 目录版本为 8.4.8.12 |
| [`plruby`](/ext/e/plruby/) | `2.5.0` | `2.5.0` | PG15–18，暂缓支持 PG19 |
| [`plv8`](/ext/e/plv8/) | `3.2.5-1` | `3.2.5-2` | PG15–19，保留 V8 调试符号 |
| [`plx`](/ext/e/plx/) | `2.0.1` | `3.1.0` | PG15–19，新增 Lua、C# 方言 |
| [`plxslt`](/ext/e/plxslt/) | `0.20140221` | `0.20140221` | 仅 DEB。新增 PG19 支持 |
| [`pointcloud`](/ext/e/pointcloud/) | RPM `1.2.5`<br>DEB — | `1.2.5` | 适配 PG19，DEB 补包包含 `pointcloud_postgis` |
| `PolarDB` | `17.9.1.0` | — | 仅 RPM。EL8–10 下架旧包，PG17 使用 `polardb-17` |
| `polardb-17` | `17.11.1.0` | `17.12.1.0-2` | 基于 PostgreSQL 17.12，本批 RPM 更新 EL9/10 |
| [`postbis`](/ext/e/postbis/) | `1.0` | `1.0` | 新增 PG19 支持 |
| [`postcode`](/ext/e/postcode/) | — | `2.1.1` | PG15–19，英国邮编类型，支持索引和前缀查询 |
| [`postgis_tiger_geocoder`](/ext/e/postgis_tiger_geocoder/) | `2025.2` | `2025.2` | PG16–19 |
| `postgresql_anonymizer` | `1.3.2` | `1.3.2` | 仅 DEB。旧版 SQL 1.3.2，仅 PG15–18 |
| [`powa`](/ext/e/powa/) | `5.3.0` | `5.3.0` | 新增 PG19 支持，由 PGDG 提供 |
| [`preprepare`](/ext/e/pre_prepare/) | `0.9-2` | `0.10` | 仅 RPM。PG15–19，EL9/10。位码并入主包 |
| `proj96` | `9.6.2` | `9.6.2` | 仅 RPM。停用 EL8 配方目标 |
| [`provsql`](/ext/e/provsql/) | `1.13.1` | `1.14.1` | PG15–19（EL8 最高 PG18），依赖 uuid-ossp |
| [`psql_bm25s`](/ext/e/psql_bm25s/) | `0.4.14` | `0.4.14` | 应用 PG19 兼容补丁 |
| [`q3c`](/ext/e/q3c/) | `2.0.6` | `2.0.6` | 新增 PG19 支持，由 PGDG 提供 |
| [`qdgc`](/ext/e/qdgc/) | `0.1.0` | `0.1.0` | PG15–19，PGXN 纯 SQL 版 |
| [`quantile`](/ext/e/quantile/) | `1.1.8` | `1.1.8` | 新增 PG19 支持 |
| [`rdf_fdw`](/ext/e/rdf_fdw/) | `3.1.0` | `3.1.0` | 新增 PG19 支持 |
| [`rdkit`](/ext/e/rdkit/) | `202609.2` | `202609.3` | PG15–18，DEB 覆盖 Debian 13 和 Ubuntu 24.04/26.04。EL9/10 下架缺少依赖的 PG14 包 |
| [`re2`](/ext/e/re2/) | `0.4.1` | `0.4.1` | PG16–19 |
| `redis` | `7.2.17` | `7.2.17` | 服务端与开发包摘要变化 |
| [`redis_fdw`](/ext/e/redis_fdw/) | `2.0` | `3.0.0` | 软件包 3.0.0，SQL 版本为 2.1。EL8 从 2.0 快照升级 |
| [`repmgr`](/ext/e/repmgr/) | `5.5.1` | `5.5.1` | 适配 PG19 的 C11 编译。PIG 1.14.1 目录中的 RPM 为 5.5.2，DEB 为 5.5.1 |
| [`rum`](/ext/e/rum/) | RPM `1.3.15`<br>DEB — | `1.3.15` | 适配 PG19，DEB 补包并验证 `rum_validate` |
| [`safeupdate`](/ext/e/safeupdate/) | `1.7` | `1.7` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| `scws` | `1.2.3` | `1.2.3` | 仅 RPM。改用 PGSTY 标识 |
| [`sequential_uuids`](/ext/e/sequential_uuids/) | `1.0.3` | `1.0.3` | 新增 PG19 支持 |
| [`session_variable`](/ext/e/session_variable/) | `3.6` | `3.6` | 新增 PG19 支持 |
| [`shacrypt`](/ext/e/shacrypt/) | `1.1` | `1.1` | 新增 PG19 支持 |
| [`smlar`](/ext/e/smlar/) | RPM `1.0-2`<br>DEB `1.0` | RPM `1.0-3`<br>DEB `1.0` | 新增 PG19 支持，RPM 将位码并入主包 |
| [`snowflake`](/ext/e/snowflake/) | `2.6.0` | `2.6.1` | 随 pgEdge 15–18 提供 |
| `spat` | `0.1.0a4` | `0.1.0-a5PGSTY` | 仅 PG17，SQL 0.1.0a5，排序低于 a4 |
| [`spock`](/ext/e/spock/) | `5.0.13` | `5.0.15` | 随 pgEdge 15–18 提供，PG18 有 DEB 转接包。新增的 pgEdge 19 也包含 5.0.15 |
| [`sqlite_fdw`](/ext/e/sqlite_fdw/) | `2.5.0` | `2.5.0` | 应用 PG19 兼容补丁 |
| [`sslutils`](/ext/e/sslutils/) | `1.4.1` | `1.4.2` | PG15–19，修复 SQL 与权限 |
| [`stannum`](/ext/e/stannum/) | `0.1.0-1` | `0.1.0-2` | PG17–18，pgrx 0.20.1 |
| [`storage_engine`](/ext/e/storage_engine/) | `2.4.0` | `2.4.0` | 新增 PG19 支持 |
| [`supautils`](/ext/e/supautils/) | `4.0.0` | `4.0.1` | 新增 PG19 支持 |
| [`system_stats`](/ext/e/system_stats/) | `4.1` | `4.1` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`table_log`](/ext/e/table_log/) | `0.6.4` | `0.6.4` | 仅 RPM。新增 PG19 支持 |
| [`table_version`](/ext/e/table_version/) | `1.11.1` | `1.11.1` | 新增 PG19 支持，RPM 为 noarch 脚本包 |
| [`temporal_tables`](/ext/e/temporal_tables/) | `1.2.2` | `1.2.2` | 适配 PG19 的哈希表分配器 |
| [`textsearch_intl`](/ext/e/textsearch_intl/) | `1.0.1` | `1.0.1` | 新增 PG19 支持 |
| [`timescaledb`](/ext/e/timescaledb/) | PG16–18 `2.31.0`<br>PG15 `2.28.3` | PG16–19 `2.32.3`<br>PG15 `2.28.5` | 2.28.5 修复 PG15.20 任务调度。EL8 的 PG16–18 保留 2.32.2，PG15 保留 2.28.3 |
| [`timescaledb_toolkit`](/ext/e/timescaledb_toolkit/) | `1.27.0` | `1.30.0` | PG16–19 支持从 1.29.0 原位升级。PG15 保留 1.27.0 |
| [`timestamp9`](/ext/e/timestamp9/) | `1.4.0` | `1.4.0` | 新增 PG19 支持，由 PGDG 提供 |
| [`toastinfo`](/ext/e/toastinfo/) | `1.7` | `1.7` | 仅 RPM。新增 PG19 支持 |
| [`topn`](/ext/e/topn/) | `2.7.1` | `2.7.1` | 新增 PG19 支持，RPM 由 PGDG 提供 |
| [`ulak`](/ext/e/ulak/) | `0.2.0` | `0.3.0` | 适配 PG19 的 numeric 接口，EL8 回退到 curl 调用 |
| [`url_encode`](/ext/e/url_encode/) | `1.2.5` | `1.2.5` | 新增 PG19 支持 |
| `valkey` | `9.1.3` | `9.2.2` | 可与 Redis 7.2 共存。9.2.2 更新 EL9 和 Ubuntu 24.04 的 ARM64 服务包及双架构开发包 |
| [`vasco`](/ext/e/vasco/) | `0.1.0` | `0.1.0` | 适配 PG19 的元组头文件 |
| [`vchord`](/ext/e/vchord/) | `1.3.0` | `1.5.0` | 从 1.3.0 升级须先经过 1.4.0。EL8 保留 1.3.0 |
| [`vchord_bm25`](/ext/e/vchord_bm25/) | `1.1.0` | `1.3.0` | 保留格式 4 索引 |
| [`vgram`](/ext/e/vgram/) | `1.0` | `1.0` | 应用 PG19 兼容补丁 |
| [`wal2mongo`](/ext/e/wal2mongo/) | `1.0.7` | `1.0.7` | 应用 PG19 兼容补丁 |
| [`wrappers`](/ext/e/wrappers/) | `0.6.4-1` | `0.6.4-2` | PG15–19，使用 pgrx 0.20.1 重建，修复 x86_64 的 CityHash |
| [`zhparser`](/ext/e/zhparser/) | `2.3` | `2.3` | 适配 PG19 的系统缓存头文件 |
{.full-width .wide .expand}

[**返回 v4.7.0**](#v470) · [**扩展升级注意事项**](#v470-extension-upgrade) · [**RPM 变更日志**](/docs/repo/pgsql/rpm/) · [**DEB 变更日志**](/docs/repo/pgsql/deb/)

**INFRA 软件包更新**
{#v470-infra-packages}

[**INFRA 日志**](https://doc.pgext.cloud/zh/release/infra/) 在 2026 年 12 月 1 日、9 日、11 日和 16 日共记录 185 条变更。连续升级按包名合并后共 **102 项**，其中 **26 项新增**。旧版本取本期首次变更前的版本，新版本取日志中的最终目标版本。点击包名可查看上游发布记录。

- **公开仓库。** 核对 [**12 月 16 日的软件清单**](/docs/repo/infra/list/) 时，34 个目标版本中有 31 个已在中外镜像的双架构 APT 和 YUM 仓库公开。PIG、PGEXT 和 etcd 的备注列出了当时的公开源版本。
- **离线包。** 14 份 PG18 离线包使用制包时的 PIG 1.14.0、PG Exporter 1.8.0 和 lego 5.10.3。联网安装以所选仓库的实际索引为准。

| 软件包 | 旧版本 | 新版本 | 备注 |
|:---|:---:|:---:|:---|
| [`agentsview`](https://github.com/kenn-io/agentsview/releases/tag/v0.52.0) | `0.47.0` | `0.52.0` |  |
| [`alertmanager`](https://github.com/prometheus/alertmanager/releases/tag/v0.35.1) | `0.35.0` | `0.35.1` |  |
| [`barn`](https://github.com/pgsty/barn/releases/tag/v1.7.0) | `1.2.0` | `1.7.0` | 先升级 Barn 再刷新镜像目录。`barn ps` 可跨工作目录列出虚拟机，恢复快照会覆盖虚拟机磁盘 |
| [`bifrost-http`](https://github.com/maximhq/bifrost/releases/tag/transports/v2.9.1) | — | `2.9.1` | 大模型 API 网关。Relay 请求使用全局请求头过滤规则 |
| [`blackbox-exporter`](https://github.com/prometheus/blackbox_exporter/releases/tag/v0.30.0) | `0.29.1` | `0.30.0` | 新增 TLS 密钥交换指标 |
| [`cargo-pgrx-0194`](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.19.4) | — | `0.19.4` | PG13–19，修复 CVE-2026-6460 需重编扩展 |
| [`cargo-pgrx-0195`](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.19.5) | — | `0.19.5` | PG13–19，Rust 1.96+ |
| [`cargo-pgrx-0200`](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.20.0) | — | `0.20.0` | PG15–19，修复 CVE-2026-6460 需重编扩展 |
| [`cargo-pgrx-0201`](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.20.1) | — | `0.20.1` | PG15–19，Rust 1.99.1+ |
| [`claude-code`](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) | `2.1.322` | `2.1.348` | VIBE 默认改用此包，替换旧 `claude` 包 |
| [`cli-proxy-api`](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.27) | — | `8.1.27` | AI 编码工具 API 代理。请在 2027-01-01 前迁至 `/v8/management` |
| [`cloudflared`](https://github.com/cloudflare/cloudflared/releases/tag/2026.12.0) | `2026.10.7` | `2026.12.0` |  |
| [`code`](https://code.visualstudio.com/updates/v1_151) | `1.146.0` | `1.151.0` | ARM64 的套接字过滤依赖 `apply-seccomp` |
| [`code-server`](https://github.com/coder/code-server/releases/tag/v4.150.0) | `4.145.2` | `4.150.0` | 支持设置 Cookie 有效期和 `--app-icon`，ARM64 的套接字过滤依赖 `apply-seccomp` |
| [`codex`](https://github.com/openai/codex/releases/tag/rust-v0.178.0) | `0.167.2` | `0.178.0` | 恢复 Linux musl 版对基线 x86-64 指令集的兼容性 |
| [`crush`](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) | `0.100.0` | `1.0.0` |  |
| [`dblab`](https://github.com/danvergara/dblab/releases/tag/v0.55.3) | `0.55.2` | `0.55.3` |  |
| [`doggo`](https://github.com/mr-karan/doggo/releases/tag/v1.5.0) | — | `1.5.0` | DNS 查询工具 |
| [`duckdb`](https://github.com/duckdb/duckdb/releases/tag/v2.0.1) | `2.0.0` | `2.0.1` |  |
| [`etcd`](https://github.com/etcd-io/etcd/releases/tag/v3.7.5) | `3.7.3` | `3.7.5` | 公开源为 `3.7.4`。修复 RBAC 授权问题 |
| [`garage`](https://git.deuxfleurs.fr/Deuxfleurs/garage/releases/tag/v2.6.0) | `2.5.0` | `2.6.0` |  |
| [`gh`](https://github.com/cli/cli/releases/tag/v2.107.0) | — | `2.107.0` | GitHub CLI |
| [`golang`](https://go.dev/doc/devel/release#go1.27.5) | `1.27.4` | `1.27.5` | 修复 JSON、MIME 和 HTTP 标准库安全问题 |
| [`grafana`](https://grafana.com/api/grafana/versions/13.4.0) | `13.3.1` | `13.4.0` | OSS 版，DEB 移除 systemd 依赖 |
| [`grafana-gcx`](https://github.com/grafana/gcx/releases/tag/v1.11.0) | — | `1.11.0` | Grafana CLI，在 Debian 上与 `gcx` 冲突。OAuth 需直连 k6 API |
| [`grafana-infinity-ds`](https://github.com/grafana/grafana-infinity-datasource/releases/tag/v4.1.9) | `4.1.6` | `4.1.9` | 重定向时逐跳检查允许的主机和基础 URL |
| [`grafana-plugins`](https://grafana.com/api/plugins/marcusolsson-json-datasource) | `13.3.0` | `13.3.2` | 架构无关包，含 JSON 数据源 1.4.6 |
| [`grafana-victorialogs-ds`](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.36.1) | `0.34.0` | `0.36.1` | 要求 VictoriaLogs 1.54.0+，错误信息不再暴露服务地址 |
| [`grafana-victoriametrics-ds`](https://github.com/VictoriaMetrics/victoriametrics-datasource/releases/tag/v1.0.3) | `1.0.1` | `1.0.3` |  |
| [`headscale`](https://github.com/juanfont/headscale/releases/tag/v0.29.8) | `0.29.7` | `0.29.8` | Tailscale 客户端 ≥ 1.80.0 |
| [`herdr`](https://github.com/herdrdev/herdr/releases/tag/v0.9.5) | — | `0.9.5` | 终端复用器 |
| [`hugo`](https://github.com/gohugoio/hugo/releases/tag/v0.172.3) | `0.169.0` | `0.172.3` | Extended 版，新增内置客户端搜索，修复共享资源链接 |
| [`ivorysql`](https://github.com/IvorySQL/IvorySQL/releases/tag/IvorySQL_6.0) | `5.6` | `6.0` | 基于 PG19.0，包名改为 `ivorysql-6`（DEB）和 `ivorysql6`（RPM） |
| [`k3s`](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1) | `1.37.2+k3s1` | `1.37.3+k3s1` |  |
| [`k3s-images`](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1) | `1.37.2+k3s1` | `1.37.3+k3s1` | 与同版 K3s 配套使用 |
| [`kafka-exporter`](https://github.com/danielqsj/kafka_exporter/releases/tag/v1.12.0) | `1.11.0` | `1.12.0` |  |
| [`kes`](https://github.com/pgsty/kes/releases/tag/RELEASE.2026-12-16T00-00-00Z) | `20261026000000.0.0` | `20261216000000.0.0` | 待所有节点升级且回滚期结束后再轮换 Transit 密钥 |
| [`lego`](https://github.com/go-acme/lego/releases/tag/v5.10.3) | — | `5.10.3` | 新增 ACME 客户端。由 [lego v4 升级](https://go-acme.github.io/lego/migration/cli/) 时先执行 `lego migrate`，续期改用 `lego run` |
| [`logcli`](https://github.com/grafana/loki/releases/tag/v3.7.11) | `3.7.9` | `3.7.11` |  |
| [`loki`](https://github.com/grafana/loki/releases/tag/v3.7.11) | `3.7.9` | `3.7.11` |  |
| [`loki-canary`](https://github.com/grafana/loki/releases/tag/v3.7.11) | `3.7.9` | `3.7.11` |  |
| [`maddy`](https://github.com/foxcpp/maddy/releases/tag/v0.9.8) | `0.9.7` | `0.9.8` |  |
| [`magpie-cli`](https://github.com/yetone/magpie-releases/releases/tag/v0.1.6157) | — | `0.1.6157` | 模型服务商管理 CLI |
| [`mcli`](https://github.com/pgsty/mc/releases/tag/RELEASE.2026-12-16T00-00-00Z) | `20261112000000.0.0` | `20261216000000.0.0` | 镜像删除前先双向预演 |
| [`mcp-grafana`](https://github.com/grafana/mcp-grafana/releases/tag/v2.7.0) | — | `2.7.0` | Grafana MCP 服务 |
| [`mcp-toolbox`](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.20.0) | `1.16.0` | `1.20.0` | 要求 glibc 2.28+ |
| [`mongodb-exporter`](https://github.com/percona/mongodb_exporter/releases/tag/v0.55.0) | `0.54.0` | `0.55.0` |  |
| [`mtail`](https://github.com/jaqx0r/mtail/releases/tag/v3.5.1) | `3.4.20` | `3.5.1` | 新增 `ipmatch()` 函数 |
| [`nexttrace`](https://github.com/nxtrace/nexttrace-debs/releases/tag/v1.7.7) | — | `1.7.7` | 网络路径探测 |
| [`nginx-exporter`](https://github.com/nginx/nginx-prometheus-exporter/releases/tag/v1.5.4) | `1.5.3` | `1.5.4` |  |
| [`node-exporter`](https://github.com/prometheus/node_exporter/releases/tag/v1.13.1) | `1.12.1` | `1.13.1` |  |
| [`nodejs`](https://nodejs.org/dist/v26.15.0/) | `26.13.1` | `26.15.0` | Lithium LTS，RPM 保留 Epoch 2 |
| [`npgsqlrest`](https://github.com/NpgsqlRest/NpgsqlRest/releases/tag/v4.2.0) | `3.21.0` | `4.2.0` | 登录和授权机制有变化，amd64 要求 x86-64-v2 |
| [`obi`](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v1.0.1) | — | `1.0.1` | OpenTelemetry eBPF 探针 |
| [`openbao`](https://github.com/openbao/openbao/releases/tag/v2.7.3) | `2.7.2` | `2.7.3` |  |
| [`opencode`](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) | `1.19.5-2PGSTY` | `2.5.1` | 健康检查改用带认证的 `GET /api/info` |
| [`opentofu`](https://github.com/opentofu/opentofu/releases/tag/v1.13.11) | `1.13.9` | `1.13.11` | 包名 `tofu`，修复 GO-2026-6859 |
| [`orca-ide`](https://github.com/stablyai/orca/releases/tag/v1.4.311) | — | `1.4.311` | Linux 桌面工具，支持多仓库 |
| [`packslip`](https://github.com/jdx/packslip/releases/tag/v1.12.1) | — | `1.12.1` | 软件包验签与安装 |
| [`pg-exporter`](https://github.com/pgsty/pg_exporter/releases/tag/v1.8.0) | `1.6.1` | `1.8.0` | 修复并发采集同一目标时的 503 错误，支持两段式 PgBouncer 版本号。升级时合并新版采集器 YAML |
| [`pg-hardstorage`](https://github.com/cybertec-postgresql/pg_hardstorage/releases/tag/v1.7.2) | `1.7.0` | `1.7.2` | 支持按库恢复。修复备份进程被强制终止后阻塞后续备份的问题 |
| [`pgbot`](https://github.com/pgrundev/pgbot/releases/tag/v0.11.1) | `0.9.0` | `0.11.1` |  |
| [`pgext`](https://github.com/pgsty/pgext/releases/tag/v1.11.2) | `1.7.1` | `1.11.2` | 公开源为 `1.11.1`。独立目录先备份，1.9.0 用户先迁移四个 ID。执行 [`pgext schema`](https://github.com/pgsty/pgext/releases/tag/v1.11.0#upgrade-the-standalone-catalog) 并重建矩阵，`pg_pinecone` 的 ID 调整为 1995 |
| [`pgfathom`](https://github.com/lvcas-dotcom/pgfathom/releases/tag/v0.2.0) | — | `0.2.0` | 检测 PostgreSQL 隐式外键 |
| [`pgschema`](https://github.com/pgplex/pgschema/releases/tag/v2.0.1) | `1.14.1` | `2.0.1` | 将忽略规则从 `.pgschemaignore` 迁移到 `pgschema.toml` |
| [`pgstream`](https://github.com/xataio/pgstream/releases/tag/v1.7.0) | `1.6.0` | `1.7.0` |  |
| [`pgvector-filterbench`](https://github.com/lame13/pgvector-filterbench/releases/tag/v0.1.2) | — | `0.1.2` | pgvector 过滤查询基准测试 |
| [`pi-coding-agent`](https://github.com/earendil-works/pi/releases/tag/v1.10.0) | `1.5.2` | `1.10.0` | 延迟注册工具改用 `pi.registerPendingNamespace()` |
| [`pig`](https://github.com/pgsty/pig/releases/tag/v1.14.1) | `1.11.0` | `1.14.1` | 公开源为 `1.14.0`。支持 PG19 与 Mimus 19，内嵌 637 项扩展目录。`pig do` 移除操作需确认，`--xid` 只接受无前导零的十进制数 |
| [`postgrest`](https://github.com/PostgREST/postgrest/releases/tag/v16.8) | `16.5` | `16.8` |  |
| [`prometheus`](https://github.com/prometheus/prometheus/releases/tag/v3.17.0) | `3.16.0` | `3.17.0` | 实验性 PromQL 调用 `info(v, {})` 改用 `info(v)` |
| [`rclone`](https://github.com/rclone/rclone/releases/tag/v1.76.1) | `1.76.0` | `1.76.1` |  |
| [`redis-exporter`](https://github.com/oliver006/redis_exporter/releases/tag/v1.100.0) | `1.97.0` | `1.100.0` | 修复无效 URL 导致的集群发现崩溃 |
| [`restic`](https://github.com/restic/restic/releases/tag/v0.20.0) | `0.19.1` | `0.20.0` |  |
| [`rust-toolchain`](https://static.rust-lang.org/dist/2026-11-27/channel-rust-stable.toml) | `1.99.1` | `1.100.1` | glibc ≥ 2.17 |
| [`rustfs`](https://github.com/rustfs/rustfs/releases/tag/1.0.7) | `1.0.5` | `1.0.7` |  |
| [`sabiql`](https://github.com/riii111/sabiql/releases/tag/v3.4.0) | `3.0.3` | `3.4.0` | glibc ≥ 2.39 |
| [`sccache`](https://github.com/mozilla/sccache/releases/tag/v0.21.0) | — | `0.21.0` | 编译缓存 |
| [`sealos`](https://github.com/labring/sealos/releases/tag/v5.0.1) | `5.1.1` | `5.0.1-2PGSTY` | 锁定 Apache-2.0 版，须手动降级 |
| [`seaweedfs`](https://github.com/seaweedfs/seaweedfs/releases/tag/4.58) | `4.53` | `4.58` |  |
| [`silo`](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-12-16T00-00-00Z) | `20261112000000.0.0` | `20261216000000.0.0` | 升级前暂停写入，所有节点统一重启 |
| [`silo-console`](https://github.com/pgsty/silo-console/releases/tag/v2.8.5) | `2.7.2` | `2.8.5` | 独立 S3 管理控制台 |
| [`sow`](https://github.com/pgsty/sow/releases/tag/v0.10.0) | `0.7.1` | `0.10.0` | 升级前用 0.7.1 完成中断的 GC，等待写入结束。严格校验使用 `--strict`，`--trim` 会原地删除可选包 |
| [`sql-studio`](https://github.com/frectonz/sql-studio/releases/tag/0.1.54) | `0.1.53` | `0.1.54` |  |
| [`sqlcmd`](https://github.com/microsoft/go-sqlcmd/releases/tag/v1.11.0) | `1.10.0` | `1.11.0` |  |
| [`squawk`](https://github.com/sbdchd/squawk/releases/tag/v2.75.0) | — | `2.75.0` | PostgreSQL 迁移 SQL 检查 |
| [`stalwart`](https://github.com/stalwartlabs/stalwart/releases/tag/v1.2.3) | `1.1.0` | `1.2.1` | 1.2.2 和 1.2.3 暂缓入库，等待确认 SELv2 分发授权 |
| [`sub2api`](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.29) | — | `0.2.29` | 多用户模型网关，升级后复核中转计费设置 |
| [`syft`](https://github.com/anchore/syft/releases/tag/v1.57.2) | — | `1.57.2` | 生成软件物料清单（SBOM） |
| [`t3code`](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16) | — | `0.1.16` | 要求 glibc 2.34+，可选组件要求 2.39+ |
| [`tailcat`](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | `0.7.0` | `0.8.0` |  |
| [`tigerbeetle`](https://github.com/tigerbeetle/tigerbeetle/releases/tag/0.18.1) | `0.17.9` | `0.18.1` | 先升级副本，再升级客户端。副本最低版本为 0.17.7，客户端最低版本为 0.16.4 |
| [`timescaledb-tools`](https://github.com/timescale/timescaledb-parallel-copy/releases/tag/v0.14.1) | `0.19.1-1PGSTY` | `0.19.1-3PGSTY` | `parallel-copy` 从 0.13.2 升至 0.14.1 |
| [`uv`](https://github.com/astral-sh/uv/releases/tag/0.13.15) | `0.13.7` | `0.13.15` |  |
| [`vector`](https://github.com/vectordotdev/vector/releases/tag/v0.64.0) | `0.61.0` | `0.64.0` | MongoDB 源要求 4.4+。升级前核对 VRL、Kubernetes CA 和 [指标变更](https://vector.dev/releases/0.64.0/#upgrade-guide) |
| [`victoria-logs`](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | `1.53.0` | `1.56.0` | 慢查询日志中 `executionDuration` 改名为 `duration`，移除 `waitDuration` |
| [`victoria-metrics`](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.158.0) | `1.156.0` | `1.158.0` | 含 `victoria-metrics-cluster` 和 `vmutils`。写操作须用 POST，`vmctl vm-native` 需指定 `--vm-native-filter-time-end` |
| [`vip-manager`](https://github.com/cybertec-postgresql/vip-manager/releases/tag/v5.1.0) | `5.0.0` | `5.1.0` | etcd 不可用时释放 VIP |
| [`vlagent`](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | `1.53.0` | `1.56.0` |  |
| [`vlogscli`](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | `1.53.0` | `1.56.0` |  |
| [`waggle`](https://github.com/danielloader/waggle/releases/tag/v0.22.1) | — | `0.22.1` | 本地 OTLP 查看器 |
| [`wg`](https://git.zx2c4.com/wireguard-tools/tag/?h=v1.0.20260223) | — | `1.0.20260223-1PGSTY` | WireGuard 用户态工具，与 `wireguard-tools` 冲突 |
{.full-width .wide .expand}

[**返回 v4.7.0**](#v470) · [**PGSQL 软件包更新**](#v470-pgsql-packages) · [**INFRA 变更日志**](/docs/repo/infra/log/) · [**PIG 发布记录**](https://pig.pgsty.com/zh/release/)

------

## v4.6.0

[**发布博客**](/blog/pigsty/v4.6/) · [中文](#v460-zh) · [English](#v460-en) · [软件包更新 / Packages](#v460-packages) · [离线包与验证 / Offline](#v460-offline)

### 中文 {#v460-zh}

Pigsty **v4.6.0** 发布于 **2026-11-13**，是一个涵盖新密钥管理模块、MySQL 8.4 模块重构、PostgreSQL 18.7 与内核变体升级、625 个已打包扩展以及基础设施与供应链更新的功能版本。
标签间源码差异见 [`v4.5.0...v4.6.0`](https://github.com/pgsty/pigsty/compare/v4.5.0...v4.6.0)（139 个提交、441 个文件变更），发布资产见 [GitHub Release v4.6.0](https://github.com/pgsty/pigsty/releases/tag/v4.6.0)。

**亮点特性**

- **VAULT 密钥管理模块**：新增基于 OpenBao 2.7.2（MPL-2.0）的 [VAULT 模块](/docs/vault/)，提供内置 Raft 高可用、自动解封、TLS 1.3、VIP/HAProxy 入口、每日快照、监控告警与防误删护栏。
- **MySQL 8.4 模块重构**：全面收敛 [MYSQL 模块](/docs/mysql/) 为 16 项公开参数，统一 `/data/mysql` 目录模型，支持全集群停机自愈（`rebootClusterFromCompleteOutage`）与 Clone 重建，并扩展至 70 条记录规则与 8 条告警规则。
- **PostgreSQL 18.7 与内核变体升级**：默认生产版本升级至 **PostgreSQL 18.7**，同步更新 IvorySQL 5.6、Babelfish 6.2.0 / 5.7.0、Percona `pg_tde` 18.6.1、OrioleDB 1.10.3、AgensGraph 2.18.6.1、pgEdge `3PGSTY`（Spock 5.0.13）、PolarDB 17.11.1.0、Cloudberry 2.2.0 与 DocumentDB 1.0。
- **625 个已打包扩展**：内置扩展目录较 v4.5.0（575 项）新增 52 项、移除 2 项，净增 50 项至 **625** 个已打包扩展、**457** 个非 contrib 独立包族；大批 Rust 扩展升级至 `pgrx 0.19.3`。
- **可观测性与核心工具链升级**：`pig` 升级至 **v1.11.0**，`pg_exporter` 升级至 **v1.6.1**，`sow` 升级至 **v0.7.1**，Silo 升级至 `20261112`（配套 `silo-console 2.7.2`）；Grafana 仪表盘增至 **68** 套，静态记录规则增至 **775** 条（含动态模板共 790 条），告警规则 **79** 条。
- **模板归位与自动化增强**：10 套内核分支模板统一迁入 `conf/fork/*`（含 `conf/mysql.yml` 重命名为 `conf/fork/halo.yml`），新增 `app/silo` 与 `app/discourse` 至 **53** 套独立配置模板；`terraform/` 默认切换至 OpenTofu（`tofu`），离线包默认路径收敛至 `/var/tmp/pkg.tgz`，`docker` 与 `nginx` 拆分为独立上游仓库模块。

- **14 份离线包完成实机验证**：EL9/10、Debian 12/13、Ubuntu 22/24/26 的 x86_64 与 ARM64 包均小于 **2 GiB**；在全新 VM 中隔离外网，独立完成 `bootstrap → configure -c rich → deploy`，**14/14 通过**。

**新模块与数据服务演进**

- **[VAULT 模块](/docs/vault/)（Beta）**：在固定 `vault` 分组上部署 OpenBao 2.7.2，采用“拓扑即模式”（单成员实验、三成员生产 Raft 高可用），不依赖 ETCD 或外部数据库。公开 [8 项参数](/docs/vault/param/)（5 项部署 + 3 项移除），默认开启 `vault_safeguard: true`。使用管理节点生成的 static seal 密钥自动解封，信任根统一收纳于 `files/pki/vault/`；默认启用 `secret/`（KV v2）、`transit/` 与 `approle`，通过 Pigsty CA 签发 TLS 1.3 证书并复用 L2 VIP + HAProxy 暴露 `https://vault.pigsty:8200`；每日通过带 `flock` 互斥锁的 `/usr/local/bin/vault-backup` 从主节点拉取 Raft 快照并保留 7 份，初始化后与整集群移除前自动回收快照至管理节点；配套 14 条记录规则、6 条告警规则与 `Vault Overview` 面板。
- **[MYSQL 模块](/docs/mysql/) 重构**：公开参数由旧版收敛为 [16 项](/docs/mysql/param/)（13 项部署 + 3 项移除），移除并显式拦截旧 `mysql_backup_repo` 等废弃变量；`configure -g` 会自动随机化 `mysql_root_password`、`mysql_monitor_password` 与 `mysql_cluster_password`。数据目录统一为 `/data/mysql`，物理备份目录默认 `/data/backups/mysql`（保留 3 份），内存基线按节点规格及是否混部 PostgreSQL 自动推导，`server_id` 按节点 IPv4 自动推导。编排层新增全集群停机自愈（`dba.rebootClusterFromCompleteOutage()`）与基于 InnoDB Clone + `cluster.rescan()` 的副本重建；`mysql_safeguard` 默认设为 `true`；监控规则升级适配 `mysqld-exporter 0.21.0`，扩充为 70 条记录规则与 8 条告警规则（新增 `MySQLBackupStale` 备份陈旧告警）。
- **[KAFKA 模块](/docs/kafka/) 增强**：新增 [`kafka_jmx_exporter_enabled`](/docs/kafka/param/#kafka_jmx_exporter_enabled)（默认 `true`），允许按需关闭内嵌 JMX Java Agent 及其抓取目标，协议级 `kafka-exporter` 保持独立运行；`kafka-rm.yml` 在停服前先将动态 KRaft Controller 投票节点从仲裁组安全退役，并完整清理 Exporter 服务单元、环境文件与抓取目标。Apache Kafka 升级至 `4.4.0`。
- **[JUICE](/docs/juice/) 与 [VIBE](/docs/vibe/) 加固**：JuiceFS systemd 单元在重启与 `ExecStartPost` 阶段通过 `Result=success` 和 `findmnt` 严格校验挂载点就绪；VIBE 模块将 Claude Code（切换官方签名包 `claude-code 2.1.322`，保留旧 `claude` 包）与 OpenAI Codex（`codex 0.167.2`）改为从 Infra 仓库直接安装原生系统包，JupyterLab 改用 `/data/jupyter/.venv` 下的 `uv venv` 隔离环境，Node.js 升级至 `26.13.1` LTS。

**PostgreSQL 内核、编排与扩展生态**

- **PostgreSQL 18.7 与内核分支**：默认版本更新为 PostgreSQL **18.7**；内核模板统一归入 `conf/fork/<name>.yml`（使用 `./configure -c fork/<name>`），原 `conf/mysql.yml`（OpenHaloDB MySQL 兼容内核）重命名为 `conf/fork/halo.yml`，消除与原生 MySQL 模板 `demo/mysql` 的命名歧义；`./configure -v` 版本覆盖自动排除固定大版本的 `fork/mssql` 与 `fork/polar`。同时补齐各分支内核的 `pgbackrest` 备份兼容处理。
- **PGSQL 角色与高可用细节**：新增第 125 项参数 [`pg_pitr`](/docs/pgsql/param/#pg_pitr)，用于声明式渲染 `/pg/bin/pg-pitr` 恢复脚本配置；PostgreSQL 服务端 TLS 证书自动将 `pg_vip_address` 纳入 SAN；`crit.yml` 模板在单主首次引导阶段先使用 `synchronous_commit: local`，待集群就绪后再切换同步提交仲裁，避免单节点初始化死锁；HAProxy 健康检查将 `pg_rto` 安全转换为合法时长。
- **625 个已打包扩展**：基于 [`pig` v1.11.0](https://pig.pgsty.com/zh/release/pig-1.11.0/) 目录快照与 v4.5.0（`pig` v1.7.0，575 项）对比，本版本新增 **52** 项、移除 **2** 项，净增 **50** 项至 **625** 项（含 **457** 个非 contrib 独立包族，在线总目录收录 **2740** 项）：
  - **新增 49 个主扩展与工具包**：`acdat`、`addressing_dictionary`、`codesystem`、`colnames`、`edtf_postgres`、`encsearch`、`hdr_histogram`、`is_jsonb_valid`、`istore`、`jev`、`kafgres`、`libx509pq`、`macavity`、`oai_fdw`、`opencc`、`pg_agent_gate`、`pg_circuit`、`pg_grammar_guard`、`pg_icu_parser`、`pg_improv`、`pg_integrity_checksums`、`pg_json_diff`、`pg_kv`、`pg_lease`、`pg_lexo`、`pg_lion`、`pg_living_assertions`、`pg_money`、`pg_nanotime`、`pg_relation_sql`、`pg_rusage`、`pg_stat_tcpinfo`、`pg_statecharts`、`pg_statkit`、`pg_statvfs`、`pg_synonym`、`pg_table_range`、`pg_tre`、`pg_try_cast`、`pg_vectorsearch`、`pg_warren`、`pgexporter_ext`、`pgs3`、`pgtelemetry`、`plphp`、`stannum`、`textsearch_intl`、`tin`、`vgram`。
  - **随主包新增 3 个子扩展**：`pg_lion_citext`、`pg_lion_vector`、`pg_statecharts_dev`。
  - **移除 2 个子扩展**：`documentdb_distributed`（上游 DocumentDB 1.0 移除）与 `pgcontext_pgvector`。
  - **关键扩展升级**：`documentdb 1.0`、`citus 14.3.0`、`timescaledb 2.31.0`、`postgis 3.7.0`、`pg_duckdb 1.2.0` + `duckdb_fdw 2.0.2` + `pg_mooncake 0.3.0`（适配 DuckDB 2.0.0）、`pg_search 0.26.6`、`pg_lake 3.6.0`、`vchord 1.3.0` + `vchord_bm25 1.1.0` + `pg_tokenizer 1.1.0`（原生 `tsvector`）、`pgroonga 4.1.0`（Groonga 16.1.5）、`mobilitydb 1.3.1`、`pg_trickle 0.108.3`、`pg_turbovec 2.15.0`、`pg_fts 1.16.0`、`anon 3.3.2`、`credcheck 6.0`、`rdf_fdw 3.1.0`、`pg_task 3.0.0`、`rdkit 202609.2` 等。

**基础设施、应用与发布工程**

- **INFRA、证书与仓库拆分**：Docker 上游源从 `infra` 拆分为独立 `docker` 仓库模块，EL 与 Debian/Ubuntu 的 Nginx 官方源统一拆分为独立 `nginx` 仓库模块（`docker-ce 29.9.2`、`nginx 1.31.8`）；INFRA 新增生产 Nginx 门户模板与缓存目录参数；Certbot 续期钩子 `/etc/nginx/certbot-deploy-hook` 自动调用 `/etc/nginx/link-cert` 更新软链接后再校验重载 Nginx；远程监控 [`pg_exporters`](/docs/pgsql/param/#pg_exporters) 渲染配置属主收紧为 `prometheus`、权限 `0600`。
- **Docker 应用模板**：`app.yml` 在生成 `.env` 时自动将字面量 `$` 转义为 `$$`，避免 Docker Compose 变量误展开并保持 `0600` 权限；新增 [`silo`](/docs/app/silo/)（替代独立 MinIO Compose 模板）与 [`discourse`](/docs/app/discourse/)（固定镜像摘要 SHA），同步更新 Supabase `0.8.2`、Dify `1.17.1`、InsForge `2.3.3`、JumpServer `5.0.0`、Registry `3.1.2` 等 [应用目录](/docs/app/) 模板。
- **OpenTofu、离线安装与 Docker**：`terraform/` 的 Makefile 与辅助脚本默认使用 OpenTofu（`tofu`），可通过 `IAC_CLI=terraform` 切换回 Terraform，详见 [OpenTofu 指南](/docs/deploy/terraform/)；云镜像与 Vagrant Box 基线刷新（含 Debian 13.7 等）。远端缓存归档与 `bootstrap` 默认离线包路径改为 `/var/tmp/pkg.tgz`（缺失时兼容回退 `/tmp/pkg.tgz`），解包失败或缺少 `repo_complete` 标记时自动清理残留并中止，详见 [离线安装](/docs/setup/offline/)。[Docker 环境](/docs/setup/docker/) 改为通过 `make source` 打包本地归档构建，基于 Debian 13.7 并固定安装 `pig=1.11.0-*`。

- **离线仓库依赖求解修复**：APT/DNF 对完整目标包集合统一求解，使用空安装状态，关闭 APT 推荐/建议包和 DNF 弱依赖；`hdfs_fdw` 与 OneSparse（别名 `one_sparse`）从默认分组隐藏，避免引入 Java 与 GraphBLAS/LAGraph。本次归档也排除了误选 PG14、重复 PostGIS 分支及 Babelfish；GCC、Qt 等仍被目标包强依赖的组件予以保留。隐藏默认分组不等于从扩展目录或在线仓库删除。

### English {#v460-en}

Pigsty **v4.6.0**, released on **2026-11-13**, adds a secrets-management module, rebuilds MySQL 8.4 orchestration, updates the default PostgreSQL baseline to **18.7**, and expands the packaged extension catalog to **625** entries. The tagged source comparison contains **139 commits and 441 changed files** since v4.5.0; the attached source archive also includes the offline dependency fixes described below.

**Highlights**

- **VAULT secrets management:** the new OpenBao **2.7.2** module provides Raft HA, static-seal auto-unseal, TLS 1.3, a VIP/HAProxy endpoint, daily snapshots, monitoring and removal safeguards.
- **MySQL 8.4 overhaul:** a **16-parameter** public interface, a consistent `/data/mysql` layout, recovery from a complete cluster outage, InnoDB Clone rebuilding, **70 recording rules** and **8 alerts**.
- **PostgreSQL and kernel variants:** PostgreSQL **18.7**, IvorySQL **5.6**, Babelfish **6.2.0 / 5.7.0**, Percona PostgreSQL TDE **18.6.1**, OrioleDB **1.10.3**, AgensGraph **2.18.6.1**, pgEdge revision **3PGSTY** with Spock **5.0.13**, PolarDB **17.11.1.0**, Cloudberry **2.2.0**, and DocumentDB **1.0**.
- **625 packaged extensions:** **52 additions and 2 removals**, a net gain of 50 over v4.5.0; **457 non-contrib package families**. Many Rust extensions move to **pgrx 0.19.3**. These are catalog counts, not the number installed by a template or included in one platform archive.
- **Observability and tooling:** PIG **1.11.0**, PG Exporter **1.6.1**, SOW **0.7.1**, and Silo **20261112** with Console **2.7.2**; **68 dashboards**, **775 static recording rules** (790 including dynamic templates), and **79 alerts**.
- **Templates and automation:** ten kernel templates move under `conf/fork/`; OpenHalo's former `conf/mysql.yml` becomes `conf/fork/halo.yml`. The template library grows to **53**, including `app/silo` and `app/discourse`. OpenTofu becomes the default IaC CLI, while Docker and Nginx get independent repository modules.
- **Validated offline installation:** **14 complete archives**, each below **2 GiB**, cover seven distributions on x86_64 and ARM64. Every platform passed a fresh, isolated `bootstrap → configure -c rich → deploy` installation.

**Modules and orchestration**

- **VAULT (Beta)** deploys OpenBao on the `vault` group. One member provides a lab instance; three members form a production Raft cluster without ETCD or an external database. Its eight public parameters comprise five deployment and three removal settings, with `vault_safeguard: true`. Static-seal material is kept under `files/pki/vault/` on the admin node. Defaults enable `secret/` (KV v2), `transit/` and `approle`; Pigsty CA certificates secure TLS 1.3, and VIP/HAProxy exposes `https://vault.pigsty:8200`. The daily `vault-backup` job uses `flock`, retains seven snapshots, and retrieves snapshots to the admin node after initialization and before whole-cluster removal. The module adds 14 recording rules, six alerts and a Vault Overview dashboard.
- **MYSQL** reduces its public interface to 13 deployment and three guarded removal parameters. Preflight rejects obsolete variables such as `mysql_backup_repo`; `configure -g` randomizes the root, monitor and cluster passwords. Data lives under `/data/mysql`, with three retained physical backups under `/data/backups/mysql`. Memory settings account for host size and PostgreSQL co-location; `server_id` derives from the node IPv4 address. Reconciliation supports `dba.rebootClusterFromCompleteOutage()`, InnoDB Clone and `cluster.rescan()`. `mysql_safeguard` defaults to `true`, and the rules adapt to mysqld-exporter **0.21.0**, including a stale-backup alert.
- **KAFKA** adds `kafka_jmx_exporter_enabled` (default `true`) to control the embedded JMX agent and its scrape target independently of the protocol exporter. Removal retires dynamic KRaft controller voters before stopping services, then cleans exporter units and targets. Kafka updates to **4.4.0**.
- **JUICE and VIBE** tighten service readiness and package installation. JuiceFS checks both the systemd result and the actual mount with `findmnt`. VIBE installs native `claude-code` **2.1.322** and `codex` **0.167.2** packages from the INFRA repository, isolates JupyterLab in `/data/jupyter/.venv` with `uv`, and updates Node.js to **26.13.1 LTS**. The legacy `claude` package remains separately available.

**PostgreSQL and extensions**

- Kernel templates use `./configure -c fork/<name>`. Version overrides exclude the fixed-major `fork/mssql` and `fork/polar` templates, and kernel-specific pgBackRest compatibility handling is completed.
- The new `pg_pitr` parameter renders declarative recovery settings into `/pg/bin/pg-pitr`. PostgreSQL TLS certificates include the configured VIP in their SANs. The `crit` profile starts a single primary with `synchronous_commit: local`, then enables synchronous quorum settings after bootstrap. HAProxy health checks normalize `pg_rto` to a valid duration.
- PIG **1.11.0** embeds **625 available catalog records**. The new entries cover search, time types, vector search, graph workloads, auditing and administration; `documentdb_distributed` and `pgcontext_pgvector` are removed. Key versions include TimescaleDB **2.31.0**, PostGIS **3.7.0**, pgvector **0.8.7**, Citus **14.3.0**, pg_search **0.26.6**, pg_lake **3.6.0**, pg_fts **1.16.0**, pg_duckdb **1.2.0**, duckdb_fdw **2.0.2**, pg_mooncake **0.3.0**, VectorChord **1.3.0**, vchord_bm25 **1.1.0**, pg_tokenizer **1.1.0**, and PGroonga **4.1.0**. The shared package tables retain RPM/DEB differences and distinguish optional repository packages from the PG18 offline snapshot.

**Infrastructure, applications and release engineering**

- Docker and Nginx upstream repositories are separate `docker` and `nginx` modules, with Docker CE **29.9.2** and Nginx **1.31.8**. INFRA adds production portal templates and cache-directory settings. Certbot's deploy hook refreshes certificate symlinks before validating and reloading Nginx. Rendered remote PostgreSQL exporter credentials use owner `prometheus` and mode `0600`.
- Docker application `.env` rendering escapes literal `$` as `$$` and retains mode `0600`. New Silo and digest-pinned Discourse templates join updates to Supabase **0.8.2**, Dify **1.17.1**, InsForge **2.3.3**, JumpServer **5.0.0**, and Registry **3.1.2**.
- IaC scripts default to `tofu`, with `IAC_CLI=terraform` available as an override. Cloud and VM image baselines are refreshed. The offline archive defaults to `/var/tmp/pkg.tgz`, with `/tmp/pkg.tgz` as a fallback; failed extraction or a missing `repo_complete` marker aborts bootstrap and removes partial output. Docker builds use `make source`, Debian **13.7**, and `pig=1.11.0-*`.
- Offline repositories resolve the complete explicit package set in one APT/DNF transaction against an empty installed state. APT recommendations/suggestions and DNF weak dependencies are disabled. `hdfs_fdw` and OneSparse are hidden from default package groups, so their Java and GraphBLAS/LAGraph dependency chains are absent. The verified archives also avoid unintended PG14 and duplicate PostGIS branches. Required dependencies remain; this is not a claim that every optional repository package is installed or that the solver produces a mathematically minimal set.

### 软件包更新 / Package updates {#v460-packages}

**发布包基线 / Release package baseline**

以下核心组件版本来自 2026-11-13 实际发布的 PG18 离线包，包发行号、架构及文件摘要以附件 `PACKAGE-MANIFEST.json` 为准。
The core versions below come from the actual PG18 release archives. Exact package revisions, architectures and hashes are recorded in `PACKAGE-MANIFEST.json`.

| 组件 / Component | 发布基线 / Release baseline |
|:---|:---|
| PostgreSQL | `18.7` |
| Patroni | `4.1.5` |
| PgBouncer | `1.26.1` |
| pgBackRest | `2.60.0` |
| PostGIS | `3.7.0` |
| pgvector | `0.8.7` |
| TimescaleDB | `2.31.0` |
| PIG / PG Exporter / SOW | `1.11.0 / 1.6.1 / 0.7.1` |
| Grafana | `13.3.1` |
| VictoriaMetrics / Logs / Traces | `1.156.0 / 1.53.0 / 0.13.0` |
| ETCD / HAProxy | `3.7.3 / 3.4.7` |
| Silo / Console | `20261112 / 2.7.2` |
{.wide .expand}

**PostgreSQL 内核、扩展与配套软件包更新汇总 / PGSQL package updates**

合并 v4.5.0 之后的 [RPM 变更日志](/docs/repo/pgsql/rpm/)、[DEB 变更日志](/docs/repo/pgsql/deb/)，并用本次发布归档校正 PG18 版本。旧版本是本期首条变更的基线；新版本是最终仓库记录或明确标出的 PG18 发布快照。表内也包含可选内核、扩展与依赖库，不表示这些包全部进入默认安装或每份离线包；其他 PG 大版本与平台以对应仓库为准。
This table consolidates the RPM/DEB changes since v4.5.0, checked against the PG18 release archives. Previous versions are the earliest recorded baselines in this cycle. Current versions are the final repository records or explicitly marked PG18 snapshots. Optional kernels, extensions and libraries are included in the changelog; they are not all installed by default or bundled on every platform. Other PostgreSQL majors follow their own repository branches.

| 包名 / Package | 旧版本 / Previous | 新版本 / Current | 说明 / Notes |
|:---|:---|:---|:---|
| `postgresql-18` | `18.6` | `18.7` | 默认生产大版本小版本更新；PG 14–17 同步常规维护基线<br>Default production baseline: PostgreSQL 18.7; other supported majors follow their own maintenance branches. |
| `acdat` | `0.1.1` | `0.1.1` | PG14-18；已有扩展首次正式全量入库；80 主包<br>PG14-18; First full production packaging of an existing extension; 80 main packages |
| `address_standardizer` | - | RPM: 3.7.0-1PGSTY / DEB: 3.7.0 | EL8 补包；独立包；SQL 3.7；含 data_us；不依赖 PostGIS<br>EL8 gap fill; standalone; SQL 3.7; includes data_us; no PostGIS dependency |
| `addressing_dictionary` | - | `1.1` | PG14-18；纯 SQL<br>PG14-18; SQL-only |
| `age` | `1.7.0` | RPM: `1.8.0` / DEB: `1.8.0~rc0` | PG18 离线快照；旧 PG 大版本按对应发布线选择<br>PG18 snapshot: RPM 1.8.0 and PGDG DEB 1.8.0~rc0; older PG majors retain their release branches. |
| `agensgraph-18` | - | `2.18.6.1` | PG18.6 内核与配套扩展<br>PG18.6 kernel and contrib |
| `arrow` | `22.0.0` | RPM: 25.0.1 / DEB: 24.0.0 / 25.0.1 | 含 compute/devel；ABI 2500<br>Runtime, compute and development libraries; versions vary by distribution and ABI. |
| `babelfish-17` | `5.4.0` | `5.7.0` | PG17.11；含四个配套扩展<br>PG17.11; includes all four companion extensions |
| `babelfish-18` | `6.0.0` | `6.2.0` | PG18.6；含四个配套扩展<br>PG18.6; includes all four companion extensions |
| `biscuit` | `3.0.0` | `3.1.0` | PG16-18<br>PG16-18 |
| `cat_tools` | `0.3.0` | `0.4.0` | 纯 SQL<br>SQL-only |
| `citus` | `14.2.0` | `14.3.0` | PG16-18；含 citus_columnar<br>PG16-18; includes citus_columnar |
| `cloudberry` | `2.1.0` | `2.2.0` | 内核与配套扩展<br>Kernel and contrib |
| `cloudberry-backup` | `2.1.0` | `2.2.0` | 六个备份恢复工具<br>Six backup/restore tools |
| `cloudberry-pxf` | `2.1.0` | `2.2.0` | 配套 Cloudberry 2.2.0；含 pxf/pxf_fdw<br>For Cloudberry 2.2.0; includes pxf/pxf_fdw |
| `codesystem` | - | RPM only: 0.2.1 | PG14-18；SQL 版本 0.2.0<br>PG14-18; SQL version 0.2.0 |
| `colnames` | - | `1.7.1` | PG14-18；SQL 1.7.0<br>PG14-18; SQL 1.7.0 |
| `credcheck` | RPM only: 4.7 | `6.0` | PG18 离线包采用 PGDG；EL8 提供 Pigsty 补包<br>PGDG packages in the PG18 snapshot; Pigsty fills EL8 gaps. |
| `ddlx` | `0.30` | `0.31` | PG14-18；纯 SQL<br>PG14-18; SQL-only |
| `documentdb` | `0.114` | RPM: 1.0-2PGSTY / DEB: 1.0 | PG15-18；PostGIS 3.7<br>PG15-18; PostGIS 3.7 |
| `duckdb_fdw` | `1.4.3` | `2.0.2` | PG15-18；DuckDB 2.0.0；与 pg_duckdb 互斥<br>PG15-18; DuckDB 2.0.0; conflicts with pg_duckdb |
| `edtf_postgres` | - | `1.3.2` | PG18 离线发布快照；日期时间类型<br>PG18 release snapshot; extended date/time types. |
| `emaj` | `5.0.0` | `5.0.1` | PG14-18；修复 emaj_adm 权限提升与并行回滚问题<br>PG14-18; fixes emaj_adm privilege escalation and parallel rollback |
| `encsearch` | - | RPM only: 0.1.1 | PG17；加密搜索<br>PG17; encrypted search |
| `graphblas` | `10.5.0` | `10.5.2` | 运行库与开发包；ABI 10；不纳入默认分组及本次离线包<br>Runtime and development libraries, ABI 10; excluded from default groups and these offline archives. |
| `groonga` | RPM: 15.1.8 / DEB: 15.1.7 / 15.1.9 / 16.0.0 | RPM: 16.1.5 / DEB: 16.0.5 / 16.1.3 | EL8/9/10；x86_64/aarch64；含 libs/devel<br>RPM 16.1.5; DEB runtime versions differ by distribution. |
| `groonga-tokenizer-mecab` | RPM: 15.1.8 / DEB: 15.1.7 / 15.1.9 / 16.0.0 | RPM: 16.1.5 / DEB: 16.0.5 / 16.1.3 | EL8/9/10；x86_64/aarch64；MeCab 分词器<br>MeCab tokenizer; versions follow the matching Groonga packages. |
| `haproxy` | `3.4.4` | `3.4.7` | 含文档子包<br>RPM includes the haproxy-doc subpackage |
| `hdr_histogram` | - | `1.0.0` | PG14-18；SQL 版本 1.0<br>PG14-18; SQL version 1.0 |
| `hypopg` | 1.4.4 | 1.4.5 | PGDG 软件包<br>PGDG packages |
| `is_jsonb_valid` | - | `0.1.4` | PG14-18<br>PG14-18 |
| `istore` | - | `0.1.12` | PG14-18<br>PG14-18 |
| `ivorysql-18` | `5.4` | `5.6` | PG18.6 内核<br>PG18.6 kernel |
| `ivorysql-contrib` | `5.4` | `5.6` | PG18（IvorySQL）；含 38 个扩展<br>PG18 (IvorySQL); includes 38 extensions |
| `jev` | - | `0.2.1` | PG14-17<br>PG14-17 |
| `jsonschema` | `0.1.9` | `0.1.11` | PG14-18；pgrx 0.19.3<br>PG14-18; pgrx 0.19.3 |
| `kafgres` | - | `0.3.2` | PG16<br>PG16 |
| `lagraph` | `1.2.2` | `1.2.2` | 使用 GraphBLAS 10.5.2 重建；不纳入本次离线包<br>Rebuilt against GraphBLAS 10.5.2; excluded from these offline archives. |
| `lead` | - | `1.0.6` | PG17-18；扩展名 tin；开发快照<br>PG17-18; extension tin; development snapshot |
| `libx509pq` | - | `1.3` | PG14-18<br>PG14-18 |
| `log_fdw` | `1.4` | `1.5` | PG14-18<br>PG14-18 |
| `login_hook` | `1.8` | `1.9` | PG14-17 PGDG；PG18 Pigsty<br>PG14-17 PGDG; PG18 Pigsty |
| `lolor` | `1.2.2` | `1.2.3` | 随 pgEdge 15-18 更新<br>Updated with pgEdge 15-18 |
| `macavity` | - | `0.2.0` | PG16-18；故障注入；仅限测试<br>PG16-18; Fault injection; testing only |
| `mobilitydb` | `1.3.0` | RPM: 1.3.1-2PGSTY / DEB: 1.3.1 | PG14-18；PostGIS 3.7<br>PG14-18; PostGIS 3.7 |
| `nominatim_fdw` | `2.1.0` | `2.3` | PG14-18；RPM 主供 PGDG；同版本 Pigsty 补位包并存<br>PG14-18; PGDG is the principal RPM provider; same-version Pigsty supplements remain |
| `oai_fdw` | - | `1.16.0` | PG14-18；OAI-PMH FDW；SQL 1.16<br>PG14-18; OAI-PMH FDW; SQL 1.16 |
| `onesparse` | `1.0.0-1PGSTY` | `1.0.0-2PGSTY` | PG18；随 GraphBLAS/LAGraph 重建；需预加载；已从默认分组隐藏<br>PG18; rebuilt with GraphBLAS/LAGraph; preload required; hidden from default groups. |
| `opencc` | - | `0.1.0` | PG14-18；繁简中文转换<br>PG14–18; conversion between simplified and traditional Chinese. |
| `orioledb-16` | `1.8-beta16` | `1.10.3` | PG16.15 内核；SQL 1.10<br>PG16.15 kernel; SQL 1.10 |
| `orioledb-17` | `1.8-beta16` | `1.10.3` | PG17.11 内核；SQL 1.10<br>PG17.11 kernel; SQL 1.10 |
| `orioledb-18` | `1.8-beta16` | `1.10.3` | PG18.6 内核；SQL 1.10<br>PG18.6 kernel; SQL 1.10 |
| `passwordcheck_cracklib` | `3.2.0` | `3.2.1` | PG14-18<br>PG14-18 |
| `passwordpolicy` | 2.0.5 | 2.0.6 | PGDG 软件包<br>PGDG packages |
| `pg_adhoc` | RPM only: 17.4 | RPM only: 19.0 | 含 pg_filedump<br>Includes pg_filedump |
| `pg_agent_gate` | - | `0.4.1` | PG18；修复代理角色逃逸；需预加载<br>PG18; fixes agent-role escape; preload required |
| `pg_anon` | `3.2.2` | `3.3.2` | PG14-18；pgrx 0.19.3；安全更新；需要删除并重建<br>PG14-18; pgrx 0.19.3; security update; drop/recreate required |
| `pg_background` | `2.0.3` | `2.0.4-2PGSTY` | PG14-18；移除下游升级补丁<br>PG14-18; remove downstream upgrade patch; built, import pending |
| `pg_circuit` | - | `0.1.0` | PG16-18；需预加载<br>PG16-18; preload |
| `pg_clickhouse` | `0.10.0` | `0.11.1` | PG14-18；SQL 0.11<br>PG14-18; SQL 0.11 |
| `pg_curl` | `2.4.5` | `2.5.0` | PG14-18；SQL 2.5<br>PG14-18; SQL 2.5 |
| `pg_currency` | 0.0.4 | 0.0.6 | PG14-18；扩展名 currency<br>PG14-18; extension currency |
| `pg_duckdb` | `1.1.1` | `1.2.0` | DuckDB 2.0.0；与 duckdb_fdw 冲突<br>DuckDB 2.0.0; conflicts with duckdb_fdw |
| `pg_durable` | `0.2.3` | `0.2.9` | PG14-18；需预加载<br>PG14-18; preload required; imported locally |
| `pg_eviltransform` | `0.0.5` | `0.0.7` | PG14-18<br>PG14-18 |
| `pg_fts` | `0.2.0` | `1.16.0` | PG17-18；修复 top-k 与删除后性能退化<br>PG17-18; fixes top-k and delete performance |
| `pg_grammar_guard` | - | `0.4.9` | PG14-18；Apache-2.0<br>PG14-18; Apache-2.0; built, import pending |
| `pg_graphql` | `1.6.2` | `1.6.3` | 修复 nodeId 的带引号主键<br>Fixes quoted primary keys in nodeId |
| `pg_h3` | `4.2.3` | `4.5.0` | PG14-18；含 h3_postgis；新增 50 个 DEB；按上游迁移指南升级<br>PG14-18; Includes h3_postgis; adds 50 DEBs; follow upstream migration guidance |
| `pg_hint_plan` | 1.8.0/1.7.1/1.6.2/1.5.3/1.4.4 | 1.8.1/1.7.2/1.6.3/1.5.4/1.4.5 | PGDG 的 PG18/17/16/15/14 发布线<br>PGDG PG18/17/16/15/14 release lines |
| `pg_icu_parser` | - | `1.0.0` | PG14-18；EL8/9/10 x86_64/aarch64；修复 PG18 兼容性<br>PG14-18; EL8/9/10 x86_64/aarch64; PG18 compatibility fix; imported locally |
| `pg_improv` | - | `0.14.0` | PG15-18；pgrx 0.19.3<br>PG15-18; pgrx 0.19.3 |
| `pg_incremental` | `1.5.0` | RPM: `1.5.0` / DEB: `1.6.1` | DEB 升级至 1.6.1；PG18 RPM 保持 1.5.0<br>DEB upgraded to 1.6.1; PG18 RPM remains at 1.5.0. |
| `pg_integrity_checksums` | - | `2.2.0` | PG14-18；SQL 2.2<br>PG14-18; SQL 2.2 |
| `pg_ivm` | `1.15` | `1.17` | PG14-18<br>PG14-18 |
| `pg_json_diff` | - | `1.0` | PG14-18<br>PG14-18 |
| `pg_kv` | - | `0.1.0` | PG15-18；非持久化共享内存 KV<br>PG15-18; non-persistent shared-memory KV |
| `pg_lake` | `3.4.0` | `3.6.0` | PG16-18；八个扩展，SQL 3.6；覆盖 EL9/10 与 Debian/Ubuntu<br>PG16–18; eight extensions, SQL 3.6; EL9/10 and Debian/Ubuntu packages. |
| `pg_lease` | - | RPM only: 0.1.0 | PG14-18；纯 SQL<br>PG14-18; SQL-only |
| `pg_lexo` | - | `0.6.1` | PG16-18；SQL 0.6.0；修复序号生成与排序<br>PG16-18; SQL 0.6.0; fix rank generation and ordering |
| `pg_lion` | - | `0.3.0` | PG14-18；含 pg_lion_citext、pg_lion_vector 子扩展<br>PG16-18; includes citext/vector companions |
| `pg_living_assertions` | - | `0.5.10` | 纯 SQL；全平台重建<br>SQL-only rebuild |
| `pg_local_cache` | `1.3.0` | `3.1.0` | PG14-18；OpenSSL 依赖<br>PG14-18; OpenSSL dependency; built, import pending |
| `pg_mentat` | `1.6.0` | `1.20.0` | PG14-18<br>PG14-18 |
| `pg_money` | - | `0.3.0` | PG14-18<br>PG14-18 |
| `pg_mooncake` | `0.2.0` | `0.3.0-1PGSTY` | PGSTY 分支；适配 pg_duckdb 1.2.0 / DuckDB 2.0.0；缺少 0.2.0 升级脚本<br>PGSTY fork; pg_duckdb 1.2.0 / DuckDB 2.0.0; no 0.2.0 upgrade script |
| `pg_nanotime` | - | `0.3.0` | PG18 离线发布快照；纳秒时间戳<br>PG18 release snapshot; nanosecond timestamps. |
| `pg_parquet` | `0.5.1-3PIGSTY` | `0.5.1-4PGSTY` | 修复流式 COPY 临时文件泄漏<br>Fixes streaming COPY temporary-file leaks |
| `pg_pinyin` | `0.0.6` | `0.0.8` | PG14-18<br>PG14-18 |
| `pg_profile` | `4.11` | `4.16` | PG14-18；恢复缺失 RPM；纯 SQL<br>PG14–18; missing RPM coverage restored; SQL-only. |
| `pg_regresql` | `2.0.0` | `2.1.0` | PG14-18；SQL 版本 2.0<br>PG14-18; SQL version 2.0 |
| `pg_relusage` | `0.0.1` | `1.0.2` | PG14-18；需加载<br>PG14-18; loading required |
| `pg_rusage` | - | `1.0` | PG14-18<br>PG14-18 |
| `pg_search` | `0.25.2` | `0.26.6` | PG15-18；需预加载；MPP JoinScan 已知崩溃风险<br>PG15-18; preload; known MPP JoinScan crash risk |
| `pg_semver` | `0.41.0` | `0.42.0` | PG14-18<br>PG14-18; imported locally |
| `pg_stat_ch` | `0.3.6` | `0.4.0` | PG16-18；PG18 离线包的 RPM/DEB 均为 0.4.0<br>PG16–18; both RPM and DEB use 0.4.0 in the PG18 snapshot. |
| `pg_stat_kcache` | 2.3.1 | 2.3.2 | PGDG 软件包<br>PGDG packages |
| `pg_stat_monitor` | `2.3.2` | `2.4.0` | PG14-18；需预加载<br>PG14-18; preload |
| `pg_stat_tcpinfo` | - | `1.1` | PG14-18；PGDG 主供，Pigsty 补充<br>PG14-18; PGDG primary, Pigsty supplement |
| `pg_statecharts` | - | `0.1.0` | PG14-18；含 pg_statecharts_dev 子扩展<br>PG16-18; includes pg_statecharts_dev |
| `pg_statkit` | - | `1.1.0` | PG14-17<br>PG14-17 |
| `pg_statvfs` | - | `1.0` | PG14-18<br>PG14-18 |
| `pg_statviz` | RPM: 0.9 / 1.2 / DEB: 1.2.1 | `1.2.1` | PG14-18；正式 RPM 从 PGDG 旧版切换至 Pigsty 1.2.1；SQL 版本 1.2；补齐 30 个 RPM<br>PG14-18; Production RPMs switch from older PGDG builds to Pigsty 1.2.1; SQL version 1.2; fills 30 RPM coordinates |
| `pg_synonym` | - | `1.0.0` | PG15-18；SQL 版本 1.0<br>PG15-18; SQL version 1.0 |
| `pg_table_range` | - | RPM only: 0.1.2 | PG16-18；范围剪枝<br>PG16-18; range pruning |
| `pg_task` | `2.1.29` | `3.0.0` | PG14-18；需预加载<br>PG14-18; preload |
| `pg_textsearch` | `1.4.0` | `1.5.1` | PG17-18；RPM 采用 PGDG；DEB 由 Pigsty 提供<br>PG17-18; RPMs from PGDG; DEBs from Pigsty |
| `pg_tle` | `1.5.2` | RPM: `1.5.2` / DEB: `1.5.3` | PG18 离线快照保留平台版本差异<br>The PG18 snapshot retains different RPM and DEB versions. |
| `pg_tokenizer` | `0.1.1` | `1.1.0` | PG14-18；原生 tsvector<br>PG14-18; native tsvector |
| `pg_tre` | - | `4.6.2` | PG17-18<br>PG17-18 |
| `pg_trickle` | `0.81.0` | `0.108.3` | PG18；pgrx 0.19.3<br>PG18; pgrx 0.19.3; built, import pending |
| `pg_try_cast` | - | `1.0.0` | PG16-18；SQL 版本 1.0<br>PG16-18; SQL version 1.0 |
| `pg_turbovec` | `2.2.2` | `2.15.0` | PG14-18<br>PG14-18 |
| `pg_utl_smtp` | DEB only: 1.0.0 | DEB only: 2.0.0 | PG14-18；IO::Socket::SSL 依赖<br>PGDG covers EL8/9/10 |
| `pg_vault_tde` | `1.7.0` | `1.7.2` | PG17-18；EL9/10<br>PG17-18; EL9/10 |
| `pg_vectorsearch` | - | `0.1.0` | PG18；Alpha<br>PG18; alpha; imported locally |
| `pg_warren` | - | `0.8.0` | PG14-18；新增扩展<br>PG15-18 |
| `pgaudit` | RPM only: 1.6.3 / 1.7.1 | RPM only: 1.6.3-1PGSTY / 1.7.1-1PGSTY | PG14/15；统一 pgaudit_$v 包名并兼容 PGDG 旧名；PG16-18 复用 PGDG<br>Pigsty unifies PG14/15 package names; PG16–18 use PGDG packages, with 18.0 for PG18. |
| `pgbson` | `2.1.0` | `2.2.0` | PG14-18；RPM 包名 postgresbson<br>PG14-18; RPM package postgresbson |
| `pgdog` | `0.1.57` | `0.1.63` | PostgreSQL 连接池<br>PostgreSQL connection pooler |
| `pgedge-15` | `15.19-1PGSTY` | `15.19-3PGSTY` | 含 Spock 5.0.13、LOLOR 1.2.3<br>Includes Spock 5.0.13 and LOLOR 1.2.3; imported locally |
| `pgedge-16` | `16.15-1PGSTY` | `16.15-3PGSTY` | 含 Spock 5.0.13、LOLOR 1.2.3<br>Includes Spock 5.0.13 and LOLOR 1.2.3; imported locally |
| `pgedge-17` | `17.11-1PGSTY` | `17.11-3PGSTY` | 含 Spock 5.0.13、LOLOR 1.2.3<br>Includes Spock 5.0.13 and LOLOR 1.2.3; imported locally |
| `pgedge-18` | `18.6-1PGSTY` | `18.6-3PGSTY` | 含 Spock 5.0.13、LOLOR 1.2.3<br>Includes Spock 5.0.13 and LOLOR 1.2.3; imported locally |
| `pgexporter_ext` | - | `0.2.5` | 新增 DEB 补包；RPM 沿用 PGDG<br>New DEB coverage; RPM continues to use PGDG. |
| `pgextwlist` | `1.19` | `1.20` | PG14-18；RPM 配方更新；正式包采用 PGDG<br>PG14-18; RPM recipe updated; production packages from PGDG |
| `pggraph` | `1.2.0` | `1.2.1` | PG14-18；扩展名 graph；修正 DEB SQL 文件验收<br>PG14-18; Extension graph; fix DEB SQL payload checks |
| `pghydro` | RPM only: 6.6-1PIGSTY | RPM only: 6.6-2PGSTY | PG14-18；PostGIS 3.7；noarch<br>PG14-18; PostGIS 3.7; noarch |
| `pgmb` | RPM only: 1.0.0-1PIGSTY | RPM only: 1.0.0-2PGSTY | PG14-18；修复 schema 创建与 pgsql_http 依赖<br>PG14-18; fix schema creation and pgsql_http dependency |
| `pgmnemo` | `0.20.0` | `0.21.0` | PG17-18；pg_dump 会保留语料表和序列<br>PG17-18; preserves corpus tables and sequences in pg_dump |
| `pgmq` | `1.12.0` | `1.13.1` | PG14-18；纯 SQL<br>PG14-18; SQL-only |
| `pgmqtt` | `0.5.0` | `0.5.1` | PG14-18；需预加载；CDC 需 logical WAL<br>PG14-18; Preload required; CDC requires logical WAL |
| `pgrdf` | `0.6.20` | `0.6.40` | PG14-18；pgrx 0.19.3<br>PG14-18; pgrx 0.19.3; built, import pending |
| `pgroonga` | `4.0.8` | RPM: 4.1.0-4PGSTY.el9 / DEB: 4.1.0 | PG14-18；EL9 修订；EL8/10 以 2PGSTY 重建；Groonga 16.1.5<br>PG14-18; EL9 release; EL8/10 rebuilt at 2PGSTY; Groonga 16.1.5 |
| `pgrouting` | 4.0.1 | 4.0.2 | PGDG 软件包<br>PGDG packages |
| `pgs3` | `0.1.1` | `0.1.1` | PG17-18；已有扩展首次正式全量入库；32 主包；alpha<br>PG17-18; First full production packaging of an existing extension; 32 main packages; alpha |
| `pgsentinel` | `1.5.0` | `1.5.2` | PGDG 软件包；PG14-18<br>PGDG packages |
| `pgsodium` | 3.1.9 | RPM: 3.1.9 / DEB: 3.1.11 | DEB 升级并重建 libsodium 依赖；PG18 RPM 保持 3.1.9<br>DEB upgraded with matching libsodium; PG18 RPM remains at 3.1.9. |
| `pgsql_tweaks` | `1.0.5` | `1.1.0` | PG14-18；纯 SQL<br>PG14-18; SQL-only |
| `pgtde-18` | `18.4` | `18.6` | Percona 18.6.1；pg_tde 2.2.2<br>Percona 18.6.1; pg_tde 2.2.2 |
| `pgtde-18-contrib` | `18.4` | `18.6` | pg_stat_monitor 2.4.0；vector 0.8.6<br>pg_stat_monitor 2.4.0; vector 0.8.6 |
| `pgtelemetry` | - | `1.7` | PG14-18；纯 SQL；依赖 pg_stat_statements<br>PG14-18; SQL-only; requires pg_stat_statements |
| `pgvector` | `0.8.6` | `0.8.7` | PG18 离线包的 RPM/DEB 均采用 PGDG 0.8.7<br>Both RPM and DEB use PGDG 0.8.7 in the PG18 offline snapshot. |
| `pgvectorscale` | `0.9.1` | `0.9.1` | PG14-18；扩展名 vectorscale；同版本重构建、订正目录旧标签<br>PG14-18; Extension vectorscale; same-version rebuild and correction of stale catalog label |
| `plpgsql_check` | `2.10.4` | `2.10.16` | PG18 离线发布快照；SQL 版本 2.10<br>PG18 release snapshot; SQL version 2.10. |
| `plphp` | - | `2.6` | PG14-18；修正嵌入运行库依赖<br>PG14-18; fix embedded runtime dependencies |
| `plprql` | `18.0.1` | `18.0.2` | PG14-18<br>PG14-18 |
| `plv8` | `3.2.4` | `3.2.5` | PG14-18；修复 EL10 LTO 构建<br>PG14-18; Fix EL10 LTO builds |
| `polardb-17` | `17.10.1.0` | `17.11.1.0-2PGSTY` | PG17.11 内核与扩展；使用新版 PolarStore SDK 重建<br>PG17.11 kernel/contrib; rebuilt with updated PolarStore SDK |
| `polarstore` | `1.2.42-2PGSTY` | `1.2.42-3PGSTY` | 使用 zlog 1.2.20 重建<br>Rebuilt with zlog 1.2.20 |
| `postgis` | RPM: 3.6.4 / DEB: 3.7.0 | RPM: 3.7.0-1PGSTY / DEB: 3.7.0 | EL8 补包；EL9/10 由 PGDG 主供<br>PostGIS 3.7; Pigsty fills EL8 gaps; EL9/10 use PGDG. The PG18 archives contain one PostGIS branch. |
| `postgis_tiger_geocoder` | - | RPM: 2025.2-1PGSTY / DEB: 2025.2 | EL8 PG16-18 补包；独立 noarch 包<br>EL8 PG16-18 gap fill; standalone noarch package |
| `provsql` | `1.12.0` | `1.13.1` | 修复电路大小与取消操作；需预加载<br>Fixes circuit sizes/cancellation; preload required |
| `psql_bm25s` | `0.4.13` | `0.4.14` | PG17-18<br>PG17-18 |
| `q3c` | RPM only: 2.0.5 | RPM only: 2.0.6 | PGDG 软件包<br>PGDG packages |
| `rdf_fdw` | `2.7.0` | `3.1.0` | PG18 离线发布快照；RDF 外部数据访问<br>PG18 release snapshot; RDF foreign data access. |
| `rdkit` | RPM: 202303.3 / 202503.6 / DEB: 202503.6 | `202609.2` | PG14-18；EL9/10；移除下游升级补丁<br>EL9/10; D13/U24/U26; older OS packages retained |
| `redis` | `7.2.16` | `7.2.17-1PGSTY` | 含开发包<br>Includes devel package |
| `repmgr` | RPM only: 5.5.0 | RPM only: 5.5.1 | PGDG 软件包<br>PGDG packages |
| `session_variable` | `3.5` | `3.6` | PG14-18<br>PG14-18 |
| `set_user` | 4.2.0 | 4.3.0 | PGDG 软件包<br>PGDG packages |
| `snowflake` | `2.6.0` | `2.6.0` | PG15-18；随 pgEdge 重构建；订正旧目录 2.5.0 标签<br>PG15-18; Rebuilt with pgEdge; correct stale 2.5.0 catalog label |
| `spock` | `5.0.11` | `5.0.13` | 随 pgEdge 15-18 更新；需预加载<br>Updated with pgEdge 15-18; preload required |
| `stannum` | - | `0.1.0` | PG17-18；开发快照<br>PG17-18; development snapshot |
| `supautils` | `3.4.3` | `4.0.0` | PG18 离线发布快照<br>PG18 release snapshot. |
| `textsearch_intl` | - | `1.0.1` | PG18 离线包的 RPM/DEB 均为 1.0.1；SQL 版本 1.0<br>Both RPM and DEB use 1.0.1 in the PG18 snapshot; SQL version 1.0. |
| `timescaledb` | `2.29.1` | `2.31.0` | PG16-18；TSL<br>PG16-18; TSL |
| `timescaledb_toolkit` | 1.26.0 | 1.27.0 | PG15-18；保留 PG14 旧包<br>PG15-18; older PG14 packages retained |
| `ulak` | `0.0.2` | `0.2.0` | PG14-18；需预加载<br>PG14-18; preload |
| `valkey` | `9.1.1` | `9.1.3-1PGSTY` | 安全更新；含开发包<br>Security update; includes devel package |
| `vchord` | `1.1.1` | `1.3.0-1PGSTY` | PG14-18<br>PG14-18 |
| `vchord_bm25` | `0.3.0` | `1.1.0` | PG14-18；原生 tsvector<br>PG14-18; native tsvector |
| `vectorize` | `0.26.2` | `0.27.1` | PG14-18；SQL 0.23.0；多行处理修复<br>PG14-18; SQL 0.23.0; multi-row fix |
| `vgram` | - | `1.0` | PG14-18<br>PG14-18 |
| `wal2json` | 2.6 | 2.7 | PGDG 软件包<br>PGDG packages |
| `wrappers` | `0.6.2` | `0.6.4` | PG18 离线发布快照<br>PG18 release snapshot. |
| `zlog` | `1.2.18` | `1.2.20` | 联动重建 PolarStore 与 PolarDB<br>Rebuilds PolarStore and PolarDB |
{.wide .expand}

**INFRA、PIG 与上游仓库更新汇总 / INFRA, PIG and upstream updates**

合并 v4.5.0 之后的 [Infra 变更日志](/docs/repo/infra/log/) 与 [PIG 版本发布](https://pig.pgsty.com/zh/release/)。`UPSTREAM` 行对应独立的 Docker/Nginx 上游仓库模块；工具链、应用与可选服务按需安装。
This table consolidates the INFRA and PIG changes since v4.5.0. `UPSTREAM` rows belong to the separate Docker/Nginx repository modules. Toolchains, applications and optional services remain opt-in.

| 仓库 / Repo | 项目 / Package | 版本变化 / Versions | 说明 / Notes |
|:---|:---|:---|:---|
| INFRA | `agentsview` | `0.40.1` → `0.47.0` | AI 会话查看器更新<br>Repacked for both architectures |
| INFRA | `alertmanager` | `0.33.1` → `0.35.0` | 告警管理器升级<br>Repacked for both architectures |
| INFRA | `barn` | `—` → `1.2.0` | 新增官方原生包并升级至 1.2 稳定版<br>Official native packages |
| INFRA | `blackbox-exporter` | `0.28.0` → `0.29.1` |  |
| INFRA | `caddy` | `2.11.4` → `2.11.9` | 含 FastCGI 安全修复<br>FastCGI security fixes |
| INFRA | `cargo-pgrx-0192` / `cargo-pgrx-0193` | Added `0.19.2` / `0.19.3` | 独立版本槽；EL8 双架构源码构建<br>Separate version slots; built from source for both EL8 architectures. |
| INFRA | `claude` / `claude-code` | `2.1.227` → `2.1.322` | 切换 Anthropic 官方签名原生包 `claude-code`；旧 `claude` 保留在 `2.1.319`<br>Switch to the official signed claude-code package; the old claude package remains at 2.1.319. |
| INFRA | `cloudflared` | `2026.7.3` → `2026.10.7` | 裸二进制重打包<br>Repacked upstream executable. |
| INFRA | `code` | `1.133.0` → `1.146.0` | 官方原生 DEB/RPM；仓库 RPM 副本签名<br>Official DEB/RPM packages; repository RPM copies are signed. |
| INFRA | `code-server` | `4.132.0` → `4.145.2` | 官方原生 DEB/RPM<br>Upstream native packages |
| INFRA | `codex` | `0.147.0` → `0.167.2` | 保留完整上游运行时及原始 bwrap<br>Complete canonical runtime preserved, including bundled bwrap |
| INFRA | `crush` | `0.88.1` → `0.100.0` | 官方 tarball 合规重打包并保留许可证<br>Repacked official tarball with licenses preserved. |
| INFRA | `dblab` | `0.47.4` → `0.55.2` | Repacked for both architectures |
| INFRA | `duckdb` | `1.5.5` → `2.0.0` | 大版本更新<br>Major version update. |
| INFRA | `etcd` | `3.7.1` → `3.7.3` |  |
| INFRA | `garage` | `2.3.0` → `2.5.0` |  |
| INFRA | `golang` | `1.26.5` → `1.27.4` | 官方工具链更新<br>Repacked for both architectures |
| INFRA | `grafana` | `13.1.3` → `13.3.1` | 官方原生 DEB/RPM<br>Official native packages |
| INFRA | `grafana-infinity-ds` | `3.11.3` → `4.1.6` | 大版本更新；含安全与 gRPC 修复<br>Security / gRPC fixes |
| INFRA | `grafana-plugins` | `13.0.0` → `13.3.0` | noarch 插件合集；JSON datasource 1.4.4、ECharts 7.3.0 等<br>Plugin bundle; includes JSON datasource 1.4.4 and ECharts 7.3.0. |
| INFRA | `grafana-victorialogs-ds` | `0.31.0` → `0.34.0` | Repacked for both architectures |
| INFRA | `grafana-victoriametrics-ds` | `0.25.2` → `1.0.1` | 1.0 正式版；POST/WITH 与安全修复<br>POST/WITH / security fixes |
| INFRA | `headscale` | `0.29.3` → `0.29.7` |  |
| INFRA | `hugo` | `0.164.0` → `0.169.0` | Extended 版本<br>Extended build. |
| INFRA | `ivorysql` | `5.4` → `5.6` | 新增原包配方；DEB `ivorysql-5` / RPM `ivorysql5`；PG 18.6 内核<br>New native recipe; DEB ivorysql-5 / RPM ivorysql5; PostgreSQL 18.6 |
| INFRA | `jmx-exporter` | `1.6.0` → `1.7.0` | noarch<br>Noarch; imported locally |
| INFRA | `juicefs` | `1.4.1` → `1.4.2` |  |
| INFRA | `k3s` / `k3s-images` | `1.36.3` → `1.37.2` | 二进制与 air-gap 离线镜像同步（`2PGSTY`）<br>Matching binary and air-gap image packages, revision 2PGSTY. |
| INFRA | `kafka` | `4.3.1` → `4.4.0` | noarch RPM / all DEB；上游 SHA512 已核验<br>Noarch RPM and all DEB; upstream SHA512 verified; imported locally |
| INFRA | `kafka-exporter` | `1.9.0` → `1.11.0` |  |
| INFRA | `kes` | `—` → `20261026000000.0.0` | 新增 PGSTY KES 密钥管理服务；保留上游签名<br>Key management service |
| INFRA | `logcli` / `loki` / `loki-canary` | `3.7.6` → `3.7.9` | Loki 组件同步更新<br>Loki components updated together. |
| INFRA | `maddy` | `0.9.5` → `0.9.7` | DMARC/IMAP 修复<br>DMARC/IMAP fixes |
| INFRA | `mcli` | `20260806000000.0.0` → `20261112000000.0.0` | pgsty 原生包；路径 `/usr/local/bin/mcli`<br>Native pgsty packages; executable at /usr/local/bin/mcli. |
| INFRA | `mcp-toolbox` | `1.8.0` → `1.16.0` | CGO 源码构建；glibc 2.28<br>CGO; glibc 2.28 |
| INFRA | `mongodb-exporter` | `0.52.0` → `0.54.0` |  |
| INFRA | `mtail` | `3.4.7` → `3.4.20` | Repacked for both architectures |
| INFRA | `mysqld-exporter` | `0.19.0` → `0.21.0` | 指标类型变更，与新版 MYSQL 规则对齐<br>Metric type changes |
| INFRA | `nginx-exporter` | `1.5.1` → `1.5.3` | Dual-architecture RPM/DEB built |
| INFRA | `nodejs` | `24.19.0` → `26.13.1` | 升级至 Node.js 26 LTS；RPM epoch 2<br>Node.js 26 LTS; RPM epoch 2. |
| INFRA | `openbao` | `—` → `2.7.2` | 新增官方原生双架构包；支撑 VAULT 模块<br>New official packages for both architectures; used by the VAULT module. |
| INFRA | `opencode` | `1.18.16` → `1.19.5` | 含 Bun 安全修复（`2PGSTY`）<br>Updated to 1.19.5; package revision 2PGSTY includes Bun security fixes. |
| INFRA | `opentofu` | `—` → `1.13.9` | 新增 IaC 默认工具；包名 `tofu`；含状态持久化修复<br>New default IaC tool, package name tofu; includes state persistence fixes. |
| INFRA | `pev2` | `1.23.0` → `1.25.0` | noarch RPM / all DEB<br>noarch RPM / all DEB |
| INFRA | `pg-exporter` | `1.4.1` → `1.6.1` | 升级至 v1.6.1；连接治理、失败冷却与 PG19 指标补齐<br>Connection governance, failure cooldown and additional PostgreSQL 19 metrics. |
| INFRA | `pg-hardstorage` | `1.2.1` → `1.7.0` | 静态二进制重打包<br>Repacked for both architectures |
| INFRA | `pg-timetable` | `7.0.0` → `7.1.0` | Dual-architecture RPM/DEB built |
| INFRA | `pgbackrest-exporter` | `0.24.0` → `0.25.0` | 源码构建<br>Source build |
| INFRA | `pgbot` | `—` → `0.9.0` | 新增；beta<br>New; beta |
| INFRA | `pgext` | `—` → `1.7.1` | 新增官方原生包配方<br>Official native packages |
| INFRA | `pggo` | `—` → `0.1.1` | 新增<br>New |
| INFRA | `pgschema` | `1.12.2` → `1.14.1` | 裸二进制重打包<br>Repacked for both architectures |
| INFRA | `pgstream` | `1.3.1` → `1.6.0` | 固定提交源码构建<br>Source build from pinned commit |
| INFRA | `pgsync` | `—` → `0.1.1` | 新增；beta<br>New; beta |
| INFRA | `pgterm` | `—` → `0.4.0` | 新增；beta<br>New; beta |
| INFRA | `pi-coding-agent` | `—` → `1.5.2` | 新增；保留完整上游运行时<br>New package; complete upstream runtime |
| INFRA | `pig` | `1.8.0` → `1.11.0` | 支持 Pigsty 4.6.0；内置 625 项扩展目录<br>Pigsty 4.6.0 support; embedded catalog contains 625 available extensions. |
| INFRA | `postgrest` | `16.1` → `16.5` | 最低支持 PostgreSQL 14<br>Requires PostgreSQL 14 or newer. |
| INFRA | `prometheus` | `3.13.2` → `3.16.0` | TLS / Remote Write 更新<br>TLS / Remote Write changes |
| INFRA | `promtail` | `3.6.7` → `3.6.11` | 补齐 EOL 制品<br>EOL artifact backfill |
| INFRA | `pushgateway` | `1.11.3` → `1.11.4` | Both architectures; imported locally |
| INFRA | `rainfrog` | `0.4.3` → `0.4.7` | Repacked for both architectures |
| INFRA | `rclone` | `1.75.0` → `1.76.0` | Repacked for both architectures |
| INFRA | `redis-exporter` | `1.89.0` → `1.97.0` | 支持 Redis 8 KEYSIZES<br>Redis 8 KEYSIZES |
| INFRA | `rust-toolchain` | `1.97.1` → `1.99.1` | 官方签名与双架构 ELF ABI 检查<br>Upstream signatures and dual-architecture ELF ABI checks passed; imported locally |
| INFRA | `rustfs` | `1.0.0-rc.1` → `1.0.5` | 保留仓库软件包，非 MINIO 模块后端<br>Available as an optional repository package; not a MINIO module backend. |
| INFRA | `sabiql` | `1.15.1` → `3.0.3` | 新增 MySQL 支持；需 Oracle MySQL CLI 8.4<br>Repacked for both architectures |
| INFRA | `sealos` | `5.0.1` → `5.1.1` | 官方原包；源码采用 Sealos Sustainable Use License<br>Official packages; upstream source uses the Sealos Sustainable Use License. |
| INFRA | `seaweedfs` | `4.41` → `4.53` | 包版本 `4.53.0`<br>Package version: 4.53.0 |
| INFRA | `silo` | `20260806000000.0.0` → `20261112000000.0.0` | 正式版原生包（`1PGSTY`），内嵌 Console 2.7.2<br>Native release packages, revision 1PGSTY, with Console 2.7.2 embedded. |
| INFRA | `silo-console` | `—` → `2.7.2` | 新增独立控制台原生包，与 Silo 20261112 配套<br>New standalone console package, paired with Silo 20261112. |
| INFRA | `sow` | `0.3.0` → `0.7.1` | 旧 0.3/0.4 workspace 升级需显式迁移<br>Existing 0.3/0.4 workspaces require an explicit migration. |
| INFRA | `sql-studio` | `0.1.51` → `0.1.53` | Dual-architecture RPM/DEB built |
| INFRA | `stalwart` | `0.16.17` → `1.1.0` | 1.x 大版本更新；0.16.x 需迁移<br>Major update to 1.x; migration required from 0.16.x. |
| INFRA | `tailcat` | `—` → `0.7.0` | 官方发布 tarball 构建<br>Verified and built dual-architecture RPM/DEB |
| INFRA | `timescaledb-tools` | `0.19.0` → `0.19.1` | tune `0.19.1` + parallel-copy `0.13.2`；Go 1.27.4 源码构建<br>tune 0.19.1 + parallel-copy 0.13.2; Go 1.27.4 source builds |
| INFRA | `uv` | `0.12.3` → `0.13.7` |  |
| INFRA | `v2ray` | `5.52.0` → `5.53.0` | Dual-architecture RPM/DEB built |
| INFRA | `vector` | `0.57.0` → `0.61.0` | 官方原生 DEB/RPM<br>Official native DEB/RPM packages. |
| INFRA | `victoria-logs` / `vlogscli` / `vlagent` | `1.52.0` → `1.53.0` | 日志组件同步更新<br>Logs components updated together. |
| INFRA | `victoria-metrics` / `victoria-metrics-cluster` / `vmutils` | `1.149.0` → `1.156.0` | 单机、集群与 vmutils 同步更新<br>Single-node, cluster and utility packages updated together. |
| INFRA | `victoria-traces` | `0.10.0` → `0.13.0` | gRPC TLS 改为可选<br>gRPC TLS now opt-in |
| INFRA | `xray` | `26.3.27` → `26.11.9` | 安全与协议更新<br>Repacked for both architectures |
| PIG | `v1.8.1` | `v1.8.0` → `v1.8.1` | Go 1.27.1；CLI、仓库与构建安全加固<br>Go 1.27.1; CLI, repository and build safety improvements. |
| PIG | `v1.9.0` | `v1.8.1` → `v1.9.0` | Xray 客户端/服务端；仓库签名公钥；pgrx 0.19.3；目录 600<br>Xray client/server, repository signing keys, pgrx 0.19.3 and a 600-entry catalog. |
| PIG | `v1.10.0` – `v1.10.4` | `v1.9.0` → `v1.10.4` | PG 目标与恢复安全、Inventory 保真、分类别名修复；Go 1.27.3<br>Safer PG targets and recovery, inventory preservation, category aliases and Go 1.27.3. |
| PIG | `v1.11.0` | `v1.10.4` → `v1.11.0` | 适配 Pigsty v4.6.0；隔离内核分支配置、收紧备份恢复与清理边界；内置 625 项扩展目录<br>Pigsty 4.6.0 support, kernel-specific configuration isolation, stricter backup/recovery/cleanup boundaries and a 625-entry catalog. |
| UPSTREAM | `containerd.io` | - → `2.4.2-3` | 官方 RPM/DEB（拆分为独立 docker 仓库模块）<br>Official packages; separate docker repository module. |
| UPSTREAM | `docker-buildx-plugin` | - → `0.38.1` | 官方 RPM/DEB（独立 docker 仓库模块）<br>Official packages; separate docker repository module. |
| UPSTREAM | `docker-ce` | - → `29.9.2` | 官方 RPM/DEB（独立 docker 仓库模块）<br>Official packages; separate docker repository module. |
| UPSTREAM | `docker-ce-cli` | - → `29.9.2` | 官方 RPM/DEB（独立 docker 仓库模块）<br>Official packages; separate docker repository module. |
| UPSTREAM | `docker-ce-rootless-extras` | - → `29.9.2` | 官方 RPM/DEB（独立 docker 仓库模块）<br>Official packages; separate docker repository module. |
| UPSTREAM | `docker-compose-plugin` | - → `5.7.0` | 官方 RPM/DEB（独立 docker 仓库模块）<br>Official packages; separate docker repository module. |
| UPSTREAM | `nginx` | - → `1.31.8` | 官方 RPM/DEB（拆分为独立 nginx 仓库模块）<br>Official packages; separate nginx repository module. |
| UPSTREAM | `nginx-module-acme` | - → `1.31.8+0.4.1` | 官方 RPM/DEB（独立 nginx 仓库模块）<br>Official packages; separate nginx repository module. |
{.wide .expand}

### 离线包、验证与下载 / Offline packages and validation {#v460-offline}

本次提供 **14 个完整 `.tgz` 离线包**，每包小于 **2 GiB**，无需分卷拼接；另有源码包、包清单、离线说明与校验清单。每份离线包内含已索引的本地仓库、`repo_complete` 校验记录及相同的 `pigsty-v4.6.0.tgz` 源码。
The release provides **14 complete `.tgz` offline archives**, each below **2 GiB**, with no reassembly required. Each contains an indexed local repository, `repo_complete` checksums and the same `pigsty-v4.6.0.tgz` source archive. Source, package manifests, offline notes and checksum files are attached separately.

| 系统 / OS | x86_64（GiB） | ARM64（GiB） | 完整离线部署 / Full offline deployment |
|:---|---:|---:|:---|
| EL 9 | 1.917 | 1.775 | 通过 / PASS |
| EL 10 | 1.942 | 1.795 | 通过 / PASS |
| Debian 12 | 1.753 | 1.599 | 通过 / PASS |
| Debian 13 | 1.781 | 1.625 | 通过 / PASS |
| Ubuntu 22.04 | 1.765 | 1.631 | 通过 / PASS |
| Ubuntu 24.04 | 1.774 | 1.639 | 通过 / PASS |
| Ubuntu 26.04 | 1.782 | 1.649 | 通过 / PASS |
{.wide .expand}

**验证结果 / Validation results**

- **14/14 全新 VM 完整通过**：初始没有 Ansible、Pigsty 源码目录或本地仓库；隔离外网、宿主机代理及其他 VM 服务，每台独立使用原始 `rich` 模板完成引导、配置与部署。正式 Ansible 部署的 `failed`、`unreachable`、`ignored`、`rescued` 均为 **0**。
- **14/14 fresh-VM installations passed:** no preinstalled Ansible, Pigsty checkout or local repository; external access, host proxies and other guest services were blocked. Every VM independently ran the stock `rich` template. Real Ansible deployments finished with **zero failed, unreachable, ignored or rescued tasks**.
- PostgreSQL 18 主库、`vector` / `postgis` / `timescaledb` / `pg_wait_sampling`、16 项核心服务、HTTP 健康接口及写入 Silo 的 pgBackRest 全量备份均通过；无误装 PG14、HDFS/Java、OneSparse/GraphBLAS/LAGraph 或重复 PostGIS 分支。
- Checks passed for the PG18 primary, the four rich extensions, 16 core services, HTTP health endpoints and a full pgBackRest backup to Silo. No unintended PG14, HDFS/Java, OneSparse/GraphBLAS/LAGraph or duplicate PostGIS branch was installed.
- 所有归档通过 gzip/tar 完整性、归档内文件与包成员、架构、嵌入源码及传输后的 SHA-256 校验；APT/DNF 还通过仅使用本地仓库、空安装状态的依赖闭包检查。EL10 离线包使用与 Rocky 10.2 匹配的 EPEL 10.2 快照。
- Archive integrity, file/package membership, architecture, embedded source and transferred SHA-256 digests were verified. APT/DNF dependency closure also passed against an empty installed state using only the local repository. EL10 archives use an EPEL 10.2 snapshot matching Rocky 10.2.
- 冷启动的 Ansible `--check` 仍受尚未生成 CA CSR 文件的限制；该限制不影响实际部署。验证范围是 `rich` 已启用模块，未执行注释中的可选应用示例。
- Cold-start Ansible `--check` remains limited by the not-yet-generated CA CSR; real deployment passes. Validation covers the enabled rich modules, not commented optional application examples.

**源码与标签 / Source archive and tag**

安装请使用 Release 附件 **`pigsty-v4.6.0.tgz`** 或离线包内嵌的同名源码。它们基于标签提交 `d71d9de86bf63aa4aa2886baeb542af66dbdfba6`，额外包含完整目标集合求解器与重新生成的包分组修复。这些修复尚未提交，标签未移动，因此 GitHub 自动生成的 **Source code (zip/tar.gz)** 不包含这些修复。标签比较链接仅描述已提交部分。
Use the attached **`pigsty-v4.6.0.tgz`**, or its identical embedded copy, for installation. It is based on tag commit `d71d9de86bf63aa4aa2886baeb542af66dbdfba6` and additionally includes the complete-set dependency solver and regenerated package maps. These fixes remain uncommitted and the tag has not moved, so GitHub's automatic **Source code (zip/tar.gz)** archives do not contain them. The tag comparison covers only committed changes.

源码包 SHA-256 / Source archive SHA-256：

```text
6b4a54b52c23bb56753d5d7352582a0a5f78339c12535a56ad263c16f6dca21b
```

下载同一发布页的 `SHA256SUMS`，在离线包所在目录校验：
Download `SHA256SUMS` from the same release and verify the files in your download directory:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

完整安装步骤参见 [离线安装](/docs/setup/offline/)；精确文件列表与平台差异见 `PACKAGE-MANIFEST.json`、`OFFLINE-NOTES.txt`。
See the [offline installation guide](https://pigsty.io/docs/setup/offline/) for the installation workflow, and `PACKAGE-MANIFEST.json` / `OFFLINE-NOTES.txt` for exact contents and platform differences.


------

## v4.5.0

Pigsty v4.5.0 是一个以新试点模块、可替换数据服务、集群身份编排、可观测性和软件供应链为重点的功能版本。
它引入 Kafka KRaft 与 MySQL 8.4 模块，为 REDIS 增加 Valkey 引擎，将 MINIO 模块收敛到 Silo，并把已打包扩展目录从 531 个推进到 575 个。
该版本发布时的完整源码差异见 [`v4.4.0...v4.5.0`](https://github.com/pgsty/pigsty/compare/v4.4.0...v4.5.0)。下文软件包、扩展与模板数量均为发布时快照。

**亮点特性**

- **575 个扩展**：相比 v4.4.0 的 531 项，当前目录新增 46 项、移除 2 项，净增 44 项；现有 575 个扩展、406 个非 contrib 主软件包族。RPM/DEB 覆盖差异继续按平台记录。
- **Kafka KRaft 模块**：新增 Pigsty 原生 Kafka 编排，支持多集群、动态成员加入与退役、SCRAM/TLS、安全轮转、监控指标和 Grafana 仪表盘。
- **MySQL 8.4 模块**：新增单机与三节点 InnoDB Cluster、MySQL Router、XtraBackup、用户与数据库置备、监控告警和幂等协调能力。
- **Valkey 与 Silo**：REDIS 模块新增 `redis_type: valkey`；MINIO 模块在最终源码中仅接受 `minio_type: silo`。本周期曾开发的 RustFS 集成已在候选基线前完整撤回。
- **51 个独立配置模板**：在 v4.4.0 的 48 个独立模板基础上新增 `demo/kafka`、`demo/mysql` 与八节点 `ha/octo` 仿真模板；另保留 `conf/app/supa.yml` → `../supabase.yml` 兼容软链接。
- **更安全的集群身份编排**：PGSQL、REDIS、MINIO、KAFKA 及 MYSQL 的初始化剧本，以及除 `mysql-rm.yml` 外的对应移除剧本，都会按显式集群身份跳过无关主机；`mysql-rm.yml` 则对任何误选主机失败关闭。etcd 委派和 DBSU 密钥交换也改用实际集群成员。
- **可观测性与供应链**：Grafana 仪表盘重导出为 Dashboard API v2，MinIO/Silo 改采 Metrics V3；本地仓库由 SOW 原子生成，不再写入伪造的 ModuleMD 元数据。
- **内核与工具链更新**：完善 PostgreSQL 19 Beta 模板的 pgBackRest 支持，启用 Percona PostgreSQL TDE 集群模式，修正 IvorySQL 初始化与 WAL 压缩，并更新 PostgreSQL 扩展包映射、Exporter 与构建工具链。

**新模块与数据服务**

- [Kafka 模块](/docs/kafka/) 采用节点状态为权威源的动态 KRaft 编排，可在同一清单中管理一个或多个集群，也可裸跑 `kafka.yml`；不完整的 `--limit` 会被拒绝。破坏性的 `kafka-rm.yml` 则强制要求非空 `-l/--limit`，并在任何停服前校验安全的绝对数据目录以及部分退役所需的幸存 Broker/Controller 锚点。节点保存权威 manifest/secrets，支持动态控制器加入、Broker 准入、成员退役、故障节点三步替换、SCRAM-SHA-512/TLS、凭据与证书轮换，以及带自测的分区健康门禁。
- [MySQL 试点模块](/docs/mysql/) 面向固定的 MySQL 8.4 LTS 平台，支持一节点独立实例或三节点 InnoDB Cluster；包括 MySQL Shell/Router、XtraBackup 定时全量备份、TLS、账户与数据库置备、主键策略检查、保守成员移除和幂等协调能力。
- REDIS 模块保留 `redis` 默认引擎，同时可通过 `redis_type: valkey` 部署 Valkey；服务单元改用 `Type=notify`，启动超时扩展到 1800 秒，并加强拓扑校验、密码处理、标签化移除语义和重建保护。
- MINIO 模块现在部署并且只部署 Silo；`minio_type` 仍作为扩展点保留，但当前唯一合法值是 `silo`。启动流程通过 systemd Invocation ID 与 `ActiveState=active` 确认本次重启成功，默认最多等待约 600 秒，再执行 Silo 自带的集群健康检查。Infra 软件包线新增 `silo` 与 `mcli`，继续沿用 S3/Admin API、`/minio/*` 路由、`MINIO_*` 环境变量和磁盘格式。
- 对象存储拓扑按 `minio_cluster` 聚合，清单分组名可与集群标识不同，同一清单也可声明多个对象存储集群；每个集群还应使用不同的 `minio_alias`、`minio_domain` 与 `minio_endpoint`，避免在 INFRA 节点覆盖共享客户端别名。`demo/minio` 已显式选择 Silo，并把本地仓库裁剪为 `infra,node` 模块。
- 独立 FERRET 模块由 [PostgreSQL Mongo 模式](/docs/conf/mongo/) 与 [FerretDB Docker APP](/docs/app/ferretdb/) 取代；PostgreSQL 负责 DocumentDB 数据层，Docker Compose 负责 FerretDB 协议层。

**编排、安全与工具链**

- `deploy.yml`、`slim.yml` 以及 PGSQL、REDIS、MINIO、KAFKA、MYSQL 的初始化剧本现在根据对应的 `*_cluster` 身份跳过无关主机；PGSQL、REDIS、MINIO 与 KAFKA 的移除剧本同样处理。MySQL 移除是有意的例外：`mysql-rm.yml` 不跳过无身份主机，而是在 `mysql_rm_check` 失败关闭。所有进入角色的目标仍会执行内部身份校验。
- PGSQL 配置、PITR 与移除流程仅在规范的 `etcd` 分组存在且至少有一个成员时才委派，不再在缺少 etcd 目标时静默落到本机；DBSU SSH 密钥按实际 `pg_cluster_members` 交换，可正确覆盖 Citus 等跨清单组拓扑。
- PGSQL 的 PITR 与移除流程现在只删除以 `/<cluster>/` 为界的 etcd 子树，避免集群名称互为前缀时误删相邻集群元数据；初始 pgBackRest 备份也只在备份命令成功后写入 `/etc/pgbackrest/initial.done`。
- HAProxy 采用 `/etc/haproxy/haproxy.cfg` 与 `/etc/haproxy/conf.d` 的固定布局，并使用上游 master-worker 模式、master socket 与 `Type=notify`；dnsmasq 改用动态绑定，同时本地回答私网反向解析，可处理晚于 INFRA 初始化加入的节点地址。
- Pigsty 管理的渲染后 systemd 单元统一放在 `/etc/systemd/system`，敏感配置和特权文件权限进一步收紧；移除流程会先停服务，再进入数据清理阶段。
- REPO 与 CACHE 角色改用 `sow create --pigsty` 原子生成 RPM/APT 元数据及 SHA-256 `repo_complete` 标记，不再生成伪造的 ModuleMD 元数据；`pg_id` 的集群规模比较也改为显式整数，以兼容较旧 Ansible。
- RPM Exporter 包名由下划线形式统一为连字符形式，例如 `node_exporter` → `node-exporter`；同时修复 Debian 仓库名与 PGDG YUM 扩展包名映射。
- 针对不同系统版本选择 tuned 配置目录：EL 10、Debian 13 与 Ubuntu 26 使用 `/etc/tuned/profiles`，EL 8/9、Debian 12 与 Ubuntu 22/24 继续使用 `/etc/tuned`；Debian/Ubuntu 安装包时还会阻止 Silo、Redis/Valkey 及遗留日志服务被软件包脚本提前启动。
- 中国区域的软件源路由完成一次系统性刷新：操作系统、Docker、Grafana、Percona、受支持的 MongoDB APT 与 uv/PyPI 路径优先使用腾讯云；EL 与 Docker 条目按平台保留华为云、阿里云回退，MySQL/Kubernetes 使用中科大镜像，ClickHouse 使用华为云。MongoDB RPM 不再声明已经不可用的中国区替代地址；每个平台的最终选择仍以 `roles/node_id/vars/<os>.<arch>.yml` 为准。
- Docker 镜像更新到 Debian 13.6 并标记 v4.5.0；Vagrant 新增 `root_disk`，默认 64 GiB、构建矩阵 128 GiB，并支持固定 Box 版本，新增八节点 `ha/octo` 实验环境。`docker/Makefile` 的数据目录固定为 `./data`，`make purge` 会直接删除该目录。
- GitHub Actions 的 checkout、CodeQL、Docker build/login 与 Cosign 动作批量升级；发布、引导、安装和校验脚本同步收紧文件与参数处理。发布归档现在从 `conf/meta.yml` 生成顶层 `pigsty.yml`，纳入 Kafka/MySQL 剧本并移除旧 Mongo 剧本。
- 源码中的 Cosign 工作流要求从 `main` 分支发起，仅处理 `pigsty-<tag>.tgz`。GitHub 发布页面另外提供源码、14 个离线包与 `checksums` 的 GPG 分离签名，共 32 个上传资产；下载与校验见 [**离线安装**](/docs/setup/offline/)。构建机矩阵与 `conf/build/oss.yml` 对齐为 EL 9/10、Debian 12/13、Ubuntu 22/24/26。

**可观测性**

- 使用 Pig/Grafana 工具重导出整套仪表盘为 Dashboard API v2；新增 4 个 Kafka 与 5 个 MySQL 仪表盘，并更新节点、PostgreSQL、Redis 与 Infra 仪表盘的链接、变量和布局。
- MinIO/Silo 的 Overview 与 Instance 仪表盘迁移到 Metrics V3；Victoria 抓取统一使用 `/minio/metrics/v3` 根端点，并丢弃带非空 `bucket` 标签的高基数样本。
- `pg_exporter` 配置升级到 1.4.0，并修复 1.4.1 `pg_subrel` 查询产生重复时间序列的问题；PG19 新增 `pg_sub_19`、`pg_recovery_state`、`pg_wal_19`、`pg_lock_stat` 与 `pg_vacuum_score` 采集器，PG10+ 新增 `pg_xact_age` 事务年龄直方图，同时补齐复制槽 `idle_timeout` 与 WAL Receiver `connecting` 状态编码。Kafka JMX/协议 Exporter 与 MySQL Exporter 也纳入统一目标和告警规则。

**PostgreSQL 内核与扩展软件包**

- PostgreSQL 19 beta3 模板补齐 pgBackRest 软件包与备份支持。
- 四套标准 Patroni 模板为 PostgreSQL 18.6 加入 `output_plugin_libraries: 'pgoutput, test_decoding, wal2json'` 逻辑解码插件白名单；Patroni 会在不支持该参数的旧 PostgreSQL 版本上过滤它。
- Percona PostgreSQL 18 TDE 模式改为集群模式，继续使用 Pigsty 私有前缀包避免与原生 PostgreSQL 冲突。
- IvorySQL 补齐默认数据库初始化，并在工作负载模板中启用兼容的 WAL 压缩设置。
- PostgreSQL 事实加载器、各平台 `package_map` 与默认扩展组同步刷新，补齐缺失包并修正 PGDG/YUM 命名。以 v4.4.0 对应的 PIG v1.5.1 目录与当前目录做名称集合比较，共新增 46 项、移除 2 项：

  - 新增 32 个主扩展：`argm`, `cat_tools`, `cron_utils`, `fbsql`, `oidc_validator`, `online_advisor`, `pg_cjk_parser`, `pg_column_tetris`, `pg_describe`, `pg_disorder`, `pg_fts`, `pg_jieba`, `pg_kpart`, `pg_lake`, `pg_local_cache`, `pg_mentat`, `pg_oidc_validator`, `pg_policy`, `pg_roast`, `pg_tiktoken_c`, `pg_turbovec`, `pg_vault_tde`, `pgcontext`, `pgfr_record`, `pgmemento`, `pgmonitor`, `pgsqlmock`, `pgwasm`, `plruby`, `plx`, `postbis`, `qdgc`。
  - 随上述软件包新增 13 个子扩展：`hstore_plruby`, `jsonb_plruby`, `ltree_plruby`, `pg_extension_base`, `pg_extension_updater`, `pg_lake_copy`, `pg_lake_engine`, `pg_lake_iceberg`, `pg_lake_table`, `pg_map`, `pgcontext_pgvector`, `pgfr_analyze`, `qdgc_postgis`。
  - 新增 1 个 PGDG 扩展：`pg_statviz`；其软件包从默认安装组隐藏，但扩展仍属于在线目录。
  - 移除 2 个目录项：`pg_analytics`, `spat`。因此总数从 531 增至 575，净增 44。

- 累计关键升级包括 `citus` 14.2.0、`pg_search` 0.25.2、`timescaledb` 2.29.1、`vector` 0.8.6、`documentdb` 0.114、`pg_partman` 5.5.0、`pgmnemo` 0.16.1、`plpgsql_check` 2.10.4、`provsql` 1.12.0 与 `pgbson` 2.1.0，并为大量 Rust 扩展切换到 pgrx 0.19.1。
- 扩展包的完整构建记录与平台差异见下方合并表及原始 [RPM 变更日志](/docs/repo/pgsql/rpm/)、[DEB 变更日志](/docs/repo/pgsql/deb/)；当前目录页可见 [`pg_local_cache`](/ext/e/pg_local_cache/) 与 [`pg_policy`](/ext/e/pg_policy/) 等新增项。日志日期反映软件包批次，不宜与当前 CSV 的 `mtime` 逐项等同。
- `pg_statviz` 在 [`db/reload.sql`](https://github.com/pgsty/pgext/blob/main/db/reload.sql) 中只被排除出默认安装组；在线目录仍保留其详情、平台覆盖与包名差异。

**扩展软件包更新记录**

下表合并 v4.4.0 发布后的 [RPM 变更日志](/docs/repo/pgsql/rpm/) 与 [DEB 变更日志](/docs/repo/pgsql/deb/)，按“批次 + 扩展名”对齐后共 231 行。RPM 与 DEB 完全相同的记录合并展示；版本或说明不同时分别列出。版本未变化仍表示重构建、包名、许可证元数据或平台覆盖发生变化。

扩展日志在 7 月 10 日后的首个批次为 7 月 24 日；该批次原文覆盖 7 月 7–24 日且没有逐项日期，因此这里完整纳入该批次，以免遗漏发布后的 pgrx 重构建与软件包矩阵修复。“仅 RPM”或“仅 DEB”只表示另一份变更日志中没有同批同名记录。

| 批次       | 扩展                      | 版本变化                                         | 说明                                                                                                                                           |
|:-----------|:--------------------------|:-------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------|
| 2026-08-14 | `asn1oid`                 | 仅 RPM：`1.6` → `1.6`                            | 许可证元数据：`GPL-3.0-or-later`；r2；PG14-18                                                                                                  |
| 2026-08-14 | `emailaddr`               | `0` → `0`                                        | 许可证元数据：`LicenseRef-Upstream-No-License`；r3；PG14-18                                                                                    |
| 2026-08-14 | `explain_ui`              | `0.0.2` → `0.0.2`                                | 许可证元数据：`LicenseRef-Upstream-No-License`；r4；PG14-18                                                                                    |
| 2026-08-14 | `numeral`                 | 仅 RPM：`1.3` → `1.3`                            | 许可证元数据：`GPL-2.0-or-later`；r6；PG14-18                                                                                                  |
| 2026-08-14 | `oidc_validator`          | `0.1.0` → `0.1.0`                                | Rust 模块；`LicenseRef-Upstream-No-License`；r2；PG18                                                                                          |
| 2026-08-14 | `pg_failover_slots`       | `1.2.1` → `1.2.1`                                | 许可证元数据：`PostgreSQL`；r2；需预加载；PG14-18                                                                                              |
| 2026-08-14 | `pg_geohash`              | `1.0` → `1.0`                                    | 许可证元数据：`MIT`；r4；修复 SQL 文件名与目标 PG ABI；PG14-18                                                                                 |
| 2026-08-14 | `pg_oidc_validator`       | `0.2` → `1.1.0`                                  | RPM：PG18 OAuth 校验模块；新增 `discovery_url_override`；仅 EL10<br>DEB：PG18 OAuth 校验模块；新增 `discovery_url_override` 与 GSSAPI 构建依赖 |
| 2026-08-14 | `pg_relation_sql`         | `-` → `0.2.2`                                    | RPM：独立 SQL；不支持 `CREATE EXTENSION`；noarch；PG14-18<br>DEB：独立 SQL；不支持 `CREATE EXTENSION`；Architecture: all；PG14-18              |
| 2026-08-14 | `pg_summarize`            | `0.0.1` → `0.0.1`                                | 许可证元数据：`LicenseRef-Upstream-No-License`；r6；PG14-18                                                                                    |
| 2026-08-14 | `pg_when`                 | `0.1.9` → `0.1.10`                               | GitHub/PGXN 同一发行版；上游 pgrx 0.18.1，打包使用 0.19.1；PG14-18                                                                             |
| 2026-08-14 | `pre_prepare`             | 仅 RPM：`0.9` → `0.9`                            | 许可证元数据：`PostgreSQL`；r2；PG14-18                                                                                                        |
| 2026-08-14 | `smlar`                   | `1.0` → `1.0`                                    | 许可证元数据：`LicenseRef-Upstream-No-License`；r2；PG14-18                                                                                    |
| 2026-08-14 | `unit`                    | `7.10` → `7.10`                                  | 许可证元数据：`GPL-3.0-or-later`；r7；PG14-18                                                                                                  |
| 2026-08-12 | `biscuit`                 | `2.4.3` → `3.0.0`                                | PG16-18；2.x 索引需 REINDEX                                                                                                                    |
| 2026-08-12 | `cat_tools`               | `-` → `0.3.0`                                    | 纯 SQL；PG14-18                                                                                                                                |
| 2026-08-12 | `citus`                   | `14.1.0` → `14.2.0`                              | 含 citus_columnar；PG16-18                                                                                                                     |
| 2026-08-12 | `pg_clickhouse`           | `0.3.2` → `0.10.0`                               | PG14-18                                                                                                                                        |
| 2026-08-12 | `pg_describe`             | `-` → `1.0.0`                                    | PG17-18                                                                                                                                        |
| 2026-08-12 | `pg_disorder`             | `-` → `0.1.0`                                    | PG14-18                                                                                                                                        |
| 2026-08-12 | `pg_local_cache`          | `-` → `1.3.0`                                    | PG14-18；需预加载；仅单主                                                                                                                      |
| 2026-08-12 | `pg_mentat`               | `-` → `1.5.7`                                    | PG14-18                                                                                                                                        |
| 2026-08-12 | `pg_policy`               | `-` → `0.1.0`                                    | 纯 SQL；PG14-18                                                                                                                                |
| 2026-08-12 | `pg_rational`             | `0.0.2` → `0.0.3`                                | RPM：PIGSTY；PG14-18<br>DEB：PGDG；PG14-18                                                                                                     |
| 2026-08-12 | `pg_readme`               | `0.7.0` → `0.7.1`                                | RPM：目录 0.7.1；RPM 仍为 PGDG 0.7.0<br>DEB：含 pg_readme_test_extension；PG14-18                                                              |
| 2026-08-12 | `pg_search`               | `0.25.0` → `0.25.2`                              | PG15-18；pgrx 0.19.1；需预加载                                                                                                                 |
| 2026-08-12 | `pg_squeeze`              | `1.9.2` → `1.9.4`                                | PGDG；PG14-18                                                                                                                                  |
| 2026-08-12 | `pg_statviz`              | RPM：`-` → `0.9`<br>DEB：`-` → `1.1`             | RPM：PGDG；PG14-16，另有 EL10 PG18；无 PG17；非默认包组<br>DEB：PGDG；PG14-18（U22 除外）；非默认包组                                          |
| 2026-08-12 | `pg_turbovec`             | `-` → `1.29.0`                                   | PG14-18；pgrx 0.19.1                                                                                                                           |
| 2026-08-12 | `pg_uuid_v8`              | `1.0.0` → `1.1.0`                                | PG14-18；含 1.0 至 1.1 升级脚本                                                                                                                |
| 2026-08-12 | `pg_vault_tde`            | `-` → `1.7.0`                                    | RPM：PG17-18；仅 EL9/10；需预加载<br>DEB：PG17-18；需预加载                                                                                    |
| 2026-08-12 | `pgbson`                  | `2.0.4` → `2.1.0`                                | RPM：RPM 包名 postgresbson；PG14-18<br>DEB：源码包 postgresbson；PG14-18                                                                       |
| 2026-08-12 | `pgmnemo`                 | `0.15.0` → `0.16.1`                              | PG17-18                                                                                                                                        |
| 2026-08-12 | `plpgsql_check`           | `2.10.3` → `2.10.4`                              | PG14-18                                                                                                                                        |
| 2026-08-12 | `plruby`                  | `-` → `2.5.0`                                    | 含 jsonb_plruby、hstore_plruby、ltree_plruby；PG14-18                                                                                          |
| 2026-08-12 | `polardb-17`              | `17.10.1.0-1PIGSTY` → `17.10.1.0-2PGSTY`         | 重构建；PG17                                                                                                                                   |
| 2026-08-12 | `polarstore`              | `1.2.42-1PIGSTY` → `1.2.42-2PGSTY`               | 重构建                                                                                                                                         |
| 2026-08-12 | `provsql`                 | `1.11.0` → `1.12.0`                              | PG14-18                                                                                                                                        |
| 2026-08-12 | `q3c`                     | RPM：`2.0.2` → `2.0.5`<br>DEB：`2.0.4` → `2.0.5` | RPM：PGDG；PIGSTY 仍为 2.0.2；PG14-18<br>DEB：PGDG；PG14-18                                                                                    |
| 2026-08-12 | `timescaledb`             | `2.29.0` → `2.29.1`                              | PG16-18                                                                                                                                        |
| 2026-08-12 | `vector`                  | `0.8.6` → `0.8.6`                                | PGDG 仓库刷新；PG14-18                                                                                                                         |
| 2026-08-12 | `zlog`                    | `1.2.18-1PIGSTY` → `1.2.18-2PGSTY`               | 重构建                                                                                                                                         |
| 2026-07-30 | `emaj`                    | RPM：`-` → `5.0.0`<br>DEB：`4.7.1` → `5.0.0`     | RPM：包名改为 `e-maj`；Provides/Obsoletes `emaj`；r2<br>DEB：PG14-18                                                                           |
| 2026-07-30 | `graph`                   | `0.1.8` → `1.0.0`                                | pggraph；PG14-18；pgrx 0.19.1                                                                                                                  |
| 2026-07-30 | `nominatim_fdw`           | `2.0.0` → `2.1.0`                                | PG14-18                                                                                                                                        |
| 2026-07-30 | `numeral`                 | 仅 RPM：`1.3` → `1.3`                            | 包名改为 `postgresql-numeral`；Provides/Obsoletes `numeral`；r3                                                                                |
| 2026-07-30 | `pg_ai_query`             | 仅 RPM：`0.1.1` → `0.1.1`                        | 仅 EL9/10（GCC 13/OpenSSL 3）；r2 尚未入库                                                                                                     |
| 2026-07-30 | `pg_column_tetris`        | `-` → `0.1.0`                                    | 纯 SQL；PG14-18                                                                                                                                |
| 2026-07-30 | `pg_net`                  | `0.20.5` → `0.20.5`                              | RPM：EL8/9：0.9.2；EL10：0.20.5；r3 尚未入库<br>DEB：D12/D13/U24/U26：0.20.5；U22：0.9.2；r2 尚未入库                                          |
| 2026-07-30 | `pg_partman`              | RPM：`5.4.0` → `5.5.0`<br>DEB：`5.4.2` → `5.5.0` | RPM：PG14-18<br>DEB：使用 `postgresql-PGVERSION-partman` 包名                                                                                  |
| 2026-07-30 | `pg_search`               | `0.24.3` → `0.25.0`                              | PG15-18；pgrx 0.19.1；新增 pgvector/OpenBLAS 依赖                                                                                              |
| 2026-07-30 | `pgcontext`               | `-` → `0.2.0`                                    | PG17-18；pgrx 0.19.1；可选 pgvector 兼容桥                                                                                                     |
| 2026-07-30 | `pgedge`                  | 仅 RPM：`18.4` → `18.4`                          | PG15-18 ABI 修复；r2 尚未入库                                                                                                                  |
| 2026-07-30 | `pgmnemo`                 | `0.13.0` → `0.15.0`                              | PG17-18；依赖 pgvector >= 0.7.0                                                                                                                |
| 2026-07-30 | `pgmp`                    | `-` → `1.0.6`                                    | PG14-18；依赖 GMP                                                                                                                              |
| 2026-07-30 | `pgpcre`                  | 仅 RPM：`0.20190509` → `0.20190509`              | 仅 EL8/9；r2 尚未入库                                                                                                                          |
| 2026-07-30 | `pgwasm`                  | `-` → `0.1.0`                                    | PG14-18                                                                                                                                        |
| 2026-07-30 | `plpgsql_check`           | `2.10.1` → `2.10.3`                              | PG14-18；预加载改为可选                                                                                                                        |
| 2026-07-30 | `postbis`                 | `-` → `1.0`                                      | PG14-18 兼容补丁；r2                                                                                                                           |
| 2026-07-30 | `qdgc`                    | `-` → `0.1.0`                                    | PG14-18；包含 qdgc_postgis                                                                                                                     |
| 2026-07-30 | `rdf_fdw`                 | `2.6.0` → `2.7.0`                                | PG14-18                                                                                                                                        |
| 2026-07-30 | `timescaledb`             | `2.28.3` → `2.29.0`                              | PG16-18                                                                                                                                        |
| 2026-07-30 | `uri`                     | 仅 RPM：`1.20251029` → `1.20251029`              | 包名改为 `pguri`；Provides/Obsoletes `pg_uri`；r2                                                                                              |
| 2026-07-30 | `vector`                  | `0.8.5` → `0.8.6`                                | PG14-18；0.8.6 尚未入库                                                                                                                        |
| 2026-07-30 | `pg_rewrite`              | 仅 DEB：`2.0.0` → `2.2`                          | 包名改为 `postgresql-PGVERSION-pg-rewrite`；PG14-18                                                                                            |
| 2026-07-30 | `pgactive`                | 仅 DEB：`2.1.7` → `2.1.7`                        | 修复 PG14-18 构建；r2 尚未入库                                                                                                                 |
| 2026-07-30 | `pgzint`                  | 仅 DEB：`-` → `0.2.0`                            | 仅 D13/U26；依赖 Zint >= 2.14；尚未入库                                                                                                        |
| 2026-07-30 | `timeseries`              | 仅 DEB：`0.2.1` → `0.2.1`                        | 修正 partman/cron 推荐依赖与文档；r3                                                                                                           |
| 2026-07-24 | `argm`                    | `-` → `1.1.1`                                    | PG14-18                                                                                                                                        |
| 2026-07-24 | `cron_utils`              | `-` → `0.1.0`                                    | 纯 SQL；PG14-18                                                                                                                                |
| 2026-07-24 | `fbsql`                   | `-` → `0.1.0`                                    | 依赖 PL/R；PG16-18                                                                                                                             |
| 2026-07-24 | `oidc_validator`          | `-` → `0.1.0`                                    | Rust OIDC；PG18                                                                                                                                |
| 2026-07-24 | `online_advisor`          | `-` → `1.0`                                      | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_cjk_parser`           | `-` → `0.1.0`                                    | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_extension_base`       | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_extension_updater`    | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_fts`                  | `-` → `0.2.0`                                    | PG17-18                                                                                                                                        |
| 2026-07-24 | `pg_jieba`                | `-` → `1.1.0`                                    | 包 2.0.1；SQL 1.1.0；PG14-18                                                                                                                   |
| 2026-07-24 | `pg_kpart`                | `-` → `1.0`                                      | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_lake`                 | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_lake_copy`            | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_lake_engine`          | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_lake_iceberg`         | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_lake_table`           | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_map`                  | `-` → `3.4`                                      | pg_lake 3.4；PG16-18；RPM 仅 EL9/10                                                                                                            |
| 2026-07-24 | `pg_oidc_validator`       | `-` → `0.2`                                      | Percona OIDC；PG18；DEB 全平台，RPM 仅 EL10                                                                                                    |
| 2026-07-24 | `pg_roast`                | `-` → `1.0`                                      | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_tiktoken_c`           | `-` → `1.1`                                      | PG14-18                                                                                                                                        |
| 2026-07-24 | `pgfr_analyze`            | `-` → `2.29.2`                                   | pg_flight_recorder；PG15-18                                                                                                                    |
| 2026-07-24 | `pgfr_record`             | `-` → `2.29.2`                                   | pg_flight_recorder；PG15-18                                                                                                                    |
| 2026-07-24 | `pgmemento`               | `-` → `0.7.4`                                    | 纯 SQL；PG14-18                                                                                                                                |
| 2026-07-24 | `pgmonitor`               | `-` → `2.2.0`                                    | PG14-18                                                                                                                                        |
| 2026-07-24 | `pgsqlmock`               | `-` → `1.0.1`                                    | PG14-18                                                                                                                                        |
| 2026-07-24 | `plx`                     | `-` → `1.3.1`                                    | PG14-18                                                                                                                                        |
| 2026-07-24 | `anon`                    | `3.1.1` → `3.1.3`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `block_copy_command`      | `0.1.5` → `0.1.5`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `convert`                 | `0.1.0` → `0.1.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `etcd_fdw`                | `0.0.1` → `0.0.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `explain_ui`              | `0.0.2` → `0.0.2`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `graph`                   | `0.1.7` → `0.1.8`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `jsonschema`              | `0.1.9` → `0.1.9`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_base58`               | `0.0.1` → `0.0.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_bestmatch`            | `0.0.2` → `0.0.2`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_cardano`              | `1.2.0` → `1.2.0`                                | pgrx 0.19.1；PG15-18                                                                                                                           |
| 2026-07-24 | `pg_command_fw`           | `0.1.0` → `0.1.0`                                | pgrx 0.19.1；PG15-18                                                                                                                           |
| 2026-07-24 | `pg_durable`              | `0.2.2` → `0.2.3`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_enigma`               | `0.5.0` → `0.5.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_eviltransform`        | `0.0.2` → `0.0.4`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_graphql`              | `1.6.1` → `1.6.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_idkit`                | `0.4.0` → `0.4.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_jsonschema`           | `0.3.4` → `0.3.4`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_kazsearch`            | `2.2.0` → `2.3.0`                                | pgrx 0.19.1；PG16-18                                                                                                                           |
| 2026-07-24 | `pg_later`                | `0.4.0` → `0.4.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_mooncake`             | `0.2.0` → `0.2.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_parquet`              | `0.5.1` → `0.5.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_pinyin`               | `0.0.4` → `0.0.5`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_polyline`             | `0.0.1` → `0.0.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_render`               | `0.1.3` → `0.1.3`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_rrf`                  | `0.0.3` → `0.0.3`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_search`               | `0.24.0` → `0.24.3`                              | pgrx 0.19.1；PG15-18                                                                                                                           |
| 2026-07-24 | `pg_session_jwt`          | `0.5.0` → `0.5.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_smtp_client`          | `0.2.1` → `0.2.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_strict`               | `1.0.5` → `1.0.5`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_summarize`            | `0.0.1` → `0.0.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_tiktoken`             | `0.0.1` → `0.0.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_tokenizer`            | `0.1.1` → `0.1.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pg_trickle`              | `0.81.0` → `0.81.0`                              | pgrx 0.19.1；PG18                                                                                                                              |
| 2026-07-24 | `pg_when`                 | `0.1.9` → `0.1.9`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pgdd`                    | `0.6.1` → `0.6.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pglinter`                | `2.0.0` → `2.0.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pglite_fusion`           | `0.0.6` → `0.0.6`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pgmqtt`                  | `0.3.0` → `0.4.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pgrdf`                   | `0.6.4` → `0.6.20`                               | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pgsmcrypto`              | `0.1.1` → `0.1.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `pgx_ulid`                | `0.2.3` → `0.2.3`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `plprql`                  | `18.0.1` → `18.0.1`                              | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `timescaledb_toolkit`     | `1.23.0` → `1.23.0`                              | pgrx 0.19.1；PG15-18                                                                                                                           |
| 2026-07-24 | `typeid`                  | `0.3.0` → `0.3.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `tzf`                     | `0.3.0` → `0.3.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `vchord`                  | `1.1.1` → `1.1.1`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `vchord_bm25`             | `0.3.0` → `0.3.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `vectorize`               | `0.26.2` → `0.26.2`                              | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `vectorscale`             | `0.9.0` → `0.9.0`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `wrappers`                | `0.6.1` → `0.6.2`                                | pgrx 0.19.1；PG14-18                                                                                                                           |
| 2026-07-24 | `age`                     | 仅 RPM：`1.7.0` → `1.8.0`                        | PG18：1.8.0-rc0；PG17：1.7.0                                                                                                                   |
| 2026-07-24 | `babelfishpg_tsql`        | `5.5.0` → `5.4.0`                                | 目录修正为 5.4.0；PG17-18                                                                                                                      |
| 2026-07-24 | `biscuit`                 | `2.4.1` → `2.4.3`                                | 包 2.4.3；SQL 2.4.1；PG16-18                                                                                                                   |
| 2026-07-24 | `decoderbufs`             | `3.5.0` → `3.6.0`                                | DEB 3.6.0；RPM 3.5.0；PG14-18                                                                                                                  |
| 2026-07-24 | `documentdb`              | `0.113` → `0.114`                                | PG15-18；16 平台                                                                                                                               |
| 2026-07-24 | `documentdb_core`         | `0.113` → `0.114`                                | PG15-18；16 平台                                                                                                                               |
| 2026-07-24 | `documentdb_distributed`  | `0.113` → `0.114`                                | PG15-18；16 平台                                                                                                                               |
| 2026-07-24 | `documentdb_extended_rum` | `0.113` → `0.114`                                | PG15-18；16 平台                                                                                                                               |
| 2026-07-24 | `http`                    | `1.7.1` → `1.7.2`                                | PG14-18                                                                                                                                        |
| 2026-07-24 | `jdbc_fdw`                | `0.4.0` → `0.5.0`                                | 包 0.5.0；SQL 1.2；PG14-18；16 平台                                                                                                            |
| 2026-07-24 | `nominatim_fdw`           | `1.3` → `2.0.0`                                  | PG14-18；16 平台                                                                                                                               |
| 2026-07-24 | `odbc_fdw`                | `0.5.1` → `0.6.1`                                | 包 0.6.1；SQL 0.5.2；PG14-18                                                                                                                   |
| 2026-07-24 | `ogr_fdw`                 | `1.1.8` → `1.1.9`                                | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_csv`                  | 仅 RPM：`1.0.1` → `1.0.2`                        | +RPM；包 1.0.2；SQL 1.0.1；PG14-18                                                                                                             |
| 2026-07-24 | `pg_dbms_errlog`          | `2.2` → `2.4`                                    | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_ivm`                  | `1.14` → `1.15`                                  | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_net`                  | `0.20.3` → `0.20.5`                              | RPM：包 0.20.5；SQL 0.20.4；PG14-18；RPM EL10<br>DEB：D12/D13/U24/U26：0.20.5；U22：0.9.2（libcurl）；PG14-18                                  |
| 2026-07-24 | `pg_rewrite`              | 仅 RPM：`2.0.0` → `2.2`                          | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_statement_rollback`   | `1.5` → `1.6`                                    | PG14-18                                                                                                                                        |
| 2026-07-24 | `pg_tde`                  | `2.1` → `2.2`                                    | Percona；PG17-18                                                                                                                               |
| 2026-07-24 | `pgnodemx`                | 仅 RPM：`1.7` → `2.0.1`                          | 包 2.0.1；SQL 2.0；PG14-18；cgroup 安全                                                                                                        |
| 2026-07-24 | `pgauditlogtofile`        | `1.8.4` → `1.8.5`                                | PG14-18                                                                                                                                        |
| 2026-07-24 | `pgbson`                  | `2.0.2` → `2.0.4`                                | 包 2.0.4；SQL 2.0；PG14-18                                                                                                                     |
| 2026-07-24 | `pgclone`                 | `4.3.2` → `4.4.2`                                | PG14-18                                                                                                                                        |
| 2026-07-24 | `pgextwlist`              | `1.19` → `1.20`                                  | PG14-18                                                                                                                                        |
| 2026-07-24 | `pgmnemo`                 | `0.12.1` → `0.13.0`                              | PG17-18                                                                                                                                        |
| 2026-07-24 | `pgmq`                    | `1.11.1` → `1.12.0`                              | PG14-18                                                                                                                                        |
| 2026-07-24 | `pgsentinel`              | `1.4.1` → `1.4.2`                                | RPM 1.4.2；DEB 1.4.0；U26 1.4.1；PG14-18                                                                                                       |
| 2026-07-24 | `plpgsql_check`           | `2.9.2` → `2.10.1`                               | PG14-18                                                                                                                                        |
| 2026-07-24 | `plproxy`                 | `2.11.0` → `2.12.0`                              | PG14-18                                                                                                                                        |
| 2026-07-24 | `powa`                    | `5.1.2` → `5.2.0`                                | DEB 5.2.0；RPM 5.1.0；PG14-18                                                                                                                  |
| 2026-07-24 | `provsql`                 | `1.10.0` → `1.11.0`                              | PG14-18                                                                                                                                        |
| 2026-07-24 | `re2`                     | `0.3.0` → `0.4.1`                                | PG16-18                                                                                                                                        |
| 2026-07-24 | `snowflake`               | `2.4` → `2.5.0`                                  | pgEdge；PG15-18                                                                                                                                |
| 2026-07-24 | `spock`                   | `5.0.6` → `5.0.10`                               | pgEdge；PG15-18                                                                                                                                |
| 2026-07-24 | `tdigest`                 | `1.4.3` → `1.4.4`                                | PG14-18                                                                                                                                        |
| 2026-07-24 | `timescaledb`             | `2.28.2` → `2.28.3`                              | PG15-18：2.28.3；PG14：2.19.3；6 个 EL                                                                                                         |
| 2026-07-24 | `vector`                  | `0.8.4` → `0.8.5`                                | PG14-18                                                                                                                                        |
| 2026-07-24 | `babelfishpg_money`       | `1.1.0` → `1.1.0`                                | Babelfish：+PG18                                                                                                                               |
| 2026-07-24 | `babelfishpg_tds`         | `1.0.0` → `1.0.0`                                | Babelfish：+PG18                                                                                                                               |
| 2026-07-24 | `citus`                   | `14.1.0` → `14.1.0`                              | Citus 13.0.0；EL10 双架构 RPM PG14                                                                                                             |
| 2026-07-24 | `dbt2`                    | `0.61.7` → `0.61.7`                              | +DEB PG14-18；+EL8 双架构 RPM PG17-18                                                                                                          |
| 2026-07-24 | `decoder_raw`             | `1.0` → `1.0`                                    | EL10/D13；PG14-16；双架构                                                                                                                      |
| 2026-07-24 | `faker`                   | `0.5.3` → `0.5.3`                                | RPM：+DEB PG14-18<br>DEB：+DEB PG14-18；D12/U22：python3-fake-factory 22.0.0                                                                   |
| 2026-07-24 | `gb18030_2022`            | `1.0` → `1.0`                                    | IvorySQL 5.4；PG18；16 平台                                                                                                                    |
| 2026-07-24 | `h3`                      | `4.2.3` → `4.2.3`                                | EL8 x86_64 RPM PG17-18                                                                                                                         |
| 2026-07-24 | `hdfs_fdw`                | `2.3.3` → `2.3.3`                                | +DEB PG14-18                                                                                                                                   |
| 2026-07-24 | `hstore_pllua`            | `2.0.12` → `2.0.12`                              | +RPM 6 个 EL PG14-18                                                                                                                           |
| 2026-07-24 | `hstore_plluau`           | `2.0.12` → `2.0.12`                              | +RPM 6 个 EL PG14-18                                                                                                                           |
| 2026-07-24 | `hunspell_cs_cz`          | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_de_de`          | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_en_us`          | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_fr`             | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_ne_np`          | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_nl_nl`          | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_nn_no`          | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_pt_pt`          | `1.0` → `1.0`                                    | 16 平台；pt_pt.stop 避免内核冲突                                                                                                               |
| 2026-07-24 | `hunspell_ru_ru`          | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `hunspell_ru_ru_aot`      | `1.0` → `1.0`                                    | hunspell 合包；10 词典；16 平台；PG14-18                                                                                                       |
| 2026-07-24 | `imgsmlr`                 | `1.0` → `1.0`                                    | EL10/D13；PG14-18；双架构                                                                                                                      |
| 2026-07-24 | `ivorysql_ora`            | `1.0` → `1.0`                                    | IvorySQL 5.4；PG18；16 平台                                                                                                                    |
| 2026-07-24 | `mobilitydb`              | `1.3.0` → `1.3.0`                                | +RPM 6 个 EL PG14-18；+U22 DEB PG18                                                                                                            |
| 2026-07-24 | `mobilitydb_datagen`      | `1.3.0` → `1.3.0`                                | 随 mobilitydb；+RPM 6 个 EL；+U22 DEB PG18                                                                                                     |
| 2026-07-24 | `omni`                    | `0.2.14` → `0.2.14`                              | 20251108；EL10 PG14-18；EL8/9、D12/U22 PG18                                                                                                    |
| 2026-07-24 | `ora_btree_gin`           | `1.0` → `1.0`                                    | IvorySQL 5.4；PG18；16 平台                                                                                                                    |
| 2026-07-24 | `ora_btree_gist`          | `1.0` → `1.0`                                    | IvorySQL 5.4；PG18；16 平台                                                                                                                    |
| 2026-07-24 | `pg_dbms_job`             | `2.0` → `2.0`                                    | +DEB PG14-18                                                                                                                                   |
| 2026-07-24 | `pg_dbms_lock`            | `2.0` → `2.0`                                    | +DEB PG14-18                                                                                                                                   |
| 2026-07-24 | `pg_dbms_metadata`        | `1.0.0` → `1.0.0`                                | +DEB PG14-18；+EL8 aarch64 RPM PG15                                                                                                            |
| 2026-07-24 | `pg_fact_loader`          | `2.0.1` → `2.0.1`                                | U26 DEB PG14-18                                                                                                                                |
| 2026-07-24 | `pg_get_functiondef`      | `1.0` → `1.0`                                    | IvorySQL 5.4；PG18；16 平台                                                                                                                    |
| 2026-07-24 | `pg_strom`                | `6.1` → `6.1`                                    | pg_strom 3.5；EL10 x86_64 PG14                                                                                                                 |
| 2026-07-24 | `pgautofailover`          | `2.2` → `2.2`                                    | 6 个 EL RPM：+PG18                                                                                                                             |
| 2026-07-24 | `pgbouncer_fdw`           | `1.4.0` → `1.4.0`                                | +DEB PG14-18                                                                                                                                   |
| 2026-07-24 | `pg_wait_sampling`        | 仅 RPM：`1.1.11` → `1.1.11`                      | +RPM PG14-18；SQL 1.1                                                                                                                          |
| 2026-07-24 | `pgl_ddl_deploy`          | `2.2.1` → `2.2.1`                                | RPM：+RPM PG14-18；+U26 DEB PG14-17<br>DEB：10 个 DEB：+PG18；U26 PG14-17                                                                      |
| 2026-07-24 | `pglogical_ticker`        | `1.4.1` → `1.4.1`                                | 6 个 EL RPM PG14-17                                                                                                                            |
| 2026-07-24 | `pgmemcache`              | `2.3.0` → `2.3.0`                                | EL8 aarch64 RPM PG14-15                                                                                                                        |
| 2026-07-24 | `pgml`                    | `2.10.0` → `2.10.0`                              | EL10/D13/U26；PG14-17；双架构                                                                                                                  |
| 2026-07-24 | `pgspider_ext`            | `1.3.0` → `1.3.0`                                | RPM：+RPM PG14-18；兼容 PG18<br>DEB：10 个 DEB：+PG18；支持 PG15-18                                                                            |
| 2026-07-24 | `plisql`                  | `1.0` → `1.0`                                    | IvorySQL 5.4；PG18；16 平台                                                                                                                    |
| 2026-07-24 | `pllua`                   | `2.0.12` → `2.0.12`                              | 6 个 EL：+PG18；EL8 aarch64：+PG14-15                                                                                                          |
| 2026-07-24 | `rdkit`                   | `202503.6` → `202503.6`                          | RPM：202303.3；EL8/9、D12/U22；PG14-18<br>DEB：D12/U22 PG17-18：202303.3；U26 PG14-17：202503.6；运行时不变                                    |
| 2026-07-24 | `sqlite_fdw`              | `2.5.0` → `2.5.0`                                | RPM：RPM r3：+PG18、兼容 EL8 SQLite；PG14-18<br>DEB：10 个 DEB：+PG18；支持 PG14-18                                                            |
| 2026-07-24 | `sslutils`                | `1.4` → `1.4`                                    | EL8 双架构 RPM PG18                                                                                                                            |
| 2026-07-24 | `wal2mongo`               | `1.0.7` → `1.0.7`                                | RPM：+RPM PG14-18；兼容 PG17-18<br>DEB：10 个 DEB：+PG17-18；支持 PG14-18                                                                      |
| 2026-07-24 | `system_stats`            | 仅 DEB：`4.0` → `4.1`                            | PG14-18；10 个 DEB 目标                                                                                                                        |
{.wide .expand}

**Infra 软件包更新记录**

下表收录 v4.4.0 发布后、从 2026-07-16 到当前最新 2026-08-12 Infra 日志的全部记录，共 144 行；其中也纳入日志正文记录的 `ferretdb2` 重构建与 RPM Exporter 包名迁移。同一软件包在多个批次连续升级时逐条保留，因此可能出现多次。

表中的构建、下载与核验状态沿用原始日志口径，不代表仓库索引、签名、同步或离线包验收已经完成。完整上下文见 [Infra 变更日志](/docs/repo/infra/log/)。

| 批次       | 软件包                     | 旧版本                 | 新版本           | 说明                                               |
|:-----------|:---------------------------|:-----------------------|:-----------------|:---------------------------------------------------|
| 2026-08-12 | `claude`                   | `2.1.226`              | `2.1.227`        | 通过代理下载并按官方清单核验，已构建双架构 RPM/DEB |
| 2026-08-12 | `code-server`              | `4.131.0`              | `4.132.0`        | 官方双架构 RPM/DEB 已下载并核验                    |
| 2026-08-12 | `grafana-infinity-ds`      | `3.11.2`               | `3.11.3`         | 已构建双架构 RPM/DEB                               |
| 2026-08-12 | `mtail`                    | `3.4.6`                | `3.4.7`          | 已构建双架构 RPM/DEB                               |
| 2026-08-12 | `opencode`                 | `1.18.15`              | `1.18.16`        | 已构建双架构 RPM/DEB                               |
| 2026-08-12 | `pg-hardstorage`           | `1.1.1`                | `1.2.1`          | 官方双架构 RPM/DEB 已下载并核验                    |
| 2026-08-12 | `pig`                      | `1.6.1`                | `1.8.0`          | 官方双架构 RPM/DEB 已下载并核验                    |
| 2026-08-12 | `postgrest`                | `16.0`                 | `16.1`           | 双架构静态制品；最低支持 PostgreSQL 14             |
| 2026-08-12 | `redis-exporter`           | `1.88.0`               | `1.89.0`         | 已构建双架构 RPM/DEB                               |
| 2026-08-12 | `sow`                      | `0.2.0`                | `0.3.0`          | 官方双架构 RPM/DEB 已下载并核验                    |
| 2026-08-12 | `stalwart`                 | `0.16.16`              | `0.16.17`        | 已构建双架构 RPM/DEB                               |
| 2026-08-08 | `claude`                   | `2.1.223`              | `2.1.226`        | 通过代理下载并按官方清单核验，已构建双架构 RPM/DEB |
| 2026-08-08 | `codex`                    | `0.146.1`              | `0.147.0`        | 稳定发布标签 `rust-v0.147.0`，已构建双架构 RPM/DEB |
| 2026-08-08 | `crush`                    | `0.88.0`               | `0.88.1`         | 由官方 tarball 合规重打包为 `1PGSTY`，内含许可证   |
| 2026-08-08 | `grafana`                  | `13.1.2`               | `13.1.3`         | 官方双架构 RPM/DEB 成品                            |
| 2026-08-08 | `opencode`                 | `1.18.14`              | `1.18.15`        | 已构建双架构 RPM/DEB                               |
| 2026-08-08 | `postgrest`                | `14.16`                | `16.0`           | 双架构静态制品；最低支持 PostgreSQL 14             |
| 2026-08-08 | `rainfrog`                 | `0.4.2`                | `0.4.3`          | 已构建双架构 RPM/DEB                               |
| 2026-08-08 | `rustfs`                   | `1.0.0-b12`            | `1.0.0-rc1`      | 上游 `rc.1-preview.1`；已构建双架构 RPM/DEB        |
| 2026-08-08 | `uv`                       | `0.12.2`               | `0.12.3`         | 已构建双架构 RPM/DEB                               |
| 2026-08-07 | `claude`                   | `2.1.222`              | `2.1.223`        | 通过代理下载并按官方清单核验，已构建               |
| 2026-08-07 | `codex`                    | `0.146.0`              | `0.146.1`        | 稳定发布标签 `rust-v0.146.1`，已构建               |
| 2026-08-07 | `code`                     | `1.131.0`              | `1.132.0`        | 官方双架构 RPM/DEB 已下载并核验                    |
| 2026-08-07 | `dblab`                    | `0.47.2`               | `0.47.4`         | 已构建双架构 RPM/DEB                               |
| 2026-08-07 | `grafana-infinity-ds`      | `3.11.1`               | `3.11.2`         | 已构建双架构 RPM/DEB                               |
| 2026-08-07 | `grafana-victorialogs-ds`  | `0.30.1`               | `0.31.0`         | 已构建双架构 RPM/DEB                               |
| 2026-08-07 | `k3s`                      | `1.36.2`               | `1.36.3`         | 官方稳定通道 `v1.36.3+k3s1`，已构建                |
| 2026-08-07 | `k3s-images`               | `1.36.2`               | `1.36.3`         | 与 k3s 精确匹配的双架构离线镜像包，已构建          |
| 2026-08-07 | `mcli`                     | `20260804000000`       | `20260806000000` | pgsty 分支官方双架构 RPM/DEB 已下载并核验          |
| 2026-08-07 | `opencode`                 | `1.18.13`              | `1.18.14`        | 已构建双架构 RPM/DEB                               |
| 2026-08-07 | `pgschema`                 | `1.12.1`               | `1.12.2`         | 官方双架构 RPM/DEB 已下载并核验                    |
| 2026-08-07 | `seaweedfs`                | `4.40`                 | `4.41`           | 已构建双架构 RPM/DEB                               |
| 2026-08-07 | `silo`                     | `minio 20260804000000` | `20260806000000` | 正式替换 minio；官方双架构 RPM/DEB 已核验          |
| 2026-08-07 | `uv`                       | `0.12.1`               | `0.12.2`         | 已构建双架构 RPM/DEB                               |
| 2026-08-07 | `victoria-metrics`         | `1.148.0`              | `1.149.0`        | 主包、cluster 与 vmutils 均已构建双架构 RPM/DEB    |
| 2026-08-07 | `ferretdb2`                | `2.7.0`                | `2.7.0`          | 按当前版本重新构建双架构 RPM/DEB                   |
| 2026-08-05 | `agentsview`               | `0.39.0`               | `0.40.1`         | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `claude`                   | `2.1.220`              | `2.1.222`        | 通过代理下载并按官方清单核验，已构建               |
| 2026-08-05 | `code-server`              | `4.130.0`              | `4.131.0`        | 官方成品已下载并核验                               |
| 2026-08-05 | `crush`                    | `0.87.0`               | `0.88.0`         | 仅更新官方链接；再分发仍受许可证条款阻塞           |
| 2026-08-05 | `grafana`                  | `13.1.1`               | `13.1.2`         | 官方成品已下载并核验；含安全修复                   |
| 2026-08-05 | `juicefs`                  | `1.4.0`                | `1.4.1`          | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `mcli`                     | `20260417000000`       | `20260804000000` | pgsty 分支官方成品已下载并核验                     |
| 2026-08-05 | `minio`                    | `20260618000000`       | `20260804000000` | pgsty 分支官方成品已下载并核验                     |
| 2026-08-05 | `mongodb-exporter`         | `0.51.0`               | `0.52.0`         | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `mtail`                    | `3.0.8`                | `3.4.6`          | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `nodejs`                   | `24.18.1`              | `24.19.0`        | Node.js 24.x LTS；已构建                           |
| 2026-08-05 | `opencode`                 | `1.18.9`               | `1.18.13`        | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `pg-hardstorage`           | `1.0.17`               | `1.1.1`          | 官方成品已下载并核验                               |
| 2026-08-05 | `pgbackrest-exporter`      | `0.23.0`               | `0.24.0`         | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `pgstream`                 | `1.2.5`                | `1.3.1`          | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `rclone`                   | `1.74.4`               | `1.75.0`         | 官方成品已下载并核验                               |
| 2026-08-05 | `rustfs`                   | `1.0.0-b11`            | `1.0.0-b12`      | Beta 版本线；已构建双架构 RPM/DEB                  |
| 2026-08-05 | `stalwart`                 | `0.16.15`              | `0.16.16`        | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `uv`                       | `0.12.0`               | `0.12.1`         | 已构建双架构 RPM/DEB                               |
| 2026-08-05 | `vray`                     | `5.51.2`               | `5.52.0`         | 最新稳定版；已构建双架构 RPM/DEB                   |
| 2026-08-05 | `xray`                     | `26.3.27`              | `26.7.28`        | 最新日期版本；已构建双架构 RPM/DEB                 |
| 2026-08-05 | `prometheus`               | `3.13.1`               | `3.13.2`         | 安全与稳定性修复                                   |
| 2026-08-05 | `pig`                      | `1.6.0`                | `1.6.1`          | 扩展目录刷新                                       |
| 2026-07-30 | `agentsview`               | `0.38.1`               | `0.39.0`         |                                                    |
| 2026-07-30 | `claude`                   | `2.1.218`              | `2.1.220`        |                                                    |
| 2026-07-30 | `cloudflared`              | `2026.7.2`             | `2026.7.3`       |                                                    |
| 2026-07-30 | `code`                     | `1.130.0`              | `1.131.0`        |                                                    |
| 2026-07-30 | `code-server`              | `4.129.0`              | `4.130.0`        |                                                    |
| 2026-07-30 | `codex`                    | `0.145.0`              | `0.146.0`        | 发布标签 `rust-v0.146.0`                           |
| 2026-07-30 | `crush`                    | `0.86.0`               | `0.87.0`         |                                                    |
| 2026-07-30 | `dblab`                    | `0.46.0`               | `0.47.2`         |                                                    |
| 2026-07-30 | `etcd`                     | `3.7.0`                | `3.7.1`          |                                                    |
| 2026-07-30 | `genai-toolbox`            | `1.7.0`                | `1.8.0`          | 源码构建；已验证 Rocky 8/9 与 Debian 12            |
| 2026-07-30 | `headscale`                | `0.29.2`               | `0.29.3`         |                                                    |
| 2026-07-30 | `nodejs`                   | `24.18.0`              | `24.18.1`        | 安全更新                                           |
| 2026-07-30 | `opencode`                 | `1.18.4`               | `1.18.9`         |                                                    |
| 2026-07-30 | `pg-exporter`              | `1.4.0`                | `1.4.1`          | 官方发布成品                                       |
| 2026-07-30 | `pg-hardstorage`           | `1.0.13`               | `1.0.17`         |                                                    |
| 2026-07-30 | `pgschema`                 | `1.12.0`               | `1.12.1`         |                                                    |
| 2026-07-30 | `pgstream`                 | `1.2.2`                | `1.2.5`          |                                                    |
| 2026-07-30 | `pig`                      | `1.5.1`                | `1.6.0`          |                                                    |
| 2026-07-30 | `postgrest`                | `14.15`                | `14.16`          |                                                    |
| 2026-07-30 | `rainfrog`                 | `0.3.20`               | `0.4.2`          |                                                    |
| 2026-07-30 | `redis-exporter`           | `1.87.0`               | `1.88.0`         |                                                    |
| 2026-07-30 | `rustfs`                   | `1.0.0-beta.10`        | `1.0.0-beta.11`  | 排除 preview 版本                                  |
| 2026-07-30 | `stalwart`                 | `0.16.14`              | `0.16.15`        |                                                    |
| 2026-07-30 | `uv`                       | `0.11.31`              | `0.12.0`         |                                                    |
| 2026-07-30 | `victoria-traces`          | `0.9.4`                | `0.10.0`         |                                                    |
| 2026-07-23 | `claude`                   | `2.1.215`              | `2.1.218`        | 通过 8118 代理下载并按官方清单核验                 |
| 2026-07-23 | `codex`                    | `0.144.6`              | `0.145.0`        | 发布标签 `rust-v0.145.0`                           |
| 2026-07-23 | `dblab`                    | `0.44.1`               | `0.46.0`         |                                                    |
| 2026-07-23 | `duckdb`                   | `1.5.4`                | `1.5.5`          |                                                    |
| 2026-07-23 | `grafana-infinity-ds`      | `3.8.0`                | `3.11.1`         |                                                    |
| 2026-07-23 | `grafana-victorialogs-ds`  | `0.30.0`               | `0.30.1`         |                                                    |
| 2026-07-23 | `opencode`                 | `1.18.3`               | `1.18.4`         |                                                    |
| 2026-07-23 | `pg-timetable`             | `6.3.0`                | `7.0.0`          | 主版本更新                                         |
| 2026-07-23 | `pgstream`                 | `1.2.0`                | `1.2.2`          |                                                    |
| 2026-07-23 | `stalwart`                 | `0.16.13`              | `0.16.14`        |                                                    |
| 2026-07-23 | `uv`                       | `0.11.29`              | `0.11.31`        |                                                    |
| 2026-07-23 | `grafana`                  | `13.1.0`               | `13.1.1`         | 直链构建产物更新                                   |
| 2026-07-23 | `pg-hardstorage`           | `1.0.12`               | `1.0.13`         | 直链构建产物更新                                   |
| 2026-07-23 | `crush`                    | `0.85.0`               | `0.86.0`         | 直链构建产物更新                                   |
| 2026-07-23 | `code`                     | `1.129.1`              | `1.130.0`        | 直链构建产物更新                                   |
| 2026-07-20 | `RPM Exporter 包名`        | `xxx_exporter`         | `xxx-exporter`   | 下划线式 RPM 包名改为连字符形式，与 DEB 包名对齐   |
| 2026-07-20 | `pg-exporter`              | `1.3.0`                | `1.4.0`          | 改为从上游 Linux tarball 重新打包                  |
| 2026-07-20 | `victoria-metrics`         | `1.147.0`              | `1.148.0`        | VictoriaMetrics 主包                               |
| 2026-07-20 | `victoria-metrics-cluster` | `1.147.0`              | `1.148.0`        | VictoriaMetrics 配套组件                           |
| 2026-07-20 | `vmutils`                  | `1.147.0`              | `1.148.0`        | VictoriaMetrics 配套组件                           |
| 2026-07-20 | `victoria-logs`            | `1.51.0`               | `1.52.0`         | VictoriaLogs 主包                                  |
| 2026-07-20 | `vlogscli`                 | `1.51.0`               | `1.52.0`         | VictoriaLogs 配套组件                              |
| 2026-07-20 | `vlagent`                  | `1.51.0`               | `1.52.0`         | VictoriaLogs 配套组件                              |
| 2026-07-20 | `grafana-victorialogs-ds`  | `0.29.0`               | `0.30.0`         |                                                    |
| 2026-07-20 | `seaweedfs`                | `4.39`                 | `4.40`           |                                                    |
| 2026-07-20 | `rustfs`                   | `1.0.0-b9`             | `1.0.0-b10`      | 预发布版本线；排除 preview 版本                    |
| 2026-07-20 | `sabiql`                   | `1.14.0`               | `1.15.1`         |                                                    |
| 2026-07-20 | `timescaledb-tools`        | `0.19.0-1`             | `0.19.0-2`       | 内含 timescaledb-parallel-copy 0.13.0              |
| 2026-07-20 | `claude`                   | `2.1.211`              | `2.1.215`        | 通过 8118 代理下载并核验                           |
| 2026-07-20 | `codex`                    | `0.144.4`              | `0.144.6`        | 发布标签 `rust-v0.144.6`                           |
| 2026-07-20 | `genai-toolbox`            | `1.6.0`                | `1.7.0`          | 使用官方 GCS 二进制与 arm64 容器产物进行外部构建   |
| 2026-07-20 | `opencode`                 | `1.18.2`               | `1.18.3`         |                                                    |
| 2026-07-20 | `pg-hardstorage`           | `1.0.10`               | `1.0.12`         | 直链构建产物更新                                   |
| 2026-07-20 | `code`                     | `1.129.0`              | `1.129.1`        | 直链构建产物更新                                   |
| 2026-07-20 | `code-server`              | `4.128.0`              | `4.129.0`        | 直链构建产物更新                                   |
| 2026-07-20 | `pev2`                     | `1.22.0`               | `1.23.0`         | noarch 软件包                                      |
| 2026-07-20 | `k3s`                      | `-`                    | `1.36.2`         | 上游 `v1.36.2+k3s1`，支持 amd64 与 arm64           |
| 2026-07-20 | `k3s-images`               | `-`                    | `1.36.2`         | 与二进制精确匹配的系统镜像包，支持双架构           |
| 2026-07-16 | `jmx-exporter`             | `-`                    | `1.6.0`          | 新增 noarch 软件包                                 |
| 2026-07-16 | `node_exporter`            | `1.11.1`               | `1.12.1`         |                                                    |
| 2026-07-16 | `redis_exporter`           | `1.86.0`               | `1.87.0`         |                                                    |
| 2026-07-16 | `etcd`                     | `3.6.13`               | `3.7.0`          |                                                    |
| 2026-07-16 | `dblab`                    | `0.43.0`               | `0.44.1`         |                                                    |
| 2026-07-16 | `pgstream`                 | `1.1.1`                | `1.2.0`          |                                                    |
| 2026-07-16 | `rainfrog`                 | `0.3.19`               | `0.3.20`         |                                                    |
| 2026-07-16 | `rustfs`                   | `1.0.0-b8`             | `1.0.0-b9`       | 预发布版本线                                       |
| 2026-07-16 | `agentsview`               | `0.37.5`               | `0.38.1`         |                                                    |
| 2026-07-16 | `claude`                   | `2.1.206`              | `2.1.211`        | 通过 8118 代理下载并核验                           |
| 2026-07-16 | `codex`                    | `0.144.1`              | `0.144.4`        | 发布标签 `rust-v0.144.4`                           |
| 2026-07-16 | `stalwart`                 | `0.16.12`              | `0.16.13`        |                                                    |
| 2026-07-16 | `npgsqlrest`               | `3.20.0`               | `3.21.0`         |                                                    |
| 2026-07-16 | `postgrest`                | `14.14`                | `14.15`          |                                                    |
| 2026-07-16 | `opencode`                 | `1.17.18`              | `1.18.2`         |                                                    |
| 2026-07-16 | `uv`                       | `0.11.28`              | `0.11.29`        |                                                    |
| 2026-07-16 | `vector`                   | `0.56.0`               | `0.57.0`         | 直链构建产物更新                                   |
| 2026-07-16 | `pg-hardstorage`           | `1.0.8`                | `1.0.10`         | 直链构建产物更新                                   |
| 2026-07-16 | `crush`                    | `0.84.0`               | `0.85.0`         | 直链构建产物更新                                   |
| 2026-07-16 | `code`                     | `1.128.0`              | `1.129.0`        | 直链构建产物更新                                   |
| 2026-07-16 | `code-server`              | `4.127.0`              | `4.128.0`        | 直链构建产物更新                                   |
| 2026-07-16 | `cloudflared`              | `2026.7.1`             | `2026.7.2`       | 直链构建产物更新                                   |
{.wide .expand}

**兼容性变化与升级说明**

- 现有 FERRET 部署应移除旧的 `ferretdb` systemd 服务，并使用 `docker.yml` 与 `app.yml` 重新部署协议层；旧的 `mongo.yml` 剧本、`mongo_*` 参数、抓取任务和专用仪表盘不再提供。
- HAProxy 单元不再由 Pigsty 渲染 `/etc/default/haproxy`，但会可选读取该文件。仅使用 `EXTRAOPTS` 传递进程参数，不再使用 `OPTIONS`；若覆盖 `EXTRAOPTS`，必须保留 `-S /run/haproxy-master.sock`，且不得在其中加入 `-f`。
- 新版模块剧本要求目标主机显式定义对应的 `pg_cluster`、`redis_cluster`、`minio_cluster`、`kafka_cluster` 或 `mysql_cluster`。过去依赖固定组名但缺少集群身份变量的自定义清单需要先补齐身份定义。
- MINIO 角色现在只接受 `minio_type: silo`；`minio` 与 `rustfs` 都会在身份检查阶段失败。Silo 与 MinIO 保持协议及磁盘格式兼容，但软件包、二进制与 systemd 服务名已经变更；升级既有对象存储前仍须完成备份、原地兼容性和回滚验证，不得把软件包替换当作自动迁移已经验收。
- Valkey 仍是显式选择：设置 `redis_type: valkey` 后安装 `valkey-server` / `valkey-cli`，但配置路径、服务名、监控 job 与其他模块接口继续使用 `redis`，便于兼容现有清单和面板。
- Pigsty 核心 REPO/CACHE 角色要求 SOW，并使用 `sow create --pigsty` 生成本地仓库；旧离线包或旧本地仓库若不包含 `sow` 0.3.0，必须先从 Pigsty INFRA 仓库补齐或刷新。`pig repo create` 属于 CLI 的另一条执行路径，应按其自身版本核对回退行为。
- MySQL 的 `mysql_databases` 条目只接受 `name`、`encoding` 与 `collate`，数据库固定以 `DEFAULT ENCRYPTION='N'` 创建；`mysql_parameters` 不能通过 `loose_`、`skip_`、`disable_` 或 `enable_` 前缀绕过平台保留项与复制/TLS 选项保护。
- 自建 RPM 仓库或外部自动化如果仍引用 `node_exporter`、`redis_exporter` 等旧下划线包名，需要迁移到 `node-exporter`、`redis-exporter` 等连字符名称。
- `docker/Makefile` 不再允许用 `DATA` 把清理目标指向其他路径；`make purge` 会无倒计时直接删除仓库内的 `./data`，执行前应自行确认需要保留的数据。
- `ha/trio` 的新部署改为三节点、每节点单数据盘的 Silo 池，采用 EC:1；已有单节点池不能直接扩展成该拓扑，应建立新池并迁移对象。
- KAFKA 与 MYSQL 仍是试点模块；Kafka 客户端必须直连并解析各 Broker，不能把数据平面置于 HAProxy/VIP/L4 负载均衡器之后。MySQL 当前只接受 1 或 3 个成员。





------

## v4.4.0

Pigsty v4.4.0 是一个维护版本，重点涵盖 PostgreSQL 18.4、PostgreSQL 19 beta 试用支持、531 个扩展、内核变体更新与更广泛的平台覆盖。

发布于 **2026-07-10**。参见 [GitHub 发布页面](https://github.com/pgsty/pigsty/releases/tag/v4.4.0) 与 [v4.3.0 以来的完整变更](https://github.com/pgsty/pigsty/compare/v4.3.0...v4.4.0)。

**亮点特性**

- **PostgreSQL 18.4 / 19 beta**：PostgreSQL 18.4 现已成为生产默认版本，并提供精简的 PostgreSQL 19 beta 模板用于评估。
- **531 个扩展与内核更新**：扩展目录新增 21 个扩展，并在支持的平台矩阵上更新主要 PostgreSQL 内核变体。
- **Pig 1.5.1 与更安全的运维**：新增克隆、分叉与 PITR 工作流，并引入 VIP 网卡自动发现、pgBackRest Zstandard 压缩和独立的 Patroni 日志采集。
- **安全、应用与工具**：加固敏感配置处理与仓库安全自动化，增加应用模板，重新设计基础设施门户，并提供可选的 Codex 支持。
- **平台验证**：七个操作系统基线在 `x86_64` 与 `aarch64` 上的 14 组离线部署测试全部通过。
- **离线制品**：社区版在 GitHub 公开发布 Debian 13、EL 10、Ubuntu 24.04 的双架构离线包，共 6 个；其余已验证基线的预制离线包通过商业版提供。

**兼容性变化**

- 新生成的 pgBackRest 配置改用 `compress-type=zst`；重新渲染前请保留有意设置的本地自定义项。[#744](https://github.com/pgsty/pigsty/issues/744)
- Patroni 日志改用 `/pg/log/patroni` 与 `job=patroni`；使用旧 syslog 选择器的自定义日志查询和告警规则需要同步更新。
- VIP 接口默认值改为 `auto`，dnsmasq 记录迁移到 `/etc/dnsmasq.d/pigsty`，同时 Pigsty 开始管理 `/etc/default/haproxy`；非标准网络环境应保留显式覆盖配置。
- etcd 默认后端配额从 16 GiB 降至 8 GiB；应用新配置前请先检查现有后端用量。
- `pig` 自动化脚本执行破坏性命令时必须传入 `-y/--yes`；`pig pb restore` 与 `pig pitr` 均要求指定且仅指定一个恢复目标。参见 [`pig` v1.5](https://pig.pgsty.com/zh/release/pig-1.5.0/) 发布说明。
- Supabase Analytics 改用 `_supabase` 数据库与 `_analytics` 模式；现有部署切换新版栈前应先创建这些对象。

**安全与运维**

- `pg-pitr` 包装脚本加入更安全的恢复目标选择、时间线与 dry-run 支持，并加强对不安全恢复目标的检查。
- Ansible 输出不再显示应用敏感配置，生成的 `.env` 文件权限设为 `0600`，Grafana 也不再打印管理员密码。
- `dbsu` sudo 策略增加受控的日志查看权限；仓库同时加入安全策略、CodeQL、Dependabot、锁定 GitHub Actions 依赖版本与发布签名自动化。

**应用与工具**

- 新增 Immich、Maybe 与 JumpServer 模板，并更新 Supabase、Dify、InsForge、Registry、Jupyter、Kong、Odoo、Teable、Mattermost 及相关启动脚本。
- 重新设计中英双语基础设施门户；实验性 VIBE 模块支持按需安装 Codex CLI，Claude Code 仍是其默认托管编码代理。
- 移除旧版 FerretDB Compose 模板；FERRET 模块仍然可用。

**问题修复**

- 修复 EL10 PostgreSQL/libpq 软件包提供者冲突、EPEL 路径处理和 PGDG 小版本仓库规则。[#752](https://github.com/pgsty/pigsty/issues/752)
- `bootstrap` 过程会复用已有 `/www` 目录，并修复 Redis Sentinel HA 密码渲染问题。[#753](https://github.com/pgsty/pigsty/issues/753) [#748](https://github.com/pgsty/pigsty/issues/748)
- 修正 `pg_http`、`pg_gzip`、`apache-age` 与 `odbc_fdw` 的 RPM 包名和软件包分组。[#750](https://github.com/pgsty/pigsty/issues/750)
- 避免 Debian 与 Ubuntu 安装软件包时意外启动服务，并改进 EL9 aarch64 Patroni 包处理。
- 修复 VirtualBox 私有网络路由与默认网卡选择。
- 修复 shell 兼容性与 Vector 日志生命周期问题，以及 PG19 `io_workers`、Teable HBA 和若干应用运行时默认值。

**PostgreSQL 与扩展软件包变更**

本版本新增 21 个扩展，更新 PostgreSQL 18.4 软件包图谱，引入 PostgreSQL 19 beta 模板，并刷新主要内核变体。以下版本以最终仓库元数据为准；纳入离线包的版本同时与 v4.4.0 制品核对。PG 大版本范围表示扩展目录与软件仓库的覆盖范围。

[PostgreSQL RPM 变更](https://pigsty.cc/docs/repo/pgsql/rpm/) · [PostgreSQL DEB 变更](https://pigsty.cc/docs/repo/pgsql/deb/) · [基础设施软件包变更](https://pigsty.cc/docs/repo/infra/log/)

| 包名                  | 旧版本        | 新版本                         | 备注                                           |
|-----------------------|---------------|--------------------------------|------------------------------------------------|
| `polardb-17`          | `17.9.1.0`    | `17.10.1.0`                    | PG 17；新增 RPM 包                             |
| `agensgraph-17`       | `2.16.0`      | `2.17.0`                       | PG 17.10                                       |
| `openhalodb-14`       | `1.0-beta`    | `1.0-2`                        | OpenHaloDB                                     |
| `babelfish-17`        | `5.4.0`       | `5.4.0`                        | PG 17.7；重新构建                              |
| `babelfish-18`        | -             | `6.0.0`                        | PG 18.3                                        |
| `pgedge`              | `17.9 / 18.3` | `15.18 / 16.14 / 17.10 / 18.4` | 新增 PG 15/16；更新 PG 17/18；Spock 5.0.10     |
| `ivorysql-18`         | `5.0`         | `5.4`                          | PG 18；新增 RPM 包                             |
| `cloudberry`          | `2.1.0-1`     | `2.1.0-2 / 2.1.0-3`            | DEB/RPM 重新构建；RPM 路径为 `/usr/cloudberry` |
| `cloudberry-backup`   | `2.1.0-1`     | `2.1.0-2 / 2.1.0-3`            | 备份子包                                       |
| `cloudberry-pxf`      | `2.1.0-1`     | `2.1.0-2 / 2.1.0-3`            | PXF 子包                                       |
| `pg_ducklake`         | -             | `1.0.0`                        | PG 14-18                                       |
| `psql_bm25s`          | -             | `0.4.13`                       | BM25 检索；PG 17-18                            |
| `mongo_fdw`           | `5.5.3`       | `5.5.3`                        | 新增 DEB 打包；已有 PGDG RPM；PG 14-18         |
| `multicorn`           | `3.2`         | `3.2`                          | 新增 DEB 打包；已有 PGDG RPM；PG 14-18         |
| `pg_orca`             | -             | `1.0.0`                        | 仅 PG 18                                       |
| `pg_sorted_heap`      | -             | `0.14.0`                       | PG 16-18                                       |
| `pg_stl`              | -             | `1.0.0`                        | PG 16-18                                       |
| `fsm_core`            | -             | `1.1.0`                        | PG 15-18                                       |
| `pg_projection`       | -             | `1.0.0`                        | PG 14-18                                       |
| `graph`               | -             | `0.1.7`                        | PG 14-18                                       |
| `jsonschema`          | -             | `0.1.9`                        | PG 14-18                                       |
| `pg_durable`          | -             | `0.2.2`                        | PG 14-18                                       |
| `pg_stat_log`         | -             | `0.1`                          | 仅 PG 18                                       |
| `pg_stat_plans`       | -             | `2.1.0`                        | PG 16-18                                       |
| `pg_task`             | `1.0.0`       | `2.1.29`                       | PG 14-18；修复 pcre2grep 依赖                  |
| `pg_stat_backtrace`   | -             | `1.0.0`                        | PG 14-18；依赖 libunwind                       |
| `pg_mockable`         | -             | `1.1.0`                        | PG 14-18                                       |
| `db2fce`              | -             | `0.0.17`                       | PG 14-18                                       |
| `pg_uuid_v8`          | -             | `1.0.0`                        | PG 14-18                                       |
| `pg_extra_time`       | `2.0.0`       | `2.1.0`                        | PG 14-18                                       |
| `pg_pinyin`           | `0.0.2`       | `0.0.4`                        | PG 14-18                                       |
| `passwordpolicy`      | -             | `2.0.5`                        | PG 14-18                                       |
| `pgdisablelogerror`   | -             | `1.0`                          | PG 14-18                                       |
| `plpgsql_wrap`        | -             | `1.0`                          | PG 14-18                                       |
| `timescaledb`         | `2.26.4`      | `2.28.2`                       | PG 15-18                                       |
| `documentdb`          | `0.110`       | `0.113`                        | PG 15-18                                       |
| `citus`               | `14.0.0-4`    | `14.1.0`                       | PG 16-18                                       |
| `pgvector`            | `0.8.2`       | `0.8.4`                        | PG 14-18                                       |
| `orioledb`            | `1.7-beta15`  | `1.8-beta16`                   | 面向 PG 16/17/18 构建                          |
| `pg_search`           | `0.23.1`      | `0.24.0`                       | PG 15-18                                       |
| `pg_textsearch`       | `1.1.0`       | `1.2.0`                        | BM25 全文检索；PG 17-18                        |
| `storage_engine`      | `1.3.4`       | `2.4.0`                        | 升级到 PGXN 2.x；PG 15-18                      |
| `pg_clickhouse`       | `0.2.0`       | `0.3.2`                        | PGXN 版本更新；ClickHouse 集成                 |
| `provsql`             | `1.2.3`       | `1.10.0`                       | PGXN 版本更新；PG 14-18                        |
| `pgclone`             | `4.0.0`       | `4.3.2`                        | PGXN 版本更新；PG 14-18                        |
| `biscuit`             | `2.2.2`       | `2.4.0` DEB / `2.4.1` RPM      | PG 16-18                                       |
| `pgmnemo`             | `0.7.2`       | `0.12.1`                       | PG 14-18                                       |
| `rdf_fdw`             | `2.5.0`       | `2.6.0`                        | PG 14-18；libcurl 兼容性补丁                   |
| `roaringbitmap`       | `1.1.0`       | `1.2.0-2`                      | PG 14-18；修复 llvm-lto 打包                   |
| `plpgsql_check`       | `2.9.0`       | `2.9.2`                        | PG 14-18                                       |
| `timescaledb_toolkit` | `1.22.0`      | `1.23.0`                       | PG 15-18；pgrx 0.18.1                          |
| `wrappers`            | `0.6.0`       | `0.6.1`                        | PG 14-18；pgrx 0.18.1                          |
| `pgrdf`               | `0.5.0`       | `0.6.4`                        | PG 14-17；pgrx 0.18.1                          |
| `pg_graphql`          | `1.5.12`      | `1.6.1`                        | PG 14-18；pgrx 0.18.1                          |
| `pg_anon`             | `3.0.13`      | `3.1.1`                        | PG 14-18；pgrx 0.18.1                          |
| `pg_kazsearch`        | `2.0.0`       | `2.2.0`                        | PG 16-18；pgrx 0.18.1                          |
| `pg_session_jwt`      | `0.4.0`       | `0.5.0`                        | PG 14-18；pgrx 0.18.1                          |
| `pg_tzf`              | `0.2.4`       | `0.3.0`                        | PG 14-18；pgrx 0.18.1                          |
| `pg_vectorize`        | `0.26.1`      | `0.26.2`                       | PG 14-18；pgrx 0.18.1                          |
| `pglinter`            | `1.1.2`       | `2.0.0`                        | PG 14-18；pgrx 0.18.1                          |
| `pgmqtt`              | `0.1.0`       | `0.3.0`                        | PG 14-18；pgrx 0.18.1                          |
| `etcd_fdw`            | `0.0.0`       | `0.0.1`                        | PG 14-18；pgrx 0.18.1                          |
| `pg_http`             | `1.7.0`       | `1.7.1`                        | PG 14-18；RPM 包重命名为 `pgsql_http_$v`       |
| `pg_gzip`             | `1.0.0`       | `1.1.0`                        | PG 14-18；RPM 包重命名为 `pgsql_gzip_$v`       |
| `age`                 | `1.7.0`       | `1.7.0`                        | PG 17-18；RPM 包重命名为 `age_$v`              |
| `pg_trickle`          | `0.40.0`      | `0.81.0`                       | 仅 PG 18                                       |
| `re2`                 | `0.1.1`       | `0.4.0`                        | PG 16-18                                       |
| `pg_background`       | `1.9.2`       | `2.0.2` DEB / `2.0` RPM        | PG 14-18                                       |
| `firebird_fdw`        | `1.4.1`       | `1.4.2`                        | PG 14-18                                       |
| `pg_net`              | `0.20.2`      | `0.20.3`                       | DEB 与 EL10 RPM 更新；EL8/9 RPM 保持为 `0.9.2` |
| `pg_dirtyread`        | `2.7`         | `2.8`                          | PG 14-18                                       |
| `pg_stat_ch`          | `0.3.6`       | `0.3.6`                        | PG 16-18；重新构建                             |
| `pggraph`             | `0.1.5`       | `0.1.7`                        | PG 14-18                                       |
| `pgsql_tweaks`        | `1.0.2`       | `1.0.5`                        | PG 14-18；PGDG RPM 同时包含 `1.0.3`            |
| `pgfincore`           | `1.3.1`       | `1.4.0`                        | PG 14-18                                       |
| `toastinfo`           | `1.5`         | `1.7`                          | PG 14-18                                       |
| `pg_ivm`              | `1.14`        | `1.15` DEB / `1.14` RPM        | PG 14-18                                       |
| `timeseries`          | `0.2.0`       | `0.2.1`                        | PG 14-18                                       |
{.wide .expand}

**基础设施软件包变更**

| 软件包                       | 旧版本           | 新版本           | 备注                              |
|------------------------------|------------------|------------------|-----------------------------------|
| `pig`                        | `1.4.1`          | `1.5.1`          |                                   |
| `pg_exporter`                | `1.2.2`          | `1.3.0`          |                                   |
| `pgschema`                   | `1.9.0`          | `1.12.0`         |                                   |
| `pgstream`                   | `1.0.1`          | `1.1.1`          |                                   |
| `pg-hardstorage`             | -                | `1.0.8`          |                                   |
| `codex`                      | `0.125.0`        | `0.144.1`        |                                   |
| `claude`                     | `2.1.123`        | `2.1.206`        |                                   |
| `opencode`                   | `1.14.30`        | `1.17.18`        |                                   |
| `agentsview`                 | `0.26.0`         | `0.37.5`         |                                   |
| `genai-toolbox`              | `1.1.0`          | `1.6.0`          | 软件包名为 `mcp-toolbox`          |
| `crush`                      | `0.64.0`         | `0.84.0`         |                                   |
| `code`                       | `1.118.1`        | `1.128.0`        |                                   |
| `code-server`                | `4.117.0`        | `4.127.0`        |                                   |
| `victoria-metrics`           | `1.142.0`        | `1.147.0`        |                                   |
| `victoria-metrics-cluster`   | `1.142.0`        | `1.147.0`        |                                   |
| `vmutils`                    | `1.142.0`        | `1.147.0`        |                                   |
| `victoria-logs`              | `1.50.0`         | `1.51.0`         |                                   |
| `vlagent`                    | `1.50.0`         | `1.51.0`         |                                   |
| `vlogscli`                   | `1.50.0`         | `1.51.0`         |                                   |
| `victoria-traces`            | `0.8.2`          | `0.9.4`          |                                   |
| `prometheus`                 | `3.11.3`         | `3.13.1`         |                                   |
| `alertmanager`               | `0.32.1`         | `0.33.1`         |                                   |
| `pushgateway`                | `1.11.2`         | `1.11.3`         |                                   |
| `node_exporter`              | `1.11.1`         | `1.11.1`         | 补齐 tarball 缓存；修正版本元数据 |
| `redis_exporter`             | `1.82.0`         | `1.86.0`         |                                   |
| `mongodb_exporter`           | `0.50.0`         | `0.51.0`         |                                   |
| `grafana`                    | `13.0.1`         | `13.1.0`         |                                   |
| `grafana-victorialogs-ds`    | `0.26.3`         | `0.29.0`         |                                   |
| `grafana-victoriametrics-ds` | `0.24.0`         | `0.25.2`         |                                   |
| `vector`                     | `0.55.0`         | `0.56.0`         |                                   |
| `minio`                      | `20260417000000` | `20260618000000` |                                   |
| `seaweedfs`                  | `4.22`           | `4.39`           |                                   |
| `rustfs`                     | `1.0.0-b1`       | `1.0.0-b8`       | 预发布版本线                      |
| `duckdb`                     | `1.5.2`          | `1.5.4`          |                                   |
| `kafka`                      | `4.2.0`          | `4.3.1`          |                                   |
| `etcd`                       | `3.6.10`         | `3.6.13`         |                                   |
| `restic`                     | `0.18.1`         | `0.19.1`         |                                   |
| `juicefs`                    | `1.3.1`          | `1.4.0`          |                                   |
| `tigerbeetle`                | `0.17.2`         | `0.17.9`         |                                   |
| `tigerfs`                    | `0.6.0`          | `0.7.0`          |                                   |
| `caddy`                      | `2.11.2`         | `2.11.4`         |                                   |
| `cloudflared`                | `2026.2.0`       | `2026.7.1`       |                                   |
| `headscale`                  | `0.28.0`         | `0.29.2`         |                                   |
| `v2ray`                      | `5.48.0`         | `5.51.2`         |                                   |
| `nodejs`                     | `24.15.0`        | `24.18.0`        |                                   |
| `golang`                     | `1.26.2`         | `1.26.5`         |                                   |
| `hugo`                       | `0.161.1`        | `0.164.0`        |                                   |
| `uv`                         | `0.11.8`         | `0.11.28`        |                                   |
| `rclone`                     | `1.73.5`         | `1.74.4`         |                                   |
| `asciinema`                  | `3.2.0`          | `3.2.1`          |                                   |
| `stalwart`                   | `0.16.2`         | `0.16.12`        |                                   |
| `maddy`                      | `0.9.3`          | `0.9.5`          |                                   |
| `dblab`                      | `0.38.0`         | `0.43.0`         |                                   |
| `npgsqlrest`                 | `3.12.0`         | `3.20.0`         |                                   |
| `postgrest`                  | `14.10`          | `14.14`          |                                   |
| `sabiql`                     | `1.11.1`         | `1.14.0`         |                                   |
| `pev2`                       | `1.21.0`         | `1.22.0`         |                                   |
| `rainfrog`                   | `0.3.18`         | `0.3.19`         |                                   |
{.wide .expand}

**验证与校验和**

覆盖 EL9/10、Debian 12/13 与 Ubuntu 22/24/26，横跨 `x86_64` 和 `aarch64` 的 14 组离线部署测试全部完成，结果均为 `failed=0`、`unreachable=0`；EL8 仅继续支持在线安装。

以下 MD5 覆盖全部 14 个已验证制品，其中 6 个社区版制品上传至 GitHub，其余 8 个通过商业版交付；GitHub 会为已上传的社区版制品记录 SHA-256 摘要。

```bash
7de8b932412f1863fd9c033a7be355d7  pigsty-pkg-v4.4.0.d12.aarch64.tgz
2e5006a8d35eb1c087dc0ed11cf14d14  pigsty-pkg-v4.4.0.d12.x86_64.tgz
955308c00d3890f6e82a6a83bc624760  pigsty-pkg-v4.4.0.d13.aarch64.tgz
350f31c66de0aafff3bd91c2c9d740a0  pigsty-pkg-v4.4.0.d13.x86_64.tgz
0b4817a8edbab0bdf37ecee730fb0412  pigsty-pkg-v4.4.0.el10.aarch64.tgz
4584a61e4456749e68d86e4817cfe526  pigsty-pkg-v4.4.0.el10.x86_64.tgz
21621daf510a532829c36464d48f9198  pigsty-pkg-v4.4.0.el9.aarch64.tgz
504afd5030e2738a25e1b4c570d0e654  pigsty-pkg-v4.4.0.el9.x86_64.tgz
461c999424dee587ca33fe1a63df40d7  pigsty-pkg-v4.4.0.u22.aarch64.tgz
20ccc5ab8f9f4648b05bcd304f9fb5fc  pigsty-pkg-v4.4.0.u22.x86_64.tgz
d092c48ee55116ed5e2c99a3d909ccdd  pigsty-pkg-v4.4.0.u24.aarch64.tgz
24fa5399d8421305961fcaf91325b382  pigsty-pkg-v4.4.0.u24.x86_64.tgz
36f69b699d8b3041d35384970e157631  pigsty-pkg-v4.4.0.u26.aarch64.tgz
330047d117b20f04317dce506edd5d9a  pigsty-pkg-v4.4.0.u26.x86_64.tgz
3077203c0c656ec99abc32b227f6566b  pigsty-v4.4.0.tgz
```


------

## v4.3.0

**亮点**

- 新增约 50 个 PostgreSQL 扩展，总可用数量达到 510 个
- 支持 Ubuntu 26.04 x86_64/arm64 新架构，弃用 Ubuntu 20.04 支持；小版本更新至 Debian 13.4 / Ubuntu 24.04.4
- 内核更新：Supabase 更新至最新版本，pgEdge 更新至 PG 18，PolarDB 更新至 PG 17
- Grafana 更新至 13.0.1，MinIO 使用修复 CVE 后的 pgsty 分支。
- vagrant 模板统一切换至 cloud-image 系列镜像。
- 新增应用模板：immich, jumpserver

**问题修复**

- PostgreSQL 用户名校验放宽，允许 `@.-` 几个字符出现在用户名中。
- 修复 IPv6 nameserver 解析，避免 DNS 配置只匹配提取 IPv4 的旧 DNS Server。
- VictoriaTraces Grafana 数据源路径改为 `/select/jaeger`。
- Vagrant 磁盘探测更稳健，新增 EL vagrant 镜像 guest 网络修复脚本 bin/el-fix。

**PostgreSQL 与扩展包变更汇总**

| 包名                 | 旧版本     | 新版本     | 备注                                               |
|:---------------------|:-----------|:-----------|:---------------------------------------------------|
| `block_copy_command` | -          | 0.1.5      | 新增；PG 14-18；Rust/pgrx 0.17.0                   |
| `cloudberry`         | 2.0.0      | 2.1.0      | 内核包组；RPM release 2 修复 initdb errno 问题     |
| `cloudberry-backup`  | -          | 2.1.0      | 新增 Cloudberry 备份工具包                         |
| `cloudberry-pxf`     | -          | 2.1.0      | 新增 Cloudberry PXF 包                             |
| `credcheck`          | 4.6        | 4.7        | 升级；PG 14-18；PGDG                               |
| `datasketches`       | -          | 1.7.0      | 新增；PG 14-18                                     |
| `ddl_historization`  | 0.0.7      | 0.2        | 升级                                               |
| `documentdb`         | 0.109      | 0.110      | 升级到上游版本；PG 15-18                           |
| `external_file`      | -          | 1.2        | 新增；PG 14-18                                     |
| `logical_ddl`        | -          | 0.1.0      | 新增；PG 14-18                                     |
| `nominatim_fdw`      | 1.1.0      | 1.2        | 升级                                               |
| `onesparse`          | -          | 1.0.0      | 新增；仅 PG 18                                     |
| `orioledb`           | beta15 1.7 | beta15 1.7 | 配套 OriolePG 17.18                                |
| `oriolepg`           | 17.16      | 17.18      | 内核补丁集更新                                     |
| `parray_gin`         | -          | 1.5.0      | 新增后升级；PG 14-18                               |
| `pg_accumulator`     | -          | 1.1.3      | 新增；PG 14-18                                     |
| `pg_anon`            | 3.0.1      | 3.0.13     | 升级；Rust/pgrx 0.16.1 -> 0.17.0                   |
| `pg_background`      | 1.8        | 1.9.2      | 仅 DEB                                             |
| `pg_bikram_sambat`   | -          | 0.1.0      | 新增；Bikram Sambat 日期类型与 AD/BS 转换函数      |
| `pg_byteamagic`      | -          | 0.2.4      | 新增；PG 14-18                                     |
| `pg_cardano`         | 1.1.1      | 1.2.0      | 升级；Rust/pgrx 0.17.0                             |
| `pg_clickhouse`      | 0.1.5      | 0.2.0      | 升级                                               |
| `pg_datasentinel`    | -          | 1.0        | 新增；PG 15-18                                     |
| `pg_dbms_job`        | 1.5        | 2.0        | 升级；PG 14-18；PGDG                               |
| `pg_dispatch`        | -          | 0.1.5      | 新增；PG 14-18                                     |
| `pg_failover_slots`  | 1.2.0      | 1.2.1      | 升级                                               |
| `pg_fsql`            | -          | 1.1.0      | 新增；PG 14-18                                     |
| `pg_incremental`     | 1.4.1      | 1.5.0      | 升级                                               |
| `pg_isok`            | -          | 1.4.1      | 新增；PG 14-18                                     |
| `pg_ivm`             | 1.13       | 1.14       | 升级；PG 14-18                                     |
| `pg_kazsearch`       | -          | 2.0.0      | 新增；PG 16-18；Rust/pgrx 0.17.0                   |
| `pg_liquid`          | -          | 0.1.7      | 新增；PG 14-18                                     |
| `pg_pathcheck`       | -          | 0.9.1      | 新增；PG 17-18；需 shared_preload_libraries        |
| `pg_query_rewrite`   | -          | 0.0.5      | 新增；PG 14-18                                     |
| `pg_regresql`        | -          | 2.0.0      | 新增；PG 14-18                                     |
| `pg_rrf`             | -          | 0.0.3      | 新增；PG 14-17；Rust/pgrx 0.16.1 -> 0.17.0         |
| `pg_savior`          | 0.0.1      | 0.1.0      | 升级；高风险 DDL/DML 防护 hook；需 preload 或 LOAD |
| `pg_search`          | 0.22.2     | 0.23.1     | 升级；PG 15-18；pgrx 0.18.0                        |
| `pg_slug_gen`        | -          | 1.0.0      | 新增；PG 15-18                                     |
| `pg_stat_ch`         | -          | 0.3.6      | 新增后升级；PG 16-18；EL8 break                    |
| `pg_store_plans`     | 1.9        | 1.10       | 升级                                               |
| `pg_strict`          | 1.0.3      | 1.0.5      | 升级；Rust/pgrx 0.16.1 -> 0.17.0                   |
| `pg_text_semver`     | -          | 1.2.1      | 新增；PG 14-18                                     |
| `pg_textsearch`      | 0.5.0      | 1.1.0      | 升级；PG 17-18；需 shared_preload_libraries        |
| `pg_trickle`         | 0.16.0     | 0.40.0     | 升级；仅 PG 18；pgrx 0.18.0                        |
| `pg_tzf`             | 0.2.3      | 0.2.4      | 升级；Rust/pgrx 0.17.0                             |
| `pg_vectorize`       | 0.26.0     | 0.26.1     | 升级；Rust/pgrx 0.16.1 -> 0.17.0                   |
| `pg_variables`       | -          | 1.2.5      | 新增；PG 14-18                                     |
| `pg_when`            | -          | 0.1.9      | 新增；PG 14-18；Rust/pgrx 0.17.0                   |
| `pgxicor`            | 0.1.0      | 0.1.1      | 升级                                               |
| `pgcalendar`         | -          | 1.1.0      | 新增；PG 14-18                                     |
| `pgclone`            | -          | 4.0.0      | 新增后升级；PG 14-18                               |
| `pgelog`             | -          | 1.0.2      | 新增；PG 14-18                                     |
| `pglinter`           | 1.1.1      | 1.1.2      | 升级；Rust/pgrx 0.16.1 -> 0.17.0                   |
| `pglock`             | -          | 1.0.0      | 新增；PG 14-18                                     |
| `pgmq`               | 1.11.0     | 1.11.1     | 升级；PG 14-18                                     |
| `pgmqtt`             | -          | 0.1.0      | 新增；PG 14-18；Rust/pgrx 0.16.1 -> 0.17.0         |
| `pgproto`            | -          | 0.5.0      | 新增后升级；原生 Protobuf 支持                     |
| `pghydro`            | -          | 6.6        | 新增；PG 14-18                                     |
| `pgx_ulid`           | 0.2.2      | 0.2.3      | 升级；Rust/pgrx 0.17.0                             |
| `plv8`               | 3.2.4      | 3.2.4-2    | 仅 RPM；EL10 构建修复                              |
| `PolarDB`            | 15.15      | 17.9.1.0   | PG 15 -> 17                                        |
| `postgresbson`       | -          | 2.0.2      | 新增；PG 14-18                                     |
| `postgis`            | 3.6.2      | 3.6.3      | 仅 DEB                                             |
| `prefix`             | 1.2.10     | 1.2.11     | 升级；PG 14-18；PGDG                               |
| `provsql`            | -          | 1.2.3      | 新增；PG 14-18                                     |
| `rdf_fdw`            | -          | 2.5.0      | 新增后升级；PG 14-18                               |
| `rdkit`              | -          | 202503.6   | 新增；PG 14-18                                     |
| `re2`                | -          | 0.1.1      | 新增；PG 16-18                                     |
| `storage_engine`     | -          | 1.3.4      | 新增后升级；PG 14-18；列式与行压缩表访问方法       |
| `supautils`          | 3.1.0      | 3.2.1      | 升级                                               |
| `system_stats`       | 3.2        | 4.0        | 升级                                               |
| `timescaledb`        | 2.25.2     | 2.26.4     | 升级；TSL 小版本更新                               |
| `ulak`               | -          | 0.0.2      | 新增；PG 14-18                                     |
| `wrappers`           | 0.5.7      | 0.6.0      | 升级；Rust/pgrx 0.16.1 -> 0.17.0                   |
{.wide .expand}


**基础设施软件包更新**

| 包名                         | 旧版本         | 新版本         | 备注                             |
|:-----------------------------|:---------------|:---------------|:---------------------------------|
| `alertmanager`               | 0.31.1         | 0.32.1         |                                  |
| `agentsview`                 | 0.15.0         | 0.26.0         |                                  |
| `claude`                     | 2.1.81         | 2.1.123        | 通过 8118 代理下载并核验         |
| `code`                       | 1.112.0        | 1.118.1        | 直链元数据更新                   |
| `code-server`                | 4.112.0        | 4.117.0        | 直链元数据更新                   |
| `codex`                      | 0.116.0        | 0.125.0        | 从预发布链收敛到稳定版后继续升级 |
| `crush`                      | 0.51.2         | 0.64.0         | 直链元数据更新                   |
| `dblab`                      | 0.34.3         | 0.38.0         |                                  |
| `duckdb`                     | 1.5.0          | 1.5.2          |                                  |
| `etcd`                       | 3.6.9          | 3.6.10         | 统一软件包版本                   |
| `garage`                     | 2.2.0          | 2.3.0          |                                  |
| `genai-toolbox`              | 0.27.0         | 1.1.0          | 上游已更名为 mcp-toolbox         |
| `golang`                     | 1.26.1         | 1.26.2         |                                  |
| `grafana`                    | 12.4.1         | 13.0.1         | 主版本升级后继续刷新元数据       |
| `grafana-infinity-ds`        | 3.7.4          | 3.8.0          |                                  |
| `grafana-plugins`            | 12.3.0         | 13.0.0         | Noarch 插件包，手工归集          |
| `grafana-victoriametrics-ds` | 0.23.1         | 0.24.0         |                                  |
| `hugo`                       | 0.158.0        | 0.161.1        |                                  |
| `maddy`                      | 0.8.2          | 0.9.3          |                                  |
| `mcli`                       | 20260321000000 | 20260417000000 | pgsty 分支，修复 cve             |
| `minio`                      | 20260325000000 | 20260417000000 | pgsty 分支，修复 cve             |
| `mongodb_exporter`           | 0.49.0         | 0.50.0         |                                  |
| `node_exporter`              | 1.10.2         | 1.11.1         |                                  |
| `nodejs`                     | 24.14.0        | 24.15.0        | 维持在 24.x 策略线               |
| `npgsqlrest`                 | 3.11.1         | 3.12.0         |                                  |
| `opencode`                   | 1.2.27         | 1.14.30        | 改为版本化缓存并重新构建         |
| `pg_exporter`                | 1.2.1          | 1.2.2          | 直链元数据更新                   |
| `pgflo`                      | 0.0.15         | -              | 已移除                           |
| `pgschema`                   | 1.7.4          | 1.9.0          |                                  |
| `pig`                        | 1.3.2          | 1.4.1          | 仅更新元信息                     |
| `postgrest`                  | 14.7           | 14.10          |                                  |
| `prometheus`                 | 3.10.0         | 3.11.3         |                                  |
| `rainfrog`                   | 0.3.17         | 0.3.18         |                                  |
| `rclone`                     | 1.73.2         | 1.73.5         | 直链元数据更新                   |
| `rustfs`                     | 1.0.0-alpha.89 | 1.0.0-b1       | 预发布版本线                     |
| `sabiql`                     | 1.8.2          | 1.11.1         |                                  |
| `seaweedfs`                  | 4.17           | 4.22           |                                  |
| `sqlcmd`                     | 1.9.0          | 1.10.0         |                                  |
| `stalwart`                   | 0.15.5         | 0.16.2         |                                  |
| `tigerbeetle`                | 0.16.77        | 0.17.2         |                                  |
| `tigerfs`                    | 0.5.0          | 0.6.0          |                                  |
| `timescaledb-tools`          | 0.18.2         | 0.19.0         | 重新构建 timescaledb-tune        |
| `uv`                         | 0.10.12        | 0.11.8         |                                  |
| `victoria-logs`              | 1.48.0         | 1.50.0         | 主包                             |
| `victoria-metrics`           | 1.138.0        | 1.142.0        |                                  |
| `victoria-metrics-cluster`   | 1.138.0        | 1.142.0        | VictoriaMetrics 配套组件         |
| `victoria-traces`            | 0.8.0          | 0.8.2          |                                  |
| `vip-manager`                | 4.0.0          | 4.2.0          | 直链元数据更新                   |
| `vlagent`                    | 1.48.0         | 1.50.0         | VictoriaLogs 配套组件            |
| `vlogscli`                   | 1.48.0         | 1.50.0         | VictoriaLogs 配套组件            |
| `vmutils`                    | 1.138.0        | 1.142.0        | VictoriaMetrics 配套组件         |
| `vector`                     | 0.54.0         | 0.55.0         | 直链元数据更新                   |
| `v2ray`                      | 5.47.0         | 5.48.0         |                                  |
| `xray`                       | 26.2.6         | 26.3.27        |                                  |
{.wide .expand}

**校验和**

```bash
58a914fce7bc521b65e167f66e7961a3  pigsty-v4.3.0.tgz
9ce070efb0420057a83c632b2856d1b3  pigsty-pkg-v4.3.0.d12.aarch64.tgz
bf21c36d3aff94a1a6353130597ffa85  pigsty-pkg-v4.3.0.d12.x86_64.tgz
81b4790c4e5567cee9d1beadd06e48e6  pigsty-pkg-v4.3.0.d13.aarch64.tgz
06baab9341ab683eaeea2e066b28a0f4  pigsty-pkg-v4.3.0.d13.x86_64.tgz
fb4bf751df5e09f547c49b8ab7cac9a0  pigsty-pkg-v4.3.0.el10.aarch64.tgz
a3e752c8148122d1eaea74a6d8d8df0d  pigsty-pkg-v4.3.0.el10.x86_64.tgz
cb2a9af36615513e66fd5ac3e9f4d797  pigsty-pkg-v4.3.0.el9.aarch64.tgz
e24641a879dec7a8eea74dab42f85920  pigsty-pkg-v4.3.0.el9.x86_64.tgz
6b675fd8d9e039193481f0838aa4b92c  pigsty-pkg-v4.3.0.u22.aarch64.tgz
c0e344ccb9d190a619591e5d46116424  pigsty-pkg-v4.3.0.u22.x86_64.tgz
3e0ec9534cf595201ec79eb1fc6549d8  pigsty-pkg-v4.3.0.u24.aarch64.tgz
0a3d19513eca9615bdd66a4b2bf66f1d  pigsty-pkg-v4.3.0.u24.x86_64.tgz
683a10ff8fd993358d6befa9f4e02913  pigsty-pkg-v4.3.0.u26.aarch64.tgz
fd1ea5cd5554bfe91fadd51ad80860e3  pigsty-pkg-v4.3.0.u26.x86_64.tgz
```

------

## v4.2.2

**亮点特性**

- Insforge 2.0.1 自建模板
- Infra 软件包批量更新，MinIO/MCLI 更新至 20260321
- 新增 infra 软件包：tigerfs, pgstream, sql-studio, rainfog, crush
- 更新 PG 工具：数据恢复 pdu，连接池 pgdog
- 更新 PG 扩展：pg_search, pgsentinel, pg_track_optimizer, pgcollection, pg_ttl_index, pg_clickhouse
- 更新 PG 内核：IvorySQL 5.1 -> 5.3

**PostgreSQL 软件包更新**

| 包名               | 旧版本  | 新版本    | 备注       |
|:-------------------|:--------|:----------|:-----------|
| pg_search          | 0.21.12 | 0.22.2    |            |
| pgsentinel         | 1.4.0   | 1.4.1     | 仅更新 rpm |
| pg_track_optimizer | 0.9.1   | 0.9.2     |            |
| pgcollection       | 1.0.0   | 2.0.0     |            |
| pg_ttl_index       | 2.0.0   | 3.0.0     |            |
| pg_clickhouse      | 0.1.4   | 0.1.5     |            |
| pdu                |         | 3.0.25.12 | 新增       |
| pgdog              |         | 0.1.32    | 新增       |

**基础设施软件包更新**

| 名称                       | 旧版本         | 新版本         | 备注 |
|:---------------------------|:---------------|:---------------|:-----|
| `grafana`                  | 12.4.0         | 12.4.1         |      |
| `pgbackrest_exporter`      | 0.22.0         | 0.23.0         |      |
| `redis_exporter`           | 1.81.0         | 1.82.0         |      |
| `victoria-logs`            | 1.47.0         | 1.48.0         |      |
| `vlagent`                  | 1.47.0         | 1.48.0         |      |
| `vlogscli`                 | 1.47.0         | 1.48.0         |      |
| `victoria-traces`          | 0.7.1          | 0.8.0          |      |
| `duckdb`                   | 1.4.4          | 1.5.0          |      |
| `pg_timetable`             | 6.2.0          | 6.3.0          |      |
| `pgschema`                 | 1.4.2          | 1.7.4          |      |
| `pgstream`                 | -              | 1.0.1          | 新增 |
| `tigerbeetle`              | 0.16.75        | 0.16.77        |      |
| `grafana-victorialogs-ds`  | 0.26.2         | 0.26.3         |      |
| `grafana-infinity-ds`      | 3.7.3          | 3.7.4          |      |
| `caddy`                    | 2.11.1         | 2.11.2         |      |
| `npgsqlrest`               | 3.10.0         | 3.11.1         |      |
| `postgrest`                | 14.5           | 14.7           |      |
| `opencode`                 | 1.2.17         | 1.2.27         |      |
| `pev2`                     | 1.20.2         | 1.21.0         |      |
| `golang`                   | 1.26.0         | 1.26.1         |      |
| `vector`                   | 0.53.0         | 0.54.0         |      |
| `rclone`                   | 1.73.1         | 1.73.2         |      |
| `code-server`              | 4.109.5        | 4.112.0        |      |
| `code`                     | 1.109.4        | 1.112.0        |      |
| `seaweedfs`                | 4.15           | 4.17           |      |
| `uv`                       | 0.10.8         | 0.10.12        |      |
| `codex`                    | 0.110.0        | 0.116.0        |      |
| `v2ray`                    | 5.44.1         | 5.47.0         |      |
| `sabiql`                   | 1.6.2          | 1.8.2          |      |
| `sql-studio`               | -              | 0.1.51         | 新增 |
| `rainfrog`                 | -              | 0.3.17         | 新增 |
| `agentsview`               | 0.10.0         | 0.15.0         |      |
| `crush`                    | -              | 0.51.2         | 新增 |
| `tigerfs`                  | -              | 0.5.0          | 新增 |
| `victoria-metrics`         | 1.137.0        | 1.138.0        |      |
| `victoria-metrics-cluster` | 1.137.0        | 1.138.0        |      |
| `vmutils`                  | 1.137.0        | 1.138.0        |      |
| `hugo`                     | 0.157.0        | 0.158.0        |      |
| `rustfs`                   | 1.0.0-alpha.85 | 1.0.0-alpha.89 |      |
| `mysqld_exporter`          | 0.18.0         | 0.19.0         |      |
| `pg_exporter`              | 1.2.0          | 1.2.1          |      |
| `pig`                      | 1.3.1          | 1.3.2          |      |
| `minio`                    | 20260214       | 20260321       |      |
| `mcli`                     | 20260213       | 20260321       |      |
| `claude`                   | 2.1.68         | 2.1.81         |      |
| `ivroysql`                 | 5.1            | 5.3            |      |
{.wide .expand}

**校验和**

```bash
0d9f907ff626203578c687d1418b38ba  pigsty-pkg-v4.2.2.d12.aarch64.tgz
4129baf773c3005f4d697cf452f927a0  pigsty-pkg-v4.2.2.d12.x86_64.tgz
40d5a0d9c2a97615bf0421bae42458ae  pigsty-pkg-v4.2.2.d13.aarch64.tgz
cf91113a2296ad11fff79802ac9b1483  pigsty-pkg-v4.2.2.d13.x86_64.tgz
dbccfeb3978ffb928bd0b501c3c0d42d  pigsty-pkg-v4.2.2.el10.aarch64.tgz
8c848a4e3fa93c2455285fbcad5ddd78  pigsty-pkg-v4.2.2.el10.x86_64.tgz
7c15c9a36f7d2dd740019c20e8c75a4b  pigsty-pkg-v4.2.2.el9.aarch64.tgz
7d6e9e529236a0db2382f42660790ed9  pigsty-pkg-v4.2.2.el9.x86_64.tgz
8f64bb14885ce330603172b186062671  pigsty-pkg-v4.2.2.u22.aarch64.tgz
16d4c36c9e1ff848848c34a257b1025c  pigsty-pkg-v4.2.2.u22.x86_64.tgz
401230741af5b04f163ffc8e688315ab  pigsty-pkg-v4.2.2.u24.aarch64.tgz
5312aa0841694fc560778b9377a32c89  pigsty-pkg-v4.2.2.u24.x86_64.tgz
cabeeb898b56b26c0855f33d5e60411a  pigsty-v4.2.2.tgz
```


------

## v4.2.1

这是一个维护版本，新增了 3 个扩展插件，

**主要变更**

- **新增扩展**：`pg_eviltransform` 加入 GIS 包组，`pg_pinyin` 加入 FTS 包组，`pg_qos` 加入 Admin 包组 —— 均支持 PG 14–18。
- **移除 PG13**：所有平台变体（EL7/8/9/10、Debian 12/13、Ubuntu 22/24，x86_64 与 aarch64）中的 `pgdg13`、`pgdg13-nonfree` 仓库条目和 PG13 包别名（`pg13-*`）全部移除。
- 配置模板（`fat.yml`、`pro.yml`、`dev.yml`、`el.yml`、`debian.yml`）不再引用 PG13 包或仓库。扩展版本注释更新为仅覆盖 PG 14–18。
- **Percona 仓库**：Origin URL 从 `ppg-18.1` 更新为 `ppg-18.3`，跟踪最新 Percona PostgreSQL 发行版。
- **Nginx 仓库**：Debian/Ubuntu 平台上 Nginx 上游 APT 仓库的模块标签从 `infra` 修正为 `nginx`。
- **UV Venv 修复**：`roles/node/tasks/pkg.yml` 现在会先检查虚拟环境是否已存在，避免重复执行 `uv venv` 导致的冗余创建或重新置备报错。
- **Docker 镜像**：Pigsty Docker 镜像基础包中新增 `less`。
- **Demo 配置**：`el.yml` 和 `debian.yml` 示例配置的默认防火墙规则新增 `5432` 端口，支持直接访问 PostgreSQL。

**兼容性说明**

PostgreSQL 13 已于 2025-11-13 [到达生命周期终点](https://www.postgresql.org/support/versioning/)。
PGDG YUM 仓库已经归档移除 [pg13](https://yum.postgresql.org/news/pg13-end-of-life/) / [pg12](https://yum.postgresql.org/news/pg12-end-of-life/) 目录。
如果您在 EL 系统上安装 Pigsty （即使没有使用 PG 13 版本），也有可能因为仓库访问失败而导致安装或更新失败。

您可以选择直接使用 Pigsty v4.2.1，或者手工修改 `roles/node_id/vars/` 您对应操作系统 `repo_upstream_default` 变量，移除仓库定义中的 pg13 一行即可。

此外，EL8 仍然在 Pigsty 的兼容操作系统中，但从此版本开始将不再发布 el8 的离线软件包。

本版本没有其他破坏性 API 或配置变更。

**7 个提交**，84 文件变更，+4,925 / -5,351 行（`v4.2.0..v4.2.1`，2026-03-04 ~ 2026-03-06）

**PostgreSQL 软件包更新**

| 包名             | 旧版本  | 新版本  | 备注                          |
|:-----------------|:--------|:--------|:------------------------------|
| timescaledb      | 2.25.1  | 2.25.2  |                               |
| vchord           | 1.1.0   | 1.1.1   | 新增 clang 构建依赖，修复错误 |
| vchord_bm25      | 0.3.0-1 | 0.3.0-2 | 修复版本注入问题              |
| aggs_for_vecs    | 1.4.0   | 1.4.1   |                               |
| pg_search        | 0.21.9  | 0.21.12 |                               |
| pg_pinyin        | -       | 0.0.2   | 新增扩展                      |
| pg_eviltransform | -       | 0.0.2   | 新增扩展                      |
| pg_qos           | -       | 1.0.0   | 新增扩展，QoS 资源治理        |


**基础设施软件包更新**

| 名称                       | 旧版本         | 新版本         | 备注 |
|:---------------------------|:---------------|:---------------|:-----|
| `asciinema`                | 3.1.0          | 3.2.0          |      |
| `grafana-infinity-ds`      | 3.7.2          | 3.7.3          |      |
| `victoria-metrics`         | 1.136.0        | 1.137.0        |      |
| `victoria-metrics-cluster` | 1.136.0        | 1.137.0        |      |
| `vmutils`                  | 1.136.0        | 1.137.0        |      |
| `hugo`                     | 0.155.3        | 0.157.0        |      |
| `opencode`                 | 1.2.15         | 1.2.17         |      |
| `rustfs`                   | 1.0.0-alpha.83 | 1.0.0-alpha.85 |      |
| `seaweedfs`                | 4.13           | 4.15           |      |
| `tigerbeetle`              | 0.16.74        | 0.16.75        |      |
| `uv`                       | 0.10.4         | 0.10.8         |      |
| `codex`                    | 0.105.0        | 0.110.0        |      |
| `claude`                   | 2.1.59         | 2.1.68         |      |
| `xray`                     | -              | 26.2.6         | 新增 |
| `gost`                     | -              | 2.12.0         | 新增 |
| `sabiql`                   | -              | 1.6.2          | 新增 |
| `agentsview`               | -              | 0.10.0         | 新增 |
{.wide .expand}


**校验和**

```bash
262b7671424a38b208872582fe835ef8  pigsty-v4.2.1.tgz
62edcca1d1e572a247be018e1c26eda8  pigsty-pkg-v4.2.1.d12.aarch64.tgz
1d55367e2fd9106e6f18b7ee112be736  pigsty-pkg-v4.2.1.d12.x86_64.tgz
f122b1e5ba8a7ae8e3dc6e6dd53eba65  pigsty-pkg-v4.2.1.d13.aarch64.tgz
617a76bfc8df8766e78abf24339152eb  pigsty-pkg-v4.2.1.d13.x86_64.tgz
908509b350403ad1a4a27a88795fee06  pigsty-pkg-v4.2.1.el10.aarch64.tgz
70cb4afd90ed7aea6ab43a264f8eb4a8  pigsty-pkg-v4.2.1.el10.x86_64.tgz
98fbd67334f5c674b12e6af81ef76923  pigsty-pkg-v4.2.1.el9.aarch64.tgz
687fa741ccd9dcf611a2aa964bcf1de8  pigsty-pkg-v4.2.1.el9.x86_64.tgz
a2a30f4b1146b3e79be91d5be57615b6  pigsty-pkg-v4.2.1.u22.aarch64.tgz
7a1f571bd8526106775c175ba728eee1  pigsty-pkg-v4.2.1.u22.x86_64.tgz
a5574071bac1955798265f71ad73c3d4  pigsty-pkg-v4.2.1.u24.aarch64.tgz
59a7632c650a3c034f1fe6cd589d7ab5  pigsty-pkg-v4.2.1.u24.x86_64.tgz
```

------

## v4.2.0

**亮点特性**

- 离线小版本跟进 PostgreSQL 紧急小版本：18.3、17.9、16.13、15.17、14.22。
- PostgreSQL 扩展总数达到 461 个。
- PG 内核更新：Babelfish、AgensGraph、pgEdge、OriolePG、OpenHalo、Cloudberry。
- Babelfish 模板切换到 Pigsty 自建维护的 PG17 兼容版本，移除对 WiltonDB 仓库的依赖。
- 更新 Supabase 镜像与自建模板至最新版本，使用自行维护的 [MinIO 分支 pgsty/minio](https://github.com/pgsty/minio)

**主要变更**

- `mssql` 模板切换到 Babelfish PG17 默认：`pg_version: 17`，`pg_packages: [babelfish, pgsql-common, sqlcmd]`，并移除额外 `mssql` repo 依赖。
- `pg_home_map` 调整：`mssql` 指向 `/usr/babelfish-$v/`，`gpsql` 指向 `/usr/local/cloudberry`，统一内核路径语义。
- `package_map` 新增 `cloudberry` 独立映射，并修复 `babelfish*` 组件别名到版本化包名（RPM/DEB）。
- Redis 默认主目录从 `/data` 调整为 `/data/redis`；部署阶段阻止旧默认值继续使用，`redis_remove` 增加旧路径兼容清理。
- `configure` 支持 `-o` 绝对路径输出并自动建目录；区域探测改为三态（境内/境外/离线回退），修复 `behind_gfw()` 卡住问题。
- 修复 Debian/Ubuntu 默认仓库 URL（`updates/backports/security` 对应关系）与中国区镜像组件字段，避免节点初始化拉包失败。
- Supabase 应用栈例行升级（含 PostgREST `14.5`、Vector `0.53.0` 等）并补齐 S3 协议访问密钥变量。
- Rich/Sample 模板显式补全 `dbuser_meta` 默认值；`node.sh` 中 systemd 自动补全逻辑简化。
- `pgbackrest` 初始化增加重试（2 次、间隔 5 秒），缓解 `stanza-create` 与 `archive-push` 锁竞争失败。
- Vibe 模板更新：内置 `@anthropic-ai/claude-code`、`@openai/codex`、`happy-coder` 等 npm 工具，默认示例补入 `age` 扩展。


**PG 软件更新**

- PostgreSQL 18.3, 17.9, 16.13, 15.17, 14.22
- [RPM Changelog 2026-02-27](/docs/repo/pgsql/rpm/#2026-02-27)
- [DEB Changelog 2026-02-27](/docs/repo/pgsql/deb/#2026-02-27)
- 核心升级：`timescaledb 2.25.0 -> 2.25.1`，`citus 14.0.0-3 -> 14.0.0-4`，`pg_search -> 0.21.9`
- 新增/重建：`pgedge 17.9`，`spock 5.0.5`，`lolor 1.2.2`，`snowflake 2.4`，`babelfish 5.5.0`，`cloudberry 2.0.0`
- 内核配套：`oriolepg 17.11 -> 17.16`，`orioledb beta12 -> beta14`，`openhalo 14.10 -> 1.0(14.18)`

| 包名                | 旧版本          | 新版本   | 备注                         |
|:--------------------|:----------------|:---------|:-----------------------------|
| `timescaledb`       | 2.25.0          | 2.25.1   |                              |
| `citus`             | 14.0.0-3        | 14.0.0-4 | 使用最新官方版本重新构建     |
| `age`               | 1.7.0           | 1.7.0    | 新增 PG 17 的 1.7.0 版本支持 |
| `pgmq`              | 1.10.0          | 1.10.1   | 当前没有该扩展包             |
| `pg_search`         | 0.21.7 / 0.21.6 | 0.21.9   | RPM/DEB 旧版本不同           |
| `oriolepg`          | 17.11           | 17.16    | OriolePG 内核更新            |
| `orioledb`          | beta12          | beta14   | 配套 OriolePG 17.16          |
| `openhalo`          | 14.10           | 1.0      | 更新并重命名，14.18          |
| `pgedge`            | -               | 17.9     | 新增多主边缘分布式内核       |
| `spock`             | -               | 5.0.5    | 新增，pgEdge 核心扩展        |
| `lolor`             | -               | 1.2.2    | 新增，pgEdge 核心扩展        |
| `snowflake`         | -               | 2.4      | 新增，pgEdge 核心扩展        |
| `babelfishpg`       | -               | 5.5.0    | 新增 BabelfishPG 包组        |
| `babelfish`         | -               | 5.5.0    | 新增 Babelfish 兼容包        |
| `antlr4-runtime413` | -               | 4.13     | 新增 Babelfish 依赖运行时    |
| `cloudberry`        | -               | 2.0.0    | 仅 RPM 构建                  |
| `pg_background`     | -               | 1.8      | 仅 DEB 构建                  |
{.wide .expand}

**基础设施软件更新**

| 名称                         | 旧版本         | 新版本         |
|:-----------------------------|:---------------|:---------------|
| `grafana`                    | 12.3.2         | 12.4.0         |
| `prometheus`                 | 3.9.1          | 3.10.0         |
| `mongodb_exporter`           | 0.47.2         | 0.49.0         |
| `victoria-metrics`           | 1.135.0        | 1.136.0        |
| `victoria-metrics-cluster`   | 1.135.0        | 1.136.0        |
| `vmutils`                    | 1.135.0        | 1.136.0        |
| `victoria-logs`              | 1.45.0         | 1.47.0         |
| `vlagent`                    | 1.45.0         | 1.47.0         |
| `vlogscli`                   | 1.45.0         | 1.47.0         |
| `loki`                       | 3.6.5          | 3.6.7          |
| `promtail`                   | 3.6.5          | 3.6.7          |
| `logcli`                     | 3.6.5          | 3.6.7          |
| `grafana-victorialogs-ds`    | 0.24.1         | 0.26.2         |
| `grafana-victoriametrics-ds` | 0.21.0         | 0.23.1         |
| `grafana-infinity-ds`        | 3.7.0          | 3.7.2          |
| `redis_exporter`             | 1.80.2         | 1.81.0         |
| `etcd`                       | 3.6.7          | 3.6.8          |
| `dblab`                      | 0.34.2         | 0.34.3         |
| `tigerbeetle`                | 0.16.72        | 0.16.74        |
| `seaweedfs`                  | 4.09           | 4.13           |
| `rustfs`                     | 1.0.0-alpha.82 | 1.0.0-alpha.83 |
| `uv`                         | 0.10.0         | 0.10.4         |
| `kafka`                      | 4.1.1          | 4.2.0          |
| `npgsqlrest`                 | 3.7.0          | 3.10.0         |
| `postgrest`                  | 14.4           | 14.5           |
| `caddy`                      | 2.10.2         | 2.11.1         |
| `rclone`                     | 1.73.0         | 1.73.1         |
| `pev2`                       | 1.20.1         | 1.20.2         |
| `genai-toolbox`              | 0.25.0         | 0.27.0         |
| `opencode`                   | 1.1.59         | 1.2.15         |
| `claude`                     | 2.1.37         | 2.1.59         |
| `codex`                      | 0.104.0        | 0.105.0        |
| `code`                       | 1.109.2        | 1.109.4        |
| `code-server`                | 4.108.2        | 4.109.2        |
| `nodejs`                     | 24.13.1        | 24.14.0        |
| `pig`                        | 1.1.2          | 1.3.0          |
| `stalwart`                   | -              | 0.15.5         |
| `maddy`                      | -              | 0.8.2          |
{.wide .expand}


**API 变化**

- `pg_mode` 增加 `agens` 与 `pgedge`。
- `mssql` 默认配置改为 `pg_version: 17` + `pg_packages: [babelfish, pgsql-common, sqlcmd]`。
- `pg_home_map` 与 `package_map` 的内核/包别名映射更新（Babelfish / OpenHalo / IvorySQL / Cloudberry / pgEdge 家族）。
- `redis_fs_main` 默认值改为 `/data/redis`，并新增部署保护与移除兼容策略。
- `configure` 输出路径与区域探测逻辑更新，增加离线回退告警；SSH 探测统一超时参数。
- `grafana.ini.j2` 跟进 Grafana 12.4 新配置项与废弃项调整。

**兼容性说明**

- 存量 Redis 配置如果仍使用 `redis_fs_main: /data`，请先改为 `/data/redis` 再执行部署。
- Grafana 12.4 后 data link 合并行为变化，本版本已将关键链接下沉到字段 override 规避冲突；如有自定义看板，建议同步检查。

**26 个提交**，122 文件变更，+2,116 / -2,215 行（`v4.1.0..v4.2.0`，2026-02-15 ~ 2026-02-28）

**校验和**

```bash
24a90427a7e7351ca1a43a7d53289970  pigsty-v4.2.0.tgz
d980edf5eeb0419d4f1aa7feb0100e14  pigsty-pkg-v4.2.0.d12.aarch64.tgz
24bc237d841457fbdcc899e1d0a3f87e  pigsty-pkg-v4.2.0.d12.x86_64.tgz
e395b38685e2ecbe9c3a2850876d9b7b  pigsty-pkg-v4.2.0.d13.aarch64.tgz
c5c8776f9bead9f29528b26058801f83  pigsty-pkg-v4.2.0.d13.x86_64.tgz
28ea40434bd06135fc8adc0df1c8407d  pigsty-pkg-v4.2.0.el10.aarch64.tgz
58ad715ac20dc1717d1687daecfcf625  pigsty-pkg-v4.2.0.el10.x86_64.tgz
008f955439ea311581dd0ebcf5b8bd34  pigsty-pkg-v4.2.0.el8.aarch64.tgz
2acfd127a517b09f07540f808fe9547a  pigsty-pkg-v4.2.0.el8.x86_64.tgz
58e62a92f35291a40e3f05839a1b6bc4  pigsty-pkg-v4.2.0.el9.aarch64.tgz
d311bfdf5d5f60df5fe6cb3d4ced4f9c  pigsty-pkg-v4.2.0.el9.x86_64.tgz
c98972fe9226657ac1faa7b72a22498b  pigsty-pkg-v4.2.0.u22.aarch64.tgz
44a174ee9ba030ac1ea386cf0b85f6e7  pigsty-pkg-v4.2.0.u22.x86_64.tgz
143e404f4681c7d0bbd78ef7982cd652  pigsty-pkg-v4.2.0.u24.aarch64.tgz
00dfa86f477f3adff984906211ab3190  pigsty-pkg-v4.2.0.u24.x86_64.tgz
```


------

## v4.1.0

```bash
curl https://pigsty.cc/get | bash -s v4.1.0
```

**72 个提交**，252 文件变更，+5,744 / -5,015 行（`v4.0.0..v4.1.0`，2026-02-02 ~ 2026-02-13）

**亮点特性**

- 新增 7 个扩展，总计 **451** 个扩展支持。
- `pig` 从传统脚本接口升级为 **Agent-Native CLI**（`1.0.0 -> 1.1.0`），支持主动暴露上下文并提供 JSON/YAML 输出。
- `pig` 新增 PostgreSQL / OS **大小版本更新** 统一能力（覆盖 major/minor 升级流程）。
- `pg_exporter` 升级到 **v1.2.0**（`1.1.2 -> 1.2.0`），并修复 PG17/18 指标链路与单位换算。
- 防火墙默认安全策略更新：`node_firewall_mode` 默认改为 `zone`，`node_firewall_public_port` 默认从 `[22,80,443,5432]` 收敛为 `[22,80,443]`。
- PostgreSQL 小版本更新：18.2、17.8、16.12、15.16、14.21。
- EL 默认小版本更新到 `EL 9.7 / EL 10.1`，Debian 默认小版本更新到 `12.13 / 13.3`。
- 集中修复 PGSQL / PGCAT Grafana 看板可用性：`$dsn` 动态数据源、schema 级跳转、Age 指标、链接映射与语义一致性。
- 新增 Mattermost 一键应用模板，支持数据库、目录、门户与可选 PGFS/JuiceFS 方案。
- 重构 `infra-rm` 卸载逻辑，新增 `deregister` 分段清理能力，可回收 Victoria target、Grafana datasource、Vector 日志配置。
- 优化 PostgreSQL 默认 autovacuum 阈值，减少小表高频 vacuum/analyze。
- 修复 FD 上限链路：新增 `fs.nr_open=8M` 并统一 `LimitNOFILE=8M`，避免 systemd/setrlimit 导致服务启动失败。
- 调整 Vibe 默认体验：Jupyter 默认关闭，Claude Code 改由 npm 包统一安装管理。

**版本更新**

- Pigsty 版本：`v4.0.0 -> v4.1.0`
- `pig` CLI：`1.0.0 -> 1.1.0`（Agent-Native + 大小版本更新支持）
- `pg_exporter`：`1.1.2 -> 1.2.0`
- 默认 EL 小版本：`9.6/10.0 -> 9.7/10.1`
- 默认 Debian 小版本：`12.12/13.1 -> 12.13/13.3`

**扩展更新**
- [RPM Changelog 2026-02-12](/docs/repo/pgsql/rpm/#2026-02-12)
- [DEB Changelog 2026-02-12](/docs/repo/pgsql/deb/#2026-02-12)
- timescaledb `2.24.0 -> 2.25.0`
- pg_search `0.21.4 -> 0.21.7`
- pgmq `1.9.0 -> 1.10.0`
- pg_textsearch `0.4.0 -> 0.5.0`
- pljs `1.0.4 -> 1.0.5`
- pg_track_optimizer `0.9.1`（新增）
- nominatim_fdw `1.1.0`（新增）
- pg_utl_smtp `1.0.0`（新增）
- pg_strict `1.0.2`（新增）
- pgmb `1.0.0`（新增）
- pg_pwhash（新增支持）
- informix_fdw（新增支持）

**INFRA 组件版本**

[Infra Changelog 2026-02-12](/docs/repo/infra/log/#2026-02-12)

| 软件包           | 版本    | 软件包        | 版本     |
|------------------|---------|---------------|----------|
| victoria-metrics | 1.135.0 | victoria-logs | 1.45.0   |
| vector           | 0.53.0  | grafana       | 12.3.2   |
| alertmanager     | 0.31.1  | etcd          | 3.6.7    |
| duckdb           | 1.4.4   | pg_exporter   | 1.2.0    |
| pig              | 1.1.0   | claude        | 2.1.37   |
| opencode         | 1.1.59  | uv            | 0.10.0   |
| code-server      | 4.108.2 | caddy         | 2.10.2   |
| hugo             | 0.155.2 | cloudflared   | 2026.2.0 |
| headscale        | 0.28.0  |               |          |

**API 变化**

- `io_method` / `io_workers` 模板生效条件从 `pg_version >= 17` 更正为 `pg_version >= 18`。
- `idle_replication_slot_timeout` / `initdb --no-data-checksums` 的 PG18 守卫条件修正。
- `maintenance_io_concurrency` 生效范围放宽至 `PG13+`。
- `autovacuum_vacuum_threshold`：`oltp/crit/tiny` 从 50 提升到 500，`olap` 提升到 1000。
- `autovacuum_analyze_threshold`：`oltp/crit/tiny` 从 50 提升到 250，`olap` 提升到 500。
- `checkpoint_completion_target` 默认从 `0.90` 提升到 `0.95`。
- Node tuned 模板新增 `fs.nr_open=8388608`，并统一 `fs.file-max / fs.nr_open / LimitNOFILE` 层级关系。
- postgres、patroni、minio 的 systemd `LimitNOFILE` 从 `16777216` 调整为 `8388608`。
- `node_sysctl_params` 默认加入 `fs.nr_open: 8388608`。
- `node_firewall_mode` 默认值从 `none` 调整为 `zone`：默认启用防火墙，内网信任，公网仅开放 `node_firewall_public_port`；如需完全自管防火墙请设为 `none`。
- `node_firewall_public_port` 默认值从 `[22,80,443,5432]` 调整为 `[22,80,443]`，数据库端口 `5432` 需要按需显式添加。注意防火墙规则为“只增不删”，存量节点若已放行 `5432` 需手工移除；单机体验模板（如 `meta` / `vibe`）会显式覆盖并保留 `5432` 以便远程使用。
- `bin/validate` 新增 `pg_databases[*].parameters` 与 `pg_hba_rules[*].order` 校验支持，并修复 HBA 错误未正确返回失败的问题。
- `infra-rm.yml` 新增 `deregister`、`config`、`env` 等分段标签。
- Vibe 默认 `jupyter_enabled=false`，`npm_packages` 默认加入 `@anthropic-ai/claude-code`、`happy-coder`，并新增 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`。
- PgBouncer 参数别名收敛：`pool_size_reserve -> pool_reserve`，`pool_max_db_conn -> pool_connlimit`。

**兼容性修复（去重归并）**

- 注：同一问题的重复回补（反复引入后再次修复）仅计一次，以下按问题域归并。
- 修复 Redis `replicaof` 判空逻辑与 systemd 停止行为。
- 修复 `pg_migration` 脚本 schema/table/sequence 全限定、标识符 quoting 与日志格式字符串安全问题。
- 修复 pgsql role handler 重启对象与变量使用错误。
- 修复 blackbox 配置文件名清理项与 pgAdmin pgpass 文件格式。
- `pg_exporter` 启动改为非阻断，避免 exporter 启动失败拖慢主流程。
- VIP 地址解析逻辑简化，未显式 CIDR 时默认掩码 `24`。
- MinIO 健康检查重试从 `3` 提升到 `5`。
- 节点主机名设置改用 hostname 模块，替代 shell 调用。
- 修复 `app/electric` 与 `app/pg_exporter` 的 `.env` 格式为标准 `KEY=VALUE`。
- 修复 `pigsty.yml` 的 `pg_crontab` 语法错误。
- 更新 ETCD 文档，明确默认 TLS 与可选 mTLS 的语义差异。
- 修复 `repo-add` 参数传递、Debian 中国镜像组件兼容性、`bin/psql.py` 的 Python3 兼容性。
- 加固 redis exporter 凭据文件权限，减少敏感信息暴露风险。
- `pgsql-user.yml` 隐藏用户凭据日志输出并对敏感步骤启用 `no_log`。
- 修复 `pg_monitor` 注册 Victoria target 的 gate 条件。
- `pg_remove` 备份清理改为集群级目录，避免误删其他集群备份。

**提交清单（v4.0.0..v4.1.0，共 72，2026-02-02 ~ 2026-02-13）**

```text
7410de401 v4.1.0 release
fa31213ce conf(node): default firewall to zone with single-node 5432 override
bb8382c58 update default extension list to 451
770d01959 hide user credential in pgsql-user playbook
7219a896c pg_monitor: fix victoria registration gate conditions
084c98432 remove one cluster in backup dir during pg_remove
7005617f1 pgsql: drop legacy pgbouncer pool parameter aliases
f8165a886 docs(roles): fix typos and align juice role documentation
06a589218 chore(meta): normalize platform versions for current lint schema
e0a208248 fix(roles): harden redis exporter file permissions
fd0469881 terraform/vagrant: parameterize aliyun region/zone, fix vagrant scripts
74c59aabe grafana: fix dashboard links, descriptions, and overrides
443e58724 conf: clean legacy params and fix template references
536c4b39d adjust grafana dashboard dead links
f3b9866ce grafana(pgsql): fix panel typos and title consistency
bcb69be11 grafana(pgsql): fix drilldown links and variable mappings
1ce4374a1 grafana: fill pglog panel titles and normalize wording
2d127f9f4 grafana: fix minio traffic metrics and pigsty dashboard links
9d3ca0118 grafana: align victoria instance dashboards with query scope
55bc61622 grafana: fix infra dashboard copy, links, and table semantics
607b75535 grafana(node): fix panel drilldown links and clean dashboard metadata
1321de532 grafana(redis): fix dashboard links and blocked-clients panel semantics
91e0c8437 fix(grafana): correct Redis alert drill-down dashboard links
0fde78c02 fix(tooling): improve Python3 compatibility and enforce vagrant scale lower bound
fa3454a52 fix(bootstrap): use Debian-compatible components for CN apt mirror
36c95c749 fix(cli): restore repo-add execution and HBA validation failure propagation
797385929 add macbook local vagrant image override
f9c928e32 fix(grafana): restore reverted dashboard bugfixes
c11af8b6a Bump version to v4.1.0
307a236ba update extension list
f17024807 override el9/u24 vagrant box for convient testing
c2ada1283 terraform: bump Aliyun Debian images to 12.13/13.3
25bd8210f fix(node): add daemon_reload to systemd tasks for keepalived, chronyd, and cron
6f2576fd0 fix(node): set default fs.nr_open via node_sysctl_params
43a71245e add pg_bgwriter_buffers_backend for pg 17-
da832a47b fix(monitor): keep checkpointer metrics for checkpoint stats
90434ca8a fix(monitor): add pg_bgwriter fallback for checkpointer metrics
e2d75e787 fix(monitor): use pg_checkpointer metrics for checkpoint stats
a0b7474f8 fix grafana dashboard metrics and lengend
27ddacbc6 vagrant: refresh box selector and OS shortcuts
26e108788 fix(monitor): correct unit for time metrics scaled by pg_exporter
ee90044b5 fix(pgsql): correct min_parallel scan size params in oltp/crit templates
d439464b2 pgsql: fix pg_version guards for PG18-only settings
26320f120 docs: recommend RockyLinux 10.1
1e9b9f33a terraform: bump Aliyun Rocky images to 9.7/10.1
d6e9c7122 monitor: optimize table/index bloat estimators
42d45d32e fix(grafana): align panel semantics across node/infra/redis
3972d2c45 fix(grafana/pgsql): align dashboard semantics for query monitoring
cb52375ac bump checkpoint_completion_target from 0.90 to 0.95
13115a95d fix legend in pgsql-persist checkpoint panel
102cd2edb fix(pg_migration): make template logging format-safe
c402f0e6d fix: correct io_method/io_workers version guard from PG17 to PG18
3bf676546 vibe: disable jupyter by default and install claude-code via npm_packages
613c4efa9 fix: set fs.nr_open in tuned profiles and reduce LimitNOFILE to 8M
07e499d4d new app conf template matter most
4cc68ed61 Refine infra removal playbook
7cfb98f69 fix: app docker .env file format
9b36b1875 Fix config templates and validation
318d85e6e Simplify VIP parsing and make pg_exporter non-blocking
571cd9e70 Use hostname module for nodename
de98f073c Fix blackbox config filename and pgpass format
4bff01100 Fix redis replicaof guard and systemd stop
38445b68d minio: increase health check retries
c99854969 docs(etcd): clarify TLS vs mTLS
41229124a fix pgsql roles typo
e575d17c6 fix pg_migration scripts to use fully qualified identifiers
ec4207202 fix pgsql-schema broken links
a237e6c99 tune autovacuum threshold to reduce small table vacuum frequency
e80754760 fix pgcat-database links to pgcat-table https://github.com/pgsty/pigsty/issues/690
0060f5346 fix pgsql-database / pgsql-databases age metric fix https://github.com/pgsty/pigsty/issues/695
43cdf72bc fix pigsty.yml typo
0d9db7b08 fix: update datasource to $dsn - fix https://github.com/pgsty/pigsty/issues/692#issuecomment-3835461620
```

**致谢**

- 感谢 [@l2dy](https://github.com/l2dy) 为本项目提出诸多改进意见与 Issue。


**校验和**

```bash
8bc75e8df0e3830931f2ddab71b89630  pigsty-v4.1.0.tgz
da10de99d819421630f430d01bc9de62  pigsty-pkg-v4.1.0.d12.aarch64.tgz
e1f2ed2da0d6b8c360f9fa2faaa7e175  pigsty-pkg-v4.1.0.d12.x86_64.tgz
382bb38a81c138b1b3e7c194211c2138  pigsty-pkg-v4.1.0.d13.aarch64.tgz
13ceaa728901cc4202687f03d25f1479  pigsty-pkg-v4.1.0.d13.x86_64.tgz
92d061de4d495d05d42f91e4283e7502  pigsty-pkg-v4.1.0.el10.aarch64.tgz
be629ea91adf86bbd7e1c59b659d0069  pigsty-pkg-v4.1.0.el10.x86_64.tgz
c14be706119ba33dd06c71dda6c02298  pigsty-pkg-v4.1.0.el8.aarch64.tgz
0c8b6952ffc00e3b169896129ea39184  pigsty-pkg-v4.1.0.el8.x86_64.tgz
cfcc63b9ecc525165674f58f9365aa19  pigsty-pkg-v4.1.0.el9.aarch64.tgz
34f733080bfa9c8515d1573c35f3e870  pigsty-pkg-v4.1.0.el9.x86_64.tgz
ad52ce9bf25e4d834e55873b3f9ada51  pigsty-pkg-v4.1.0.u22.aarch64.tgz
300b2185c61a03ea7733248e526f3342  pigsty-pkg-v4.1.0.u22.x86_64.tgz
2e561e6ae9abb14796872059d2f694a8  pigsty-pkg-v4.1.0.u24.aarch64.tgz
c462bb4cb2359e771ffcad006888fbd4  pigsty-pkg-v4.1.0.u24.x86_64.tgz
```




------

## v4.0.0

```bash
curl https://pigsty.cc/get | bash -s v4.0.0
```

**318 个提交**，604 文件变更，+118,655 / -327,552 行，发布页面: https://github.com/pgsty/pigsty/releases/tag/v4.0.0

**亮点特性**

- **可观测性革命**：Prometheus → VictoriaMetrics（10x 性能提升），Loki + Promtail → VictoriaLogs + Vector
- **安全加固**：自动生成强密码、etcd RBAC、防火墙/SELinux 模式、权限收紧、Nginx Basic Auth
- **容器支持**：支持在 Docker 容器中运行 Pigsty 本身
- **新增模块**：JUICE，提供将 PG 挂载为文件系统并进行 PITR 的能力
- **新增模块**：VIBE，提供 Claude Code、JupyterLab、VS Code Server、Node.js 的配置与可观测性
- **数据库管理**: `pg_databases` state（create/absent/recreate）、`strategy` 瞬间克隆数据库
- **PITR 与分叉**: `/pg/bin/pg-fork` CoW 瞬间克隆、`pg-pitr` 增强支持 PITR 前备份
- **高可用增强**: `pg_rto_plan` 提供四档 RTO 预置参数（fast/norm/safe/wide），`pg_crontab` 定时任务
- **多云 Terraform**：AWS、Azure、GCP、Hetzner、DigitalOcean、Linode、Vultr、腾讯云模板
- **许可证变更**：AGPL-3.0 → Apache-2.0

**基础设施软件包更新**

MinIO 开始使用 [pgsty/minio](https://github.com/pgsty/minio) fork RPM/DEB

| 软件包              | 版本    | 软件包            | 版本     |
|---------------------|---------|-------------------|----------|
| victoria-metrics    | 1.134.0 | victoria-logs     | 1.43.1   |
| vector              | 0.52.0  | grafana           | 12.3.1   |
| alertmanager        | 0.30.1  | etcd              | 3.6.7    |
| duckdb              | 1.4.4   | pg_exporter       | 1.1.2    |
| pgbackrest_exporter | 0.22.0  | blackbox_exporter | 0.28.0   |
| node_exporter       | 1.10.2  | minio             | 20251203 |
| pig                 | 1.0.0   | claude            | 2.1.19   |
| opencode            | 1.1.34  | uv                | 0.9.26   |
| asciinema           | 3.1.0   | prometheus        | 3.9.1    |
| pushgateway         | 1.11.2  | juicefs           | 1.4.0    |
| code-server         | 4.100.2 | caddy             | 2.10.2   |
| hugo                | 0.154.5 | cloudflared       | 2026.1.1 |
| headscale           | 0.27.1  |                   |          |
{.full-width .wide .expand}

**新增模块**

- **JUICE 模块**：JuiceFS 分布式文件系统，使用 PostgreSQL 作为元数据引擎，支持利用 PITR 恢复文件系统
- **VIBE 模块**：AI 辅助编程沙箱环境（整合了 Code-Server、JupyterLab、Node.js 与 Claude Code）
  - Code-Server：浏览器中的 VS Code
  - JupyterLab：交互式计算环境
  - Node.js：JavaScript 运行时环境
  - Claude Code：AI 编程助手 CLI 配置，内置 OpenTelemetry 可观测性

**PostgreSQL 扩展**

**新扩展**: [pg_textsearch](https://github.com/timescale/pg_textsearch) 0.4.0, [pg_clickhouse](https://github.com/clickhouse/pg_clickhouse/) 0.1.3, [pg_ai_query](https://github.com/benodiwal/pg_ai_query) 0.1.1, [etcd_fdw](https://github.com/pgsty/etcd_fdw), [pg_ttl_index](https://github.com/pg-ttl-index) 0.1.0, [pljs](https://github.com/plv8/pljs) 1.0.4, [pg_retry](https://github.com/pg-retry/pg_retry) 1.0.0, [pg_weighted_statistics](https://github.com/pgsty/pg_weighted_statistics) 1.0.0, [pg_enigma](https://github.com/pgsty/pg_enigma) 0.5.0, [pglinter](https://github.com/pgsty/pglinter) 1.0.1, [documentdb_extended_rum](https://github.com/microsoft/documentdb) 0.109, [mobilitydb_datagen](https://github.com/MobilityDB) 1.3.0

**重要更新**：timescaledb 2.24.0, pg_search 0.21.4, citus 14.0.0, documentdb 0.109, age 1.7.0, pg_duckdb 1.1.1, vchord 1.0.0, vchord_bm25 0.3.0, pg_biscuit 2.2.2, pg_anon 2.5.1, wrappers 0.5.7, pg_vectorize 0.26.0, pg_session_jwt 0.4.0, pg_partman 5.4.0, pgmq 1.9.0, pg_bulkload 3.1.23, pg_timeseries 0.2.0, pg_convert 0.1.0, pgBackRest 2.58

**破坏性变更**

**可观测性栈**

| 旧组件     | 新组件          |
|------------|-----------------|
| Prometheus | VictoriaMetrics |
| Loki       | VictoriaLogs    |
| Promtail   | Vector          |
{.full-width}

**参数变更**

| 移除                       | 替代                                                |
|----------------------------|-----------------------------------------------------|
| `node_disable_firewall`    | `node_firewall_mode` (off/none/zone)                |
| `node_disable_selinux`     | `node_selinux_mode` (disabled/permissive/enforcing) |
| `pg_pwd_enc`               | 已移除，统一使用 scram-sha-256                      |
| `infra_pip_packages`       | `node_pip_packages`                                 |
| `code_home`/`jupyter_home` | `vibe_data`                                         |
{.full-width}

**默认值变更**

| 参数                       | 变化                  |
|----------------------------|-----------------------|
| `grafana_clean`            | true → false          |
| `effective_io_concurrency` | 1000 → 200            |
| `install.yml`              | 重命名为 `deploy.yml` |
{.full-width}

**可观测性**

- 使用全新的 VictoriaMetrics 替代 Prometheus，用几分之一的资源实现数倍的性能
- 使用全新的日志收集方案：VictoriaLogs + Vector，取代 Promtail + Loki
- 统一调整了所有组件的日志格式，PG 日志使用 UTC 时间戳（log_timezone）
- 调整了 PostgreSQL 日志的轮换方式，使用按周循环截断日志轮转模式
- 在 PG 日志中记录超过 1MB 的临时文件分配，在特定模版中启用 PG 17/18 日志新参数
- 新增了 Nginx / Syslog / PG CSV / Pgbackrest / Grafana / Redis / etcd / MinIO 等日志的 Vector 解析配置
- 注册数据源现在会在所有 Infra 节点上进行，Victoria 数据源将自动注册入 Grafana
- 新增 `grafana_pgurl` 参数，允许指定 Grafana 使用 PG 作为后端存储元数据库
- 新增 `grafana_view_password` 参数，指定 Grafana Meta 数据源使用的密码
- `pgbackrest_exporter` 的默认选项现在设置 120 秒的内部缓存间隔（原本为 600s）
- `grafana_clean` 参数的默认值现在由 `true` 改为 `false`，即默认不清除
- 新增指标收集器 `pg_timeline`，收集更实时的时间线指标 `pg_timeline_id`
- `pg_exporter` 更新至 1.1.2，新增 `pg_timeline` 采集器，修复大量历史遗留问题
- 新增 `node-vector` 仪表盘，监控 Vector 日志收集器状态
- 新增 `node-juice` 仪表盘，监控 JuiceFS 分布式文件系统状态
- 新增 `claude-code` 仪表盘，监控 Claude Code AI 编程助手使用情况
- PGSQL Cluster/Instance 仪表盘新增版本横幅显示
- 所有仪表盘使用 compact JSON 格式，大幅减少文件体积

**接口改进**

- `install.yml` 剧本现在重命名为 `deploy.yml` 以更符合语义
- 新增 `vibe.yml` 剧本，用于部署 VIBE AI 编程沙箱环境
- `pg_databases` 数据库制备功能改进
  - 添加删库能力：可以使用 `state` 字段指定 `create`, `absent`, `recreate` 三种状态
  - 添加克隆能力：数据库定义中使用 `strategy` 参数指定克隆方法
  - 支持较新版本引入的 locale 配置参数：`locale_provider`，`icu_locale`，`icu_rules`，`builtin_locale`
  - 支持 `is_template` 参数，将数据库标记为模板数据库
  - 添加了更多类型检查，避免了字符类参数的注入
  - 允许在 extension 中指定 `state: absent` 以删除扩展
- `pg_users` 用户制备功能改进，新增参数 `admin`，类似 `roles`，但是带有 `ADMIN OPTION` 权限可以转授
- `pg_hba` 支持 `order` 字段，允许指定 HBA 规则的排序优先级，支持 IPv6 的 localhost 访问
- 新增 `infra_extra_services` 参数用于首页额外服务入口导航

**参数优化**

- `pg_io_method` 参数：auto, sync, worker, io_uring 四种方式可选，默认 worker
- `maintenance_io_concurrency` 设置为 100（如果使用 SSD）
- `effective_io_concurrency` 从 1000 减小为 200
- `file_copy_method` 参数为 PG18 默认设置为 `clone`，提供瞬间克隆数据库的能力
- `idle_replication_slot_timeout` 默认 7d，crit 模板 3d
- `log_lock_failures`：oltp, crit 模版开启
- `track_cost_delay_timing`：olap, crit 模版开启
- `log_connections`：oltp/olap 开启认证日志，crit 开启全部日志
- 新增 `pg_rto_plan` 参数，整合 Patroni 与 HAProxy 的 RTO 相关配置（fast/norm/safe/wide）
- `pg_crontab` 参数：为 postgres dbsu 配置定时任务
- 对于 PG17+，如果 `pg_checksums` 开关关闭，在 Patroni 初始化集群时显式禁用校验和
- Crit 模板启用 Patroni 严格同步模式
- PITR 默认 `archive_mode` 改为 `preserve`，确保恢复后保留归档能力
- `pg-pitr` 支持恢复前自动备份数据
- 修复了 `duckdb.allow_community_extensions` 总是生效的问题
- 允许通过 `node_firewall_intranet` 指定 HBA 信任的 "内网网段"
- 现在 pg_hba 与 pgbouncer_hba 支持 IPv6 的 localhost 访问

**架构改进**

- 在 Infra 节点上，设置固定的 `/infra` 软连接指向 Infra 数据目录 `/data/infra`
- 现在 Infra 的数据默认放置于 `/data/infra` 目录下，这使得在容器中使用更为便利
- 本地软件仓库现在放置于 `/data/nginx/pigsty`，`/www` 现在作为软链接指向 `/data/nginx` 确保兼容
- DNS 解析记录现放置于 dnsmasq 专属的 `/etc/dnsmasq.d/pigsty` 目录，并保留原子发布，兼容 SELinux 与 AppArmor
- 默认首页域名从 `h.pigsty` 更名为 `i.pigsty`，新增中文首页支持
- 新增了 `/pg/bin/pg-fork` 脚本，用于快速创建 CoW 副本数据库实例
- 调整 `/pg/bin/pg-pitr` 脚本，现在可以用于实例级别的 PITR 恢复，支持恢复前自动备份
- 新增 `/pg/bin/pg-drop-role` 脚本，用于安全删除用户角色
- 新增 `bin/pgsql-ext` 脚本，用于安装 PostgreSQL 扩展
- 恢复 `pg-vacuum` 和 `pg-repack` 脚本
- 新增剧本 `juice.yml`：部署 JuiceFS 分布式文件系统实例
- 新增剧本 `vibe.yml`：部署 VIBE AI 编程沙箱环境（含 Code-Server、JupyterLab、Claude Code）
- 显式安装 cron/cronie 包，确保定时任务功能在最小化安装的系统上可用
- UV Python 包管理器从 `infra` 模块迁移至 `node` 模块，新增 `node_uv_env` 参数指定虚拟环境路径
- `pg_remove`/`pg_pitr` 移除 etcd 元数据的任务，现在不再依赖 admin_ip 管理节点，而在 etcd 集群上执行
- 36 节点仿真模板 simu 简化为 20 节点的版本
- 适配上游变化，移除 PGDG sysupdate 仓库，移除 EL 系统上所有 llvmjit 的相关包
- 为 EPEL 10 / PGDG 9/10 仓库使用操作系统完整版本号（`major.minor`）
- 允许在仓库定义中指定 `meta` 参数，覆盖 yum 仓库的定义元数据
- 确保 Vagrant libvirt 模板默认带有 128GB 磁盘，以 xfs 挂载于 `/data`
- 确保 pgbouncer 不再将 `0.0.0.0` 监听地址修改为 `*`
- 新增 10 节点、Citus 等 Vagrant 配置模板
- 恢复 EL7 系统兼容性支持
- 多云 Terraform 模板：AWS、Azure、GCP、Hetzner、DigitalOcean、Linode、Vultr、腾讯云

**安全改进**

- `configure` 现在支持 `-g` 参数自动生成随机强密码，避免使用默认密码带来的安全隐患
- 更改了 MinIO 模块的默认密码，避免与众所周知的默认密码冲突
- 移除 `node_disable_firewall`，新增 `node_firewall_mode`，支持 off, none, zone 三种模式
- 移除 `node_disable_selinux`，新增 `node_selinux_mode`，支持 disabled, permissive, enforcing 三种模式
- 为 HAProxy、Nginx、DNSMasq、Redis 等组件配置了正确的 SELinux 上下文
- 启用了针对 etcd 的 RBAC，每个集群现在只能管理自己的 PostgreSQL 数据库集群
- etcd root 密码现在放置于 `/etc/etcd/etcd.pass` 文件中，仅对管理员可读
- 将 `admin_ip` 添加到 Patroni API 允许访问的 IP 列表白名单中
- 总是创建 admin 系统用户组，patronictl 配置收紧为仅限 admin 组用户访问
- 新增 `node_admin_sudo` 参数，允许指定/调整数据库管理员的 sudo 权限模式（all/nopass）
- 收回了所有非 root 用户对可执行脚本的拥有权限
- 新增 Nginx Basic Auth 支持，可以为 Nginx Server 设置可选的 HTTP Basic Auth
- 修复 ownca 证书有效期问题，确保了 Chrome 可以识别自签名证书
- 新增 `vip_auth_pass` 参数用于 VRRP 认证
- 修复了若干 `ansible copy content` 字段为空时报错的问题
- 修复了 `pg_pitr` 中遗留的一些问题，确保 Patroni 集群恢复时没有竞态条件
- 使用 `mode 0700` 保护 `files/pki/ca` 目录

**问题修复**

- 修复 ownca 证书有效期 Chrome 兼容性问题
- 修复 Vector 0.52 syslog_raw 解析问题
- 修复 pg_pitr 多副本 clonefrom 时序问题
- 修复 Ansible SELinux dnsmasq 竞态条件
- 修复 EL9 aarch64 patroni & llvmjit 问题
- 修复 Debian groupadd 路径问题
- 修复空 sudoers 文件生成问题
- 修复 pgbouncer pid 路径（`/run/postgresql`）
- 修复 `duckdb.allow_community_extensions` 始终生效问题
- 因上游问题隐藏 EL8 上的 pg_partman 扩展
- 修复 HAProxy 服务模板变量路径
- 修复 Redis remove 任务变量名
- 移除 MinIO reload handler 无效处理器
- 修正 vmetrics_port 默认值为 8428
- 修复 pg-failover-callback 脚本处理所有 Patroni 回调事件
- 修复 pg-vacuum 事务块处理逻辑
- 添加 PG16+ 并行逻辑复制支持
- 修复 FerretDB 证书配置和服务重启策略
- 修正 Polar Exporter 监控指标类型定义
- 修复代理环境变量未传递问题
- 修复移除模式下 postgres 服务配置
- 更新 Docker 默认数据目录路径
- 修复 EL10 系统上的缓存问题
- 修复 etcd/MinIO 移除时 systemd 服务和 DNS 条目清理

**新增参数**

| 参数                     | 类型   | 默认值        | 说明                                          |
|--------------------------|--------|---------------|-----------------------------------------------|
| `node_firewall_mode`     | enum   | none (v4.0)   | 防火墙模式：off/none/zone（v4.1 起默认 zone） |
| `node_selinux_mode`      | enum   | permissive    | SELinux 模式                                  |
| `node_firewall_intranet` | string | -             | HBA 信任的内网网段                            |
| `node_admin_sudo`        | enum   | nopass        | 管理员 sudo 权限级别                          |
| `pg_io_method`           | enum   | worker        | I/O 方法：auto/sync/worker/io_uring           |
| `pg_rto_plan`            | dict   | -             | RTO 预设：fast/norm/safe/wide                 |
| `pg_crontab`             | list   | []            | postgres dbsu 定时任务                        |
| `vip_auth_pass`          | string | -             | VRRP 认证密码                                 |
| `grafana_pgurl`          | string | -             | Grafana PG 后端连接字符串                     |
| `grafana_view_password`  | string | DBUser.Viewer | Grafana Meta 数据源密码                       |
| `infra_extra_services`   | list   | []            | 首页额外服务入口                              |
| `juice_cache`            | path   | /data/juice   | JuiceFS 共享缓存目录                          |
| `juice_instances`        | dict   | {}            | JuiceFS 实例定义                              |
| `vibe_data`              | path   | /fs           | VIBE 工作空间目录                             |
| `code_enabled`           | bool   | true          | 是否启用 Code-Server                          |
| `code_port`              | port   | 8443          | Code-Server 监听端口                          |
| `code_data`              | path   | /data/code    | Code-Server 数据目录                          |
| `code_password`          | string | Vibe.Coding   | Code-Server 登录密码                          |
| `code_gallery`           | enum   | openvsx       | 扩展市场：openvsx/microsoft                   |
| `jupyter_enabled`        | bool   | true          | 是否启用 JupyterLab                           |
| `jupyter_port`           | port   | 8888          | JupyterLab 监听端口                           |
| `jupyter_data`           | path   | /data/jupyter | JupyterLab 数据目录                           |
| `jupyter_password`       | string | Vibe.Coding   | JupyterLab 登录 Token                         |
| `jupyter_venv`           | path   | /data/venv    | Python 虚拟环境路径                           |
| `claude_enabled`         | bool   | true          | 是否启用 Claude Code 配置                     |
| `claude_env`             | dict   | {}            | Claude Code 额外环境变量                      |
| `nodejs_enabled`         | bool   | true          | 是否启用 Node.js 安装                         |
| `nodejs_registry`        | string | ''            | npm registry，自动配置中国镜像                |
| `node_uv_env`            | path   | /data/venv    | 节点 UV 虚拟环境路径，空则跳过                |
| `node_pip_packages`      | string | ''            | UV 虚拟环境中安装的 pip 包                    |
{.full-width .wide .expand}

**兼容性**

| 操作系统           | x86_64 | aarch64 |
|--------------------|:------:|:-------:|
| EL 8/9/10          |   ✅   |   ✅    |
| Debian 11/12/13    |   ✅   |   ✅    |
| Ubuntu 22.04/24.04 |   ✅   |   ✅    |
{.full-width}

**PostgreSQL**: 13, 14, 15, 16, 17, 18

**校验和**

```bash
9f42b8c64180491b59bd03016c26e8ca  pigsty-v4.0.0.tgz
db9797c3c8ae21320b76a442c1135c7b  pigsty-pkg-v4.0.0.d12.aarch64.tgz
1eed26eee42066ca71b9aecbf2ca1237  pigsty-pkg-v4.0.0.d12.x86_64.tgz
03540e41f575d6c3a7c63d1d30276d49  pigsty-pkg-v4.0.0.d13.aarch64.tgz
36a6ee284c0dd6d9f7d823c44280b88f  pigsty-pkg-v4.0.0.d13.x86_64.tgz
f2b6ec49d02916944b74014505d05258  pigsty-pkg-v4.0.0.el10.aarch64.tgz
73f64c349366fe23c022f81fe305d6da  pigsty-pkg-v4.0.0.el10.x86_64.tgz
287f767fbb66a9aaca9f0f22e4f20491  pigsty-pkg-v4.0.0.el8.aarch64.tgz
c0886aab454bd86245f3869ef2ab4451  pigsty-pkg-v4.0.0.el8.x86_64.tgz
094ab31bcf4a3cedbd8091bc0f3ba44c  pigsty-pkg-v4.0.0.el9.aarch64.tgz
235ccba44891b6474a76a81750712544  pigsty-pkg-v4.0.0.el9.x86_64.tgz
f2791c96db4cc17a8a4008fc8d9ad310  pigsty-pkg-v4.0.0.u22.aarch64.tgz
3099c4453eef03b766d68e04b8d5e483  pigsty-pkg-v4.0.0.u22.x86_64.tgz
49a93c2158434f1adf0d9f5bcbbb1ca5  pigsty-pkg-v4.0.0.u24.aarch64.tgz
4acaa5aeb39c6e4e23d781d37318d49b  pigsty-pkg-v4.0.0.u24.x86_64.tgz
```



------

## v3.7.0

**亮点特性**

- PostgreSQL 18 深度支持，成为默认 PG 大版本，扩展已就位！
- 新增 EL10 / Debian 13 操作系统支持，总数达 14 个！
- 新增 PostgresQL 扩展数量，总数达到 437 个！
- 支持了 Ansible 2.19 破坏性重构以后的版本！
- Supabase，PolarDB, IvorySQL, Percona 内核更新至最新版本！
- 优化了 PG 默认参数的设置逻辑，更充分利用资源。

**版本更新**

- PostgreSQL 18.1, 17.7, 16.11, 15.15, 14.20, 13.23
- Patroni 4.1.0
- Pgbouncer 1.25.0
- pg_exporter 1.0.3
- pgbackrest 2.57.0
- Supabase 2025-11
- PolarDB 15.15.5.0
- FerretDB 2.7.0
- DuckDB 1.4.2
- Etcd 3.6.6
- pig 0.7.4

更多软件版本更新信息，请参考：

- [INFRA 变更日志](/docs/repo/infra/)
- [RPM 变更日志](/docs/repo/pgsql/rpm/)
- [DEB 变更日志](/docs/repo/pgsql/deb/)。

**API 变化**

- 为并行执行的相关参数设置了更合理的优化策略，详见 [**调参说明**](/docs/pgsql/template/tune)
- 在 `rich` 与 `full` 模板中，不再默认安装 citus 扩展，因为 citus 尚未支持 PG 18
- PG 参数模板中，新增 duckdb 系列扩展存根。
- 为 `min_wal_size`, `max_wal_size`, `max_slot_wal_keep_size` 设置 200，2000，3000 GB 的封顶上限值。
- 为 `temp_file_limit` 设置 200 GB 的封顶上限，OLAP 设置为 2 TB。
- 适当增大连接池默认链接数量
- 新增 `prometheus_port` 参数，且默认值为 `9058`，避开与 EL10 RHEL Web Console 端口的冲突。
- 修改 `alertmanager_port` 参数的默认值为 `9059`，避开与 Kafka SSL 端口的潜在冲突。
- 新增 `pg_pkg` 的 `pg_pre` 子任务，在安装 PG 包前移除 el9+ 上导致 LLVM 冲突的 `bpftool`, `python3-perf`
- 在 Debian / Ubuntu 的默认仓库定义中新增 llvm 仓库模块
- 修复了 `infra-rm.yml` 移除软件包的逻辑

**兼容性修复**

- 修复了 Ubuntu/Debian 信任 CA 时 Warning 返回码错误的问题。
- 修复了 Ansible 2.19 引入的大量兼容性问题，确保在新老版本上正常运行。
- 为 seq 类变量添加了 int 类型转换，确保兼容
- 将大量 with_items 修改为 loop 语法，确保兼容
- 为密钥交换变量添加一层列表嵌套，避免在新版本下针对字符串进行字符迭代。
- 将 range 用例显式转换为 list 后使用
- 修改了 name，port 等标记保留的变量命名
- 将 `play_hosts` 修改为 `ansible_play_hosts`
- 为部分字符串类型添加了 string 强制类型转换，避免运行时错误。
- EL10 逻辑适配：
- 修复了 EL10 缺少 ansible-collection-community-crypto 无法生成密钥的问题
- 修复了 EL10 缺少 ansible 逻辑包的问题
- 移除 modulemd_tools flamegraph timescaledb-tool
- 使用 java-21-openjdk 替代 java-17-openjdk
- aarch64 YUM 仓库名称问题
- Debian 13 逻辑适配
- 使用 `bind9-dnsutils` 替代 `dnsutils`
- Ubuntu 24 修复
- 临时移除了上游依赖崩溃的 tcpdump 包

**校验和**

```bash
e00d0c2ac45e9eff1cc77927f9cd09df  pigsty-v3.7.0.tgz
987529769d85a3a01776caefefa93ecb  pigsty-pkg-v3.7.0.d12.aarch64.tgz
2d8272493784ae35abeac84568950623  pigsty-pkg-v3.7.0.d12.x86_64.tgz
090cc2531dcc25db3302f35cb3076dfa  pigsty-pkg-v3.7.0.d13.x86_64.tgz
ddc54a9c4a585da323c60736b8560f55  pigsty-pkg-v3.7.0.el10.aarch64.tgz
d376e75c490e8f326ea0f0fbb4a8fd9b  pigsty-pkg-v3.7.0.el10.x86_64.tgz
8c2deeba1e1d09ef3d46d77a99494e71  pigsty-pkg-v3.7.0.el8.aarch64.tgz
9795e059bd884b9d1b2208011abe43cd  pigsty-pkg-v3.7.0.el8.x86_64.tgz
08b860155d6764ae817ed25f2fcf9e5b  pigsty-pkg-v3.7.0.el9.aarch64.tgz
1ac430768e488a449d350ce245975baa  pigsty-pkg-v3.7.0.el9.x86_64.tgz
e033aaf23690755848db255904ab3bcd  pigsty-pkg-v3.7.0.u22.aarch64.tgz
cc022ea89181d89d271a9aaabca04165  pigsty-pkg-v3.7.0.u22.x86_64.tgz
0e978598796db3ce96caebd76c76e960  pigsty-pkg-v3.7.0.u24.aarch64.tgz
48223898ace8812cc4ea79cf3178476a  pigsty-pkg-v3.7.0.u24.x86_64.tgz
```



## v3.6.1

```bash
curl https://repo.pigsty.cc/get | bash -s v3.6.1
```

**亮点特性**

- PostgreSQL 17.6, 16.10, 15.14, 14.19, 13.22, 以及 18 Beta 3 支持
- 在中国大陆地区使用 Pigsty 提供的 PGDG APT/YUM 镜像解决更新断供问题。
- 新的网站首页： https://pgsty.com
- 增加了 el10, debian 13 的实现存根，以及 el10 的 Terraform 镜像

**基础设施软件包更新**

- Grafana 12.1.0
- pg_exporter 1.0.2
- pig 0.6.1
- vector 0.49.0
- redis_exporter 1.75.0
- mongo_exporter 0.47.0
- victoriametrics 1.123.0
- victorialogs: 1.28.0
- grafana-victoriametrics-ds 0.18.3
- grafana-victorialogs-ds 0.19.3
- grafana-infinity-ds 3.4.1
- etcd 3.6.4
- ferretdb 2.5.0
- tigerbeetle 0.16.54
- genai-toolbox 0.12.0

**数据库软件包更新**

- pg_search 0.17.3

**API 变更**

- 从 `node_kernel_modules` 默认值中移除 `br_filter` 内核模块。
- 在添加 PGDG YUM 源时使用操作大版本号，不再使用小版本号。

**校验和**

```bash
045977aff647acbfa77f0df32d863739  pigsty-pkg-v3.6.1.d12.aarch64.tgz
636b15c2d87830f2353680732e1af9d2  pigsty-pkg-v3.6.1.d12.x86_64.tgz
700a9f6d0db9c686d371bf1c05b54221  pigsty-pkg-v3.6.1.el8.aarch64.tgz
2aff03f911dd7be363ba38a392b71a16  pigsty-pkg-v3.6.1.el8.x86_64.tgz
ce07261b02b02b36a307dab83e460437  pigsty-pkg-v3.6.1.el9.aarch64.tgz
d598d62a47bbba2e811059a53fe3b2b5  pigsty-pkg-v3.6.1.el9.x86_64.tgz
13fd68752e59f5fd2a9217e5bcad0acd  pigsty-pkg-v3.6.1.u22.aarch64.tgz
c25ccfb98840c01eb7a6e18803de55bb  pigsty-pkg-v3.6.1.u22.x86_64.tgz
0d71e58feebe5299df75610607bf428c  pigsty-pkg-v3.6.1.u24.aarch64.tgz
4fbbab1f8465166f494110c5ec448937  pigsty-pkg-v3.6.1.u24.x86_64.tgz
083d8680fa48e9fec3c3fcf481d25d2f  pigsty-v3.6.1.tgz
```

------

## v3.6.0

```bash
curl https://repo.pigsty.cc/get | bash -s v3.6.0
```

**亮点特性**

- 全新文档站： https://doc.pgsty.com
- 新增 `pgsql-pitr` 剧本与备份/恢复教程，改善 PITR 体验，
- 新增内核支持：Percona PG TDE (PG17)
- 优化 Supabase 自建体验，更新至最新版本，并解决了一系列官方模板的问题
- 简化安装步骤，默认使用在线安装，更加高效简单，bootstrap 过程（安装 ansible）嵌入安装脚本中

**设计改进**

- 改善了 Etcd 模块的实现，新增独立的 `etcd-rm.yml` 剧本与扩缩容 SOP 脚本。
- 改善了 MinIO 模块的实现，支持 HTTP 模式，创建不同属性的三个桶供开箱即用
- 重新调整梳理了所有配置模板，使用更为便利
- 针对中国大陆使用速度更快的 Docker Registry 镜像站
- 优化了 tuned 操作系统参数模板，针对现代硬件与 NVMe 磁盘优化
- 新增扩展 `pgactive` 用于多主复制与亚秒级故障切换
- 调整 `pg_fs_main` / `pg_fs_backup` 默认值，简化文件目录结构设计

**问题修复**

- 修复了 pgbouncer 配置文件的错误 by @housei-zzy
- 修复了 OrioleDB 在 Debian 平台上的问题
- 修复了 tuned shm 配置参数的问题
- 离线软件包直接使用 PGDG 源，避免使用断开同步的镜像站点
- 修复了 IvorySQL libxcrypt 依赖的问题
- 替换了破损与缓慢的 EPEL 软件仓库站点
- 修复了 `haproxy_enabled` 标记位的功能

**基础设施软件包更新**

新增 Victoria Metrics / Victoria Logs 相关包

- genai-toolbox 0.9.0 (new)
- victoriametrics 1.120.0 -> 1.121.0 (重构)
- vmutils 1.121.0 (重命名 victoria-metrics-utils)
- grafana-victoriametrics-ds 0.15.1 -> 0.17.0
- victorialogs 1.24.0 -> 1.25.1 (重构)
- vslogcli 1.24.0 -> 1.25.1
- vlagent 1.25.1 (新增)
- grafana-victorialogs-ds 0.16.3 -> 0.18.1
- prometheus 3.4.1 -> 3.5.0
- grafana 12.0.0 -> 12.0.2
- vector 0.47.0 -> 0.48.0
- grafana-infinity-ds 3.2.1 -> 3.3.0
- keepalived_exporter 1.7.0
- blackbox_exporter 0.26.0 -> 0.27.0
- redis_exporter 1.72.1 -> 1.77.0
- rclone 1.69.3 -> 1.70.3

**数据库软件包更新**

- PostgreSQL 18 Beta2 更新
- pg_exporter 1.0.1，更新至最新依赖并提供 Docker 镜像
- pig 0.6.0，更新了最新扩展与仓库列表，带有 `pig install` 子命令
- vip-manager 3.0.0 -> 4.0.0
- ferretdb 2.2.0 -> 2.3.1
- dblab 0.32.0 -> 0.33.0
- duckdb 1.3.1 -> 1.3.2
- etcd 3.6.1 -> 3.6.3
- ferretdb 2.2.0 -> 2.4.0
- juicefs 1.2.3 -> 1.3.0
- tigerbeetle 0.16.41 -> 0.16.50
- pev2 1.15.0 -> 1.16.0

**PG 扩展包更新**

- OrioleDB 1.5 beta12
- OriolePG 17.11
- plv8 3.2.3 -> 3.2.4
- postgresql_anonymizer 2.1.1 -> 2.3.0
- pgvectorscale 0.7.1 -> 0.8.0
- wrappers 0.5.0 -> 0.5.3
- supautils 2.9.1 -> 2.10.0
- citus 13.0.3 -> 13.1.0
- timescaledb 2.20.0 -> 2.21.1
- vchord 0.3.0 -> [0.4.3](https://github.com/tensorchord/VectorChord/releases/tag/0.4.3)
- pgactive 2.1.5 (new)
- documentdb 0.103.0 -> 0.105.0
- pg_search 0.17.0

**API 变更**

* `pg_fs_backup`：重命名为 `pg_fs_backup`，默认值为 `/data/backups`。
* `pg_rm_bkup`：重命名为 `pg_rm_backup`，默认值为 `true`。
* `pg_fs_main`：现在默认值调整为 `/data/postgres`。
* `nginx_cert_validity`：新增参数，用于控制 Nginx 自签名证书的有效期，默认为 `397d`。
* `minio_buckets`：默认值调整为创建名为 `pgsql`、`meta`、`data` 的三个桶。
* `minio_users`：移除 `dba` 用户，新增 `s3user_meta` 和 `s3user_data` 用户，分别对应 `meta` 和 `data` 桶。
* `minio_https`：新增参数，允许配置 MinIO 使用 HTTP 模式。
* `minio_provision`：新增参数，允许跳过 MinIO 置备阶段（跳过桶和用户的创建）。
* `minio_safeguard`：新增参数，启用后会在执行 `minio-rm.yml` 时中止操作。
* `minio_rm_data`：新增参数，控制在执行 `minio-rm.yml` 时是否删除 minio 数据目录。
* `minio_rm_pkg`：新增参数，控制在执行 `minio-rm.yml` 时是否卸载 minio 软件包。
* `etcd_learner`：新增参数，允许 etcd 以学习者身份初始化。
* `etcd_rm_data`：新增参数，控制在执行 `etcd-rm.yml` 时是否删除 etcd 数据目录。
* `etcd_rm_pkg`：新增参数，控制在执行 `etcd-rm.yml` 时是否卸载 etcd 软件包。

**校验和**

```bash
df64ac0c2b5aab39dd29698a640daf2e  pigsty-v3.6.0.tgz
cea861e2b4ec7ff5318e1b3c30b470cb  pigsty-pkg-v3.6.0.d12.aarch64.tgz
2f253af87e19550057c0e7fca876d37c  pigsty-pkg-v3.6.0.d12.x86_64.tgz
0158145b9bbf0e4a120b8bfa8b44f857  pigsty-pkg-v3.6.0.el8.aarch64.tgz
07330d687d04d26e7d569c8755426c5a  pigsty-pkg-v3.6.0.el8.x86_64.tgz
311df5a342b39e3288ebb8d14d81e0d1  pigsty-pkg-v3.6.0.el9.aarch64.tgz
92aad54cc1822b06d3e04a870ae14e29  pigsty-pkg-v3.6.0.el9.x86_64.tgz
c4fadf1645c8bbe3e83d5a01497fa9ca  pigsty-pkg-v3.6.0.u22.aarch64.tgz
5477ed6be96f156a43acd740df8a9b9b  pigsty-pkg-v3.6.0.u22.x86_64.tgz
196169afc1be02f93fcc599d42d005ca  pigsty-pkg-v3.6.0.u24.aarch64.tgz
dbe5c1e8a242a62fe6f6e1f6e6b6c281  pigsty-pkg-v3.6.0.u24.x86_64.tgz
```


------

## v3.5.0

**亮点特性**

- 支持 PG 18 (Beta)，扩展更新，总数达到 421 个
- OrioleDB 与 OpenHalo 内核在全平台上可用
- 可使用 `pig do` 子命令代替 `bin` 脚本
- Supabase 自建加强，解决若干遗留问题，例如复制延迟与密钥分发
- 代码重构与架构优化，优化了 Postgres 与 Pgbouncer 默认参数
- 更新了 Grafana 12, pg_exporter 1.0 与相关插件，翻修面板

```bash
curl https://repo.pigsty.cc/get | bash -s v3.5.0
```

- 支持 PostgreSQL 18
- 通过 pg_exporter 1.0.0 支持 PG18 监控指标
- 通过 pig 0.4.1 支持 PG18 安装 Alias。
- 提供 `pg18` 配置模板
- 重构 `pgsql` 模块
- PGSQL 重构，将 PG 监控抽离为单独的 `pg_monitor` 角色，移除 `clean` 逻辑
- 去除冗余重复的任务，合并同类项，精简配置。移除 `dir/utils` 任务块
- 所有扩展默认安装至 `extensions` 模式中（与 supabase 安全实践保持一致）
- 重命名模板文件，移除所有 `.j2` 后缀
- 为所有模板中的 `monitor` 函数添加 `SET` 命令清空 `search_path`，遵循 Supabase 安全最佳实践。
- 调整 pgbouncer 默认参数，增大默认链接池大小，设置链接池清理查询。
- 新增参数 `pgbouncer_ignore_param`，允许配置 pgbouncer 忽略的参数列表
- 新增任务 `pg_key` 用于生成 `pgsodium` 所需的服务端密钥
- 针对 PG 17 默认启用 `sync_replication_slots`
- 重新调整了子任务标签，使其更符合配置小节的拆分逻辑
- 重构 `pg_remove` 模块
- 重命名参数：`pg_rm_data`, `pg_rm_bkup`, `pg_rm_pkg` 用于控制删除的内容
- 重新调整角色代码结构，使用更清楚的标签进行划分
- 新增 `pg_monitor` 模块
- `pgbouncer_exporter` 现在不再和 `pg_exporter` 共享配置文件
- 新增了 TimescaleDB， Citus，pg_wait_event 的监控指标。
- 使用 `pg_exporter` 1.0.0，更新了 PG16/17/18 相关监控指标。
- 使用更为紧凑，全新设计的指标收集器配置文件。
- Supabase 加强 (感谢来自 [@lawso017](https://github.com/lawso017) 的贡献！)
- 将 Supabase 容器镜像与数据库模式更新至最新版本
- 现在默认支持 `pgsodium` 服务端密钥加载
- 通过 supa-kick 定时任务解决 logflare 无法及时更新复制进度的问题
- 为 monitor 模式中的函数添加 `set search_path` 子句以遵循安全最佳实践
- CLI 新增 `pig do` 命令，允许通过命令行工具替代 `bin/` 中的 Shell 脚本
- 监控系统更新
- 更新 Grafana 大版本至 12.0.0，更新相关插件/数据源软件包
- 更新 Postgres 数据源 uid 命名方式（以适应新的 `uid` 长度限制与字符限制）
- 新增了 Static Datasource
- 更新了现有 Dashboard，修复若干遗留问题

**基础设施软件包更新**

- pig 0.4.2
- duckdb 1.3.0
- etcd 3.6.0
- vector 0.47.0
- minio 20250422221226
- mcli 20250416181326
- pev 1.5.0
- rclone 1.69.3
- mtail 3.0.8 (new)

**可观测性软件包更新**

- grafana 12.0.0
- grafana-victorialogs-ds 0.16.3
- grafana-victoriametrics-ds 0.15.1
- grafana-infinity-ds 3.2.1
- grafana_plugins 12.0.0
- prometheus 3.4.0
- pushgateway 1.11.1
- nginx_exporter 1.4.2
- pg_exporter [1.0.0](https://github.com/pgsty/pg_exporter/releases/tag/v1.0.0)
- pgbackrest_exporter 0.20.0
- redis_exporter 1.72.1
- keepalived_exporter 1.6.2
- victoriametrics 1.117.1
- victoria_logs 1.22.2

**数据库软件包更新**

- PostgreSQL 17.5, 16.9, 15.13, 14.18, 13.21
- PostgreSQL 18beta1 支持
- pgbouncer 1.24.1
- pgbackrest 2.55
- pgbadger 13.1

**Postgres 扩展包更新**

- spat [0.1.0a4](https://github.com/Florents-Tselai/spat) 新扩展
- pgsentinel [1.1.0](https://github.com/pgsentinel/pgsentinel/releases/tag/v1.1.0) 新扩展
- pgdd [0.6.0](https://github.com/rustprooflabs/pgdd) (pgrx 0.14.1) 新扩展
- convert [0.0.4](https://github.com/rustprooflabs/convert) (pgrx 0.14.1) 新扩展
- pg_tokenizer.rs [0.1.0](https://github.com/tensorchord/pg_tokenizer.rs) (pgrx 0.13.1)
- pg_render [0.1.2](https://github.com/mkaski/pg_render) (pgrx 0.12.8)
- pgx_ulid [0.2.0](https://github.com/pksunkara/pgx_ulid) (pgrx 0.12.7)
- pg_idkit [0.3.0](https://github.com/VADOSWARE/pg_idkit) (pgrx 0.14.1)
- pg_ivm [1.11.0](https://github.com/sraoss/pg_ivm)
- orioledb [1.4.0 beta11](https://github.com/orioledb/orioledb) 新增 debian/ubuntu 支持
- openhalo [14.10](https://github.com/HaloTech-Co-Ltd/openHalo) 新增 debian/ubuntu 支持
- omnigres 20250507 (在 d12/u22 编译最新版本失败)
- citus [12.0.3](https://github.com/citusdata/citus/releases/tag/v13.0.3)
- timescaledb [2.20.0](https://github.com/timescale/timescaledb/releases/tag/2.20.0) (移除 PG14 支持)
- supautils [2.9.2](https://github.com/supabase/supautils/releases/tag/v2.9.2)
- pg_envvar [1.0.1](https://github.com/theory/pg-envvar/releases/tag/v1.0.1)
- pgcollection [1.0.0](https://github.com/aws/pgcollection/releases/tag/v1.0.0)
- aggs_for_vecs [1.4.0](https://github.com/pjungwir/aggs_for_vecs/releases/tag/1.4.0)
- pg_tracing [0.1.3](https://github.com/DataDog/pg_tracing/releases/tag/v0.1.3)
- pgmq [1.5.1](https://github.com/pgmq/pgmq/releases/tag/v1.5.1)
- tzf-pg [0.2.0](https://github.com/ringsaturn/tzf-pg/releases/tag/v0.2.0) (pgrx 0.14.1)
- pg_search [0.15.18](https://github.com/paradedb/paradedb/releases/tag/v0.15.18) (pgrx 0.14.1)
- anon [2.1.1](https://gitlab.com/dalibo/postgresql_anonymizer/-/tree/latest/debian?ref_type=heads) (pgrx 0.14.1)
- pg_parquet [0.4.0](https://github.com/CrunchyData/pg_parquet/releases/tag/v0.3.2) (0.14.1)
- pg_cardano [1.0.5](https://github.com/Fell-x27/pg_cardano/commits/master/) (pgrx 0.12) -> 0.14.1
- pglite_fusion [0.0.5](https://github.com/frectonz/pglite-fusion/releases/tag/v0.0.5) (pgrx 0.12.8) -> 14.1
- vchord_bm25 [0.2.1](https://github.com/tensorchord/VectorChord-bm25/releases/tag/0.2.1) (pgrx 0.13.1)
- vchord [0.3.0](https://github.com/tensorchord/VectorChord/releases/tag/0.3.0) (pgrx 0.13.1)
- pg_vectorize [0.22.1](https://github.com/ChuckHend/pg_vectorize/releases/tag/v0.22.1) (pgrx 0.13.1)
- wrappers [0.4.6](https://github.com/supabase/wrappers/releases/tag/v0.4.6) (pgrx 0.12.9)
- timescaledb-toolkit [1.21.0](https://github.com/timescale/timescaledb-toolkit/releases/tag/1.21.0) (pgrx 0.12.9)
- pgvectorscale [0.7.1](https://github.com/timescale/pgvectorscale/releases/tag/0.7.1) (pgrx 0.12.9)
- pg_session_jwt [0.3.1](https://github.com/neondatabase/pg_session_jwt/releases/tag/v0.3.1) (pgrx 0.12.6) -> 0.12.9
- pg_timetable 5.13.0
- ferretdb 2.2.0
- documentdb [0.103.0](https://github.com/FerretDB/documentdb/releases/tag/v0.103.0-ferretdb-2.2.0) (新增 aarch64 支持)
- pgml [2.10.0](https://github.com/postgresml/postgresml/releases/tag/v2.10.0) (pgrx 0.12.9)
- sqlite_fdw [2.5.0](https://github.com/pgspider/sqlite_fdw/releases/tag/v2.5.0) (fix pg17 deb)
- tzf [0.2.2](https://github.com/ringsaturn/pg-tzf/releases/tag/v0.2.2) 0.14.1 (rename src)
- pg_vectorize [0.22.2](https://github.com/ChuckHend/pg_vectorize/releases/tag/v0.22.2) (pgrx 0.13.1)
- wrappers [0.5.0](https://github.com/supabase/wrappers/releases/tag/v0.5.0) (pgrx 0.12.9)

**校验和**

```bash
ab91bc05c54b88c455bf66533c1d8d43  pigsty-v3.6.0.tgz
4c9fabc2d1f0ed733145af2b6aff2f48 pigsty-pkg-v3.5.0.d12.x86_64.tgz
796d47de12673b2eb9882e527c3b6ba0 pigsty-pkg-v3.5.0.el8.x86_64.tgz
a53ef2cede1363f11e9faaaa43718fdc pigsty-pkg-v3.5.0.el9.x86_64.tgz
36da28f97a845fdc0b7bbde2d3812a67 pigsty-pkg-v3.5.0.u22.x86_64.tgz
8551b3e04b38af382163e6857778437d pigsty-pkg-v3.5.0.u24.x86_64.tgz
```

------

## v3.4.1

GitHub 发布页面：[v3.4.1](https://github.com/pgsty/pigsty/releases/tag/v3.4.1)

- 在 EL 系统上增加了对 MySQL 协议兼容 PostgreSQL 内核的支持：[openHalo](/docs/pgsql/kernel/openhalo)
- 在 EL 系统上增加了对 OLTP 增强 PostgreSQL 内核的支持：[orioledb](/docs/pgsql/kernel/orioledb)
- 优化了 pgAdmin 9.2 应用模板，具有自动服务器列表更新和 pgpass 密码填充功能
- 将 PG 默认最大连接数增加到 250、500、1000
- 从 EL8 中删除了有依赖错误的 `mysql_fdw` 扩展

**基础设施更新**

- pig 0.3.4
- etcd 3.5.21
- restic 0.18.0
- ferretdb 2.1.0
- tigerbeetle 0.16.34
- pg_exporter 0.8.1
- node_exporter 1.9.1
- grafana 11.6.0
- zfs_exporter 3.8.1
- mongodb_exporter 0.44.0
- victoriametrics 1.114.0
- minio 20250403145628
- mcli 20250403170756

**扩展更新**

- 将 pg_search 升级到 0.15.13
- 将 citus 升级到 13.0.3
- 将 timescaledb 升级到 2.19.1
- 将 pgcollection RPM 升级到 1.0.0
- 将 pg_vectorize RPM 升级到 0.22.1
- 将 pglite_fusion RPM 升级到 0.0.4
- 将 aggs_for_vecs RPM 升级到 1.4.0
- 将 pg_tracing RPM 升级到 0.1.3
- 将 pgmq RPM 升级到 1.5.1

**校验和**

```bash
471c82e5f050510bd3cc04d61f098560  pigsty-v3.4.1.tgz
4ce17cc1b549cf8bd22686646b1c33d2  pigsty-pkg-v3.4.1.d12.aarch64.tgz
c80391c6f93c9f4cad8079698e910972  pigsty-pkg-v3.4.1.d12.x86_64.tgz
811bf89d1087512a4f8801242ca8bed5  pigsty-pkg-v3.4.1.el9.x86_64.tgzz
9fe2e6482b14a3e60863eeae64a78945  pigsty-pkg-v3.4.1.u22.x86_64.tgz
```


------



## v3.4.0

GitHub 发布页面：[v3.4.0](https://github.com/pgsty/pigsty/releases/tag/v3.4.0)

介绍博客：[**Pigsty v3.4 MySQL 兼容性和全面增强**](/blog/pigsty/v3.4)

**新功能**

- 增加了新的 pgBackRest 备份监控指标和仪表板
- 增强了 Nginx 服务器配置选项，支持自动 Certbot 签发
- 现在优先使用 PostgreSQL 内置的 `C`/`C.UTF-8` 区域设置
- IvorySQL 4.4 现在在所有平台上完全支持（RPM/DEB 在 x86/ARM 上）
- 增加了新的软件包：Juicefs、Restic、TimescaleDB EventStreamer
- Apache AGE 图数据库扩展现在在 EL 上完全支持 PostgreSQL 13–17
- 改进了 `app.yml` playbook：无需额外配置即可启动标准 Docker 应用
- 升级 Supabase、Dify 和 Odoo 应用模板到最新版本
- 增加 electric 应用模板，本地优先的 PostgreSQL 同步引擎

**基础设施包**

- **+restic** 0.17.3
- **+juicefs** 1.2.3
- **+timescaledb-event-streamer** 0.12.0
- **Prometheus** 3.2.1
- **AlertManager** 0.28.1
- **blackbox_exporter** 0.26.0
- **node_exporter** 1.9.0
- **mysqld_exporter** 0.17.2
- **kafka_exporter** 1.9.0
- **redis_exporter** 1.69.0
- **pgbackrest_exporter** 0.19.0-2
- **DuckDB** 1.2.1
- **etcd** 3.5.20
- **FerretDB** 2.0.0
- **tigerbeetle** 0.16.31
- **vector** 0.45.0
- **VictoriaMetrics** 1.113.0
- **VictoriaLogs** 1.17.0
- **rclone** 1.69.1
- **pev2** 1.14.0
- **grafana-victorialogs-ds** 0.16.0
- **grafana-victoriametrics-ds** 0.14.0
- **grafana-infinity-ds** 3.0.0

**PostgreSQL 相关**

- **Patroni** 4.0.5
- **PolarDB** 15.12.3.0-e1e6d85b
- **IvorySQL** 4.4
- **pgbackrest** 2.54.2
- **pev2** 1.14
- **Babelfish** 13.17

**PostgreSQL 扩展**

- **pgspider_ext** 1.3.0（新扩展）
- **apache age** 13–17 el rpm (1.5.0)
- **timescaledb** 2.18.2 → 2.19.0
- **citus** 13.0.1 → 13.0.2
- **documentdb** 1.101-0 → 1.102-0
- **pg_analytics** 0.3.4 → 0.3.7
- **pg_search** 0.15.2 → 0.15.8
- **pg_ivm** 1.9 → 1.10
- **emaj** 4.4.0 → 4.6.0
- **pgsql_tweaks** 0.10.0 → 0.11.0
- **pgvectorscale** 0.4.0 → 0.6.0 (pgrx 0.12.5)
- **pg_session_jwt** 0.1.2 → 0.2.0 (pgrx 0.12.6)
- **wrappers** 0.4.4 → 0.4.5 (pgrx 0.12.9)
- **pg_parquet** 0.2.0 → 0.3.1 (pgrx 0.13.1)
- **vchord** 0.2.1 → 0.2.2 (pgrx 0.13.1)
- **pg_tle** 1.2.0 → 1.5.0
- **supautils** 2.5.0 → 2.6.0
- **sslutils** 1.3 → 1.4
- **pg_profile** 4.7 → 4.8
- **pg_snakeoil** 1.3 → 1.4
- **pg_jsonschema** 0.3.2 → 0.3.3
- **pg_incremental** 1.1.1 → 1.2.0
- **pg_stat_monitor** 2.1.0 → 2.1.1
- **ddl_historization** 0.7 → 0.0.7（错误修复）
- **pg_sqlog** 3.1.7 → 1.6（错误修复）
- **pg_random** 删除开发后缀（错误修复）
- **asn1oid** 1.5 → 1.6
- **table_log** 0.6.1 → 0.6.4

**接口变更**

- 增加了新的 Docker 参数：`docker_data` 和 `docker_storage_driver`（[#521](https://github.com/pgsty/pigsty/pull/521) 由 [@waitingsong](https://github.com/waitingsong) 提供）
- 增加了新的基础设施参数：`alertmanager_port`，让您指定 AlertManager 端口
- 增加了新的基础设施参数：`certbot_sign`，在 nginx 初始化期间申请证书？（默认为 false）
- 增加了新的基础设施参数：`certbot_email`，指定通过 Certbot 请求证书时使用的邮箱
- 增加了新的基础设施参数：`certbot_options`，指定 Certbot 的额外参数
- 更新 IvorySQL，从 IvorySQL 4.4 开始将其默认二进制文件放在 `/usr/ivory-4` 下
- 将 `pg_lc_ctype` 和其他区域相关参数的默认值从 `en_US.UTF-8` 更改为 `C`
- 对于 PostgreSQL 17，如果使用 `UTF8` 编码与 `C` 或 `C.UTF-8` 区域，PostgreSQL 的内置本地化规则现在优先
- `configure` 自动检测 PG 版本和环境是否都支持 `C.utf8`，并相应调整区域相关选项
- 将默认 IvorySQL 二进制路径设置为 `/usr/ivory-4`
- 更新 `pg_packages` 的默认值为 `pgsql-main patroni pgbouncer pgbackrest pg_exporter pgbadger vip-manager`
- 更新 `repo_packages` 的默认值为 `[node-bootstrap, infra-package, infra-addons, node-package1, node-package2, pgsql-utility, extra-modules]`
- 从 `/etc/profile.d/node.sh` 中删除 `LANG` 和 `LC_ALL` 环境变量设置
- 现在使用 `bento/rockylinux-8` 和 `bento/rockylinux-9` 作为 EL 的 Vagrant box 镜像
- 增加了新别名 `extra_modules`，包含额外的可选模块
- 更新 PostgreSQL 别名：`postgresql`、`pgsql-main`、`pgsql-core`、`pgsql-full`
- GitLab 仓库现在包含在可用模块中
- Docker 模块已合并到基础设施模块中
- `node.yml` playbook 现在包含 `node_pip` 任务，在每个节点上配置 pip 镜像
- `pgsql.yml` playbook 现在包含 `pgbackrest_exporter` 任务，用于收集备份指标
- `Makefile` 现在允许使用 `META`/`PKG` 环境变量
- 增加 `/pg/spool` 目录作为 pgBackRest 的临时存储
- 默认禁用 pgBackRest 的 `link-all` 选项
- 默认为 MinIO 仓库启用块级增量备份

**错误修复**

- 修复 `pg-backup` 中的退出状态码（[#532](https://github.com/pgsty/pigsty/pull/532) 由 [@waitingsong](https://github.com/waitingsong) 提供）
- 在 `pg-tune-hugepage` 中，限制 PostgreSQL 仅使用大页面（[#527](https://github.com/pgsty/pigsty/pull/527) 由 [@waitingsong](https://github.com/waitingsong) 提供）
- 修复 `pg-role` 任务中的逻辑错误
- 纠正大页面配置参数的类型转换
- 修复 `slim` 模板中 `node_repo_modules` 的默认值问题

**校验和**

```bash
768bea3bfc5d492f4c033cb019a81d3a  pigsty-v3.4.0.tgz
7c3d47ef488a9c7961ca6579dc9543d6  pigsty-pkg-v3.4.0.d12.aarch64.tgz
b5d76aefb1e1caa7890b3a37f6a14ea5  pigsty-pkg-v3.4.0.d12.x86_64.tgz
42dacf2f544ca9a02148aeea91f3153a  pigsty-pkg-v3.4.0.el8.aarch64.tgz
d0a694f6cd6a7f2111b0971a60c49ad0  pigsty-pkg-v3.4.0.el8.x86_64.tgz
7caa82254c1b0750e89f78a54bf065f8  pigsty-pkg-v3.4.0.el9.aarch64.tgz
8f817e5fad708b20ee217eb2e12b99cb  pigsty-pkg-v3.4.0.el9.x86_64.tgz
8b2fcaa6ef6fd8d2726f6eafbb488aaf  pigsty-pkg-v3.4.0.u22.aarch64.tgz
83291db7871557566ab6524beb792636  pigsty-pkg-v3.4.0.u22.x86_64.tgz
c927238f0343cde82a4a9ab230ecd2ac  pigsty-pkg-v3.4.0.u24.aarch64.tgz
14cbcb90693ed5de8116648a1f2c3e34  pigsty-pkg-v3.4.0.u24.x86_64.tgz
```

-------

## v3.3.0

- 可用扩展总数增加到 [**404**](/docs/pgsql/ext)！
- PostgreSQL 二月小版本更新：17.4、16.8、15.12、14.17、13.20
- 新功能：`app.yml` 脚本，用于自动安装 Odoo、Supabase、Dify 等应用。
- 新功能：在 `infra_portal` 中进一步自定义 Nginx 配置。
- 新功能：增加 Certbot 支持，快速申请免费 HTTPS 证书。
- 新功能：`pg_default_extensions` 现在支持纯文本扩展列表。
- 新功能：默认仓库现在包含 mongo、redis、groonga、haproxy 等。
- 新参数：`node_aliases`，为节点添加命令别名。
- 修复：解决 Bootstrap 脚本中的默认 EPEL 仓库地址问题。
- 改进：为 Debian Security 仓库添加阿里云镜像。
- 改进：IvorySQL 内核的 pgBackRest 备份支持。
- 改进：PolarDB 的 ARM64 和 Debian/Ubuntu 支持。
- pg_exporter 0.8.0 现在支持 pgbouncer 1.24 中的新指标。
- 新功能：`git`、`docker`、`systemctl` 等常用命令的自动补全 [#506](https://github.com/pgsty/pigsty/pull/506) [#507](https://github.com/pgsty/pigsty/pull/507) 由 [@waitingsong](https://github.com/waitingsong) 提供。
- 改进：优化 `pgbouncer` 配置模板中的 `ignore_startup_parameters` [#488](https://github.com/pgsty/pigsty/pull/488) 由 [@waitingsong](https://github.com/waitingsong) 提供。
- 新主页设计：Pigsty 的网站现在拥有全新的外观。
- 扩展目录：RPM/DEB 二进制包的详细信息和下载链接。
- 扩展构建：`pig` CLI 现在自动设置 PostgreSQL 扩展构建环境。

---

更多版本信息请参考 [GitHub 发布页面](https://github.com/pgsty/pigsty/releases)。




----------------

## v3.2.2

- 新增扩展包: [`Omnigres`](/ext/e/omni) 33个扩展，将 postgres 作为应用开发平台
- 新增扩展: [`pg_mooncake`](/ext/e/pg_mooncake)：postgres 中的 duckdb
- 新增扩展: [`pg_xxhash`](/ext/e/xxhash)
- 新增扩展: [`timescaledb_toolkit`](/ext/e/timescaledb_toolkit)
- 新增扩展: [`pg_xenophile`](/ext/e/pg_xenophile)
- 新增扩展: [`pg_drop_events`](/ext/e/pg_drop_events)
- 新增扩展: [`pg_incremental`](/ext/e/pg_incremental)
- 升级 [`citus`](https://github.com/citusdata/citus/tree/v13.0.0) 至13.0.0，支持 PostgreSQL 17
- 升级 [`pgml`](https://github.com/postgresml/postgresml/releases/tag/v2.10.0) 至2.10.0
- 升级 [`pg_extra_time`](/ext/e/pg_extra_time) 至2.0.0
- 升级 [`pg_vectorize`](/ext/e/vectorize) 至0.20.0

**变更内容**

- 升级 IvorySQL 至4.2版本(基于 PostgreSQL 17.2)
- 为 PolarDB 内核添加 Arm64 和 Debian 支持
- 在默认 `infra_packages` 中添加 certbot 和 certbot-nginx
- 增加 pgbouncer 的 max_prepared_statements 参数至256
- 移除 `pgxxx-citus` 包别名
- 在 `pg_extensions` 中默认隐藏 `pgxxx-olap` 类别（因为存在两对扩展冲突）



----------------

## v3.2.1

**亮点特性**

- PG 扩展插件数量提升至350个，新增强力 Rust 扩展 anon。
- IvorySQL 支持更新至 PG17 兼容的4.0版本
- 使用 Pigsty 编译的 Citus，TimescaleDB 与 PGroonga。
- 添加 Odoo 一键自建模板与新 app.yml 剧本

新增 13 扩展插件：

- 新增 pg_anon 2.0.0
- 新增 omnisketch 1.0.2
- 新增 ddsketch 1.0.1
- 新增 pg_duration 1.0.1
- 新增 ddl_historization 0.0.7
- 新增 data_historization 1.1.0
- 新增 schedoc 0.0.1
- 新增 floatfile 1.3.1
- 新增 pg_upless 0.0.3
- 新增 pg_task 1.0.0
- 新增 pg_readme 0.7.0
- 新增 vasco 0.1.0
- 新增 pg_xxhash 0.0.1

更新扩展版本

- lower_quantile 1.0.3
- quantile 1.1.8
- sequential_uuids 1.0.3
- pgmq 1.5.0 (subdir)
- floatvec 1.1.1
- pg_parquet 0.2.0
- wrappers 0.4.4
- pg_later 0.3.0
- topn fix for deb.arm64
- add age 17 on debian
- powa + pg17, 5.0.1
- h3 + pg17
- ogr_fdw + pg17
- age + pg17 1.5 on debian
- pgtap + pg17 1.3.3
- repmgr
- topn + pg17
- pg_partman 5.2.4
- credcheck 3.0
- ogr_fdw 1.1.5
- ddlx 0.29
- postgis 3.5.1
- tdigest 1.4.3
- pg_repack 1.5.2



----------------

## v3.2.0

**亮点特性**

- Pigsty 命令行工具：[`pig`](https://github.com/pgsty/pig) 0.2.0，可用于管理扩展插件。
- 提供五大发行版上 [390 个扩展](/ext/) 的 ARM64 扩展支持
- Supabase 发布周最新版本更新，全发行版均可自建。
- Grafana 更新至 11.4，新增 infinity 数据源。

**软件包变化**

- **新增扩展**

    - 新增 timescaledb, timescaledb-loader timescaledb-toolkit timescaledb-tool to PIGSTY repo
    - 新增 [pg_timescaledb](https://github.com/timescale/timescaledb)，针对 EL 进行的编译重制版本
    - 新增 [pgroonga](/ext/e/pgroonga)，针对 EL 全系进行编译重制
    - 新增 [vchord](https://github.com/tensorchord/VectorChord) 0.1.0
    - 新增 [pg_bestmatch.rs](https://github.com/tensorchord/pg_bestmatch.rs) 0.0.1
    - 新增 [pglite_fusion](https://github.com/frectonz/pglite-fusion) 0.0.3
    - 新增 [pgpdf](https://github.com/Florents-Tselai/pgpdf) 0.1.0

- **更新扩展**
    - pgvectorscale 0.4.0 -> 0.5.1
    - pg_parquet 0.1.0 -> 0.1.1
    - pg_polyline 0.0.1
    - pg_cardano 1.0.2 -> 1.0.3
    - pg_vectorize 0.20.0
    - pg_duckdb 0.1.0 -> 0.2.0
    - pg_search 0.13.0 -> 0.13.1
    - aggs_for_vecs 1.3.1 -> 1.3.2
    - `pgoutput` 被标记为新的 PostgreSQL Contrib 扩展

- **基础设施**
    - 新增 promscale 0.17.0
    - 新增 grafana-plugins 11.4
    - 新增 grafana-infinity-plugins
    - 新增 grafana-victoriametrics-ds
    - 新增 grafana-victorialogs-ds
    - vip-manager 2.8.0 -> 3.0.0
    - vector 0.42.0 -> 0.43.0
    - grafana 11.3 -> 11.4
    - prometheus 3.0.0 -> 3.0.1 (软件包名从 `prometheus2` 变更为 `prometheus`)
    - nginx_exporter 1.3.0 -> 1.4.0
    - mongodb_exporter 0.41.2 -> 0.43.0
    - VictoriaMetrics 1.106.1 -> 1.107.0
    - VictoriaLogs 1.0.0 -> 1.3.2
    - pg_timetable 5.9.0 -> 5.10.0
    - tigerbeetle 0.16.13 -> 0.16.17
    - pg_export 0.7.0 -> 0.7.1

- **缺陷修复**
    - el8.aarch64 添加 python3-cdiff 修复 patroni 依赖错漏问题
    - el9.aarch64 添加 timescaledb-tools，修复官方仓库缺失问题
    - el9.aarch64 添加 pg_filedump，修复官方仓库缺失问题

- **移除扩展**
    - **pg_mooncake** 因为与 `pg_duckdb` 冲突而被移除。
    - **pg_top** 因为出现太多版本出现缺失，因质量问题而淘汰。
    - **hunspell_pt_pt** 因为与 PG 官方字典文件冲突而被淘汰。
    - **pg_timeit** 因为无法在 AARCH64 架构上使用而被淘汰。
    - **pgdd** 因为缺乏维护，PG 17 与 pgrx 版本老旧而被标记为弃用。
    - **old_snapshot** 与 **adminpack** 被标记为 PG 17 不可用。
    - **pgml** 被设置为默认不下载不安装。


**API 变化**

- [`repo_url_packages`](/docs/infra/param#repo_url_packages) 参数现在默认值为空数组，因为所有软件包现在都通过操作系统包管理器进行安装。
- `grafana_plugin_cache` 参数弃用，现在 Grafana 插件通过操作系统包管理器进行安装
- `grafana_plugin_list` 参数弃用，现在 Grafana 插件通过操作系统包管理器进行安装
- 原名为 `prod` 的 36 节点仿真模板现在重命名为 `simu`。
- 原本在 `node_id/vars` 针对每个发行版代码生成的配置，现在同样针对 `aarch64` 生成。
- `infra_packages` 中默认添加命令行管理工具 `pig`
- `configure` 命令同样会修改自动生成配置文件中 `pgsql-xxx` 别名的版本号。
- `adminpack` 在 PG 17 中被移除，因此从 Pigsty 默认扩展中被移除。

**问题修复**

- 修复了 `pgbouncer` 仪表盘选择器问题 [#474](https://github.com/pgsty/pigsty/issues/474)
- `pg-pitr` 新增 `--arg value` 参数解析支持 by [@waitingsong](https://github.com/pgsty/pigsty/pulls?q=is%3Apr+author%3Awaitingsong)
- 修复 Redis 日志信息 typo by [@waitingsong](https://github.com/pgsty/pigsty/pull/476)

**软件包校验和**

```text
8fdc6a60820909b0a2464b0e2b90a3a6  pigsty-v3.2.0.tgz
d2b85676235c9b9f2f8a0ad96c5b15fd  pigsty-pkg-v3.2.0.el9.aarch64.tgz
649f79e1d94ec1845931c73f663ae545  pigsty-pkg-v3.2.0.el9.x86_64.tgz
c42da231067f25104b71a065b4a50e68  pigsty-pkg-v3.2.0.d12.aarch64.tgz
ebb818f98f058f932b57d093d310f5c2  pigsty-pkg-v3.2.0.d12.x86_64.tgz
24c0be1d8436f3c64627c12f82665a17  pigsty-pkg-v3.2.0.u22.aarch64.tgz
0b9be0e137661e440cd4f171226d321d  pigsty-pkg-v3.2.0.u22.x86_64.tgz
```


----------------

## v3.1.0

**亮点特性**

- PostgreSQL 17 现已成为默认使用的主要版本 (17.2)
- Ubuntu 24.04 系统支持
- arm 架构支持：EL9, Debian12, Ubuntu 22.04
- Supabase 一键自建，新的剧本 `supabase.yml`
- MinIO 最佳实践改进，配置模板与 Vagrant 模板
- 提供了一系列开箱即用的配置模板与文档说明。
- 允许在 `configure` 过程中使用 `-v|--version` 指定使用的 PG 大版本。
- 调整 PG 默认插件策略：默认安装 `pg_repack`, `wal2json` 以及 `pgvector` 三个关键扩展。
- 大幅简化 `repo_packages` 本地软件源构建逻辑，允许在 `repo_packages` 中使用软件包组别名
- 提供了 Babelfish，IvorySQL，PolarDB 的软件源镜像，简化三者的安装。
- 默认启用数据库校验和。
- 修复 ETCD 与 MINIO 日志面板

**软件升级**

- PostgreSQL 17.2, 16.6, 15.10, 14.15, 13.18, 12.22
- PostgreSQL 扩展版本变动请参考：/ext/
- Patroni 4.0.4
- MinIO 20241107 / MCLI 20241117
- Rclone 1.68.2
- Prometheus: 2.54.0 -> 3.0.0
- VictoriaMetrics 1.102.1 -> 1.106.1
- VictoriaLogs v0.28.0 -> 1.0.0
- vslogcli 1.0.0
- MySQL Exporter 0.15.1 -> 0.16.0
- Redis Exporter 1.62.0 -> 1.66.0
- MongoDB Exporter 0.41.2 -> 0.42.0
- Keepalived Exporter 1.3.3 -> 1.4.0
- DuckDB 1.1.2 -> 1.1.3
- etcd 3.5.16 -> 3.5.17
- tigerbeetle 16.8 -> 0.16.13

**API 变更**

- `repo_upstream`：针对每个具体的操作系统发行版生成默认值：[`roles/node_id/vars`](https://github.com/pgsty/pigsty/tree/main/roles/node_id/vars)
- `repo_packages`：允许使用 `package_map` 中定义的别名。
- `repo_extra_packages`：新增未指定时的默认值，允许使用 `package_map` 中定义的别名。
- `pg_checksum`：默认值修改为 `true`，默认打开。
- `pg_packages`：默认值修改为：`postgresql, wal2json pg_repack pgvector, patroni pgbouncer pgbackrest pg_exporter pgbadger vip-manager`
- `pg_extensions`：默认值修改为空数组 `[]`。
- `infra_portal`：允许为 `home` 服务器指定 `path`，替代默认的本地仓库路径 `nginx_home` (`/www`)

**校验和**

```text
e62f9ce9f89a58958609da7b234bf2f2  pigsty-v3.1.0.tgz
```


----------------

## v3.0.4

**特性**

- 针对 PostgreSQL 17 编译了所有支持的 Pigsty 扩展插件
- 提供了全新的 OLAP 扩展支持：`pg_duckdb` 与 `pg_parquet`
- 简化并优化了最新版本 Supabase 自建的流程
- 新增参数 `docker_image`，允许在 Docker 安装后自动拉取镜像。

**扩展**

欢迎查阅我们最新的 PostgreSQL 扩展目录： /ext/

|    统计项    | 总计 | PGDG | PIGSTY | MISC | MISS | PG17 | PG16 | PG15 | PG14 | PG13 | PG12 |
|:------------:|:----:|:----:|:------:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| EL 系统扩展  | 338  | 134  |  130   |  4   |  7   | 298  | 334  | 336  | 328  | 319  | 310  |
| Deb 系统扩展 | 326  | 109  |  143   |  74  |  19  | 290  | 322  | 324  | 316  | 307  | 300  |
|  RPM 软件包  | 313  | 122  |  129   |  4   |  6   | 275  | 309  | 311  | 303  | 294  | 285  |
|  DEB 软件包  | 298  |  93  |  142   |  64  |  19  | 264  | 294  | 296  | 288  | 279  | 272  |
{.wide .expand}

**版本升级**

- **新的 PGSQL 扩展**

    - [pg_parquet](https://github.com/CrunchyData/pg_parquet/)
    - [pg_explain_ui](https://github.com/davidgomes/pg-explain-ui)
    - [pg_polyline](https://github.com/yihong0618/pg_polyline)
    - [pg_cardano](https://github.com/Fell-x27/pg_cardano)
    - [pg_base58](https://github.com/Fell-x27/pg_base58)
    - [pg_summarize](https://github.com/HexaCluster/pg_summarize)
    - [pg_relusage](https://pgxn.org/dist/pg_relusage/0.0.1/)
    - [pgmq](https://github.com/tembo-io/pgmq)
    - [pg_timeseries](https://github.com/tembo-io/pg_timeseries)
    - [pg_plan_filter](https://github.com/pgexperts/pg_plan_filter)

- **升级与跟进 PG 扩展**
    - pg_search 0.11.0
    - pg_analytics 0.2.0
    - plv8 3.2.3
    - supautils 2.5.0
    - icu_ext 1.9.0
    - redis_fdw 17
    - pg_failover_slots 1.1.0
    - pg_later 0.1.3
    - plprql 1.0.0
    - pg_vectorize 0.18.3
    - unit 7.7 -> 7.9
    - log_fdw 1.4
    - pg_duckdb 0.1.0
    - pg_graphql 1.5.9 (+17)
    - pg_jsonschema 0.3.2 (+17)
    - pgvectorscale 0.4.0 (+17)
    - wrappers 0.4.3 +pg17
    - pg_ivm 1.9
    - pg_timeseries 0.1.6
    - pgmq 1.4.4
    - pg_protobuf 16 17
    - pg_uuidv7 1.6
    - pg_readonly
    - pgddl 0.28
    - pg_safeupdate
    - pg_stat_monitor 2.1
    - pg_profile 4.7
    - system_stats 3.2
    - pg_auth_mon 3.0
    - login_hook 1.6
    - logerrors 2.1.3
    - pg-orphaned
    - pgnodemx 1.7
    - sslutils 1.4 (deb+pg16,17)
    - timestamp9 (deb)
- **修复不支持 PG16/17的扩展**
    - pg_mon
    - pg_uri
    - agg_for_vecs
    - quantile
    - lower_quantile
    - pg_protobuf
    - acl
    - pg_emailaddr
    - pg_zstd
    - smlar
    - geohash
    - pgsmcrypto (+17)
    - pg_tiktoken (+17)
    - pg_idkit (+17)
- **基础设施软件包**
    - Grafana 11.3
    - duckdb 1.1.2
    - etcd 3.5.16
    - ferretdb 1.24.0
    - minio 20241013133411
    - mcli 2024101313411
    - pushgateway 1.10
    - tigerbeetle 0.16.8
    - mongodb_exporter 0.41.2
    - redis_exporter 1.64.1
    - vector 0.41.1
    - vip-manager 2.7
    - sealos 5.0.1



----------------

## v3.0.3

**特性**

- 提供对最新发布的 PostgreSQL 17 支持。
- 优化了 etcd 配置，监控，与告警规则
- （Oracle 兼容的）IvorySQL 3.4 支持，与 PostgreSQL 16.4 同步

**版本升级**

- PostGIS 3.5
- Grafana 11.2
- duckdb 1.1
- pg_search 0.10.2
- pg_analytics 0.1.4


----------------

## v3.0.2

**特性**

- [精简安装模式](https://pigsty.io/docs/setup/slim/)：使用 `slim.yml` 进行最精简的 HA PGSQL 部署。
- [PolarDB PG 15](https://github.com/ApsaraDB/PolarDB-for-PostgreSQL) 的原生支持。
- 优化 `monitor.pg_table_bloat` 与 `monitor.pg_index_bloat`，使用安全定义包装函数规避 PolarDB 统计视图权限问题。
- 在各模块的监控注册阶段，尊重 `prometheus_enabled` 与 `grafana_enabled` 配置选项，关闭时不再注册。
- 在 `/etc/profile.d/pgsql.sh` 中添加 `PGDATABASE` 与 `PGPORT` 环境变量，设置为 `pg_primary_db`（默认 `postgres`）

**变更**

- 在 Pigsty PGSQL 仓库中移除 PolarDB 11 与 CloudberryDB 1.5.4 的 RPM/APT 包。
- 使用专用的仓库分发 PolarDB 15 与 CloudberryDB 1.6.0 的 RPM/APT 包。

**问题修复**

- 修复 Redis 的 `/etc/tmp.files.d` 文件名错误。
- 在管理 pgbouncer 用户时，设置 `PGHOST` 与 `PGPORT` 环境变量。
- 临时移除 `pg_snakeoil` 扩展支持，因为 EL8 上游源 `clamv` 出现依赖缺失问题。
- 移除 `pgsql` 角色的 Notify / Handler，以兼容更老的 Ansible 2.9 版本。


----------------

## v3.0.1

**特性改进**

- PolarDB Oracle 兼容性模式支持（需要第三方商业闭源内核）
- 使用 Oracle 兼容的 SQL 语法改写监控视图与相关 SQL 语句
- Patroni [4](https://patroni.readthedocs.io/en/latest/releases.html) 支持与适配
- 新增扩展 `pg_analytics`，通过 duckdb 为 PG 加装分析能力
- 添加新扩展：`odbc_fdw` 与 `jdbc_fdw`，提供通用的外部数据源连接能力
- 仓库添加新内核 `cloudberrydb` (Greenplum 原班开发者的开源分支)
- 仓库添加新工具 `walminer`，从 WAL（replica 等级）中提取原始 SQL。（高级特性需自行购买 License）
- 更新执行计划可视化工具 Pev2 版本至 1.12.1
- 新增 Grafana 插件：`volkovlabs-rss-datasource`
- 在 PGCAT databases 监控面板中添加了已安装和待安装的扩展插件
- PGSQL 主库初始化后，会重启一次以便 pg_param & pg_files 生效，因此 Supabase PG / PolarDB 集群置备后无需重启。

**问题修复**

- 修复了 Grafana 11.1.4 面板插件默认不加载的问题
- 修复了特定操作系统上 BlackBox Exporter Ping 探针失效的问题
- 确保 /var/run/postgresql 与 /var/run/redis 临时目录总是在重启后自动创建
- 修复了 `cache.yml` 剧本没有正确移除老旧的 patroni 3.0.4 RPM 包问题
- 修复了个别告警规则中的描述信息错误
- 移除了 Patroni 配置文件中过时的 Bootstrap User/HBA 参数



----------------

## v3.0.0

**亮点特性**

- **扩展大爆炸**：

Pigsty v3 提供了史无前例的 [**333**](/docs/pgsql/ext/) 个可用扩展插件。
包括 **121** 个扩展 [**RPM包**](/docs/pgsql/ext/) 与 **133** 个 [**DEB包**](/docs/pgsql/ext/)，数量已经超过了 PGDG 官方仓库提供的扩展数量总和（135 RPM/ 109 DEB）。
而且，Pigsty 还将 EL 系统与 Debian 生态的独有 PG 扩展插件相互移植，实现了两大发行版的插件生态大对齐。

```yaml
- timescaledb periods temporal_tables emaj table_version pg_cron pg_later pg_background pg_timetable
- postgis pgrouting pointcloud pg_h3 q3c ogr_fdw geoip #pg_geohash #mobilitydb
- pgvector pgvectorscale pg_vectorize pg_similarity pg_tiktoken pgml #smlar
- pg_search pg_bigm zhparser hunspell
- hydra pg_lakehouse pg_duckdb duckdb_fdw pg_fkpart pg_partman plproxy #pg_strom citus
- pg_hint_plan age hll rum pg_graphql pg_jsonschema jsquery index_advisor hypopg imgsmlr pg_ivm pgmq pgq #rdkit
- pg_tle plv8 pllua plprql pldebugger plpgsql_check plprofiler plsh #pljava plr pgtap faker dbt2
- prefix semver pgunit md5hash asn1oid roaringbitmap pgfaceting pgsphere pg_country pg_currency pgmp numeral pg_rational pguint ip4r timestamp9 chkpass #pg_uri #pgemailaddr #acl #debversion #pg_rrule
- topn pg_gzip pg_http pg_net pg_html5_email_address pgsql_tweaks pg_extra_time pg_timeit count_distinct extra_window_functions first_last_agg tdigest aggs_for_arrays pg_arraymath pg_idkit pg_uuidv7 permuteseq pg_hashids
- sequential_uuids pg_math pg_random pg_base36 pg_base62 floatvec pg_financial pgjwt pg_hashlib shacrypt cryptint pg_ecdsa pgpcre icu_ext envvar url_encode #pg_zstd #aggs_for_vecs #quantile #lower_quantile #pgqr #pg_protobuf
- pg_repack pg_squeeze pg_dirtyread pgfincore pgdd ddlx pg_prioritize pg_checksums pg_readonly safeupdate pg_permissions pgautofailover pg_catcheck preprepare pgcozy pg_orphaned pg_crash pg_cheat_funcs pg_savior table_log pg_fio #pgpool pgagent
- pg_profile pg_show_plans pg_stat_kcache pg_stat_monitor pg_qualstats pg_store_plans pg_track_settings pg_wait_sampling system_stats pg_meta pgnodemx pg_sqlog bgw_replstatus pgmeminfo toastinfo pagevis powa pg_top #pg_statviz #pgexporter_ext #pg_mon
- passwordcheck supautils pgsodium pg_vault anonymizer pg_tde pgsmcrypto pgaudit pgauditlogtofile pg_auth_mon credcheck pgcryptokey pg_jobmon logerrors login_hook set_user pg_snakeoil pgextwlist pg_auditor noset #sslutils
- wrappers multicorn mysql_fdw tds_fdw sqlite_fdw pgbouncer_fdw mongo_fdw redis_fdw pg_redis_pubsub kafka_fdw hdfs_fdw firebird_fdw aws_s3 log_fdw #oracle_fdw #db2_fdw
- orafce pgtt session_variable pg_statement_rollback pg_dbms_metadata pg_dbms_lock pgmemcache #pg_dbms_job #babelfish
- pglogical pgl_ddl_deploy pg_failover_slots wal2json wal2mongo decoderbufs decoder_raw mimeo pgcopydb pgloader pg_fact_loader pg_bulkload pg_comparator pgimportdoc pgexportdoc #repmgr #slony
- gis-stack rag-stack fdw-stack fts-stack etl-stack feat-stack olap-stack supa-stack stat-stack json-stack
```

- **可插拔内核**：

Pigsty v3 允许您更换 PostgreSQL 内核，目前支持了 SQL Server 兼容的 Babelfish （线缆协议级仿真），Oracle 兼容的 IvorySQL，以及 PG 版的 RAC PolarDB；此外，现在自托管 Supabase 也在 Debian 系统中可用。
您可以让 Pigsty 中带有 HA，IaC，PITR，监控的生产级 PostgreSQL 集群仿真 MSSQL (via Babelfish)，Oracle via (IvorySQL)，Oracle RAC (via PolarDB), MongoDB（via FerretDB），以及 Firebase （via Supabase）。

- **专业级服务**：

我们现在提供 Pigsty Pro [**专业版**](/docs/about/service)，在开源版的功能基础上提供增值服务。专业版提供额外的功能模块：MSSQL，Oracle，Mongo，K8S，Victoria，Kafka，TigerBeetle 等……，并提供更广泛的 PG 大版本、操作系统、芯片架构的支持。
提供针对全系操作系统精准小版本定制的离线安装包，以及 EL7，Debian 11，Ubuntu 20.04 等过保老系统的支持；此外，专业版还提供内核可插拔定制服务，并对 PolarDB PG 的原生部署、监控管控支持以满足“国产化”需要。

使用以下命令快速安装体验：

```bash
curl -fsSL https://repo.pigsty.cc/get | bash
cd ~/pigsty; ./bootstrap; ./configure; ./install.yml
```


--------

**重大变更**

本次 Pigsty 发布调整大版本号，从 2.x 升级到 3.0，带有一些重大变更：

* 首要支持操作系统调整为：EL 8 / EL 9 / Debian 12 / Ubuntu 22.04
    * EL7 / Debian 11 / Ubuntu 20.04 等系统进入弃用阶段，不再提供支持
    * 有在这些系统上运行需求的用户请考虑我们的 [订阅服务](https://pigsty.io/zh/docs/about/service)

* 默认使用在线安装，不再提供离线软件包，从而解决操作系统小版本兼容性问题。
    * `bootstrap` 过程现在不再询问是否下载离线安装包，但如果 `/tmp/pkg.tgz` 存在，仍然会自动使用离线安装包。
    * 有离线安装需求请自行制作离线软件包或考虑我们的 [订阅服务](https://pigsty.io/zh/docs/about/service)

* Pigsty 使用的上游软件仓库进行统一调整，地址变更，并对所有软件包进行 GPG 签名与校验
    * 标准仓库： `https://repo.pigsty.io/{apt/yum}`
    * 国内镜像： `https://repo.pigsty.cc/{apt/yum}`

* API 参数变更与配置模板变更
    * EL 系与 Debian 系配置模板现在收拢统一，有差异的参数统一放置于 [`roles/node_id/vars/`](https://github.com/pgsty/pigsty/tree/master/roles/node_id/vars) 目录进行管理。
    * 配置目录变更，所有配置文件模板统一放置在 `conf` 目录下，并分为 `default`, `dbms`, `demo`, `build` 四大类。


--------

**其他新特性**

- PG OLAP 分析能力史诗级加强：DuckDB 1.0.0，DuckDB FDW，以及 PG Lakehouse，Hydra 移植至 Deb 系统中。
- PG 向量检索与全文检索能力加强：Vectorscale 提供 DiskANN 向量索引，Hunspell 分词字典支持，pg_search 0.8.6。
- 帮助 ParadeDB 解决了软件包构建问题，现在我们在 Debian/Ubuntu 上也能提供这一扩展。
- Supabase 所需的扩展在 Debian/Ubuntu 上全部可用，Supabase 现在可在全 OS 上自托管。
- 提供了场景化预置扩展堆栈的能力，如果您不知道安装哪些扩展，我们准备了针对特定应用场景的扩展推荐包（Stack）。
- 针对所有 PostgreSQL 生态的扩展，制作了元数据表格、文档、索引、名称映射，针对 EL 与 Deb 进行对齐，确保扩展可用性。
- 为了解决 DockerHub 被 Ban 的问题，我们加强了 `proxy_env` 参数的功能并简化其配置方式。
- 建设了一个专用的新软件仓库，提供了 12-17 版本的全部扩展插件，其中，PG16 的扩展仓库会在 Pigsty 默认的版本中实装。
- 现有软件仓库升级改造，使用标准的签名与校验机制，确保软件包的完整性与安全性。APT 仓库采用新的标准布局通过 `reprepro` 构建。
- 提供了 1,2,3,4,43 节点的沙箱环境：`meta`, `dual`, `trio`, `full`, `prod`，以及针对 7 大 OS Distro 的快捷配置模板。
- PG Exporter 新增了 PostgreSQL 17 与 pgBouncer 1.23 新监控指标收集器的定义，与使用这些指标的 Grafana Panel
- 监控面板修缮，修复了各种问题，为 PGSQL Pgbouncer 与 PGSQL Patroni 监控面板添加了日志仪表盘。
- 使用全新的 `cache.yml` Ansible 剧本，替换了原有制作离线软件包的 `bin/cache` 与 `bin/release-pkg` 脚本。

--------

**API 变更**

* 新参数选项： `pg_mode` 现在支持的模式有 `pgsql`, `citus`, `gpsql`, `mssql`, `ivory`, `polar`，用于指定 PostgreSQL 集群的模式
    * `pgsql`： 标准 PostgreSQL 高可用集群
    * `citus`： Citus 水平分布式 PostgreSQL 原生高可用集群
    * `gpsql`： 用于 Greenplum 与 GP 兼容数据库的监控（专业版）
    * `mssql`： 安装 Babelfish，提供 Microsoft SQL Server 兼容性模式的标准 PostgreSQL 高可用集群，线缆协议级支持，扩展不可用
    * `ivory`： 安装 IvorySQL 提供的 Oracle 兼容性 PostgreSQL 高可用集群，Oracle 语法/数据类型/函数/存储过程兼容，扩展不可用 （专业版）
    * `polar`： 安装 PolarDB for PostgreSQL （PG RAC）开源版本，提供国产化数据库能力支持，扩展不可用。（专业版）
* 新参数： `pg_parameters`，用于在实例级别指定 `postgresql.auto.conf` 中的参数，覆盖集群配置，实现不同实例成员的个性化配置。
* 新参数： `pg_files`，用于将额外的文件拷贝到 PGDATA 数据目录，针对需要 License 文件的商业版 PostgreSQL 分叉内核设计。
* 新参数： `repo_extra_packages`，用于额外指定需要下载的软件包，与 `repo_packages` 共同使用，便于指定 OS 版本独有的扩展列表。
* 参数重命名： `patroni_citus_db` 重命名为 `pg_primary_db`，用于指定集群中的主要数据库（在 Citus 模式中使用）
* 参数强化：`proxy_env` 中的代理服务器配置会写入 Docker Daemon，解决科学上网问题，`configure -x` 选项会自动在配置中写入当前环境中的代理服务器配置。
* 参数强化：`infra_portal` 参数现在支持指定 `path` 选项，对外暴露本机上的目录，提供 web 服务。
* 参数强化：`repo_url_packages` 中的 `repo.pigsty.io` 会在区域为中国时自动替换为 `repo.pigsty.cc`，解决科学上网问题，此外，现在可以指定下载后的文件名称。
* 参数强化：`pg_databases.extensions` 中的 `extension` 字段现在可以支持字典与扩展名字符串两种模式，字典模式提供 `version` 支持，允许安装特定版本的扩展。
* 参数强化：`repo_upstream` 参数如果没有显式覆盖定义，将从 [`rpm.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/rpm.yml) 或 [`deb.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/deb.yml) 中定义的 `repo_upstream_default` 提取对应系统的默认值。
* 参数强化：`repo_packages` 参数如果没有显式覆盖定义，将从 [`rpm.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/rpm.yml) 或 [`deb.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/deb.yml) 中定义的 `repo_packages_default` 提取对应系统的默认值。
* 参数强化：`infra_packages` 参数如果没有显式覆盖定义，将从 [`rpm.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/rpm.yml) 或 [`deb.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/deb.yml) 中定义的 `infra_packages_default` 提取对应系统的默认值。
* 参数强化：`node_default_packages` 参数如果没有显式覆盖定义，将从 [`rpm.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/rpm.yml) 或 [`deb.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/deb.yml) 中定义的 `node_packages_default` 提取对应系统的默认值。
* 参数强化：`pg_packages` 与 `pg_extensions` 中的扩展现在都会从  [`rpm.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/rpm.yml) 或 [`deb.yml`](https://github.com/pgsty/pigsty/blob/v3.0.0/roles/node_id/vars/deb.yml) 中定义的 `pg_package_map` 执行一次查找与翻译。
* 参数强化：`node_packages` 与 `pg_extensions` 参数中指定的软件包在安装时会升级至最新版本， `node_packages` 中现在默认值变为 `[openssh-server`]，帮助修复 [OpenSSH CVE](https://pigsty.io/zh/blog/db/cve-2024-6387/)
* 参数强化：`pg_dbsu_uid` 会自动根据操作系统类型调整为 `26` （EL）或 `543` （Debian），避免了手工调整。
* 设置了 pgbouncer 默认参数，`max_prepared_statements = 128` 启用了事物池化模式下的准备语句支持，并设置 `server_lifetime` 为 600，
* 修改了 patroni 模板默认参数，统一增大 `max_worker_processes` +8 可用后端进程，提高 `max_wal_senders` 与 `max_replication_slots` 至 50，并增大 OLAP 模板临时文件的大小限制为主磁盘的 1/5


--------

**版本升级**

截止至发布时刻，Pigsty 主要组件的版本升级如下：

- [**PostgreSQL**](https://www.postgresql.org/about/news/postgresql-164-158-1413-1316-1220-and-17-beta-3-released-2910/) 16.4, 15.8, 14.13, 13.16, 12.20
- [pg_exporter](https://github.com/Vonng/pg_exporter) : 0.7.0
- [Patroni](https://patroni.readthedocs.io/en/latest/): 3.3.2
- [pgBouncer](https://www.pgbouncer.org/2024/08/pgbouncer-1-23-1): 1.23.1
- [pgBackRest](https://pgbackrest.org/release.html#2.53.1): 2.53.1
- [duckdb](https://github.com/duckdb/duckdb) : 1.0.0
- [etcd](https://github.com/etcd-io/etcd) : 3.5.15
- [pg_timetable](https://github.com/cybertec-postgresql/pg_timetable): 5.9.0
- [ferretdb](https://github.com/FerretDB/FerretDB): 1.23.1
- [vip-manager](https://github.com/cybertec-postgresql/vip-manager): 2.6.0
- [minio](https://github.com/minio/minio): 20240817012454
- [mcli](https://github.com/minio/mc): 20240817113350
- [grafana](https://github.com/grafana/grafana/) : 11.1.4
- [loki](https://github.com/grafana/loki) : 3.1.1
- [promtail](https://github.com/grafana/loki) : 3.0.0
- [prometheus](https://github.com/prometheus/prometheus) : 2.54.0
- [pushgateway](https://github.com/prometheus/pushgateway) : 1.9.0
- [alertmanager](https://github.com/prometheus/alertmanager) : 0.27.0
- [blackbox_exporter](https://github.com/prometheus/blackbox_exporter) : 0.25.0
- [nginx_exporter](https://github.com/nginxinc/nginx-prometheus-exporter) : 1.3.0
- [node_exporter](https://github.com/prometheus/node_exporter) : 1.8.2
- [keepalived_exporter](https://github.com/gen2brain/keepalived_exporter) : 0.7.0
- [pgbackrest_exporter](https://github.com/woblerr/pgbackrest_exporter) 0.18.0
- [mysqld_exporter](https://github.com/prometheus/mysqld_exporter) : 0.15.1
- [redis_exporter](https://github.com/oliver006/redis_exporter)：v1.62.0
- [kafka_exporter](https://github.com/danielqsj/kafka_exporter) : 1.8.0
- [mongodb_exporter](https://github.com/percona/mongodb_exporter) : 0.40.0
- [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) : 1.102.1
- [VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaMetrics/releases)：v0.28.0
- [sealos](https://github.com/labring/sealos): 5.0.0
- [vector](https://github.com/vectordotdev/vector/releases) : 0.40.0

Pigsty 重新编译了所有 PostgreSQL 扩展插件，PostgreSQL 扩展插件的最新版本，可用的 333 个扩展插件请参考 [**扩展列表**](/docs/pgsql/ext/)

**新应用**

Pigsty 现在提供开箱即用的 Dify 与 Odoo 两款使用 PostgreSQL 软件的 Docker Compose 模板：

- [Dify](/docs/app/dify)： AI 智能体工作流编排与 LLMOps，使用 PostgreSQL 作为元数据库，PGVector 作为向量存储。
- [Odoo](/docs/app/odoo)： 企业级开源 ERP 系统，使用 PostgreSQL 作为底层数据库。

Pigsty 专业版现在提供试点的 Kubernetes 部署支持与 Kafka KRaft 集群部署与监控支持

- **`KUBE`**： 使用 cri-dockerd 或 containerd 部署由 Pigsty 托管的 Kubernetes 集群
- **`KAFKA`**：部署由 Kraft 协议支持的高可用 Kafka 集群

**问题修复**

- 修复了 Ubuntu / Debian 系统中，节点重启后可能出现的 postgresql-common 服务自动启动替代默认数据库集群的缺陷
- 通过 `node_packages` 中的默认值 `[openssh-server`]，[CVE-2024-6387](https://pigsty.io/zh/blog/db/cve-2024-6387/) 可以在 Pigsty 安装过程中被自动修复。
- 修复了 Loki 解析 Nginx 日志标签基数过大导致的内存消耗问题。
- 修复了 EL8 系统中上游 Ansible 依赖变化导致的 bootstrap 失效问题（python3.11-jmespath 升级至 python3.12-jmespath）




----------------

## v2.7.0

**亮点特性**

新增了大量强力扩展插件，特别是一些使用 `rust` 与 `pgrx` 进行开发的强力扩展：

- [pg_search](https://github.com/paradedb/paradedb/tree/dev/pg_search) v0.7.0：使用 BM25 算法对 SQL 表进行全文搜索
- [pg_lakehouse](https://github.com/paradedb/paradedb/tree/dev/pg_lakehouse) v0.7.0：在对象存储（如 S3）和表格式（如 DeltaLake）上进行查询的引擎
- [pg_analytics](https://github.com/paradedb/pg_analytics) v0.6.1：加速 PostgreSQL 内部的分析查询处理
- [pg_graphql](https://github.com/supabase/pg_graphql) v1.5.4：为 PostgreSQL 数据库提供 GraphQL 支持
- [pg_jsonschema](https://github.com/supabase/pg_jsonschema) v0.3.1：提供 JSON Schema 校验的 PostgreSQL 扩展
- [wrappers](https://github.com/supabase/wrappers) v0.3.1：由 Supabase 提供的 PostgreSQL 外部数据封装器集合
- [pgmq](https://github.com/tembo-io/pgmq) v1.5.2：轻量级消息队列，类似于 AWS SQS 和 RSMQ
- [pg_tier](https://github.com/tembo-io/pg_tier) v0.0.3：支将将冷数据分级存储到 AWS S3
- [pg_vectorize](https://github.com/tembo-io/pg_vectorize) v0.15.0: 在 PG 中实现 RAG 向量检索的封装
- [pg_later](https://github.com/tembo-io/pg_later) v0.1.0：现在执行 SQL，并在稍后获取结果
- [pg_idkit](https://github.com/VADOSWARE/pg_idkit) v0.2.3：生成多种流行类型的标识符（UUID）
- [plprql](https://github.com/kaspermarstal/plprql) v0.1.0：在 PostgreSQL 中使用 PRQL 查询语言
- [pgsmcrypto](https://github.com/zhuobie/pgsmcrypto) v0.1.0：PostgreSQL 的国密 SM 算法扩展
- [pg_tiktoken](https://github.com/kelvich/pg_tiktoken) v0.0.1：计算 OpenAI 使用的 Token 数量
- [pgdd](https://github.com/rustprooflabs/pgdd) v0.5.2：通过纯 SQL 接口，访问数据目录的元数据

当然，也有一些使用原生 C 和 C++ 开发的强力扩展：

- [parquet_s3_fdw](https://github.com/pgspider/parquet_s3_fdw) 1.1.0：从 S3 存取 Parquet 格式文件，作为湖仓之用
- [plv8](https://github.com/plv8/plv8) 3.2.2：使用 V8 引擎，允许在 PostgreSQL 中使用 Javascript 语言编写存储过程
- [md5hash](https://github.com/tvondra/md5hash) 1.0.1：用于存储原生 MD5 哈希数据类型，而非文本。
- [pg_tde](https://github.com/Percona-Lab/pg_tde) 1.0 alpha：PostgreSQL 的实验性加密存储引擎。
- [pg_dirtyread](https://github.com/df7cb/pg_dirtyread) 2.6：从 PostgreSQL 表中读取未清理的死元组，用于脏读
- 新的 deb PGDG 扩展：`pg_roaringbitmap`, `pgfaceting`, `mobilitydb`, `pgsql-http`, `pg_hint_plan`, `pg_statviz`, `pg_rrule`
- 新的 rpm PGDG 扩展：`pg_profile`, `pg_show_plans`, 使用 PGDG 的 `pgsql_http`, `pgsql_gzip`, `pg_net`, `pg_bigm` 替代 Pigsty 维护的 RPM。

**新特性**

- 允许 Pigsty 在特定 Docker 虚拟机镜像中运行。
- 针对 Ubuntu 与 EL 系操作系统发行版准备了 INFRA & PGSQL 模块的 arm64 软件包
- 新安装脚本，可从 cloudflare 下载软件，可以指定版本，提供更完善的提示信息。
- 新增的 PGSQL PITR 监控面板，用于在 PITR 过程中提供更好的可观测性
- 针对在 Docker 虚拟机镜像中运行 Pigsty 进行了一系列铺垫与准备。
- 新增了 [防呆设计](https://github.com/pgsty/pigsty/issues/402)，避免在非 Pigsty 纳管的节点上运行 pgsql.yml 剧本 （[AdamYLK](https://github.com/AdamYLK)）
- 针对每个支持的发行版大版本配置了独立的配置文件：el7, el8, el9, debian11, debian12, ubuntu20, ubuntu22


**软件版本升级**

- **PostgreSQL 16.3**
- Patroni 3.3.0
- pgBackRest 2.51
- VIP-Manager v2.5.0
- Haproxy 2.9.7
- Grafana 10.4.2
- Prometheus 2.51
- Loki & Promtail: 3.0.0 (警告：大版本非兼容性变更！)
- Alertmanager 0.27.0
- BlackBox Exporter 0.25.0
- Node Exporter 1.8.0
- pgBackrest Exporter 0.17.0
- duckdb 0.10.2
- etcd 3.5.13
- minio-20240510014138 / mcli-20240509170424
- pev2 v1.8.0 -> v1.11.0
- **pgvector** 0.6.1 -> 0.7.0
- pg_tle: v1.3.4 -> v1.4.0
- hydra: v1.1.1 -> v1.1.2
- duckdb_fdw: v1.1.0 重新针对 libduckdb 0.10.2 进行编译
- pg_bm25 0.5.6 -> pg_search 0.7.0
- pg_analytics: 0.5.6 -> 0.6.1
- pg_graphql: 1.5.0 -> 1.5.4
- pg_net 0.8.0 -> 0.9.1
- pg_sparse (deprecated)

**Docker 应用模板**

- [Odoo](https://github.com/pgsty/pigsty/tree/master/app/odoo)：开源 ERP 软件与插件
- [Jupyter](https://github.com/pgsty/pigsty/tree/master/app/jupyter)：使用容器运行 Jupyter Notebook
- [PolarDB](https://github.com/pgsty/pigsty/tree/v2.7.0/app/polardb)：运行“国产数据库” PolarDB，应付信创检查！
- [supabase](https://github.com/pgsty/pigsty/tree/master/app/supabase)：更新至最近的 GA 版本
- [bytebase](https://github.com/pgsty/pigsty/tree/master/app/bytebase)：使用 `latest` 标签替代特定版本号。
- [pg_exporter](https://github.com/pgsty/pigsty/tree/master/app/pg_exporter)：更新了 Docker 镜像的例子。

**缺陷修复**

- 修复了 pg_exporters 角色中的变量空白问题。
- 修复了 `minio_cluster` 变量没有在全局配置中注释掉的问题
- 修复了 EL7 模板中的 `postgis34` 插件名称问题，应该使用 `postgis33`
- 修复了 EL8 `python3.11-cryptography` 依赖名的问题，上游现在变更为 `python3-cryptography`。
- 修复了 `/pg/bin/pg-role` 无法在非交互式 Shell 模式下获取操作系统用户名的问题
- 修复了 `/pg/bin/pg-pitr` 无法正确提示 `-X` `-P` 选项的问题

**API 变更**

- 新参数 `node_write_etc_hosts`，用于控制是否向目标节点的 `/etc/hosts` 文件写入静态 DNS 解析记录
- 新增了 `prometheus_sd_dir` 参数，用于指定 Prometheus 静态服务发现的目标文件目录
- configure 脚本新增了 `-x|--proxy` 参数，用于将当前环境的代理信息写入配置文件 by @waitingsong in https://github.com/pgsty/pigsty/pull/405
- 不再使用 Promtail & Loki 解析 Infra 节点上的 Nginx 日志细节标签，因为这样会导致标签基数爆炸。
- 在 Prometheus 配置中使用 alertmanager API v2 替代 v1
- 在 PGSQL 模块中，使用 `/pg/cert/ca.crt` 代替 `/etc/pki/ca.crt`，降低对节点根证书的依赖。

**新的贡献者**

- @NeroSong made their first contribution in https://github.com/pgsty/pigsty/pull/373
- @waitingsong made their first contribution in https://github.com/pgsty/pigsty/pull/405

**完整的变更日志**：https://github.com/pgsty/pigsty/compar

**离线软件包校验和**

```bash
ec271a1d34b2b1360f78bfa635986c3a  pigsty-pkg-v2.7.0.el8.x86_64.tgz
f3304bfd896b7e3234d81d8ff4b83577  pigsty-pkg-v2.7.0.debian12.x86_64.tgz
5b071c2a651e8d1e68fc02e7e922f2b3  pigsty-pkg-v2.7.0.ubuntu22.x86_64.tgz
```



----------------

## v2.6.0

**亮点特性**

* 现已将 PostgreSQL 16 作为默认主要版本（16.2）
* 新增 [ParadeDB](https://www.paradedb.com/) 扩展插件：`pg_analytics`, `pg_bm25`, and `pg_sparse`
* 新增 [DuckDB](https://duckdb.org/) 与 `duckdb_fdw` 插件支持
* 全球 Cloudflare CDN https://repo.pigsty.io 与中国大陆 CDN https://repo.pigsty.cc

**软件配置变更**

- 使用 `node_repo_modules` 替换 `node_repo_method` 参数，并移除 `node_repo_local_urls` 参数。
- 暂时关闭 Grafana 统一告警功能，避免 "Database Locked" 错误。
- 新增 `node_repo_modules` 参数，用于指定在节点上添加的上游仓库源。
- 移除 `node_local_repo_urls`，其功能由 `node_repo_modules` & `repo_upstream` 替代。
- 移除 `node_repo_method` 参数，其功能由 `node_repo_modules` 替代。
- 在 `repo_upstream` 添加新的 `local` 源，并通过 `node_repo_modules` 使用，替代 `node_local_repo_urls` 的功能
- 重排 `node_default_packages`，`infra_packages`，`pg_packages`，`pg_extensions` 参数默认值。
- 在 `repo_upstream` 中替换 `repo_upstream.baseurl` 时，如果 EL8/9 PGDG 小版本特定的仓库可用，使用 `major.minor` 而不是 `major` 替换 $releasever，提高小版本兼容性。


**软件版本升级**

- Grafana 10.3
- Prometheus 2.47
- node_exporter 1.7.0
- HAProxy 2.9.5
- Loki / Promtail 2.9.4
- minio-20240216110548 / mcli-20240217011557
- etcd 3.5.11
- Redis 7.2.4
- Bytebase 2.13.2
- DuckDB 0.10.0
- FerretDB 1.19
- Metabase：新 Docker 应用模板

**PostgreSQL 扩展插件**

- PostgreSQL 小版本升级： 16.2, 15.6, 14.11, 13.14, 12.18
- PostgreSQL 16： 现在被提升为默认主版本
- pg_exporter 0.6.1：安全修复
- Patroni 3.2.2
- pgBadger 12.4
- pgBackRest 2.50
- vip-manager 2.3.0
- PostGIS 3.4.2
- TimescaleDB 2.14.1
- 向量扩展 PGVector 0.6.0：新增并行创建 HNSW 索引功能
- 新增扩展插件 [duckdb_fdw](https://github.com/alitrack/duckdb_fdw) v1.1，支持读写 DuckDB 数据 v1.1
- 新增扩展插件 [pgsql-gzip](https://github.com/pramsey/pgsql-gzip)，用于支持 Gzip 压缩解压缩 v1.0.0
- 新增扩展插件 [pg_sparse](https://github.com/paradedb/paradedb/tree/dev/pg_sparse)，高效处理稀疏向量（ParadeDB） v0.5.6
- 新增扩展插件 [pg_bm25](https://github.com/paradedb/paradedb/tree/dev/pg_bm25)，用于支持高质量全文检索 BM25 算法的插件（ParadeDB） v0.5.6
- 新增扩展插件 [pg_analytics](https://github.com/paradedb/paradedb/tree/dev/pg_analytics)，支持 SIMD 与列式存储的 PG 分析插件（ParadeDB） v0.5.6
- 升级 AIML 插件 [pgml](https://github.com/postgresml/postgresml) 至 v2.8.1，新增 PG 16 支持。
- 升级列式存储插件 [hydra](https://github.com/hydradatabase/) 版本至 v1.1.1，新增 PG 16 支持。
- 升级图扩展插件 [age](https://github.com/apache/age) 至 v1.5.0，新增 PG 16 支持。
- 升级 GraphQL 插件 [pg_graphql](https://github.com/supabase/pg_graphql) 版本至 v1.5.0，支持 Supabase。

```text
330e9bc16a2f65d57264965bf98174ff  pigsty-v2.6.0.tgz
81abcd0ced798e1198740ab13317c29a  pigsty-pkg-v2.6.0.debian11.x86_64.tgz
7304f4458c9abd3a14245eaf72f4eeb4  pigsty-pkg-v2.6.0.debian12.x86_64.tgz
f914fbb12f90dffc4e29f183753736bb  pigsty-pkg-v2.6.0.el7.x86_64.tgz
fc23d122d0743d1c1cb871ca686449c0  pigsty-pkg-v2.6.0.el8.x86_64.tgz
9d258dbcecefd232f3a18bcce512b75e  pigsty-pkg-v2.6.0.el9.x86_64.tgz
901ee668621682f99799de8932fb716c  pigsty-pkg-v2.6.0.ubuntu20.x86_64.tgz
39872cf774c1fe22697c428be2fc2c22  pigsty-pkg-v2.6.0.ubuntu22.x86_64.tgz
```




----------------

## v2.5.1

跟进 PostgreSQL v16.1, v15.5, 14.10, 13.13, 12.17, 11.22 小版本例行更新。

现在 PostgreSQL 16 的所有重要扩展已经就位（新增 `pg_repack` 与 `timescaledb` 支持）

- 软件更新：
    - PostgreSQL to v16.1, v15.5, 14.10, 13.13, 12.17, 11.22
    - Patroni v3.2.0
    - PgBackrest v2.49
    - Citus 12.1
    - TimescaleDB 2.13
    - Grafana v10.2.0
    - FerretDB 1.15
    - SealOS 4.3.7
    - Bytebase 2.11.1

* 移除  PGCAT 监控面板中查询对 `monitor` 模式前缀（允许用户将 `pg_stat_statements` 扩展装到别的地方）
* 新的配置模板 `wool.yml`，为阿里云免费99 ECS 单机针对设计。
* 为 EL9 新增 `python3-jmespath` 软件包，解决 Ansible 依赖更新后 bootstrap 缺少 jmespath 的问题

```text
31ee48df1007151009c060e0edbd74de  pigsty-pkg-v2.5.1.el7.x86_64.tgz
a40f1b864ae8a19d9431bcd8e74fa116  pigsty-pkg-v2.5.1.el8.x86_64.tgz
c976cd4431fc70367124fda4e2eac0a7  pigsty-pkg-v2.5.1.el9.x86_64.tgz
7fc1b5bdd3afa267a5fc1d7cb1f3c9a7  pigsty-pkg-v2.5.1.debian11.x86_64.tgz
add0731dc7ed37f134d3cb5b6646624e  pigsty-pkg-v2.5.1.debian12.x86_64.tgz
99048d09fa75ccb8db8e22e2a3b41f28  pigsty-pkg-v2.5.1.ubuntu20.x86_64.tgz
431668425f8ce19388d38e5bfa3a948c  pigsty-pkg-v2.5.1.ubuntu22.x86_64.tgz
```


----------------

## v2.5.0

```bash
curl https://get.pigsty.cc/latest | bash
```

**亮点特性**

- [Ubuntu](https://github.com/pgsty/pigsty/blob/v2.5.0/files/pigsty/ubuntu.yml) / [Debian](https://github.com/pgsty/pigsty/blob/v2.5.0/files/pigsty/debian.yml)  支持： bullseye, bookworm, jammy, focal
- 使用 CDN `repo.pigsty.cc` 软件源，提供 rpm/deb 软件包下载。
- Anolis 操作系统支持（兼容 EL 8.8）。
- 使用 PostgreSQL 16 替代 PostgreSQL 14 作为备选主要支持版本
- 新增了 PGSQL Exporter / PGSQL Patroni 监控面板，重做 PGSQL Query 面板
- 扩展更新：
    - PostGIS 版本至 3.4（EL8/EL9），EL7 仍使用 PostGIS 3.3
    - 移除 `pg_embedding`，因为开发者不再对其进行维护，建议使用 `pgvector` 替换。
    - 新扩展（EL）：点云插件 `pointcloud` 支持，Ubuntu 原生带有此扩展。
    - 新扩展（EL）： `imgsmlr`， `pg_similarity`，`pg_bigm` 用于搜索。
    - 重新编译 `pg_filedump` 为 PG 大版本无关的软件包。
    - 新收纳 `hydra` 列存储扩展，不再默认安装 `citus` 扩展。

- 软件更新：
    - Grafana 更新至 v10.1.5
    - Prometheus 更新至 v2.47
    - Promtail/Loki 更新至 v2.9.1
    - Node Exporter 更新至 v1.6.1
    - Bytebase 更新至 v2.10.0
    - patroni 更新至 v3.1.2
    - pgbouncer 更新至 v1.21.0
    - pg_exporter 更新至 v0.6.0
    - pgbackrest 更新至 v2.48.0
    - pgbadger 更新至 v12.2
    - pg_graphql 更新至 v1.4.0
    - pg_net 更新至 v0.7.3
    - ferretdb 更新至 v0.12.1
    - sealos 更新至 4.3.5
    - Supabase 支持更新至 `20231013070755`


**Ubuntu 支持说明**

Pigsty 支持了 Ubuntu 22.04 (jammy) 与 20.04 (focal) 两个 LTS 版本，并提供相应的离线软件安装包。

相比 EL 系操作系统，一些参数的默认值需要显式指定调整，详情请参考 [`ubuntu.yml`](https://github.com/pgsty/pigsty/blob/v2.5.0/files/pigsty/ubuntu.yml)

- `repo_upstream`：按照 Ubuntu/Debian 的包名进行了调整
- `repo_packages`：按照 Ubuntu/Debian 的包名进行了调整
- `node_repo_local_urls`：默认值为 `['deb [trusted=yes] http://${admin_ip}/pigsty ./']`
- `node_default_packages`：
    - `zlib` -> `zlib1g`, `readline` -> `libreadline-dev`
    - `vim-minimal` -> `vim-tiny`, `bind-utils` -> `dnsutils`, `perf` -> `linux-tools-generic`,
    - 新增软件包 `acl`，确保 Ansible 权限设置正常工作
- `infra_packages`：所有含 `_` 的包要替换为 `-` 版本，此外 `postgresql-client-16` 用于替换 `postgresql16`
- `pg_packages`：Ubuntu 下惯用 `-` 替代 `_`，不需要手工安装 `patroni-etcd` 包。
- `pg_extensions`：扩展名称与 EL 系不太一样，Ubuntu 下缺少 `passwordcheck_cracklib` 扩展。
- `pg_dbsu_uid`： Ubuntu 下 Deb 包不显式指定 uid，需要手动指定，Pigsty 默认分配为 `543`

**API 变更**

默认值变化：

- `repo_modules` 现在的默认值为 `infra,node,pgsql,redis,minio`，启用所有上游源
- `repo_upstream` 发生变化，现在添加了 Pigsty Infra/MinIO/Redis/PGSQL 模块化软件源
- `repo_packages` 发生变化，移除未使用的 `karma,mtail,dellhw_exporter`，移除了 PG14 主要扩展，新增了 PG16 主要扩展，添加了 virtualenv 包。
- `node_default_packages` 发生变化，默认安装 `python3-pip` 组件。
- `pg_libs`: `timescaledb` 从 shared_preload_libraries 中移除，现在默认不自动启用。
- `pg_extensions` 发生变化，不再默认安装 Citus 扩展，默认安装 `passwordcheck_cracklib` 扩展，EL8,9 PostGIS 默认版本升级至 3.4

  ```yaml
  - pg_repack_${pg_version}* wal2json_${pg_version}* passwordcheck_cracklib_${pg_version}*
  - postgis34_${pg_version}* timescaledb-2-postgresql-${pg_version}* pgvector_${pg_version}*
  ```

- Patroni 所有模板默认移除 `wal_keep_size` 参数，避免触发 Patroni 3.1.1 的错误，其功能由 `min_wal_size` 覆盖。

```text
87e0be2edc35b18709d7722976e305b0  pigsty-pkg-v2.5.0.el7.x86_64.tgz
e71304d6f53ea6c0f8e2231f238e8204  pigsty-pkg-v2.5.0.el8.x86_64.tgz
39728496c134e4352436d69b02226ee8  pigsty-pkg-v2.5.0.el9.x86_64.tgz
e3f548a6c7961af6107ffeee3eabc9a7  pigsty-pkg-v2.5.0.debian11.x86_64.tgz
1e469cc86a19702e48d7c1a37e2f14f9  pigsty-pkg-v2.5.0.debian12.x86_64.tgz
cc3af3b7c12f98969d3c6962f7c4bd8f  pigsty-pkg-v2.5.0.ubuntu20.x86_64.tgz
c5b2b1a4867eee624e57aed58ac65a80  pigsty-pkg-v2.5.0.ubuntu22.x86_64.tgz
```


----------------

## v2.4.1

- [Supabase](https://supabase.com/) 支持：开源的 Firebase 替代，现可使用 Pigsty 本地托管的 PostgreSQL 实例作为数据存储。
- [PostgresML](https://postgresml.org/) 支持：使用 SQL 完成经典机器学习算法，训练、微调、调用大语言模型（hugging face）。
- [FerretDB](https://github.com/FerretDB/FerretDB) v1.10 支持，在 PostgreSQL 上提供 MongoDB API 与协议兼容能力。
- GraphQL 扩展: [`pg_graphql`](https://github.com/supabase/pg_graphql)：从现有模式中反射出 GraphQL 模式，提供库内 GraphQL 查询能力。
- JWT 支持扩展：[`pgjwt`](https://github.com/michelp/pgjwt) 允许您使用 SQL 验证签发 JWT (JSON Web Tokens)。
- 密钥存储扩展: [`vault`](https://github.com/supabase/vault) 可以在提供一个安全存储加密密钥的保险柜。
- 数据恢复扩展：[`pg_filedump`](https://github.com/df7cb/pg_filedump)：可用于快速从 PostgreSQL 二进制文件中恢复数据
- 图数据库扩展：Apache [`age`](https://age.apache.org/)，为 PostgreSQL 添加 OpenCypher 查询支持，类似 Neo4J
- 中文分词扩展：[`zhparser`](https://github.com/amutu/zhparser)，为中文全文检索提供分词能力，类似 ElasticSearch。
- 高效位图扩展：[`pg_roaringbitmap`](https://github.com/ChenHuajun/pg_roaringbitmap)，在 PostgreSQL 中提供 roaring bitmap 的支持，高效计数聚合统计。
- 向量嵌入替代：[`pg_embedding`](https://github.com/neondatabase/pg_embedding)，提供了不同于 pgvector 的另一种 HNSW 替代实现。
- 可信语言扩展：[`pg_tle`](https://github.com/aws/pg_tle)，由 AWS 出品的，允许您打包分发管理由可信存储过程语言编写的函数。
- HTTP 客户端扩展：[`pgsql-http`](https://github.com/pramsey/pgsql-http)：使用 SQL 接口，curl API，发起 HTTP 请求，与各类系统交互。
- 异步 HTTP 扩展： [`pg_net`](https://github.com/supabase/pg_net) 允许您使用 SQL 发起非阻塞的 HTTP/HTTPS 请求。
- 列式存储引擎：[`hydra`](https://www.hydra.so/) 针对分析场景打造的向量化列存储引擎，原地替代 Citus 列存插件。
- 其他 PGDG 扩展：新收录8个由 PGDG 维护的扩展插件，Pigsty 支持的插件总数达到 150+。
- PostgreSQL 16 内核支持，监控云端 RDS / PolarDB for PostgreSQL。

**亮点特性**

- [Supabase](https://supabase.com/) 支持：开源的 Firebase 替代，现可使用 Pigsty 托管的 PostgreSQL 实例存储数据。
- [PostgresML](https://postgresml.org/) 支持：在 PostgreSQL 运行各类模型（hugging face），向量操作，经典机器学习算法。
- GraphQL 支持扩展: [`pg_graphql`](https://github.com/supabase/pg_graphql)：从现有模式中反射出 GraphQL 模式，提供库内 GraphQL 查询能力。
- 异步 HTTP 客户端扩展： [`pg_net`](https://github.com/supabase/pg_net) 允许您使用 SQL 发起非阻塞的 HTTP/HTTPS 请求
- JWT 支持扩展：[`pgjwt`](https://github.com/michelp/pgjwt) 允许您使用 SQL 验证签发 JWT (JSON Web Tokens)
- 密钥存储扩展: [`vault`](https://github.com/supabase/vault) 可以在保险柜里存储加密密钥
- 将 [FerretDB](https://github.com/FerretDB/FerretDB) 版本升级至 v1.10
- 新增组件：[`pg_filedump`](https://github.com/df7cb/pg_filedump)：可用于快速从 PostgreSQL 二进制文件中恢复数据
- 减少 EL9 离线软件包的大小，移除非必须依赖项 `proj-data*`
- 修复了 Patroni 3.1.1 的错误

```text
efabe7632d8994f3fb58f9838b8f9d7d  pigsty-pkg-v2.5.0.el7.x86_64.tgz # 1.1G
ea78957e8c8434b120d1c8c43d769b56  pigsty-pkg-v2.5.0.el8.x86_64.tgz # 1.4G
4ef280a7d28872814e34521978b851bb  pigsty-pkg-v2.5.0.el9.x86_64.tgz # 1.3G
```


----------------

## v2.4.0

使用 `bash -c "$(curl -fsSL https://get.pigsty.cc/latest)"` 快速上手。

**最新特性**

- PostgreSQL 16 正式发布，Pigsty 提供支持。
- 可以监控云数据库，RDS for PostgreSQL，以及 PolarDB，提供全新的 PGRDS 监控面板
- 正式提供商业支持与咨询服务。并发布首个 LTS 版本，为订阅客户提供最长5年的支持。
- 新扩展插件：Apache AGE, openCypher graph query engine on PostgreSQL
- 新扩展插件：zhparser, full text search for Chinese language
- 新扩展插件：pg_roaringbitmap, roaring bitmap for PostgreSQL
- 新扩展插件：pg_embedding, hnsw alternative to pgvector
- 新扩展插件：pg_tle, admin / manage stored procedure extensions
- 新扩展插件：pgsql-http, issue http request with SQL interface
- 新增插件： pg_auth_mon pg_checksums pg_failover_slots pg_readonly postgresql-unit pg_store_plans pg_uuidv7 set_user
- Redis 改进：支持 Redis 哨兵监控，配置主从集群的自动高可用。

**API 变化**

- 新增参数，`REDIS`.`redis_sentinel_monitor`，用于指定 Sentinel 集群监控的主库列表

**问题修复**

- 修复 Grafana 10.1 注册数据源时缺少 `uid` 的问题

```text
MD5 (pigsty-pkg-v2.4.0.el7.x86_64.tgz) = 257443e3c171439914cbfad8e9f72b17
MD5 (pigsty-pkg-v2.4.0.el8.x86_64.tgz) = 41ad8007ffbfe7d5e8ba5c4b51ff2adc
MD5 (pigsty-pkg-v2.4.0.el9.x86_64.tgz) = 9a950aed77a6df90b0265a6fa6029250
```


----------------

## v2.3.1

使用 `bash -c "$(curl -fsSL https://get.pigsty.cc/latest)"` 快速开始。

**最新特性**

- `pgvector` 更新至 0.5，添加 hnsw 算法支持。
- 支持 PostgreSQL 16 RC1 (el8/el9)
- 默认包中添加了 SealOS 用于快速部署 Kubernetes 集群。

**问题修复**

- 修复了 `infra`.`repo`.`repo_pkg` 任务：当 `repo_packages` 中包名包含 `*` 时，下载可能会受到 `/www/pigsty` 现有内容的影响。
- 将 `vip_dns_suffix` 的默认值由 `.vip` 调整为空字符串，即集群本身的名称将默认作为节点集群的 L2 VIP
- `modprobe watchdog` and `chown watchdog` if `patroni_watchdog_mode` is `required`
- 当 `pg_dbsu_sudo` = `limit` and `patroni_watchdog_mode` = `required` 时，授予数据库 dbsu 以下命令的 sudo 执行权限
    - `/usr/bin/sudo /sbin/modprobe softdog`：在启动 Patroni 服务时确保 softdog 内核模块启用
    - `/usr/bin/sudo /bin/chown {{ pg_dbsu }} /dev/watchdog`：在启动 Patroni 服务时，确保 watchdog 属主正确

**文档更新**

- 向英文文档中添加了更新内容。
- 添加了简体中文版本的内置文档，修复了 pigsty.cc 文档站的中文文档。

**软件更新**

- PostgreSQL 16 RC1 for EL8/EL9
- PGVector 0.5.0，支持 hnsw 索引
- TimescaleDB 2.11.2
- grafana 10.1.0
- loki & promtail 2.8.4
- redis-stack 7.2 on el7/8
- mcli-20230829225506 / minio-20230829230735
- ferretdb 1.9
- sealos 4.3.3
- pgbadger 1.12.2

```text
ce69791eb622fa87c543096cdf11f970  pigsty-pkg-v2.3.1.el7.x86_64.tgz
495aba9d6d18ce1ebed6271e6c96b63a  pigsty-pkg-v2.3.1.el8.x86_64.tgz
38b45582cbc337ff363144980d0d7b64  pigsty-pkg-v2.3.1.el9.x86_64.tgz
```


----------------

## v2.3.0

相关文章：《[Pigsty v2.3 发布：应用生态丰富](https://mp.weixin.qq.com/s/p5sP42xsAxKPhWb_T7DqSA)》

发布注记：https://github.com/pgsty/pigsty/releases/tag/v2.3.0

使用 `bash -c "$(curl -fsSL https://get.pigsty.cc/latest)"` 快速开始。

**亮点特性**

* INFRA: 添加了对 NODE/PGSQL VIP 的监控支持
* PGSQL: 通过小版本升级修复了 PostgreSQL [CVE-2023-39417](https://www.postgresql.org/about/news/postgresql-154-149-1312-1216-1121-and-postgresql-16-beta-3-released-2689/)： 15.4, 14.9, 13.12, 12.16，以及 Patroni v3.1.0
* NODE:  允许用户使用 `keepalived` 为一个节点集群绑定 L2 VIP
* REPO: Pigsty 专用 yum 源优化精简，全站默认使用 HTTPS： [`get.pigsty.cc`](https://get.pigsty.cc) 与 [`demo.pigsty.cc`](https://demo.pigsty.cc)
* APP:  升级 `app/bytebase` 版本至 v2.6.0， `app/ferretdb` 版本至 v1.8；添加新的应用模板：[nocodb](https://nocodb.com/)，开源的 Airtable。
* REDIS: 升级版本至 v7.2，并重制了 Redis 监控面板。
* MONGO: 添加基于 [FerretDB](https://www.ferretdb.io/) 1.8 实现的基本支持。
* MYSQL: 添加了 Prometheus / Grafana / CA 中的代码存根，便于后续纳管。

**API 变化**

新增一个新的参数组 `NODE`.`NODE_VIP`：包含 8 个新参数

- `NODE`.`VIP`.`vip_enabled`：在此节点集群上启用 vip 吗？
- `NODE`.`VIP`.`vip_address`：ipv4 格式的节点 vip 地址，如果启用了 vip，则必需
- `NODE`.`VIP`.`vip_vrid`：必需，整数，1-255 在相同 VLAN 中应该是唯一的
- `NODE`.`VIP`.`vip_role`：master/backup，默认为备份，用作初始角色
- `NODE`.`VIP`.`vip_preempt`：可选，true/false，默认为 false，启用 vip 抢占
- `NODE`.`VIP`.`vip_interface`：节点 vip 网络接口监听，eth0 默认
- `NODE`.`VIP`.`vip_dns_suffix`：节点 vip dns 名称后缀，默认为空字符串
- `NODE`.`VIP`.`vip_exporter_port`：keepalived 导出器监听端口，默认为 9650

```text
MD5 (pigsty-pkg-v2.3.0.el7.x86_64.tgz) = 81db95f1c591008725175d280ad23615
MD5 (pigsty-pkg-v2.3.0.el8.x86_64.tgz) = 6f4d169b36f6ec4aa33bfd5901c9abbe
MD5 (pigsty-pkg-v2.3.0.el9.x86_64.tgz) = 4bc9ae920e7de6dd8988ca7ee681459d
```



----------------

## v2.2.0

相关文章：《[Pigsty v2.2 发布 —— 监控系统大升级](https://mp.weixin.qq.com/s/NfQEL6fM8FA-ErijucXJ4g)》

发布注记：https://github.com/pgsty/pigsty/releases/tag/v2.2.0

快速开始： `bash -c "$(curl -fsSL https://get.pigsty.cc/latest)"`

**亮点特性**

* 监控面板重做: https://demo.pigsty.cc
* Vagrant 沙箱重做：支持 libvirt 与新的配置模板
* Pigsty EL Yum 仓库：统一收纳零碎 RPM，简化安装构建流程。
* 操作系统兼容性：新增信创操作系统 UOS-v20-1050e 支持
* 新的配置模板：42 节点的生产仿真配置
* 统一使用官方 PGDG citus 软件包（el7）

**软件升级**

* PostgreSQL 16 beta2
* Citus 12 / PostGIS 3.3.3 / TimescaleDB 2.11.1 / PGVector 0.44
* patroni 3.0.4 / pgbackrest 2.47 / pgbouncer 1.20
* grafana 10.0.3 / loki/promtail/logcli 2.8.3
* etcd 3.5.9 / haproxy v2.8.1 / redis v7.0.12
* minio 20230711212934 / mcli 20230711233044


**Bug 修复**

* 修复了 Docker 组权限的问题 [29434bd](https://github.com/pgsty/pigsty/commit/29434bdd39548d95d80a236de9099874ed564f9b)
* 将 `infra` 操作系统用户组作为额外的组，而不是首要用户组。
* 修复了 Redis Sentinel Systemd 服务的自动启用状态 [5c96feb](https://github.com/pgsty/pigsty/commit/5c96feb598ad6e44daa7a595e34c87e67952777b)
* 放宽了 `bootstrap` & `configure` 的检查，特别是当 `/etc/redhat-release` 不存在的时候。
* 升级到 Grafana 10，修复了 Grafana 9.x [CVE-2023-1410](https://grafana.com/blog/2023/03/22/grafana-security-release-new-versions-with-security-fixes-for-cve-2023-1410/)
* 在 CMDB `pglog` 模式中添加了 PG 14 - 16 的 command tags 与 错误代码。


**API 变化**

新增1个变量

- `INFRA`.`NGINX`.`nginx_exporter_enabled`：现在用户可以通过设置这个参数来禁用 nginx_exporter。

默认值变化：

- `repo_modules`: `node,pgsql,infra`：redis 现在由 pigsty-el 仓库提供，不再需要 `redis` 模块。
- `repo_upstream`:
    - 新增 `pigsty-el`：与具体 EL 版本无关的 RPM: 例如 grafana, minio, pg_exporter, 等等……
    - 新增 `pigsty-misc`：与具体 EL 版本有关的 RPM: 例如 redis, prometheus 全家桶，等等……
    - 移除 `citus`：现在 PGDG 中有完整的 EL7 - EL9 citus 12 支持
    - 移除 `remi`：redis 现在由 pigsty-el 仓库提供，不再需要 `redis` 模块。
- `repo_packages`:
    - ansible python3 python3-pip python3-requests python3-jmespath python3.11-jmespath dnf-utils modulemd-tools # el7: python36-requests python36-idna yum-utils
    - grafana loki logcli promtail prometheus2 alertmanager karma pushgateway node_exporter blackbox_exporter nginx_exporter redis_exporter
    - redis etcd minio mcli haproxy vip-manager pg_exporter nginx createrepo_c sshpass chrony dnsmasq docker-ce docker-compose-plugin flamegraph
    - lz4 unzip bzip2 zlib yum pv jq git ncdu make patch bash lsof wget uuid tuned perf nvme-cli numactl grubby sysstat iotop htop rsync tcpdump
    - netcat socat ftp lrzsz net-tools ipvsadm bind-utils telnet audit ca-certificates openssl openssh-clients readline vim-minimal
    - postgresql13* wal2json_13* pg_repack_13* passwordcheck_cracklib_13* postgresql12* wal2json_12* pg_repack_12* passwordcheck_cracklib_12* timescaledb-tools
    - postgresql15 postgresql15* citus_15* pglogical_15* wal2json_15* pg_repack_15* pgvector_15* timescaledb-2-postgresql-15* postgis33_15* passwordcheck_cracklib_15* pg_cron_15*
    - postgresql14 postgresql14* citus_14* pglogical_14* wal2json_14* pg_repack_14* pgvector_14* timescaledb-2-postgresql-14* postgis33_14* passwordcheck_cracklib_14* pg_cron_14*
    - postgresql16* wal2json_16* pgvector_16* pg_squeeze_16* postgis34_16* passwordcheck_cracklib_16* pg_cron_16*
    - patroni patroni-etcd pgbouncer pgbadger pgbackrest pgloader pg_activity pg_partman_15 pg_permissions_15 pgaudit17_15 pgexportdoc_15 pgimportdoc_15 pg_statement_rollback_15*
    - orafce_15* mysqlcompat_15 mongo_fdw_15* tds_fdw_15* mysql_fdw_15 hdfs_fdw_15 sqlite_fdw_15 pgbouncer_fdw_15 multicorn2_15* powa_15* pg_stat_kcache_15* pg_stat_monitor_15* pg_qualstats_15 pg_track_settings_15 pg_wait_sampling_15 system_stats_15
    - plprofiler_15* plproxy_15 plsh_15* pldebugger_15 plpgsql_check_15*  pgtt_15 pgq_15* pgsql_tweaks_15 count_distinct_15 hypopg_15 timestamp9_15* semver_15* prefix_15* rum_15 geoip_15 periods_15 ip4r_15 tdigest_15 hll_15 pgmp_15 extra_window_functions_15 topn_15
    - pg_background_15 e-maj_15 pg_catcheck_15 pg_prioritize_15 pgcopydb_15 pg_filedump_15 pgcryptokey_15 logerrors_15 pg_top_15 pg_comparator_15 pg_ivm_15* pgsodium_15* pgfincore_15* ddlx_15 credcheck_15 safeupdate_15 pg_squeeze_15* pg_fkpart_15 pg_jobmon_15
- `repo_url_packages`:
    - https://get.pigsty.cc/rpm/pev.html
    - https://get.pigsty.cc/rpm/chart.tgz
- `node_default_packages`:
    - lz4,unzip,bzip2,zlib,yum,pv,jq,git,ncdu,make,patch,bash,lsof,wget,uuid,tuned,nvme-cli,numactl,grubby,sysstat,iotop,htop,rsync,tcpdump
    - netcat,socat,ftp,lrzsz,net-tools,ipvsadm,bind-utils,telnet,audit,ca-certificates,openssl,readline,vim-minimal,node_exporter,etcd,haproxy,python3,python3-pip
- `infra_packages`
    - grafana,loki,logcli,promtail,prometheus2,alertmanager,karma,pushgateway
    - node_exporter,blackbox_exporter,nginx_exporter,redis_exporter,pg_exporter
    - nginx,dnsmasq,ansible,postgresql15,redis,mcli,python3-requests
- `PGSERVICE` in `.pigsty` 被移除了，取而代之的是 `PGDATABASE=postgres`，这用户只需 IP 地址就可以从管理节点访问特定实例。

目录结构变化：

- `bin/dns` and `bin/ssh` 现在被移动到 `vagrant/` 目录中。

```bash
MD5 (pigsty-pkg-v2.2.0.el7.x86_64.tgz) = 5fb6a449a234e36c0d895a35c76add3c
MD5 (pigsty-pkg-v2.2.0.el8.x86_64.tgz) = c7211730998d3b32671234e91f529fd0
MD5 (pigsty-pkg-v2.2.0.el9.x86_64.tgz) = 385432fe86ee0f8cbccbbc9454472fdd
```



----------------

## v2.1.0

相关文章：[Pigsty v2.1 发布：向量扩展 / PG12-16 支持](https://mp.weixin.qq.com/s/Wu9kWEFSI3oGUr8t3hrz_w)

发布注记：https://github.com/pgsty/pigsty/releases/tag/v2.1.0

**Highlight**

* PostgreSQL 16 beta 支持，以及 12 ~ 15 的支持。
* 为 PG 12 - 15 新增了 PGVector 扩展支持，用于存储 AI 嵌入。
* 为 Grafana 添加了额外6个默认的扩展面板/数据源插件。
* 添加 `bin/profile` 脚本用于执行远程 Profiling，生成火焰图。
* 添加 `bin/validate` 用于校验 `pigsty.yml` 配置文件合法性。
* 添加 `bin/repo-add` 用于快速向节点添加软件源定义。
* PostgreSQL 16 可观测性：添加了 `pg_stat_io` 支持与相关监控面板

**软件升级**

* PostgreSQL 15.3 , 14.8, 13.11, 12.15, 11.20, and 16 beta1
* pgBackRest 2.46 / pgbouncer 1.19
* Redis 7.0.11
* Grafana v9.5.3
* Loki / Promtail / Logcli 2.8.2
* Prometheus 2.44
* TimescaleDB 2.11.0
* minio-20230518000536 / mcli-20230518165900
* Bytebase v2.2.0


**改进增强**

* 当添加本地用户的公钥时，所有的 `id*.pub` 都会被添加到远程机器上（例如椭圆曲线算法生成的密钥文件）




----------------

## v2.0.2

https://github.com/pgsty/pigsty/releases/tag/v2.0.2

**亮点**

使用开箱即用的 [`pgvector`](https://github.com/pgvector/pgvector) 存储 AI Embedding、索引、检索向量。

* 新扩展 [`pgvector`](https://github.com/pgsty/pigsty/issues/267)
* [MinIO CVE-2023-28432](https://github.com/pgsty/pigsty/issues/265) 问题修复

**变更**

* 新扩展插件 [`pgvector`](https://github.com/pgsty/pigsty/issues/267) 用于存储 AI 嵌入，并执行向量相似度搜索。
* 修复 [MinIO CVE-2023-28432](https://github.com/pgsty/pigsty/issues/265)，使用 20230324 新提供的 policy API.
* 为 DNSMASQ systemd 服务添加动态重载命令
* 更新 PEV 版本至 v1.8
* 更新 grafana 版本至 v9.4.7
* 更新 MinIO 与 MCLI 版本至 20230324
* 更新 bytebase 版本至 v1.15.0
* 更新监控面板并修复死链接
* 更新了阿里云 Terraform 模板，默认使用 RockyLinux 9
* 使用 Grafana v9.4 的 Provisioning API
* 为众多管理任务添加了 asciinema 视频
* 修复了 EL8 PostgreSQL 的破损依赖：移除 anonymizer_15 faker_15 pgloader

```bash
MD5 (pigsty-pkg-v2.0.2.el7.x86_64.tgz) = d46440a115d741386d29d6de646acfe2
MD5 (pigsty-pkg-v2.0.2.el8.x86_64.tgz) = 5fa268b5545ac96b40c444210157e1e1
MD5 (pigsty-pkg-v2.0.2.el9.x86_64.tgz) = c8b113d57c769ee86a22579fc98e8345
```



----------------

## v2.0.1

https://github.com/pgsty/pigsty/releases/tag/v2.0.1

安全性改进，与对 [v2.0.0](https://github.com/pgsty/pigsty/releases/tag/v2.0.0) 的 BUG 修复。

**改进**

- 更换猪头 logo 以符合 PostgreSQL 商标政策。
- 将 grafana 版本升级至 v9.4，界面更佳且修复了 bug。
- 将 patroni 版本升级至 v3.0.1，其中包含了一些 bug 修复。
- 修改：将 grafana systemd 服务文件回滚到 rpm 默认的版本。
- 使用缓慢的 `copy` 代替 `rsync` 来复制 grafana 仪表板，更加可靠。
- 增强：bootstrap 执行后会添加回默认 repo 文件。
- 添加 asciinema 视频，用于各种管理任务。
- 安全增强模式：限制监控用户权限。
- 新的配置模板：`dual.yml`，用于双节点部署。
- 在 `crit.yml` 模板中启用 `log_connections` 和 `log_disconnections`。
- 在 `crit.yml` 模板中的 `pg_libs` 中启用 `$lib/passwordcheck`。
- 明确授予 `pg_monitor` 角色监视视图权限。
- 从 `dbuser_monitor` 中移除默认的 `dbrole_readonly` 以限制监控用户的权限
- 现在 patroni 监听在 `{{ inventory_hostname }}` 而不是 `0.0.0.0`
- 现在你可以使用 `pg_listen` 控制 postgres/pgbouncer 监听的地址
- 现在你可以在 `pg_listen` 中使用 `${ip}`, `${lo}`, `${vip}` 占位符
- 将 Aliyun terraform 镜像从 centos 7.9 提升到 rocky Linux 9
- 将 bytebase 版本升级到 v1.14.0


**BUG 修复**

* 为 alertmanager 添加缺失的 advertise 地址。
* 解决使用 `bin/pgsql-user` 创建数据库用户时，`pg_mode` 变量缺失问题。
* 在 `redis.yml` 中为 Redis 集群加入任务添加 `-a password` 选项。
* 在 `infra-rm.yml`.`remove infra data` 任务中补充缺失的默认值。
* 修复 prometheus 监控对象定义文件的属主为 `prometheus` 用户。
* 使用 管理员用户 而不是 root 去删除 DCS 中的元数据。
* 修复了由 grafana 9.4 bug 导致的问题：Meta 数据源缺失。


**注意事项**

EL8 pgdg 上游官方源处于依赖破损状态，请小心使用。涉及到的软件包: `postgis33_15, pgloader, postgresql_anonymizer_15*, postgresql_faker_15`

**如何升级？**

```bash
cd ~/pigsty; tar -zcf /tmp/files.tgz files; rm -rf ~/pigsty    # backup files dir and remove
cd ~; bash -c "$(curl -fsSL https://get.pigsty.cc/latest)"      # get latest pigsty source
cd ~/pigsty; rm -rf files; tar -xf /tmp/files.tgz -C ~/pigsty  # restore files dir
```

**Checksums**

```bash
MD5 (pigsty-pkg-v2.0.1.el7.x86_64.tgz) = 5cfbe98fd9706b9e0f15c1065971b3f6
MD5 (pigsty-pkg-v2.0.1.el8.x86_64.tgz) = c34aa460925ae7548866bf51b8b8759c
MD5 (pigsty-pkg-v2.0.1.el9.x86_64.tgz) = 055057cebd93c473a67fb63bcde22d33
```

特别感谢 [@cocoonkid](https://github.com/cocoonkid) 提供的反馈。



----------------

## v2.0.0

相关文章：

- [更好的开源RDS替代：Pigsty](https://mp.weixin.qq.com/s/-E_-HZ7LvOze5lmzy3QbQA)
- [炮打 RDS，Pigsty v2.0 发布](https://mp.weixin.qq.com/s/WsR-c64OJfkMql7zX7XmDA)
- [Pigsty v2 正式发布：更好的RDS PG开源替代](https://mp.weixin.qq.com/s/9lceZdyUZU9AzsqlAcpjTA)
- [Pigsty 2.0 展望](https://mp.weixin.qq.com/s/g-ZPWqBwjzaxZKxyjVmFig)

Pigsty [v2.0.0](https://github.com/pgsty/pigsty/releases/tag/v2.0.0) 正式发布！

从 v2.0.0 开始，PIGSTY 现在是 "PostgreSQL In Great STYle"的首字母缩写，即"全盛状态的 PostgreSQL"。

```bash
curl -fsSL https://get.pigsty.cc/latest | bash
```

> [!DETAILS]- Download directly from GitHub Release
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/pgsty/pigsty/master/bin/get)"
>
> # or download tarball directly with curl (EL9)
> curl -L https://github.com/pgsty/pigsty/releases/download/v2.0.0/pigsty-v2.0.0.tgz -o ~/pigsty.tgz
> curl -L https://github.com/pgsty/pigsty/releases/download/v2.0.0/pigsty-pkg-v2.0.0.el9.x86_64.tgz  -o /tmp/pkg.tgz
> # EL7: https://github.com/pgsty/pigsty/releases/download/v2.0.0/pigsty-pkg-v2.0.0.el7.x86_64.tgz
> # EL8: https://github.com/pgsty/pigsty/releases/download/v2.0.0/pigsty-pkg-v2.0.0.el8.x86_64.tgz
> ```


**亮点**

* 完美整合 PostgreSQL 15, PostGIS 3.3, Citus 11.2, TimescaleDB 2.10，分布式地理时序超融合数据库。
* OS 兼容性大幅增强：支持 EL7，8，9，以及 RHEL, CentOS, Rocky, OracleLinux, AlmaLinux 等兼容发行版。
* 安全性改进：自签名 CA，全局网络流量 SSL 加密，密码 scram-sha-256 认证，备份采用 AES 加密，重制的 HBA 规则系统。
* Patroni 升级至3.0，提供原生的高可用 Citus 分布式集群支持，默认启用 FailSafe 模式，无惧 DCS 故障致全局主库瘫痪。
* 提供基于 pgBackRest 的开箱即用的时间点恢复 PITR 支持，默认支持本地文件系统与专用 MinIO/S3 集群备份。
* 新模块 `ETCD`，可独立部署，简易扩缩容，自带监控高可用，彻底取代 Consul 作为高可用 PG 的 DCS。
* 新模块 `MINIO`，可独立部署，支持多盘多节点部署，用作 S3 本地替代，亦用于集中式 PostgreSQL 备份仓库。
* 大幅精简配置文件参数，无需默认值即可使用；模板自动根据机器规格调整主机与 PG 参数，HBA/服务的定义更简洁泛用。
* 受 Grafana 与 MinIO 影响，软件协议由 Apache License 2.0 变更为 AGPL 3.0


**兼容性**

* 支持 EL7, EL8, EL9 三个大版本，并提供三个版本对应的离线软件包，默认开发测试环境由 EL7 升级至 EL9。
* 支持更多 EL 兼容 Linux 发行版：RHEL, CentOS, RockyLinux, AlmaLinux, OracleLinux 等…
* 源码包与离线软件包的命名规则发生改变，现在版本号，操作系统版本号，架构都会体现在包名中。
* `PGSQL`：PostgreSQL 15.2, PostGIS 3.3, Citus 11.2, TimescaleDB 2.10 现可同时使用，协同工作。
* `PGSQL`：Patroni 升级至 3.0 版本，作为 PGSQL 的高可用组件。
    * 默认使用 ETCD 作为 DCS，取代 Consul，减少一个 Consul Agent 失效点。
    * 因为 vip-manager 升级至 2.1 并使用 ETCDv3 API，彻底弃用 ETCDv2 API，Patroni 同理
    * 提供原生的高可用 Citus 分布式集群支持。使用完全开源所有功能的 Citus 11.2。
    * 默认启用 FailSafe 模式，无惧 DCS 故障致全局主库瘫痪。
* `PGSQL`：引入 pgBackrest v2.44 提供开箱即用的 PostgreSQL 时间点恢复 PITR 功能
    * 默认使用主库上的备份目录创建备份仓库，滚动保留两天的恢复窗口。
    * 默认备选备份仓库为专用 MinIO/S3 集群，滚动保留两周的恢复窗口，本地使用需要启用 MinIO 模块。
* `ETCD` 现在作为一个独立部署的模块，带有完整的扩容/缩容方案与监控。
* `MINIO` 现在成为一个独立部署的模块，支持多盘多节点部署，用作 S3 本地替代，亦可用作集中式备份仓库。
* `NODE` 模块现在包含 `haproxy`, `docker`, `node_exporter`, `promtail` 功能组件
    * `chronyd` 现在取代 `ntpd` 成为所有节点默认的 NTP 服务。
    * HAPROXY 现从属于 `NODE` 的一部分，而不再是 `PGSQL` 专属，可以 NodePort 的方式对外暴露服务。
    * 现在 `PGSQL` 模块可以使用专用的集中式 HAPROXY 集群统一对外提供服务。
* `INFRA` 模块现在包含 `dnsmasq`, `nginx`, `prometheus`, `grafana`, `loki` 等组件
    * Infra 模块中的 DNSMASQ 服务器默认启用，并添加为所有节点的默认 DNS 服务器之一。
    * 添加了 `blackbox_exporter` 用于主机 PING 探测，`pushgateway` 用于批处理任务指标。
    * `loki` 与 `promtail` 现在使用 Grafana 默认的软件包，使用官方的 Grafana Echarts 面板插件
    * 提供针对 PostgreSQL 15 的新增可观测性位点的监控支持，添加 Patroni 监控
* 软件版本升级
    * PostgreSQL 15.2 / PostGIS 3.3 / TimescaleDB 2.10 / Citus 11.2
    * Patroni 3.0 / Pgbouncer 1.18 / pgBackRest 2.44 / vip-manager 2.1
    * HAProxy 2.7 / Etcd 3.5 / MinIO 20230131022419 / mcli 20230128202938
    * Prometheus 2.42 / Grafana 9.3 / Loki & Promtail 2.7 / Node Exporter 1.5

**安全性**

* 启用了一个完整的本地自签名 CA：`pigsty-ca`，用于签发内网组件所使用的证书。
* 创建用户/修改密码的操作将不再会在日志文件中留下痕迹。
* Nginx 默认启用 SSL 支持（如需 HTTPS，您需要在系统中信任 `pigsty-ca`，或使用 Chrome `thisisunsafe`）
* ETCD 全面启用 SSL 加密客户端与服务端对等通信
* PostgreSQL 添加并默认启用了 SSL 支持，管理链接默认都使用 SSL 访问。
* Pgbouncer 添加了 SSL 支持，出于性能考虑默认不启用。
* Patroni 添加了 SSL 支持，并默认限制了管理 API 只能从本机与管理节点使用密码认证方可访问。
* PostgreSQL 的默认密码认证方式由 `md5` 改为 `scram-sha-256`。
* Pgbouncer 添加了认证查询支持，可以动态管理连接池用户。
* pgBackRest 使用远端集中备份存储仓库时，默认使用 `AES-256-CBC` 加密备份数据。
* 提供高安全等级配置模板：强制使用全局 SSL，并要求使用管理员证书登陆。
* 所有默认 HBA 规则现在全部在配置文件中显式定义。

**可维护性**

* 现有的配置模板可根据机器规格（CPU/内存/存储）自动调整优化。
* 现在可以动态配置 Postgres/Pgbouncer/Patroni/pgBackRest 的日志目录：默认为：`/pg/log/<type>/`
* 原有的 IP 地址占位符 `10.10.10.10` 被替换为一个专用变量：`${admin_ip}`，可在多处引用，便于切换备用管理节点。
* 您可以指定 `region` 来使用不同地区的上游镜像源，以加快软件包的下载速度。
* 现在允许用户定义更细粒度的上游源地址，您可以根据不同的 EL 版本、架构，以及地区，使用不同的上游源。
* 提供了阿里云与 AWS 中国地区的 Terraform 模板，可用于一键拉起所需的 EC2 虚拟机。
* 提供了多种不同规格的 Vagrant 沙箱模板：`meta`, `full`, `el7/8/9`, `minio`, `build`, `citus`
* 添加了新的专用剧本：`pgsql-monitor.yml` 用于监控现有的 Postgres 实例或 RDS。
* 添加了新的专用剧本：`pgsql-migration.yml`，使用逻辑复制无缝迁移现有实例至 Pigsty 管理的集群。
* 添加了一系列专用 Shell 实用命令，封装常见运维操作，方便用户使用。
* 优化了所有 Ansible Role 的实现，使其更加简洁、易读、易维护，无需默认参数即可使用。
* 允许在业务数据库/用户的层次上定义额外的 Pgbouncer 参数。


**API 变更**

Pigsty v2.0 进行了大量变更，新增64个参数，移除13个参数，重命名17个参数。

**新增的参数**

- `INFRA`.`META`.`admin_ip`：主元节点 IP 地址
- `INFRA`.`META`.`region`：上游镜像区域：default|china|europe
- `INFRA`.`META`.`os_version`：企业版 Linux 发行版本：7,8,9
- `INFRA`.`CA`.`ca_cn`：CA 通用名称，默认为 pigsty-ca
- `INFRA`.`CA`.`cert_validity`：证书有效期，默认为 20 年
- `INFRA`.`REPO`.`repo_enabled`：在 infra 节点上构建本地 yum 仓库吗？
- `INFRA`.`REPO`.`repo_upstream`：上游 yum 仓库定义列表
- `INFRA`.`REPO`.`repo_home`：本地 yum 仓库的主目录，通常与 nginx_home '/www' 相同
- `INFRA`.`NGINX`.`nginx_ssl_port`：https 监听端口
- `INFRA`.`NGINX`.`nginx_ssl_enabled`：启用 nginx https 吗？
- `INFRA`.`PROMTETHEUS`.`alertmanager_endpoint`：altermanager 端点（ip|domain）：端口格式
- `NODE`.`NODE_TUNE`.`node_hugepage_ratio`：内存 hugepage 比率，默认禁用，值为 0
- `NODE`.`HAPROXY`.`haproxy_service`：要公开的 haproxy 服务列表
- `PGSQL`.`PG_ID`.`pg_mode`：pgsql 集群模式：pgsql,citus,gpsql
- `PGSQL`.`PG_BUSINESS`.`pg_dbsu_password`：dbsu 密码，默认为空字符串表示没有 dbsu 密码
- `PGSQL`.`PG_INSTALL`.`pg_log_dir`：postgres 日志目录，默认为 `/pg/data/log`
- `PGSQL`.`PG_BOOTSTRAP`.`pg_storage_type`：SSD|HDD，默认为 SSD
- `PGSQL`.`PG_BOOTSTRAP`.`patroni_log_dir`：patroni 日志目录，默认为 `/pg/log`
- `PGSQL`.`PG_BOOTSTRAP`.`patroni_ssl_enabled`：使用 SSL 保护 patroni RestAPI 通信？
- `PGSQL`.`PG_BOOTSTRAP`.`patroni_username`：patroni rest api 用户名
- `PGSQL`.`PG_BOOTSTRAP`.`patroni_password`：patroni rest api 密码（重要：请更改此密码）
- `PGSQL`.`PG_BOOTSTRAP`.`patroni_citus_db`：由 patroni 管理的 citus 数据库，默认为 postgres
- `PGSQL`.`PG_BOOTSTRAP`.`pg_max_conn`：postgres 最大连接数，`auto` 将使用推荐值
- `PGSQL`.`PG_BOOTSTRAP`.`pg_shmem_ratio`：postgres 共享内存比率，默认为 0.25，范围 0.1~0.4
- `PGSQL`.`PG_BOOTSTRAP`.`pg_rto`：恢复时间目标，故障转移的 ttl，默认为 30s
- `PGSQL`.`PG_BOOTSTRAP`.`pg_rpo`：恢复点目标，默认最多丢失 1MB 数据
- `PGSQL`.`PG_BOOTSTRAP`.`pg_pwd_enc`：密码加密算法：md5|scram-sha-256
- `PGSQL`.`PG_BOOTSTRAP`.`pgbouncer_log_dir`：pgbouncer 日志目录，默认为 `/var/log/pgbouncer`
- `PGSQL`.`PG_BOOTSTRAP`.`pgbouncer_auth_query`：如果启用，查询 pg_authid 表以检索 biz 用户，而不是填充用户列表
- `PGSQL`.`PG_BOOTSTRAP`.`pgbouncer_sslmode`：pgbouncer 客户端的 SSL：disable|allow|prefer|require|verify-ca|verify-full
- `PGSQL`.`PG_BOOTSTRAP`.`pg_service_provider`：专用的 haproxy 节点组名称，或者默认为本地节点的空字符串
- `PGSQL`.`PG_BOOTSTRAP`.`pg_default_service_dest`：如果 svc.dest='default'，则为默认服务目标
- `PGSQL`.`PG_BACKUP`.`pgbackrest_enabled`：启用 pgbackrest 吗？
- `PGSQL`.`PG_BACKUP`.`pgbackrest_clean`：初始化期间删除 pgbackrest 数据吗？
- `PGSQL`.`PG_BACKUP`.`pgbackrest_log_dir`：pgbackrest 日志目录，默认为 `/pg/log`
- `PGSQL`.`PG_BACKUP`.`pgbackrest_method`：pgbackrest 备份仓库方法，local 或 minio
- `PGSQL`.`PG_BACKUP`.`pgbackrest_repo`：pgbackrest 备份仓库配置
- `PGSQL`.`PG_DNS`.`pg_dns_suffix`：pgsql dns 后缀，默认为空字符串
- `PGSQL`.`PG_DNS`.`pg_dns_target`：auto, primary, vip, none 或 ad hoc ip
- `ETCD`.`etcd_seq`：etcd 实例标识符，必需
- `ETCD`.`etcd_cluster`：etcd 集群和组名称，默认为 etcd
- `ETCD`.`etcd_safeguard`：防止清除正在运行的 etcd 实例吗？
- `ETCD`.`etcd_clean`：在初始化期间清除现有的 etcd 吗？
- `ETCD`.`etcd_data`：etcd 数据目录，默认为 /data/etcd
- `ETCD`.`etcd_port`：etcd 客户端端口，默认为 2379
- `ETCD`.`etcd_peer_port`：etcd 对等端口，默认为 2380
- `ETCD`.`etcd_init`：etcd 初始集群状态，新建或已存在
- `ETCD`.`etcd_election_timeout`：etcd 选举超时，默认为 1000ms
- `ETCD`.`etcd_heartbeat_interval`：etcd 心跳间隔，默认为 100ms
- `MINIO`.`minio_seq`：minio 实例标识符，必须参数
- `MINIO`.`minio_cluster`：minio 集群名称，默认为 minio
- `MINIO`.`minio_clean`：初始化时清理 minio 吗？默认为 false
- `MINIO`.`minio_user`：minio 操作系统用户，默认为 `minio`
- `MINIO`.`minio_node`：minio 节点名模式
- `MINIO`.`minio_data`：minio 数据目录，使用 {x...y} 来指定多个驱动器
- `MINIO`.`minio_domain`：minio 外部域名，默认为 `sss.pigsty`
- `MINIO`.`minio_port`：minio 服务端口，默认为 9000
- `MINIO`.`minio_admin_port`：minio 控制台端口，默认为 9001
- `MINIO`.`minio_access_key`：根访问密钥，默认为 `minioadmin`
- `MINIO`.`minio_secret_key`：根秘密密钥，默认为 `minioadmin`
- `MINIO`.`minio_extra_vars`：minio 服务器的额外环境变量
- `MINIO`.`minio_alias`：本地 minio 部署的别名
- `MINIO`.`minio_buckets`：待创建的 minio 存储桶列表
- `MINIO`.`minio_users`：待创建的 minio 用户列表

**移除的参数**

- `INFRA`.`CA`.`ca_homedir`：CA 主目录，现在固定为 `/etc/pki/`
- `INFRA`.`CA`.`ca_cert`：CA 证书文件名，现在固定为 `ca.key`
- `INFRA`.`CA`.`ca_key`：CA 密钥文件名，现在固定为 `ca.key`
- `INFRA`.`REPO`.`repo_upstreams`：已被 `repo_upstream` 替代
- `PGSQL`.`PG_INSTALL`.`pgdg_repo`：现在由节点 playbooks 负责
- `PGSQL`.`PG_INSTALL`.`pg_add_repo`：现在由节点 playbooks 负责
- `PGSQL`.`PG_IDENTITY`.`pg_backup`：未使用且与部分名称冲突
- `PGSQL`.`PG_IDENTITY`.`pg_preflight_skip`：不再使用，由 `pg_id` 替代
- `DCS`.`dcs_name`：由于使用 etcd 而被移除
- `DCS`.`dcs_servers`：被 ad hoc 组 `etcd` 替代
- `DCS`.`dcs_registry`：由于使用 etcd 而被移除
- `DCS`.`dcs_safeguard`：被 `etcd_safeguard` 替代
- `DCS`.`dcs_clean`：被 `etcd_clean` 替代

**重命名的参数**

- `nginx_upstream`            -> `infra_portal`
- `repo_address`              -> `repo_endpoint`
- `pg_hostname`               -> `node_id_from_pg`
- `pg_sindex`                 -> `pg_group`
- `pg_services`               -> `pg_default_services`
- `pg_services_extra`         -> `pg_services`
- `pg_hba_rules_extra`        -> `pg_hba_rules`
- `pg_hba_rules`              -> `pg_default_hba_rules`
- `pgbouncer_hba_rules_extra` -> `pgb_hba_rules`
- `pgbouncer_hba_rules`       -> `pgb_default_hba_rules`
- `vip_mode`                  -> `pg_vip_enabled`
- `vip_address`               -> `pg_vip_address`
- `vip_interface`             -> `pg_vip_interface`
- `node_packages_default`     -> `node_default_packages`
- `node_packages_meta`        -> `infra_packages`
- `node_packages_meta_pip`    -> `infra_packages_pip`
- `node_data_dir`             -> `node_data`

**Checksums**

```text
MD5 (pigsty-pkg-v2.0.0-rc1.el7.x86_64.tgz) = af4b5db9dc38c860de609956a8f1f0d3
MD5 (pigsty-pkg-v2.0.0-rc1.el8.x86_64.tgz) = 5b7152e142df3e3cbc06de30bd70e433
MD5 (pigsty-pkg-v2.0.0-rc1.el9.x86_64.tgz) = 1362e2a5680fc1a3a014cc4f304100bd
```

特别感谢意大利用户 @alemacci 在 SSL 加密，备份，多操作系统发行版适配与自适应参数模版上的贡献！




----------------

## v1.5.1

**亮点**

重要：修复了 PG14.0-14.3 中 `CREATE INDEX|REINDEX CONCURRENTLY` 可能导致索引数据损坏的问题。

Pigsty v1.5.1 升级默认 PostgreSQL 版本至 14.4 强烈建议尽快更新。

**软件升级**

* postgres 升级至 to 14.4
* haproxy 升级至 to 2.6.0
* grafana 升级至 to 9.0.0
* prometheus 升级至 2.36.0
* patroni 升级至 2.1.4

**问题修复**

* 修复了 `pgsql-migration.yml` 中的 TYPO
* 移除了 HAProxy 配置文件中的 PID 配置项
* 移除了默认软件包中的 i686 软件包
* 默认启用所有 Systemd Redis Service
* 默认启用所有 Systemd Patroni Service

**API 变更**

* `grafana_database` 与 `grafana_pgurl` 被标记为过时 API，将从后续版本移除

**New Apps**

* wiki.js : 使用 Postgres 搭建本地维基百科
* FerretDB： 使用 Postgres 提供 MongoDB API



----------------

## v1.5.0

**亮点概述**

* 完善的 Docker 支持：在管理节点上默认启用并提供诸多开箱即用的软件模板：bytebase, pgadmin, pgweb, postgrest, minio 等。
* 基础设施自我监控：Nginx， ETCD， Consul， Prometheus， Grafana， Loki 自我监控
* CMDB 升级：兼容性改善，支持 Redis 集群/Greenplum 集群元数据，配置文件可视化。
* 服务发现改进：可以使用 Consul 自动发现所有待监控对象，并纳入 Prometheus 中。
* 更好的冷备份支持：默认定时备份任务，添加 `pg_probackup` 备份工具，一键创建延时从库。
* ETCD 现在可以用作 PostgreSQL/Patroni 的 DCS 服务，作为 Consul 的备选项。
* Redis 剧本/角色改善：现在允许对单个 Redis 实例，而非整个 Redis 节点进行初始化与移除。

**详细变更列表**

**监控面板**

* CMDB Overview：可视化 Pigsty CMDB Inventory。
* DCS Overview：查阅 Consul 与 ETCD 集群的监控指标。
* Nginx Overview：查阅 Pigsty Web 访问指标与访问日志。
* Grafana Overview：Grafana 自我监控
* Prometheus Overview：Prometheus 自我监控
* INFRA Dashboard 进行重制，反映基础设施整体状态

**监控架构**

* 现在允许使用 Consul 进行服务发现（当所有服务注册至 Consul 时）
* 现在所有的 Infra 组件会启用自我监控，并通过 `infra_register` 角色注册至 Prometheus 与 Consul 中。
* 指标收集器 pg_exporter 更新至 v0.5.0，添加新功能，`scale` 与 `default`，允许为指标指定一个倍乘因子，以及指定默认值。
*  `pg_bgwriter`, `pg_wal`, `pg_query`, `pg_db`, `pgbouncer_stat` 关于时间的指标，单位由默认的毫秒或微秒统一缩放至秒。
* `pg_table` 中的相关计数器指标，现在配置有默认值 `0`，替代原有的 `NaN`。
* `pg_class` 指标收集器默认移除，相关指标添加至 `pg_table` 与 `pg_index` 收集器中。
* `pg_table_size` 指标收集器现在默认启用，默认设置有300秒的缓存时间。

**部署方案**

* 新增可选软件包 `docker.tgz`，带有常用应用镜像：Pgadmin, Pgweb, Postgrest, ByteBase, Kong, Minio 等。
* 新增角色 ETCD，可以在 DCS Servers 指定的节点上自动部署 ETCD 服务，并自动纳入监控。
* 允许通过 `pg_dcs_type` 指定 PG 高可用使用的 DCS 服务，Consul（默认），ETCD（备选）
* 允许通过 `node_crontab` 参数，为节点配置定时任务，例如数据库备份、VACUUM，统计收集等。
* 新增了 `pg_checksum`  选项，启用时，数据库集群将启用数据校验和（此前只有 `crit` 模板默认启用）
* 新增了 `pg_delay` 选项，当实例为 Standby Cluster Leader 时，此参数可以用于配置一个 **延迟从库**
* 新增了软件包 `pg_probackup`，默认角色 `replicator` 现在默认赋予了备份相关函数所需的权限。
* Redis 部署现在拆分为两个部分：Redis 节点与 Redis 实例，通过 `redis_port` 参数可以精确控制一个具体实例。
* Loki 与 Promtail 现在使用 `frpm` 制作的 RPM 软件包进行安装。
* DCS3 配置模板现在使用一个3节点的 `pg-meta` 集群，与一个单节点的延迟从库。

**软件升级**

* 升级 PostgreSQL 至 14.3
* 升级 Redis 至 6.2.7
* 升级 PG Exporter 至 0.5.0
* 升级 Consul 至 1.12.0
* 升级 vip-manager 至 v1.0.2
* 升级 Grafana 至 v8.5.2
* 升级 Loki & Promtail 至 v2.5.0，使用 frpm 打包。

**问题修复**

* 修复了 Loki 与 Promtail 默认配置文件名的问题
* 修复了 Loki 与 Promtail 环境变量无法正确展开的问题
* 对英文文档进行了一次完整的翻译与修缮，文档依赖的 JS 资源现在直接从本地获取，无需互联网访问。

**API 变化**

**新参数**

- `node_data_dir`：主要的数据挂载路径，如果不存在会被创建。
- `node_crontab_overwrite`：覆盖 `/etc/crontab` 而非追加内容。
- `node_crontab`：要被追加或覆盖的 node crontab 内容。
- `nameserver_enabled`：在这个基础设施节节点上启用 nameserver 吗？
- `prometheus_enabled`：在这个基础设施节节点上启用 prometheus 吗？
- `grafana_enabled`：在这个基础设施节节点上启用 grafana 吗？
- `loki_enabled`：在这个基础设施节节点上启用 loki 吗？
- `docker_enable`：在这个基础设施节点上启用 docker 吗？
- `consul_enable`：启用 consul 服务器/代理吗？
- `etcd_enable`：启用 etcd 服务器/客户端吗？
- `pg_checksum`：启用 pg 集群数据校验和吗？
- `pg_delay`：备份集群主库复制重放时的应用延迟。

**参数重制**

现在 `*_clean` 是布尔类型的参数，用于在初始化期间清除现有实例。

`*_safeguard` 也是布尔类型的参数，用于在执行任何剧本时，避免清除正在运行的实例。

- `pg_exists_action` -> `pg_clean`
- `pg_disable_purge` -> `pg_safeguard`
- `dcs_exists_action` -> `dcs_clean`
- `dcs_disable_purge` -> `dcs_safeguard`

**参数重命名**

- `node_ntp_config` -> `node_ntp_enabled`
- `node_admin_setup` -> `node_admin_enabled`
- `node_admin_pks` -> `node_admin_pk_list`
- `node_dns_hosts` -> `node_etc_hosts_default`
- `node_dns_hosts_extra` -> `node_etc_hosts`
- `node_dns_server` -> `node_dns_method`
- `node_local_repo_url` -> `node_repo_local_urls`
- `node_packages` -> `node_packages_default`
- `node_extra_packages` -> `node_packages`
- `node_packages_meta` -> `node_packages_meta`
- `node_meta_pip_install` -> `node_packages_meta_pip`
- `node_sysctl_params` -> `node_tune_params`
- `app_list` -> `nginx_indexes`
- `grafana_plugin` -> `grafana_plugin_method`
- `grafana_cache` -> `grafana_plugin_cache`
- `grafana_plugins` -> `grafana_plugin_list`
- `grafana_git_plugin_git` -> `grafana_plugin_git`
- `haproxy_admin_auth_enabled` -> `haproxy_auth_enabled`
- `pg_shared_libraries` -> `pg_libs`
- `dcs_type` -> `pg_dcs_type`




----------------

## v1.4.1

日常错误修复 / Docker 支持 / 英文文档

现在，默认在元节点上启用 docker。您可以使用它启动海量的各类软件

现在提供英文文档。

- [将 docker 添加到默认包列表](https://github.com/pgsty/pigsty/commit/68f8c8da0576e043686137aca47bad01dd4e82c0)
- [将 docker-compose 添加到默认包列表](https://github.com/pgsty/pigsty/commit/765077744836d8600a8703dce8623182784d65a7)
- [默认禁用 nameserver & 默认启用 docker 角色](https://github.com/pgsty/pigsty/commit/9b8b7c5209d09049716318b624001de3b567452a)

**Bug 修复**

- [修复 promtail & loki 配置变量问题](https://github.com/pgsty/pigsty/commit/100f31842d473001f946200d9b8e2e3e89add35a)
- 修复 grafana 旧版警报。
- 默认禁用 nameserver
- 为 patroni 快捷方式重命名 pg-alias.sh
- [为所有仪表板禁用 exemplars 查询](https://github.com/pgsty/pigsty/commit/62d74f15f8c164e5971d9d1d1215869359267b53)
- [修复 loki 数据目录问题](https://github.com/pgsty/pigsty/commit/b277f488b7ed0fd0a7eeeb995e2efd75a048e0ef) https://github.com/pgsty/pigsty/issues/100
- [将 autovacuum_freeze_max_age 从 100000000 更改为 1000000000](https://github.com/pgsty/pigsty/commit/1690b490205af24d5f0394aba99007c0d9ebc49d)




----------------

## v1.4.0

**架构**

- 将系统解耦为4大类别：`INFRA`、`NODES`、`PGSQL`、`REDIS`，这使得 pigsty 更加清晰、更易于扩展。
- 单节点部署 = `INFRA` + `NODES` + `PGSQL`
- 部署 pgsql 集群 = `NODES` + `PGSQL`
- 部署 redis 集群 = `NODES` + `REDIS`
- 部署其他数据库 = `NODES` + xxx（例如 `MONGO`、`KAFKA`...待定）

**可访问性**

- 为中国大陆提供 CDN。
- 使用 `bash -c "$(curl -fsSL http://get.pigsty.cc/latest)"` 获取最新源代码。
- 使用新的 `download` 脚本下载并提取包。

**监控增强**

- 将监控系统分为5大类别：`INFRA`、`NODES`、`REDIS`、`PGSQL`、`APP`
- 默认启用日志记录
    - 现在默认启用 `loki` 和 `promtail`，带有预构建的 [loki-rpm](https://github.com/Vonng/loki-rpm)。
- 模型和标签
    - 为所有仪表板添加了一个隐藏的 `ds` prometheus 数据源变量，因此您只需选择一个新的数据源而不是修改 Grafana 数据源和仪表板。
    - 为所有指标添加了一个 `ip` 标签，并将其用作数据库指标和节点指标之间的连接键。
- INFRA 监控
    - Infra 主仪表板：INFRA 概览
    - 添加日志仪表板：日志实例
    - PGLOG 分析和 PGLOG 会话现在被视为一个示例 Pigsty APP。
- NODES 监控应用
    - 如果您完全不关心数据库，现在可以单独使用 Pigsty 作为主机监控软件！
    - 包括4个核心仪表板：节点概览 & 节点集群 & 节点实例 & 节点警报
    - 为节点引入新的身份变量：`node_cluster` 和 `nodename`
    - 变量 `pg_hostname` 现在意味着将主机名设置为与 postgres 实例名相同，以保持向后兼容性
    - 变量 `nodename_overwrite` 控制是否用 nodename 覆盖节点的主机名
    - 变量 `nodename_exchange` 将 nodename 写入彼此的 `/etc/hosts`
    - 所有节点指标引用都经过修订，通过 `ip` 连接
    - 节点监控目标在 `/etc/prometheus/targets/nodes` 下单独管理
- PGSQL 监控增强
    - 完全新的 PGSQL 集群，简化并专注于集群中的重要内容。
    - 新仪表板 PGSQL 数据库是集群级对象监控。例如整个集群而不是单个实例的表和查询。
    - PGSQL 警报仪表板现在只关注 pgsql 警报。
    - PGSQL Shard 已添加到 PGSQL 中。
- Redis 监控增强
    - 为所有 redis 仪表板添加节点监控。

**MatrixDB 支持**

- 通过 `pigsty-matrix.yml` playbook 可以部署 MatrixDB（Greenplum 7）
- MatrixDB 监控仪表板：PGSQL MatrixDB
- 添加示例配置：`pigsty-mxdb.yml`

**监控增强**

- 将监控系统分为5大类别：`INFRA`、`NODES`、`REDIS`、`PGSQL`、`APP`
- 默认启用日志记录
    - 现在默认启用 `loki` 和 `promtail`，带有预构建的 [loki-rpm](https://github.com/Vonng/loki-rpm)。
- 模型和标签
    - 为所有仪表板添加了一个隐藏的 `ds` prometheus 数据源变量，因此您只需选择一个新的数据源而不是修改 Grafana 数据源和仪表板。
    - 为所有指标添加了一个 `ip` 标签，并将其用作数据库指标和节点指标之间的连接键。
- INFRA 监控
    - Infra 主仪表板：INFRA 概览
    - 添加日志仪表板：日志实例
    - PGLOG 分析和 PGLOG 会话现在被视为一个示例 Pigsty APP。
- NODES 监控应用
    - 如果您完全不关心数据库，现在可以单独使用 Pigsty 作为主机监控软件！
    - 包括4个核心仪表板：节点概览 & 节点集群 & 节点实例 & 节点警报
    - 为节点引入新的身份变量：`node_cluster` 和 `nodename`
    - 变量 `pg_hostname` 现在意味着将主机名设置为与 postgres 实例名相同，以保持向后兼容性
    - 变量 `nodename_overwrite` 控制是否用 nodename 覆盖节点的主机名
    - 变量 `nodename_exchange` 将 nodename 写入彼此的 `/etc/hosts`
    - 所有节点指标引用都经过修订，通过 `ip` 连接
    - 节点监控目标在 `/etc/prometheus/targets/nodes` 下单独管理
- PGSQL 监控增强
    - 完全新的 PGSQL 集群，简化并专注于集群中的重要内容。
    - 新仪表板 PGSQL 数据库是集群级对象监控。例如整个集群而不是单个实例的表和查询。
    - PGSQL 警报仪表板现在只关注 pgsql 警报。
    - PGSQL Shard 已添加到 PGSQL 中。
- Redis 监控增强
    - 为所有 redis 仪表板添加节点监控。

**MatrixDB 支持**

- 通过 `pigsty-matrix.yml` playbook 可以部署 MatrixDB（Greenplum 7）
- MatrixDB 监控仪表板：PGSQL MatrixDB
- 添加示例配置：`pigsty-mxdb.yml`


**置备改进**

现在 pigsty 的工作流如下：

```text
 infra.yml ---> 在单一的元节点上安装 pigsty
      |          然后将更多节点加入 pigsty 的管理下
      |
 nodes.yml ---> 为 pigsty 准备节点（节点设置、dcs、node_exporter、promtail）
      |          然后选择一个 playbook 在这些节点上部署数据库集群
      |
      ^--> pgsql.yml   在已准备好的节点上安装 postgres
      ^--> redis.yml   在已准备好的节点上安装 redis

infra-demo.yml = 
           infra.yml -l meta     +
           nodes.yml -l pg-test  +
           pgsql.yml -l pg-test +
           infra-loki.yml + infra-jupyter.yml + infra-pgweb.yml
```

- `nodes.yml`：用于设置和准备 pigsty 的节点，
- 在节点上设置 node、node_exporter、consul agent
- `node-remove.yml` 用于节点注销
- `pgsql.yml`：现在只在已准备好的节点上工作
- `pgsql-remove` 现在只负责 postgres 本身（dcs 和节点监控由 `node.yml` 负责）
- 添加一系列新选项以在 greenplum/matrixdb 中重用 `postgres` 角色
- `redis.yml`：现在在已准备好的节点上工作
- 而 `redis-remove.yml` 现在从节点上移除 redis。
- `pgsql-matrix.yml` 现在在已准备好的节点上安装 matrixdb（Greenplum 7）。

**软件升级**

- PostgreSQL 14.2
- PostGIS 3.2
- TimescaleDB 2.6
- Patroni 2.1.3 (Prometheus 指标 + 故障转移插槽)
- HAProxy 2.5.5 (修复统计错误，更多指标)
- PG 导出器 0.4.1 (超时参数等)
- Grafana 8.4.4
- Prometheus 2.33.4
- Greenplum 6.19.4 / MatrixDB 4.4.0
- Loki 现在作为 rpm 包提供，而不是 zip 存档。

**错误修复**

- 删除 patroni 的 consul 依赖，这使其更容易迁移到新的 consul 集群
- 修复 prometheus bin/new 脚本的默认数据目录路径：从 `/export/prometheus` 更改为 `/data/prometheus`
- 在 vip-manager systemd 服务中添加重新启动秒数
- 修复错别字和任务

**API 变更**

**新增变量**

- `node_cluster`：节点集群的身份变量
- `nodename_overwrite`：如果设置，则 nodename 将设置为节点的主机名
- `nodename_exchange`：交换 play 主机之间的节点主机名（在 `/etc/hosts` 中）
- `node_dns_hosts_extra`：可以通过单个实例/集群轻松覆盖的额外静态 dns 记录
- `patroni_enabled`：如果禁用，postgres & patroni 的引导过程不会在 `postgres` 角色期间执行
- `pgbouncer_enabled`：如果禁用，pgbouncer 在 `postgres` 角色期间不会启动
- `pg_exporter_params`：生成监控目标 url 时为 pg_exporter 提供的额外 url 参数。
- `pg_provision`：布尔值变量，表示是否执行 `postgres` 角色的资源配置部分（模板，数据库，用户）
- `no_cmdb`：用于 `infra.yml` 和 `infra-demo.yml` 播放书，不会在元节点上创建 cmdb。

```text
MD5 (app.tgz) = f887313767982b31a2b094e5589a75ea
MD5 (matrix.tgz) = 3d063437c482d94bd7e35df1a08bbc84
MD5 (pigsty.tgz) = e143b88ebea1474f9ebaffddc6072c49
MD5 (pkg.tgz) = 73e8f5ce995b1f1760cb63c1904fb91b
```



----------------

## v1.3.1

**监控**

- PGSQL & PGCAT 仪表盘改进
- 优化 pgcat 实例 & pgcat 数据库的布局
- 在 pgsql 实例仪表盘中添加关键指标面板，与 pgsql 集群保持一致
- 在 pgcat 数据库中添加表/索引膨胀面板，移除 pgcat 膨胀仪表盘
- 在 pgcat 数据库仪表盘中添加索引信息
- 修复在 grafana 8.3 中的损坏面板
- 在 nginx 主页中添加 redis 索引

**部署**

- 新的 `infra-demo.yml` 剧本用于一次性引导
- 使用 `infra-jupyter.yml` 剧本部署可选的 jupyter lab 服务器
- 使用 `infra-pgweb.yml` 剧本部署可选的 pgweb 服务器
- 在 meta 节点上新的 `pg` 别名，可以从 admin 用户启动 postgres 集群（除了 postgres）
- 根据 `timescaledb-tune` 的建议调整所有 patroni 配置模板中的 `max_locks_per_transactions`
- 在配置模板中添加 `citus.node_conninfo: 'sslmode=prefer'` 以便在没有 SSL 的情况下使用 citus
- 在 pgdg14 包列表中添加所有扩展（除了 pgrouting）
- 将 node_exporter 升级到 v1.3.1
- 将 PostgREST v9.0.0 添加到包列表。从 postgres 模式生成 API。

**错误修复**

- Grafana 的安全漏洞（升级到 v8.3.1 [问题](https://grafana.com/blog/2021/12/07/grafana-8.3.1-8.2.7-8.1.8-and-8.0.7-released-with-high-severity-security-fix/))
- 修复 `pg_instance` & `pg_service` 在 `register` 角色中从剧本的中间开始时的问题
- 修复在没有 `pg_cluster` 变量存在的主机上 nginx 主页渲染问题
- 在升级到 grafana 8.3.1 时修复样式问题



----------------

## v1.3.0

- 【功能增强】Redis 部署（集群、哨兵、主从）
- 【功能增强】Redis 监控
    - Redis 总览仪表盘
    - Redis 集群仪表盘
    - Redis 实例仪表盘
      -【功能增强】 监控：PGCAT 大修
    - 新仪表盘：PGCAT 实例
    - 新仪表盘：PGCAT 数据库仪表盘
    - 重做仪表盘：PGCAT 表格
- 【功能增强】 监控：PGSQL 增强
    - 新面板：PGSQL 集群，添加 10 个关键指标面板（默认切换）
    - 新面板：PGSQL 实例，添加 10 个关键指标面板（默认切换）
    - 简化 & 重新设计：PGSQL 服务
    - 在 PGCAT & PGSL 仪表盘之间添加交叉引用
      -【功能增强】 监控部署
    - 现在 grafana 数据源在仅监控部署期间自动注册
      -【功能增强】 软件升级
    - 将 PostgreSQL 13 添加到默认包列表
    - 默认升级到 PostgreSQL 14.1
    - 添加 greenplum rpm 和依赖项
    - 添加 redis rpm & 源代码包
    - 将 perf 添加为默认包



----------------

## v1.2.0

- 【功能增强】默认使用 PostgreSQL 14 版本
- 【功能增强】默认使用 TimescaleDB 2.5 扩展
    - 现在 timescaledb 和 postgis 默认在 cmdb 中启用
- 【功能增强】 新增仅监控模式：
    - 仅通过可连接的 URL，您可以使用 pigsty 监控现有的 pg 实例
    - pg_exporter 将在本地的 meta 节点上部署
    - 新仪表板 PGSQL Cluster Monly 用于远程集群
- 【功能增强】软件升级
    - grafana 升级到 8.2.2
    - pev2 升级到 v0.11.9
    - promscale 升级到 0.6.2
    - pgweb 升级到 0.11.9
    - 新增扩展：pglogical、pg_stat_monitor、orafce
      -【功能增强】自动检测机器规格并使用适当的 `node_tune` 和 `pg_conf` 模板
      -【功能增强】重做与膨胀相关的视图，现在公开更多信息
      -【功能增强】删除 timescale 和 citus 的内部监控
      -【功能增强】新剧本 `pgsql-audit.yml` 用于创建审计报告
      -【BUG 修复】现在 pgbouncer_exporter 资源所有者是 {{ pg_dbsu }} 而不是 postgres
      -【BUG 修复】 修复在执行 `REINDEX TABLE CONCURRENTLY` 时 pg_exporter 在 pg_table pg_index 上的重复指标
      -【功能增强】现在所有配置模板都减少到两个：auto 和 demo。(已删除：`pub4, pg14, demo4, tiny, oltp`)
    - 如果 `vagrant` 是默认用户，则配置 `pigsty-demo`，否则使用 `pigsty-auto`。

**如何从 v1.1.1 升级**

在 1.2.0 中没有 API 变更。您仍然可以使用旧的 `pigsty.yml` 配置文件 (PG13)。
对于基础设施部分，重新执行 `repo` 将完成大部分工作。

至于数据库，您仍然可以使用现有的 PG13 实例。就地升级在涉及到像 PostGIS 和 Timescale 这样的扩展时非常棘手。我强烈推荐使用逻辑复制进行数据库迁移。
新的剧本 `pgsql-migration.yml` 将使这一过程变得容易得多。它将创建一系列的脚本，帮助您近乎零停机时间地迁移您的集群。



----------------

## v1.1.1

- 【功能增强】 用 `timescale` 版本替换 timescaledb 的 `apache` 版本
- 【功能增强】 升级 prometheus 到 2.30
- 【BUG 修复】 现在 pg_exporter 配置目录的属主是 `{{ pg_dbsu }}`，而不再是 `prometheus`


**如何从 v1.1.0 升级？**

这个版本的主要变动是 TimescaleDB，使用 TimescaleDB License （TSL）的官方版本替代了 PGDG 仓库中的 Apache License v2 的版本。

```bash
stop/pause postgres instance with timescaledb
yum remove -y timescaledb_13

[timescale_timescaledb]
name=timescale_timescaledb
baseurl=https://packagecloud.io/timescale/timescaledb/el/7/$basearch
repo_gpgcheck=0
gpgcheck=0
enabled=1

yum install timescaledb-2-postgresql13 
```



----------------

## v1.1.0

- 【增强功能】 增加 `pg_dummy_filesize` 以创建文件系统空间占位符
- 【增强功能】 主页大改版
- 【增强功能】 增加 Jupyter Lab 整合
- 【增强功能】 增加 pgweb 控制台整合
- 【增强功能】 增加 pgbadger 支持
- 【增强功能】 增加 pev2 支持，解释可视化工具
- 【增强功能】 增加 pglog 工具
- 【增强功能】 更新默认的 pkg.tgz 软件版本：
    - PostgreSQL 升级至 v13.4（支持官方的 pg14）
    - pgbouncer 升级至 v1.16（指标定义更新）
    - Grafana 升级至 v8.1.4
    - Prometheus 升级至 v2.2.29
    - node_exporter 升级至 v1.2.2
    - haproxy 升级至 v2.1.1
    - consul 升级至 v1.10.2
    - vip-manager 升级至 v1.0.1

**API 变更**

- `nginx_upstream` 现在持有不同的结构。（不兼容）
- 新的配置条目：`app_list`，渲染至主页的导航条目
- 新的配置条目：`docs_enabled`，在默认服务器上设置本地文档
- 新的配置条目：`pev2_enabled`，设置本地的 pev2 工具
- 新的配置条目：`pgbadger_enabled`，创建日志概要/报告目录
- 新的配置条目：`jupyter_enabled`，在元节点上启用 Jupyter Lab 服务器
- 新的配置条目：`jupyter_username`，指定运行 Jupyter Lab 的用户
- 新的配置条目：`jupyter_password`，指定 Jupyter Lab 的默认密码
- 新的配置条目：`pgweb_enabled`，在元节点上启用 pgweb 服务器
- 新的配置条目：`pgweb_username`，指定运行 pgweb 的用户
- 将内部标记 `repo_exist` 重命名为 `repo_exists`
- 现在 `repo_address` 的默认值为 `pigsty` 而非 `yum.pigsty`
- 现在 haproxy 的访问点为 `http://pigsty` 而非 `http://h.pigsty`


----------------

## v1.0.1

2021-09-14

- 文档更新
    - 现已支持中文文档
    - 现已支持机器翻译的英文文档
- 错误修复：`pgsql-remove` 不会移除主实例
- 错误修复：用 pg_cluster + pg_seq 替换 pg_instance
    - Start-At-Task 可能因为 pg_instance 未定义而失败
- 错误修复：从默认共享预加载库中移除 citus
    - citus 会强制 max_prepared_transaction 的值为非零
- 错误修复：在 `configure` 中进行 ssh sudo 检查：
    - 现在使用 `ssh -t sudo -n ls` 进行权限检查
- 笔误修复：`pg-backup` 脚本的笔误
- 警报调整：移除 NTP 合理性检查警报（与 ClockSkew 重复）
- 导出器调整：移除 collector.systemd 以减少开销



----------------

## v1.0.0

v1 正式发布，监控系统全面改进

**亮点**

- 监控系统全面改进
    - 在 Grafana 8.0 上新增仪表盘
    - 新的度量定义，增加 PG14 支持
    - 简化的标签系统：静态标签集：(job, cls, ins)
    - 新的警报规则与衍生度量
    - 同时监控多个数据库
    - 实时日志搜索 & csvlog 分析
    - 链接丰富的仪表盘，点击图形元素进行深入|汇总
- 架构变更
    - 将 citus 和 timescaledb 加入默认安装部分
    - 增加对 PostgreSQL 14beta2 的支持
    - 简化 haproxy 管理页面索引
    - 通过添加新的角色 `register` 来解耦基础设施和 pgsql
    - 添加新角色 `loki` 和 `promtail` 用于日志记录
    - 为管理员节点上的管理员用户添加新角色 `environ` 以设置环境
    - 默认使用 `static` 服务发现用于 prometheus（而不是 `consul`）
    - 添加新角色 `remove` 以优雅地移除集群和实例
    - 升级 prometheus 和 grafana 的配置逻辑
    - 升级到 vip-manager 1.0，node_exporter 1.2，pg_exporter 0.4，grafana 8.0
    - 现在，每个实例上的每个数据库都可以自动注册为 grafana 数据源
    - 将 consul 注册任务移到 `register` 角色，更改 consul 服务标签
    - 添加 cmdb.sql 作为 pg-meta 基线定义（CMDB & PGLOG）
- 应用框架
    - 可扩展框架用于新功能
    - 核心应用：PostgreSQL 监控系统：`pgsql`
    - 核心应用：PostgreSQL 目录浏览器：`pgcat`
    - 核心应用：PostgreSQL Csvlog 分析器：`pglog`
    - 添加示例应用 `covid` 用于可视化 covid-19 数据
    - 添加示例应用 `isd` 用于可视化 isd 数据
- 其他
    - 添加 jupyterlab，为数据科学提供完整的 python 环境
    - 添加 `vonng-echarts-panel` 以恢复对 Echarts 的支持
    - 添加 wrap 脚本 `createpg`，`createdb`，`createuser`
    - 添加 cmdb 动态库存脚本：`load_conf.py`，`inventory_cmdb`，`inventory_conf`
    - 移除过时的剧本：`pgsql-monitor`，`pgsql-service`，`node-remove` 等....

**API 变更**

- 新变量: `node_meta_pip_install`
- 新变量: `grafana_admin_username`
- 新变量: `grafana_database`
- 新变量: `grafana_pgurl`
- 新变量: `pg_shared_libraries`
- 新变量: `pg_exporter_auto_discovery`
- 新变量: `pg_exporter_exclude_database`
- 新变量: `pg_exporter_include_database`
- 变量重命名: `grafana_url` 为 [`grafana_endpoint`](https://doc.pigsty.cc/#/zh-cn/v-meta?id=grafana_endpoint)

**Bug 修复**

- 修复默认时区 Asia/Shanghai (CST) 问题
- 修复 pgbouncer & patroni 的 nofile 限制
- 当执行标签 `pgbouncer` 时，pgbouncer 的用户列表和数据库列表将会被生成



----------------

## v0.9.0

v0.9 极大简化了安装流程，进行了大量日志相关改进，开发了命令行工具（Beta），并修复了一系列问题。

> [!DETAILS]-
> **新功能**
>
> * 一键安装模式：
>
>   ```bash
>   /bin/bash -c "$(curl -fsSL https://pigsty.cc/install)"
>   ```
>
> * 开发命令行工具 `pigsty-cli` 封装常用 Ansible 命令，目前 pigsty-cli 处于 Beta 状态
> * 使用 Loki 与 Promtail 收集日志：
>     * 默认收集 Postgres，Pgbouncer，Patroni 日志
>     * 新增部署脚本 `infra-loki.yml` 与 `pgsql-promtail.yml`
>     * 定义基于日志的监控指标
>     * 使用 Grafana 制作日志相关可视化面板。
> * 监控组件可以使用二进制安装，使用 `files/get_bin.sh` 下载监控二进制组件。
> * 飞升模式：
>   当集群元节点初始化完成后，可以使用 `bin/upgrade` 升级为动态 Inventory
>   使用 pg-meta 上的数据库代替 YAML 配置文件。
>
>
> **问题修复**
>
> * 集中修复日志相关问题：
>     * 修复了 HAProxy 健康检查造成 PG 日志中大量 `connection reset by peer` 的问题。
>     * 修复了 HAProxy 健康检查造成 Patroni 日志中大量出现 `Connect Reset` Exception 的问题
>     * 修复了 Patroni 日志时间戳格式，去除毫秒时间戳，附加完整时区信息。
>     * 为 `dbuser_monitor` 配置1秒的 `log_min_duration_statement`，避免监控查询出现在日志中。
> * 重构 Grafana 角色
>     * 在保持 API 不变的前提下重构 Grafana 角色。
>     * 使用 CDN 下载预打包的 Grafana 插件，加速插件下载
> * 其他问题修复
>     * 修复了 `pgbouncer-create-user` 未能正确处理 md5 密码的问题。
>     * 完善了数据库与用户创建 SQL 模版中参数空置检查。
>     * 修复了 NODE DNS 配置时如果手工中断执行，DNS 配置可能出错的问题。
>     * 重构了 Makefile 快捷方式 Makefile 中的错别字
>
> **参数变更**
>
> * `node_disable_swap` 默认为 False，默认不会关闭 SWAP。
> * `node_sysctl_params` 不再有默认修改的系统参数。
> *  `grafana_plugin` 的默认值 `install` 现在意味着当插件缓存不存在时，从 CDN 下载。
> * `repo_url_packages` 现在从 Pigsty CDN 下载额外的 RPM 包，解决墙内无法访问的问题。
> * `proxy_env.no_proxy` 现在将 Pigsty CDN 加入到 NOPROXY 列表中。
> * `grafana_customize` 现在默认为 `false`，启用意味着安装 Pigsty Pro 版 UI（默认不开源所以不要启用）
> * `node_admin_pk_current`，新增选项，启用后会将当前用户的 `~/.ssh/id_rsa.pub` 添加至管理员的 Key 中
> * `loki_clean`：新增选项，安装 Loki 时是否清除现有数据
> * `loki_data_dir`：新增选项，指明安装 Loki 时的数据目录
> * `promtail_enabled` 是否启用 Promtail 日志收集服务？
> * `promtail_clean` 是否在安装 promtail 时移除已有状态信息？
> * `promtail_port` promtail 使用的默认端口，默认为9080
> * `promtail_status_file` 保存 Promtail 状态信息的文件位置
> * `promtail_send_url` 用于接收日志的 loki 服务 endpoint






----------------

## v0.8.0

v0.8 针对 **服务（Service）** 接入部分进行了彻底的重做。现在除了默认的 `primary`, `replica` 服务外，用户可以自行定义新的服务。服务的接口可以支持多种不同的实现，例如 L4 DPKG VIP 可作为 Haproxy 的替代品与 Pigsty 集成。同时，针对用户反馈的一些问题进行了集中处理与改进。

> [!DETAILS]-
> **改动内容**
>
> v0.8 是供给方案定稿版本，此后供给系统的 API 将保持稳定。
>
> **API 变更**
>
> 原有 `vip` 与 `haproxy` 角色的所有配置项，现在迁移至 `service` 角色中。
>
> ```yaml
> #------------------------------------------------------------------------------
> # SERVICE PROVISION
> #------------------------------------------------------------------------------
> pg_weight: 100              # default load balance weight (instance level)
>
> # - service - #
> pg_services:                                  # how to expose postgres service in cluster?
>   # primary service will route {ip|name}:5433 to primary pgbouncer (5433->6432 rw)
>   - name: primary           # service name {{ pg_cluster }}_primary
>     src_ip: "*"
>     src_port: 5433
>     dst_port: pgbouncer     # 5433 route to pgbouncer
>     check_url: /primary     # primary health check, success when instance is primary
>     selector: "[]"          # select all instance as primary service candidate
>
>   # replica service will route {ip|name}:5434 to replica pgbouncer (5434->6432 ro)
>   - name: replica           # service name {{ pg_cluster }}_replica
>     src_ip: "*"
>     src_port: 5434
>     dst_port: pgbouncer
>     check_url: /read-only   # read-only health check. (including primary)
>     selector: "[]"          # select all instance as replica service candidate
>     selector_backup: "[? pg_role == `primary`]"   # primary are used as backup server in replica service
>
>   # default service will route {ip|name}:5436 to primary postgres (5436->5432 primary)
>   - name: default           # service's actual name is {{ pg_cluster }}-{{ service.name }}
>     src_ip: "*"             # service bind ip address, * for all, vip for cluster virtual ip address
>     src_port: 5436          # bind port, mandatory
>     dst_port: postgres      # target port: postgres|pgbouncer|port_number , pgbouncer(6432) by default
>     check_method: http      # health check method: only http is available for now
>     check_port: patroni     # health check port:  patroni|pg_exporter|port_number , patroni by default
>     check_url: /primary     # health check url path, / as default
>     check_code: 200         # health check http code, 200 as default
>     selector: "[]"          # instance selector
>     haproxy:                # haproxy specific fields
>       maxconn: 3000         # default front-end connection
>       balance: roundrobin   # load balance algorithm (roundrobin by default)
>       default_server_options: 'inter 3s fastinter 1s downinter 5s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100'
>
>   # offline service will route {ip|name}:5438 to offline postgres (5438->5432 offline)
>   - name: offline           # service name {{ pg_cluster }}_replica
>     src_ip: "*"
>     src_port: 5438
>     dst_port: postgres
>     check_url: /replica     # offline MUST be a replica
>     selector: "[? pg_role == `offline` || pg_offline_query ]"         # instances with pg_role == 'offline' or instance marked with 'pg_offline_query == true'
>     selector_backup: "[? pg_role == `replica` && !pg_offline_query]"  # replica are used as backup server in offline service
>
> pg_services_extra: []        # extra services to be added
>
> # - haproxy - #
> haproxy_enabled: true                         # enable haproxy among every cluster members
> haproxy_reload: true                          # reload haproxy after config
> haproxy_policy: roundrobin                    # roundrobin, leastconn
> haproxy_admin_auth_enabled: false             # enable authentication for haproxy admin?
> haproxy_admin_username: admin                 # default haproxy admin username
> haproxy_admin_password: admin                 # default haproxy admin password
> haproxy_exporter_port: 9101                   # default admin/exporter port
> haproxy_client_timeout: 3h                    # client side connection timeout
> haproxy_server_timeout: 3h                    # server side connection timeout
>
> # - vip - #
> vip_mode: none                                # none | l2 | l4
> vip_reload: true                              # whether reload service after config
> # vip_address: 127.0.0.1                      # virtual ip address ip (l2 or l4)
> # vip_cidrmask: 24                            # virtual ip address cidr mask (l2 only)
> # vip_interface: eth0                         # virtual ip network interface (l2 only)
> ```
>
> **新增选项**
>
> ```yml
> # - localization - #
> pg_encoding: UTF8                             # default to UTF8
> pg_locale: C                                  # default to C
> pg_lc_collate: C                              # default to C
> pg_lc_ctype: en_US.UTF8                       # default to en_US.UTF8
>
> pg_reload: true                               # reload postgres after hba changes
> vip_mode: none                                # none | l2 | l4
> vip_reload: true                              # whether reload service after config
> ```
>
> **移除选项**
>
> ```bash
> haproxy_check_port                            # Haproxy相关参数已经被Service定义覆盖
> haproxy_primary_port
> haproxy_replica_port
> haproxy_backend_port
> haproxy_weight
> haproxy_weight_fallback
> vip_enabled                                   # vip_enabled参数被vip_mode覆盖
> ```
>
> **服务管理**
>
> `pg_services` 与 `pg_services_extra` 定义了集群中的 **服务**，每一个服务的定义结构如下例所示：
>
> 一个服务必须指定以下内容：
>
> * **名称**：服务的完整名称以数据库集群名为前缀，以 `service.name` 为后缀，通过 `-` 连接。例如在 `pg-test` 集群中 `name=primary` 的服务，其完整服务名称为 `pg-test-primary`。
>
> * **端口**：在 Pigsty 中，服务默认采用 NodePort 的形式对外暴露，因此暴露端口为必选项。但如果使用外部负载均衡服务接入方案，您也可以通过其他的方式区分服务。
>
> * **选择器**：选择器指定了服务的成员，采用 JMESPath 的形式，从所有集群实例成员中筛选变量。默认的 `[]` 选择器会选取所有的集群成员。
>
>   此外 `selector_backup` 会选择或标记用于 backup 的实例列表（当集群中所有其他成员失效时方才接管服务）
>
> ```yaml
>   # default service will route {ip|name}:5436 to primary postgres (5436->5432 primary)
>   - name: default           # service's actual name is {{ pg_cluster }}-{{ service.name }}
>     src_ip: "*"             # service bind ip address, * for all, vip for cluster virtual ip address
>     src_port: 5436          # bind port, mandatory
>     dst_port: postgres      # target port: postgres|pgbouncer|port_number , pgbouncer(6432) by default
>     check_method: http      # health check method: only http is available for now
>     check_port: patroni     # health check port:  patroni|pg_exporter|port_number , patroni by default
>     check_url: /primary     # health check url path, / as default
>     check_code: 200         # health check http code, 200 as default
>     selector: "[]"          # instance selector
>     haproxy:                # haproxy specific fields
>       maxconn: 3000         # default front-end connection
>       balance: roundrobin   # load balance algorithm (roundrobin by default)
>       default_server_options: 'inter 3s fastinter 1s downinter 5s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100'
> ```
>
> **数据库管理**
>
> 数据库现在可以对 locale 的细分选项：`lc_ctype` 与 `lc_collate` 分别进行指定。支持这一功能的主要原因是 PG 的扩展插件 `pg_trgm` 需要在 `lc_ctype!=C` 的环境中才能正常支持中文。
>
> **旧接口定义**
>
> ```yaml
> pg_databases:
>   - name: meta                      # name is the only required field for a database
>     owner: postgres                 # optional, database owner
>     template: template1             # optional, template1 by default
>     encoding: UTF8                  # optional, UTF8 by default
>     locale: C                       # optional, C by default
>     allowconn: true                 # optional, true by default, false disable connect at all
>     revokeconn: false               # optional, false by default, true revoke connect from public # (only default user and owner have connect privilege on database)
>     tablespace: pg_default          # optional, 'pg_default' is the default tablespace
>     connlimit: -1                   # optional, connection limit, -1 or none disable limit (default)
>     extensions:                     # optional, extension name and where to create
>       - {name: postgis, schema: public}
>     parameters:                     # optional, extra parameters with ALTER DATABASE
>       enable_partitionwise_join: true
>     pgbouncer: true                 # optional, add this database to pgbouncer list? true by default
>     comment: pigsty meta database   # optional, comment string for database
> ```
>
> **新的接口定义**
>
> ```yaml
> pg_databases:
>   - name: meta                      # name is the only required field for a database
>     # owner: postgres                 # optional, database owner
>     # template: template1             # optional, template1 by default
>     # encoding: UTF8                # optional, UTF8 by default , must same as template database, leave blank to set to db default
>     # locale: C                     # optional, C by default , must same as template database, leave blank to set to db default
>     # lc_collate: C                 # optional, C by default , must same as template database, leave blank to set to db default
>     # lc_ctype: C                   # optional, C by default , must same as template database, leave blank to set to db default
>     allowconn: true                 # optional, true by default, false disable connect at all
>     revokeconn: false               # optional, false by default, true revoke connect from public # (only default user and owner have connect privilege on database)
>     # tablespace: pg_default          # optional, 'pg_default' is the default tablespace
>     connlimit: -1                   # optional, connection limit, -1 or none disable limit (default)
>     extensions:                     # optional, extension name and where to create
>       - {name: postgis, schema: public}
>     parameters:                     # optional, extra parameters with ALTER DATABASE
>       enable_partitionwise_join: true
>     pgbouncer: true                 # optional, add this database to pgbouncer list? true by default
>     comment: pigsty meta database   # optional, comment string for database
> ```





----------------

## v0.7.0

v0.7 针对 **接入已有数据库实例** 进行了改进，现在用户可以采用 **仅监控部署（Monly Deployment）** 模式使用 Pigsty。同时新增了专用于管理数据库与用户、以及单独部署监控的剧本，并对数据库与用户的定义进行改进。

> [!DETAILS]-
> **Features**
>
> * [Monitor Only Deployment Support #25](https://github.com/pgsty/pigsty/issues/25)
> * [Split monolith static monitor target file into per-cluster conf #36](https://github.com/pgsty/pigsty/issues/36)
> * [Add create user playbook #29](https://github.com/pgsty/pigsty/issues/29)
> * [Add create database playbook #28](https://github.com/pgsty/pigsty/issues/28)
> * [Database provisioning interface enhancement #33](https://github.com/pgsty/pigsty/issues/33)
> * [User provisioning interface enhancement #34](https://github.com/pgsty/pigsty/issues/34)
>
> **Bug Fix**
>
> * [Create extension with schema typo #32](https://github.com/pgsty/pigsty/issues/32)
> * [pgbouncer reload with systemctl not work #35](https://github.com/pgsty/pigsty/issues/35)
>
> **API 变更**
>
> **新增选项**
>
> ```yml
> prometheus_sd_target: batch                   # batch|single    监控目标定义文件采用单体还是每个实例一个
> exporter_install: none                        # none|yum|binary 监控Exporter的安装模式
> exporter_repo_url: ''                         # 如果设置，这里的REPO连接会加入目标的Yum源中
> node_exporter_options: '--no-collector.softnet --collector.systemd --collector.ntp --collector.tcpstat --collector.processes'                          # Node Exporter默认的命令行选项
> pg_exporter_url: ''                           # 可选，PG Exporter监控对象的URL
> pgbouncer_exporter_url: ''                    # 可选，PGBOUNCER EXPORTER监控对象的URL
> ```
>
> **移除选项**
>
> ```yml
> exporter_binary_install: false                 # 功能被 exporter_install 覆盖
> ```
>
> **定义结构变更**
>
> ```text
> pg_default_roles                               # 变化细节参考 用户管理。
> pg_users                                       # 变化细节参考 用户管理。
> pg_databases                                   # 变化细节参考 数据库管理。
> ```
>
> **重命名选项**
>
> ```text
> pg_default_privilegs -> pg_default_privileges # 很明显这是一个错别字
> ```
>
> **仅监控模式**
>
> 有时用户不希望使用 Pigsty 供给方案，只希望使用 Pigsty 监控系统管理现有 PostgreSQL 实例。
>
> Pigsty 提供了仅监控部署（monly, monitor-only 模式，剥离供给方案部分，可用于监控现有 PostgreSQL 集群。
>
> 仅监控模式的部署流程与标准模式大体上保持一致，但省略了很多步骤
>
> - 在 **元节点** 上完成基础设施初始化的部分与标准流程保持一致，仍然通过 `./infra.yml` 完成。
> - 不需要在 **数据库节点** 上完成 **基础设施初始化**。
> - 不需要在 **数据库节点** 上执行数据库初始化的绝大多数任务，而是通过专用的 `./pgsql-monitor.yml` 完成仅监控系统部署。
> - 实际使用的配置项大大减少，只保留基础设施相关变量，与 监控系统相关的少量变量。
>
>
> **数据库管理**
>
> [Database provisioning interface enhancement #33](https://github.com/pgsty/pigsty/issues/33)
>
> **旧接口定义**
>
> ```yaml
> pg_databases:                       # create a business database 'meta'
>   - name: meta
>     schemas: [meta]                 # create extra schema named 'meta'
>     extensions: [{name: postgis}]   # create extra extension postgis
>     parameters:                     # overwrite database meta's default search_path
>       search_path: public, monitor
> ```
>
> **新的接口定义**
>
> ```yaml
> pg_databases:
>   - name: meta                      # name is the only required field for a database
>     owner: postgres                 # optional, database owner
>     template: template1             # optional, template1 by default
>     encoding: UTF8                  # optional, UTF8 by default
>     locale: C                       # optional, C by default
>     allowconn: true                 # optional, true by default, false disable connect at all
>     revokeconn: false               # optional, false by default, true revoke connect from public # (only default user and owner have connect privilege on database)
>     tablespace: pg_default          # optional, 'pg_default' is the default tablespace
>     connlimit: -1                   # optional, connection limit, -1 or none disable limit (default)
>     extensions:                     # optional, extension name and where to create
>       - {name: postgis, schema: public}
>     parameters:                     # optional, extra parameters with ALTER DATABASE
>       enable_partitionwise_join: true
>     pgbouncer: true                 # optional, add this database to pgbouncer list? true by default
>     comment: pigsty meta database   # optional, comment string for database
> ```
>
> **接口变更**
>
> * Add new options: `template` , `encoding`, `locale`, `allowconn`, `tablespace`, `connlimit`
> * Add new option `revokeconn`, which revoke connect privileges from public for this database
> * Add `comment` field for database
>
> **数据库变更**
>
> 在运行中集群中创建新数据库可以使用 `pgsql-createdb.yml` 剧本，在配置中定义完新数据库后，执行以下剧本。
>
> ```bash
> ./pgsql-createdb.yml -e pg_database=<your_new_database_name>
> ```
>
> 通过 `-e pg_datbase=` 告知需要创建的数据库名称，则该数据库即会被创建（或修改）。具体执行的命令参见集群主库 `/pg/tmp/pg-db-{{ database.name}}.sql` 文件。
>
> **用户管理**
>
> [User provisioning interface enhancement #34](https://github.com/pgsty/pigsty/issues/34)
>
> **旧接口定义**
>
> ```yaml
> pg_users:
>   - username: test                  # example production user have read-write access
>     password: test                  # example user's password
>     options: LOGIN                  # extra options
>     groups: [ dbrole_readwrite ]    # dborole_admin|dbrole_readwrite|dbrole_readonly
>     comment: default test user for production usage
>     pgbouncer: true                 # add to pgbouncer
> ```
>
> **新接口定义**
>
> ```yaml
> pg_users:
>   # complete example of user/role definition for production user
>   - name: dbuser_meta               # example production user have read-write access
>     password: DBUser.Meta           # example user's password, can be encrypted
>     login: true                     # can login, true by default (should be false for role)
>     superuser: false                # is superuser? false by default
>     createdb: false                 # can create database? false by default
>     createrole: false               # can create role? false by default
>     inherit: true                   # can this role use inherited privileges?
>     replication: false              # can this role do replication? false by default
>     bypassrls: false                # can this role bypass row level security? false by default
>     connlimit: -1                   # connection limit, -1 disable limit
>     expire_at: '2030-12-31'         # 'timestamp' when this role is expired
>     expire_in: 365                  # now + n days when this role is expired (OVERWRITE expire_at)
>     roles: [dbrole_readwrite]       # dborole_admin|dbrole_readwrite|dbrole_readonly
>     pgbouncer: true                 # add this user to pgbouncer? false by default (true for production user)
>     parameters:                     # user's default search path
>       search_path: public
>     comment: test user
> ```
>
> **接口变更**
>
> * `username` field rename to `name`
> * `groups` field rename to `roles`
> * `options` now split into separated configration entries:
>   `login`, `superuser`, `createdb`, `createrole`, `inherit`, `replication`,`bypassrls`,`connlimit`
> * `expire_at` and `expire_in` options
> * `pgbouncer` option for user is now `false` by default
>
> **用户管理**
>
> 在运行中集群中创建新数据库可以使用 `pgsql-createuser.yml` 剧本，在配置中定义完新数据库后，执行以下剧本。
>
> ```bash
> ./pgsql-createuser.yml -e pg_user=<your_new_user_name>
> ```
>
> 通过 `-e pg_user=` 告知需要创建的数据库名称，则该数据库即会被创建（或修改）。具体执行的命令参见集群主库 `/pg/tmp/pg-user-{{ user.name}}.sql` 文件。





----------------

## v0.6.0

v0.6 对数据库供给方案进行了修改与调整，根据用户的反馈添加了一系列实用功能与修正。针对监控系统的移植性进行优化，便于与其他外部数据库供给方案对接。

> [!DETAILS]-
> **BUG 修复**
>
> * 修复了新版本 Patroni 重启后会重置 PG HBA 的问题
> * 修复了 PG Overview Dashboard 标题中的别字
> * 修复了沙箱集群 `pg-test` 的默认主库，原来为 `pg-test-2`，应当为 `pg-test-1`
> * 修复了过时代码注释
>
> **功能改进**
>
> * 改造 Prometheus 与监控供给方式
>     * 允许在无基础设施的情况下对已有 PG 集群进行监控部署，便于监控系统与其他供给方案集成。[#11](https://github.com/pgsty/pigsty/issues/11)
>     * 基于 Inventory 渲染所有监控对象的静态列表，用于静态服务发现。[#11](https://github.com/pgsty/pigsty/issues/11)
>     * Prometheus 添加了静态对象模式，用于替代动态服务发现，集中进行身份管理 [#11](https://github.com/pgsty/pigsty/issues/11)
>     * 监控 Exporter 现在添加了 `service_registry` 选项，Consul 服务注册变为可选项 [#13](https://github.com/pgsty/pigsty/issues/13)
>     * Exporter 现在可以通过拷贝二进制的方式直接安装：`exporter_binary_install`，[#14](https://github.com/pgsty/pigsty/issues)
>     * Exporter 现在具有 `xxx_enabled` 选项，控制是否启用该组件。
> * Haproxy 供给重构与改进  [#8](https://github.com/pgsty/pigsty/issues/8)
>     * 新增了全局 HAProxy 管理界面导航，默认域名 `h.pigsty`
>     * 允许将主库加入只读服务集中，当集群中所有从库宕机时自动承接读流量。 [#8](https://github.com/pgsty/pigsty/issues/8)
>     * 允许位 Haproxy 实例管理界面启用认证 `haproxy_admin_auth_enabled`
>     * 允许通过配置项调整每个服务对应后端的流量权重. [#10](https://github.com/pgsty/pigsty/issues/10)
> * 访问控制模型改进。[#7](https://github.com/pgsty/pigsty/issues/7)
>     * 添加了默认角色 `dbrole_offline`，用于慢查询，ETL，交互式查询场景。
>     * 修改默认 HBA 规则，允许 `dbrole_offline` 分组的用户访问 `pg_role == 'offline'` 及 `pg_offline_query == true` 的实例。
> * 软件更新 Release v0.6
>     * PostgreSQL 13.2
>     * Prometheus 2.25
>     * PG Exporter 0.3.2
>     * Node Exporter 1.1
>     * Consul 1.9.3
>     * 更新默认 PG 源：PostgreSQL 现在默认使用浙江大学的镜像，加速下载安装
>
> **接口变更**
>
> **新增选项**
>
> ```yaml
> service_registry: consul                      # 服务注册机制：none | consul | etcd | both
> prometheus_options: '--storage.tsdb.retention=30d'  # prometheus命令行选项
> prometheus_sd_method: consul                  # Prometheus使用的服务发现机制：static|consul
> prometheus_sd_interval: 2s                    # Prometheus服务发现刷新间隔
> pg_offline_query: false                       # 设置后将允许dbrole_offline角色连接与查询该实例
> node_exporter_enabled: true                   # 设置后将安装配置Node Exporter
> pg_exporter_enabled: true                     # 设置后将安装配置PG Exporter
> pgbouncer_exporter_enabled: true              # 设置后将安装配置Pgbouncer Exporter
> dcs_disable_purge: false                      # 双保险，强制 dcs_exists_action = abort 避免误删除DCS实例
> pg_disable_purge: false                       # 双保险，强制 pg_exists_action = abort 避免误删除数据库实例
> haproxy_weight: 100                           # 配置实例的相对负载均衡权重
> haproxy_weight_fallback: 1                    # 配置集群主库在只读服务中的相对权重
> ```
>
> **移除选项**
>
> ```text
> prometheus_metrics_path                       # 与 exporter_metrics_path 重复
> prometheus_retention                          # 功能被 prometheus_options 覆盖
> ```




----------------

## v0.5.0

Pigsty 现在有了官方网站啦：[pigsty.cc](https://pigsty.cc/) 🎉 !


> [!DETAILS]-
> **亮点特性**
>
> * Pigsty 官方 [文档站](http://pigsty.cc/) 正式上线！
> * 添加了数据库模板的定制支持，用户可以通过配置文件定制所需的数据库内部对象。
> * 对默认 [访问控制](/docs/concept/sec/ac/) 模型进行了改进
> * 重构了 HBA 管理的逻辑，现在将由 Pigsty 替代 Patroni 直接负责生成 HBA
> * 将 Grafana 监控系统的供给方案从 sqlite 改为 JSON 文件静态 Provision
> * 将 `pg-cluster-replication` 面板加入 Pigsty 开源免费套餐。
> * 最新的经过测试的离线安装包：[pkg.tgz](https://github.com/pgsty/pigsty/releases/download/v0.5.0/pkg.tgz) (v0.5)
>
> **定制数据库**
>
>
> 您是否烦恼过单实例多租户的问题？比如总有研发拿着 PostgreSQL 当 MySQL 使，明明是一个 Schema 就能解决的问题，非要创建一个新的数据库出来，在一个实例中创建出几十个不同的 DB。
> 不要忧伤，不要心急。Pigsty 已经提供数据库内部对象的 Provision 方案，您可以轻松地在配置文件中指定所需的数据库内对象，包括：
>
> * 角色
>     * 用户/角色名
>     * 密码
>     * 用户属性
>     * 用户备注
>     * 用户所属的权限组
> * 数据库
>     * 属主
>     * 额外的模式
>     * 额外的扩展插件
>     * 数据库级的自定义配置参数
> * 数据库
>     * 属主
>     * 额外的模式
>     * 额外的扩展插件
>     * 数据库级的自定义配置参数
> * 默认权限
>     * 默认情况下这里配置的权限会应用至所有由 超级用户 和 管理员用户创建的对象上。
> * 默认扩展
>     * 所有新创建的业务数据库都会安装有这些默认扩展
> * 默认模式
>     * 所有新创建的业务数据库都会创建有这些默认的模式
>
> 配置样例
>
> ```yaml
> # 通常是每个DB集群配置的变量
> pg_users:
>   - username: test
>     password: test
>     comment: default test user
>     groups: [ dbrole_readwrite ]    # dborole_admin|dbrole_readwrite|dbrole_readonly
> pg_databases:                       # create a business database 'test'
>   - name: test
>     extensions: [{name: postgis}]   # create extra extension postgis
>     parameters:                     # overwrite database meta's default search_path
>       search_path: public,monitor
>
> # 通常是整个环境统一配置的全局变量
> # - system roles - #
> pg_replication_username: replicator           # system replication user
> pg_replication_password: DBUser.Replicator    # system replication password
> pg_monitor_username: dbuser_monitor           # system monitor user
> pg_monitor_password: DBUser.Monitor           # system monitor password
> pg_admin_username: dbuser_admin               # system admin user
> pg_admin_password: DBUser.Admin               # system admin password
>
> # - default roles - #
> pg_default_roles:
>   - username: dbrole_readonly                 # sample user:
>     options: NOLOGIN                          # role can not login
>     comment: role for readonly access         # comment string
>
>   - username: dbrole_readwrite                # sample user: one object for each user
>     options: NOLOGIN
>     comment: role for read-write access
>     groups: [ dbrole_readonly ]               # read-write includes read-only access
>
>   - username: dbrole_admin                    # sample user: one object for each user
>     options: NOLOGIN BYPASSRLS                # admin can bypass row level security
>     comment: role for object creation
>     groups: [dbrole_readwrite,pg_monitor,pg_signal_backend]
>
>   # NOTE: replicator, monitor, admin password are overwritten by separated config entry
>   - username: postgres                        # reset dbsu password to NULL (if dbsu is not postgres)
>     options: SUPERUSER LOGIN
>     comment: system superuser
>
>   - username: replicator
>     options: REPLICATION LOGIN
>     groups: [pg_monitor, dbrole_readonly]
>     comment: system replicator
>
>   - username: dbuser_monitor
>     options: LOGIN CONNECTION LIMIT 10
>     comment: system monitor user
>     groups: [pg_monitor, dbrole_readonly]
>
>   - username: dbuser_admin
>     options: LOGIN BYPASSRLS
>     comment: system admin user
>     groups: [dbrole_admin]
>
>   - username: dbuser_stats
>     password: DBUser.Stats
>     options: LOGIN
>     comment: business read-only user for statistics
>     groups: [dbrole_readonly]
>
>
> # object created by dbsu and admin will have their privileges properly set
> pg_default_privilegs:
>   - GRANT USAGE                         ON SCHEMAS   TO dbrole_readonly
>   - GRANT SELECT                        ON TABLES    TO dbrole_readonly
>   - GRANT SELECT                        ON SEQUENCES TO dbrole_readonly
>   - GRANT EXECUTE                       ON FUNCTIONS TO dbrole_readonly
>   - GRANT INSERT, UPDATE, DELETE        ON TABLES    TO dbrole_readwrite
>   - GRANT USAGE,  UPDATE                ON SEQUENCES TO dbrole_readwrite
>   - GRANT TRUNCATE, REFERENCES, TRIGGER ON TABLES    TO dbrole_admin
>   - GRANT CREATE                        ON SCHEMAS   TO dbrole_admin
>   - GRANT USAGE                         ON TYPES     TO dbrole_admin
>
> # schemas
> pg_default_schemas: [monitor]
>
> # extension
> pg_default_extensions:
>   - { name: 'pg_stat_statements',  schema: 'monitor' }
>   - { name: 'pgstattuple',         schema: 'monitor' }
>   - { name: 'pg_qualstats',        schema: 'monitor' }
>   - { name: 'pg_buffercache',      schema: 'monitor' }
>   - { name: 'pageinspect',         schema: 'monitor' }
>   - { name: 'pg_prewarm',          schema: 'monitor' }
>   - { name: 'pg_visibility',       schema: 'monitor' }
>   - { name: 'pg_freespacemap',     schema: 'monitor' }
>   - { name: 'pg_repack',           schema: 'monitor' }
>   - name: postgres_fdw
>   - name: file_fdw
>   - name: btree_gist
>   - name: btree_gin
>   - name: pg_trgm
>   - name: intagg
>   - name: intarray
>
> # postgres host-based authentication rules
> pg_hba_rules:
>   - title: allow meta node password access
>     role: common
>     rules:
>       - host    all     all                         10.10.10.10/32      md5
>
>   - title: allow intranet admin password access
>     role: common
>     rules:
>       - host    all     +dbrole_admin               10.0.0.0/8          md5
>       - host    all     +dbrole_admin               172.16.0.0/12       md5
>       - host    all     +dbrole_admin               192.168.0.0/16      md5
>
>   - title: allow intranet password access
>     role: common
>     rules:
>       - host    all             all                 10.0.0.0/8          md5
>       - host    all             all                 172.16.0.0/12       md5
>       - host    all             all                 192.168.0.0/16      md5
>
>   - title: allow local read-write access (local production user via pgbouncer)
>     role: common
>     rules:
>       - local   all     +dbrole_readwrite                               md5
>       - host    all     +dbrole_readwrite           127.0.0.1/32        md5
>
>   - title: allow read-only user (stats, personal) password directly access
>     role: replica
>     rules:
>       - local   all     +dbrole_readonly                               md5
>       - host    all     +dbrole_readonly           127.0.0.1/32        md5
> pg_hba_rules_extra: []
>
> # pgbouncer host-based authentication rules
> pgbouncer_hba_rules:
>   - title: local password access
>     role: common
>     rules:
>       - local  all          all                                     md5
>       - host   all          all                     127.0.0.1/32    md5
>
>   - title: intranet password access
>     role: common
>     rules:
>       - host   all          all                     10.0.0.0/8      md5
>       - host   all          all                     172.16.0.0/12   md5
>       - host   all          all                     192.168.0.0/16  md5
> pgbouncer_hba_rules_extra: []
> ```
>
> **数据库模板**
>
> * [pg-init-template.sql](https://github.com/pgsty/pigsty/blob/v0.5.0/roles/postgres/templates/pg-init-template.sql) 用于初始化 `template1` 数据的脚本模板
> * [pg-init-business.sql](https://github.com/pgsty/pigsty/blob/v0.5.0/roles/postgres/templates/pg-init-business.sql) 用于初始化其他业务数据库的脚本模板
>
>
> **权限模型**
>
> v0.5 改善了默认的权限模型，主要是针对单实例多租户的场景进行优化，并收紧权限控制。
>
> * 撤回了普通业务用户对非所属数据库的默认 `CONNECT` 权限
> * 撤回了非管理员用户对所属数据库的默认 `CREATE` 权限
> * 撤回了所有用户在 `public` 模式下的默认创建权限。
>
>
> **供给方式**
>
> 原先 Pigsty 采用直接拷贝 Grafana 自带的 grafana.db 的方式完成监控系统的初始化。
> 这种方式虽然简单粗暴管用，但不适合进行精细化的版本控制管理。在 v0.5 中，Pigsty 采用了 Grafana API 完成了监控系统面板供给的工作。
> 您所需的就是在 `grafana_url` 中填入带有用户名密码的 Grafana URL。
> 因此，监控系统可以背方便地添加至已有的 Grafana 中。



----------------

## v0.4.0

第二个公开测试版 v0.4 现已正式发行！

> [!DETAILS]-
> **监控系统**
>
> Pigsty v0.4 对监控系统进行了整体升级改造，精心挑选了10个面板作为标准的 Pigsty 开源内容。同时，针对 Grafana 7.3的不兼容升级进行了大量适配改造工作。使用升级的 `pg_exporter v0.3.1` 作为默认指标导出器，调整了监控报警规则的监控面板连接。
>
>
> **Pigsty 开源版**
>
> Pigsty 开源版选定了以下10个 Dashboard 作为开源内容。其他 Dashboard 作为可选的商业支持内容提供。
>
> * PG Overview
> * PG Cluster
> * PG Service
> * PG Instance
> * PG Database
> * PG Query
> * PG Table
> * PG Table Catalog
> * PG Table Detail
> * Node
>
> 尽管进行了少量阉割，这10个监控面板所涵盖的内容仍然可以吊打所有同类软件。
>
> **软件升级**
>
> Pigsty v0.4 进行了大量软件适配工作，包括：
>
> * Upgrade to PostgreSQL 13.1, Patroni 2.0.1-4, add citus to repo.
> * Upgrade to [`pg_exporter 0.3.1`](https://github.com/Vonng/pg_exporter/releases/tag/v0.3.1)
> * Upgrade to Grafana 7.3, Ton's of compatibility work
> * Upgrade to prometheus 2.23, with new UI as default
> * Upgrade to consul 1.9
>
> **其他改进**
>
> * Update prometheus alert rules
> * Fix alertmanager info links
> * Fix bugs and typos.
> * add a simple backup script
>
> **离线安装包**
>
> * v0.4 的离线安装包（CentOS 7.8）已经可以从 Github 下载：[pkg.tgz](https://github.com/pgsty/pigsty/releases/download/v0.4.0/pkg.tgz)



----------------

## v0.3.0

首个 Pigsty 公开测试版本现在已经释出！

> [!DETAILS]-
> **监控系统**
>
> Pigsty v0.3 包含以下8个监控面板作为开源内容：
> * PG Overview
> * PG Cluster
> * PG Service
> * PG Instance
> * PG Database
> * PG Table Overview
> * PG Table Catalog
> * Node
>
> **离线安装包**
>
> * v0.3 离线安装包（CentOS 7.8）已经可以从 Github 下载：[pkg.tgz](https://github.com/pgsty/pigsty/releases/download/v0.3.0/pkg.tgz)
