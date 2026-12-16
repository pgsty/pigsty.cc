---
title: "软件清单"
icon: fas fa-list
description: Infra 仓库中可用的软件清单
weight: 5441
---

截至 2026 年 12 月 16 日，中国与全球的 APT、YUM 索引在 x86_64 和 ARM64 上均提供 `pig` 的 `1.14.0-1PGSTY` 包。要安装独立发布的 [**PIG 1.14.1**](https://pig.pgsty.com/zh/release/pig-1.14.1/)，请使用 [**安装脚本**](https://pig.pgsty.com/zh/install/#script-installation)。已有 RPM 或 DEB 安装可执行 `sudo pig update -v 1.14.1`，再用 `pig version` 核对版本。

12 月 12 日已在本地 APT 和 YUM 仓库更新 12 个软件包，覆盖 amd64 和 arm64，待 CDN 发布。版本栏保留公开索引版本，备注列出本地版本。[12 月 12 日变更日志](/docs/repo/infra/log/#2026-12-12)

版本表以 12 月 11 日晚中国和全球公开 APT、YUM 索引为准。本批 18 个新增包和更新的软件包均覆盖 x86_64 与 ARM64。[**12 月 11 日变更日志**](/docs/repo/infra/log/#2026-12-11)

## 12 月 11 日新增软件包

| 名称                                                                                              | 版本       | 许可证                                                                                                                                         | 备注                                        |
| :------------------------------------------------------------------------------------------------ | :--------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------ |
| [`bifrost-http`](https://github.com/maximhq/bifrost/releases/tag/transports/v2.9.1)               | `2.9.1`    | [Apache-2.0](https://github.com/maximhq/bifrost/blob/0b3f2a6bef7a6fe52f31fd7a7bde524d96a9492e/LICENSE)                                         | 大模型 API 网关 |
| [`cli-proxy-api`](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.20)              | `8.1.20`   | [MIT](https://github.com/router-for-me/CLIProxyAPI/blob/v8.1.20/LICENSE)                                                                       | AI 编码工具 API 代理，静态版不加载动态插件。本地已入库 `8.1.23`，待发布 |
| [`doggo`](https://github.com/mr-karan/doggo/releases/tag/v1.4.2)                                  | `1.4.2`    | [GPL-3.0-only](https://github.com/mr-karan/doggo/blob/v1.4.2/LICENSE)                                                                          | DNS 查询工具                                |
| [`gh`](https://github.com/cli/cli/releases/tag/v2.107.0)                                          | `2.107.0`  | [MIT](https://github.com/cli/cli/blob/v2.107.0/LICENSE)                                                                                        | GitHub CLI                                  |
| [`grafana-gcx`](https://github.com/grafana/gcx/releases/tag/v1.10.0)                              | `1.10.0`   | [Apache-2.0](https://github.com/grafana/gcx/blob/v1.10.0/LICENSE)                                                                              | Grafana CLI，在 Debian 上与 `gcx` 冲突      |
| [`herdr`](https://github.com/herdrdev/herdr/releases/tag/v0.9.5)                                  | `0.9.5`    | [Apache-2.0](https://github.com/herdrdev/herdr/blob/v0.9.5/LICENSE)                                                                            | 终端复用器                                  |
| [`magpie-cli`](https://github.com/yetone/magpie-releases/releases/tag/v0.1.5560)                  | `0.1.5560` | [MIT](https://github.com/yetone/magpie/blob/f515e78efb658a4d071c44f4d70742da10283633/LICENSE)                                                  | 模型服务商管理工具，命令为 `magpie`         |
| [`mcp-grafana`](https://github.com/grafana/mcp-grafana/releases/tag/v2.7.0)                       | `2.7.0`    | [Apache-2.0](https://github.com/grafana/mcp-grafana/blob/v2.7.0/LICENSE)                                                                       | Grafana MCP 服务                            |
| [`nexttrace`](https://github.com/nxtrace/nexttrace-debs/releases/tag/v1.7.7)                      | `1.7.7`    | [GPL-3.0-only](https://github.com/nxtrace/NTrace-core/blob/c720017216b961111e36c366dde7bfb1a906c939/LICENSE)                                   | 网络路径探测                                |
| [`obi`](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v1.0.1) | `1.0.1`    | [Apache-2.0](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/v1.0.1/LICENSE)                                         | OpenTelemetry eBPF 探针，需内核 BTF         |
| [`packslip`](https://github.com/jdx/packslip/releases/tag/v1.12.0)                                | `1.12.0`   | [MIT](https://github.com/jdx/packslip/blob/v1.12.0/LICENSE)                                                                                    | 签名软件包的安装与验证客户端                |
| [`pgfathom`](https://github.com/lvcas-dotcom/pgfathom/releases/tag/v0.2.0)                        | `0.2.0`    | [Apache-2.0](https://github.com/lvcas-dotcom/pgfathom/blob/v0.2.0/LICENSE)                                                                     | 检测 PostgreSQL 隐式外键                    |
| [`pgvector-filterbench`](https://github.com/lame13/pgvector-filterbench/releases/tag/v0.1.2)      | `0.1.2`    | [Apache-2.0](https://github.com/lame13/pgvector-filterbench/blob/v0.1.2/LICENSE)                                                               | 测试带过滤条件的 pgvector HNSW 召回率       |
| [`sccache`](https://github.com/mozilla/sccache/releases/tag/v0.21.0)                              | `0.21.0`   | [Apache-2.0](https://github.com/mozilla/sccache/blob/v0.21.0/LICENSE)                                                                          | Rust、C 和 C++ 编译缓存                     |
| [`squawk`](https://github.com/sbdchd/squawk/releases/tag/v2.75.0)                                 | `2.75.0`   | [MIT](https://github.com/sbdchd/squawk/blob/v2.75.0/LICENSE-MIT) OR [Apache-2.0](https://github.com/sbdchd/squawk/blob/v2.75.0/LICENSE-APACHE) | PostgreSQL 迁移 SQL 检查                    |
| [`sub2api`](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.28)                             | `0.2.28`   | [LGPL-3.0-or-later](https://github.com/Wei-Shaw/sub2api/blob/v0.2.28/LICENSE)                                                                  | 多用户模型网关，需 PostgreSQL 15+、Redis 7+ |
| [`syft`](https://github.com/anchore/syft/releases/tag/v1.57.2)                                    | `1.57.2`   | [Apache-2.0](https://github.com/anchore/syft/blob/v1.57.2/LICENSE)                                                                             | 生成软件物料清单（SBOM）                    |
| [`waggle`](https://github.com/danielloader/waggle/releases/tag/v0.22.1)                           | `0.22.1`   | [GPL-3.0-only](https://github.com/danielloader/waggle/blob/v0.22.1/LICENSE)                                                                    | 用 SQLite 存储和查看 OTLP 数据              |
{.wide .expand}

## Grafana 技术栈

| 名称                                                                              | 版本     | 许可证                                                                                 | 备注                                |
| :-------------------------------------------------------------------------------- | :------- | :------------------------------------------------------------------------------------- | :---------------------------------- |
| [`grafana`](https://github.com/grafana/grafana/)                                  | `13.4.0` | [AGPLv3](https://github.com/grafana/grafana/blob/main/LICENSE)                         | 开源可观测性与数据可视化平台 |
| [`loki`](https://github.com/grafana/loki)                                         | `3.7.11`  | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | 日志聚合系统 |
| [`promtail`](https://github.com/grafana/loki/releases/tag/v3.6.11)                | `3.6.11` | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | Loki 日志采集代理（EOL）            |
| [`logcli`](https://github.com/grafana/loki/releases/tag/v3.7.11)                   | `3.7.11`  | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | Loki 日志查询命令行客户端 |
| [`loki-canary`](https://github.com/grafana/loki/releases/tag/v3.7.11)              | `3.7.11`  | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | Loki 写入路径健康探针 |
| [`grafana-infinity-ds`](https://github.com/grafana/grafana-infinity-datasource/)  | `4.1.9`  | [Apache-2.0](https://github.com/grafana/grafana-infinity-datasource/blob/main/LICENSE) | 支持 JSON/CSV/XML 等数据源 |
| [`grafana-plugins`](https://github.com/pgsty/infra-pkg/tree/main/grafana-plugins) | `13.3.2` | [Apache-2.0](https://github.com/pgsty/infra-pkg/blob/main/LICENSE)                     | Pigsty 打包的额外面板插件（noarch） |
{.wide .expand}




## Victoria 技术栈

| 名称                                                                                                    | 版本      | 许可证                                                                                           | 备注                                               |
|:--------------------------------------------------------------------------------------------------------|:----------|:-------------------------------------------------------------------------------------------------|:---------------------------------------------------|
| [`victoria-metrics`](https://github.com/VictoriaMetrics/VictoriaMetrics)                                | `1.158.0` | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaMetrics/blob/master/LICENSE)             | 高性能时序数据库，替代 Prometheus                  |
| [`victoria-logs`](https://github.com/VictoriaMetrics/VictoriaLogs)                                      | `1.56.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaLogs/blob/v1.55.0/LICENSE)               | 高性能日志存储与查询引擎 |
| [`victoria-traces`](https://github.com/VictoriaMetrics/VictoriaTraces)                                  | `0.13.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaTraces/blob/master/LICENSE)              | 分布式链路追踪后端                                 |
| [`victoria-metrics-cluster`](https://github.com/VictoriaMetrics/VictoriaMetrics)                        | `1.158.0` | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaMetrics/blob/master/LICENSE)             | VictoriaMetrics 分布式集群版                       |
| [`vmutils`](https://github.com/VictoriaMetrics/VictoriaMetrics)                                         | `1.158.0` | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaMetrics/blob/master/LICENSE)             | VictoriaMetrics 配套命令行工具                     |
| [`vlogscli`](https://github.com/VictoriaMetrics/VictoriaLogs)                                           | `1.56.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaLogs/blob/v1.55.0/LICENSE)               | VictoriaLogs 交互式查询客户端 |
| [`vlagent`](https://github.com/VictoriaMetrics/VictoriaLogs)                                            | `1.56.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaLogs/blob/v1.55.0/LICENSE)               | VictoriaLogs 日志采集代理 |
| [`grafana-victorialogs-ds`](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/)       | `0.36.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/victorialogs-datasource/blob/main/LICENSE)       | VictoriaLogs Grafana 数据源。本地已入库 `0.36.1`，待发布 |
| [`grafana-victoriametrics-ds`](https://github.com/VictoriaMetrics/victoriametrics-datasource/releases/) | `1.0.3`   | [AGPL-3.0-only](https://github.com/VictoriaMetrics/victoriametrics-datasource/blob/main/LICENSE) | VictoriaMetrics Grafana 数据源 |
{.wide .expand}




> [!NOTE] 自行安装使用 victoria grafana 数据源插件时注意
> Pigsty 将 victoria 数据源扩展拆分为特定架构的专用分包，因此如果您选择自行安装这些插件到您自己的 grafana 中使用时，
> 请在 `/etc/grafana/grafana.ini` 中配置以下参数，以允许使用未签名的插件。
>
> ```ini
> allow_loading_unsigned_plugins = victoriametrics-logs-datasource,victoriametrics-metrics-datasource
> ```




## Prometheus 技术栈

| 名称                                                                   | 版本     | 许可证                                                                            | 备注                       |
| :--------------------------------------------------------------------- | :------- | :-------------------------------------------------------------------------------- | :------------------------- |
| [`prometheus`](https://github.com/prometheus/prometheus)               | `3.17.0` | [Apache-2.0](https://github.com/prometheus/prometheus/blob/main/LICENSE)          | 云原生监控系统与时序数据库 |
| [`pushgateway`](https://github.com/prometheus/pushgateway)             | `1.11.4` | [Apache-2.0](https://github.com/prometheus/pushgateway/blob/master/LICENSE)       | 短生命周期任务指标推送网关 |
| [`alertmanager`](https://github.com/prometheus/alertmanager)           | `0.35.1` | [Apache-2.0](https://github.com/prometheus/alertmanager/blob/main/LICENSE)        | 告警管理与通知分发 |
| [`blackbox-exporter`](https://github.com/prometheus/blackbox_exporter) | `0.30.0` | [Apache-2.0](https://github.com/prometheus/blackbox_exporter/blob/master/LICENSE) | 黑盒探测，监控端点可用性 |
{.wide .expand}




## 指标导出器

| 名称                                                                      | 版本     | 许可证                                                                                | 备注                                     |
|:--------------------------------------------------------------------------|:---------|:--------------------------------------------------------------------------------------|:-----------------------------------------|
| [`pg-exporter`](https://github.com/pgsty/pg_exporter)                     | `1.7.2`  | [Apache-2.0](https://github.com/pgsty/pg_exporter/blob/master/LICENSE)                | 高级 Postgres 指标导出器。本地已入库 `1.8.0`，待发布 |
| [`pgbackrest-exporter`](https://github.com/woblerr/pgbackrest_exporter)   | `0.25.0` | [MIT](https://github.com/woblerr/pgbackrest_exporter/blob/master/LICENSE)             | 固定提交与 vendor 依赖构建，双架构可复现 |
| [`node-exporter`](https://github.com/prometheus/node_exporter)            | `1.13.1` | [Apache-2.0](https://github.com/prometheus/node_exporter/blob/master/LICENSE)         | 导出 Linux 节点指标  |
| [`keepalived-exporter`](https://github.com/mehdy/keepalived-exporter)     | `1.7.1`  | [GPL-3.0](https://github.com/mehdy/keepalived-exporter/blob/master/LICENSE)           | 导出 keepalived/VIP 指标                 |
| [`nginx-exporter`](https://github.com/nginxinc/nginx-prometheus-exporter) | `1.5.4`  | [Apache-2.0](https://github.com/nginxinc/nginx-prometheus-exporter/blob/main/LICENSE) | 导出 nginx 指标 |
| [`zfs-exporter`](https://github.com/waitingsong/zfs_exporter/releases/)   | `3.8.1`  | [MIT](https://github.com/waitingsong/zfs_exporter/blob/main/LICENSE)                  | 导出 zfs 指标                            |
| [`mysqld-exporter`](https://github.com/prometheus/mysqld_exporter)        | `0.21.0` | [Apache-2.0](https://github.com/prometheus/mysqld_exporter/blob/main/LICENSE)         | 导出 mysql 指标                          |
| [`redis-exporter`](https://github.com/oliver006/redis_exporter)           | `1.99.0` | [MIT](https://github.com/oliver006/redis_exporter/blob/master/LICENSE)                | 导出 redis 指标                          |
| [`kafka-exporter`](https://github.com/danielqsj/kafka_exporter)           | `1.12.0` | [Apache-2.0](https://github.com/danielqsj/kafka_exporter/blob/master/LICENSE)         | 导出 kafka 指标 |
| [`jmx-exporter`](https://github.com/prometheus/jmx_exporter)              | `1.7.0`  | [Apache-2.0](https://github.com/prometheus/jmx_exporter/blob/main/LICENSE)            | 导出 JVM 指标（noarch）                  |
| [`mongodb-exporter`](https://github.com/percona/mongodb_exporter)         | `0.55.0` | [Apache-2.0](https://github.com/percona/mongodb_exporter/blob/main/LICENSE)           | 导出 mongodb 指标                        |
| [`mtail`](https://github.com/jaqx0r/mtail)                                | `3.5.0` | [Apache-2.0](https://github.com/jaqx0r/mtail/blob/main/LICENSE)                       | 分析日志并生成指标 |
| [`vector`](https://github.com/vectordotdev/vector/releases)               | `0.63.0` | [MPL-2.0](https://github.com/vectordotdev/vector/blob/master/LICENSE)                 | 多功能日志收集器 |
{.wide .expand}




## 对象存储

| 名称                                                    | 版本                 | 许可证                                                                                  | 备注                                                  |
|:--------------------------------------------------------|:---------------------|:----------------------------------------------------------------------------------------|:------------------------------------------------------|
| [`silo`](https://github.com/pgsty/silo)                 | `20261207070000.0.0` | [AGPLv3](https://github.com/pgsty/silo/blob/main/LICENSE)                               | Pigsty 维护的开源 S3 兼容对象存储服务器               |
| [`silo-console`](https://github.com/pgsty/silo-console) | `2.8.2` | [AGPLv3](https://github.com/pgsty/silo-console/blob/v2.8.2/LICENSE)                     | 独立 S3 管理控制台，官方原生包                        |
| [`kes`](https://github.com/pgsty/kes)                   | `20261207070000.0.0` | [AGPL-3.0-only](https://github.com/pgsty/kes/blob/RELEASE.2026-12-07T07-00-00Z/LICENSE) | SILO 密钥管理服务                                     |
| [`mcli`](https://github.com/pgsty/mc)                   | `20261207070000.0.0` | [AGPLv3](https://github.com/pgsty/mc/blob/main/LICENSE)                                 | S3 命令行客户端                                       |
| [`rustfs`](https://github.com/rustfs/rustfs)            | `1.0.7`              | [Apache-2.0](https://github.com/rustfs/rustfs/blob/main/LICENSE)                        | 仓库保留软件包；非 MINIO 模块后端 |
| [`garage`](https://git.deuxfleurs.fr/Deuxfleurs/garage) | `2.6.0`              | [AGPL-3.0](https://git.deuxfleurs.fr/Deuxfleurs/garage/src/branch/main/LICENSE)         | 轻量级 S3                                             |
| [`seaweedfs`](https://github.com/seaweedfs/seaweedfs)   | `4.57`               | [Apache-2.0](https://github.com/seaweedfs/seaweedfs/blob/master/LICENSE)                | 小文件 S3 |
| [`rclone`](https://github.com/rclone/rclone/)           | `1.76.1`             | [MIT](https://github.com/rclone/rclone/blob/master/COPYING)                             | S3 命令行工具                                         |
| [`restic`](https://github.com/restic/restic)            | `0.20.0`             | [BSD-2](https://github.com/restic/restic/blob/master/LICENSE)                           | 备份工具                          |
| [`juicefs`](https://github.com/juicedata/juicefs)       | `1.4.2`              | [Apache-2.0](https://github.com/juicedata/juicefs/blob/main/LICENSE)                    | S3 上的文件系统                                       |
{.wide .expand}




> [!NOTE] SILO 已正式替换 MinIO
> [`silo`](https://github.com/pgsty/silo) 与 [`mcli`](https://github.com/pgsty/mc) 是 Pigsty 维护的服务端与客户端。从 2026-08-06 起，软件包、二进制与 systemd 服务名均使用 `silo`；S3/Admin API、`/minio/*` 路由、`MINIO_*` 环境变量与磁盘格式保持兼容。



## Kubernetes

| 名称                                                                      | 版本     | 许可证                                                          | 备注                                                     |
| :------------------------------------------------------------------------ | :------- | :-------------------------------------------------------------- | :------------------------------------------------------- |
| [`k3s`](https://github.com/k3s-io/k3s)                                    | `1.37.3` | [Apache-2.0](https://github.com/k3s-io/k3s/blob/master/LICENSE) | 轻量级 Kubernetes，上游 `v1.37.3+k3s1`；打包修订 1PGSTY |
| [`k3s-images`](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1) | `1.37.3` | 多种许可证                                                      | 与 `k3s` 精确匹配的双架构离线系统镜像包；打包修订 1PGSTY |
{.wide .expand}




## 数据库

PostgreSQL 相关工具、数据库管理系统和其他实用程序

| 名称                                                        | 版本     | 许可证                                                                             | 备注                  |
|-------------------------------------------------------------|----------|------------------------------------------------------------------------------------|-----------------------|
| [`etcd`](https://github.com/etcd-io/etcd)                   | `3.7.4`  | [Apache-2.0](https://github.com/etcd-io/etcd/blob/main/LICENSE)                    | 容错分布式协调服务 |
| [`kafka`](https://github.com/apache/kafka)                  | `4.4.0`  | [Apache-2.0](https://github.com/apache/kafka/blob/trunk/LICENSE)                   | 消息队列              |
| [`duckdb`](https://github.com/duckdb/duckdb)                | `2.0.1`  | [MIT](https://github.com/duckdb/duckdb/blob/main/LICENSE)                          | 嵌入式 OLAP |
| [`ferretdb`](https://github.com/FerretDB/FerretDB)          | `2.7.0`  | [Apache-2.0](https://github.com/FerretDB/FerretDB/blob/main/LICENSE)               | 基于 PG 的 MongoDB    |
| [`tigerbeetle`](https://github.com/tigerbeetle/tigerbeetle) | `0.18.1` | [Apache-2.0](https://github.com/tigerbeetle/tigerbeetle/blob/main/LICENSE)         | 金融 OLTP |
| [`ivorysql`](https://github.com/IvorySQL/IvorySQL)          | `6.0` | [Apache-2.0](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/LICENSE) | 基于 PostgreSQL 19.0，兼容 Oracle。DEB 为 `ivorysql-6`，RPM 为 `ivorysql6` |
{.wide .expand}




## 工具

Pig 包管理器、PostgreSQL 工具和其他数据库相关实用程序

| 名称                                                                                    | 版本            | 许可证                                                                                  | 备注                                                                                                  |
|:----------------------------------------------------------------------------------------|:----------------|:----------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------|
| [`pig`](https://github.com/pgsty/pig)                                                   | `1.14.0`        | [Apache-2.0](https://github.com/pgsty/pig/blob/main/LICENSE)                            | PG 包管理器 |
| [`sow`](https://github.com/pgsty/sow)                                                   | `0.9.1`         | [Apache-2.0](https://github.com/pgsty/sow/blob/main/LICENSE)                            | 软件仓库构建与发布工具。本地已入库 `0.10.0`，待发布 |
| [`barn`](https://github.com/pgsty/barn)                                                 | `1.6.0`         | [Apache-2.0](https://github.com/pgsty/barn/blob/v1.6.0/LICENSE)                         | 虚拟机管理工具（稳定版） |
| [`openbao`](https://github.com/openbao/openbao)                                         | `2.7.3`         | [MPL-2.0](https://github.com/openbao/openbao/blob/main/LICENSE)                         | 开源密钥与机密管理系统                                                            |
| [`opentofu`](https://github.com/opentofu/opentofu)                                      | `1.13.11`       | [MPL-2.0](https://github.com/opentofu/opentofu/blob/main/LICENSE)                       | 开源基础设施即代码工具 |
| [`vip-manager`](https://github.com/cybertec-postgresql/vip-manager)                     | `5.1.0`         | [BSD-2](https://github.com/cybertec-postgresql/vip-manager/blob/master/LICENSE)         | 将 L2 VIP 绑定到 PG 主节点                                                                            |
| [`pg-hardstorage`](https://github.com/cybertec-postgresql/pg_hardstorage)               | `1.7.2`         | [Apache-2.0](https://github.com/cybertec-postgresql/pg_hardstorage/blob/main/LICENSE)   | 基于连续 WAL 流的 PostgreSQL 备份工具                                                                 |
| [`pgext`](https://github.com/pgsty/pgext)                                               | `1.10.0`         | [Apache-2.0](https://github.com/pgsty/pgext/blob/v1.9.2/LICENSE)                        | PostgreSQL 扩展目录 CLI 与 Web 应用；上游原生包 |
| [`pgschema`](https://github.com/pgplex/pgschema)                                        | `2.0.1`        | [Apache-2.0](https://github.com/pgplex/pgschema/blob/main/LICENSE)                      | Terraform 风格的声明式 PG 模式迁移 CLI                                                                |
| [`pgstream`](https://github.com/xataio/pgstream)                                        | `1.6.0`         | [Apache-2.0](https://github.com/xataio/pgstream/blob/main/LICENSE)                      | PostgreSQL 复制与 DDL 变更；固定提交源码构建。本地已入库 `1.7.0`，待发布 |
| [`pgbot`](https://github.com/pgrundev/pgbot)                                            | `0.11.1`        | [Apache-2.0](https://github.com/pgrundev/pgbot/blob/v0.11.1/LICENSE)                    | PostgreSQL 诊断与 JSON/MCP（beta）                                                |
| [`pgterm`](https://github.com/pgrundev/pgterm)                                          | `0.4.0`         | [Apache-2.0](https://github.com/pgrundev/pgterm/blob/v0.4.0/LICENSE)                    | PostgreSQL 终端工作台，配套 pgbot（beta）                                                             |
| [`pggo`](https://github.com/pgrundev/pggo)                                              | `0.1.1`         | [MIT](https://github.com/pgrundev/pggo/blob/v0.1.1/LICENSE)                             | 面向脚本与 Agent 的 JSON SQL CLI                                                                      |
| [`pgsync`](https://github.com/pgrundev/pgsync)                                          | `0.1.1`         | [Apache-2.0](https://github.com/pgrundev/pgsync/blob/v0.1.1/LICENSE)                    | PostgreSQL 快照与 CDC（beta）                                                                         |
| [`pg-timetable`](https://github.com/cybertec-postgresql/pg_timetable)                   | `7.1.0`         | [PostgreSQL](https://github.com/cybertec-postgresql/pg_timetable/blob/master/LICENSE)   | PostgreSQL 高级调度                                                                                   |
| [`timescaledb-tools`](https://github.com/timescale/timescaledb-tune)                    | `0.19.1-3PGSTY` | [Apache-2.0](https://github.com/timescale/timescaledb-tune/blob/main/LICENSE)           | tune 0.19.1 + parallel-copy 0.14.1                                                                    |
| [`timescaledb-event-streamer`](https://github.com/noctarius/timescaledb-event-streamer) | `0.20.0`        | [Apache-2.0](https://github.com/noctarius/timescaledb-event-streamer/blob/main/LICENSE) | timescaledb 超表 CDC                                                                                  |
| [`tigerfs`](https://github.com/timescale/tigerfs)                                       | `0.7.0`         | [MIT](https://github.com/timescale/tigerfs/blob/main/LICENSE)                           | 将 PostgreSQL 挂载为文件系统                                                                          |
| [`dblab`](https://github.com/danvergara/dblab)                                          | `0.55.3`        | [MIT](https://github.com/danvergara/dblab/blob/main/LICENSE)                            | 多数据库命令行工具 |
| [`rainfrog`](https://github.com/achristmascarl/rainfrog)                                | `0.4.7`         | [MIT](https://github.com/achristmascarl/rainfrog/blob/main/LICENSE)                     | Postgres 终端数据库管理工具                                                                           |
| [`sql-studio`](https://github.com/frectonz/sql-studio)                                  | `0.1.54`        | [MIT](https://github.com/frectonz/sql-studio/blob/main/LICENSE)                         | 终端 SQL 数据库浏览器                                                             |
| [`sqlcmd`](https://github.com/microsoft/go-sqlcmd)                                      | `1.11.0`        | [MIT](https://github.com/microsoft/go-sqlcmd/blob/main/LICENSE)                         | MS SQL Server 数据库客户端                                                        |
| [`asciinema`](https://github.com/asciinema/asciinema)                                   | `3.2.1`         | [GPL-3.0](https://github.com/asciinema/asciinema/blob/main/LICENSE)                     | 终端会话录制与回放工具                                                                                |
| [`pev2`](https://github.com/dalibo/pev2)                                                | `1.25.0`        | [PostgreSQL](https://github.com/dalibo/pev2/blob/master/LICENSE.md)                     | PostgreSQL 执行计划可视化工具 2                                                                       |
| [`sealos`](https://github.com/labring/sealos/releases/tag/v5.0.1)                       | `5.0.1`         | [Apache-2.0](https://github.com/labring/sealos/blob/v5.0.1/LICENSE)                     | 永久锁定，不再更新；2PGSTY 本地重打包；历史 5.1.1 已清理；APT／DNF 默认选择锁定版 |
| [`v2ray`](https://github.com/v2fly/v2ray-core)                                          | `5.53.0`        | [MIT](https://github.com/v2fly/v2ray-core/blob/master/LICENSE)                          | 构建代理以绕过网络限制                                                                                |
| [`xray`](https://github.com/XTLS/Xray-core)                                             | `26.11.9`       | [MPL-2.0](https://github.com/XTLS/Xray-core/blob/main/LICENSE)                          | 新一代代理核心，支持更强路由与传输协议                                                                |
| [`gost`](https://github.com/ginuerzh/gost)                                              | `2.12.0`        | [MIT](https://github.com/ginuerzh/gost/blob/master/LICENSE)                             | Go 编写的通用隧道与代理工具                                                                           |
| [`sabiql`](https://github.com/riii111/sabiql)                                           | `3.3.0`         | [MIT](https://github.com/riii111/sabiql/blob/main/LICENSE)                              | 现代化 SQL 客户端（PostgreSQL/MySQL） |
| [`postgrest`](https://github.com/PostgREST/postgrest)                                   | `16.8.0`          | [MIT](https://github.com/PostgREST/postgrest/blob/main/LICENSE)                         | PostgreSQL RESTful API 服务器（PG 14+） |
| [`npgsqlrest`](https://github.com/NpgsqlRest/NpgsqlRest)                                | `4.2.0`         | [MIT](https://github.com/NpgsqlRest/NpgsqlRest/blob/v4.2.0/LICENSE)                     | .NET PostgreSQL REST API 生成器 |
| [`caddy`](https://github.com/caddyserver/caddy)                                         | `2.11.9`        | [Apache-2.0](https://github.com/caddyserver/caddy/blob/master/LICENSE)                  | 自动 HTTPS 的 Web 服务器                                                                              |
| [`lego`](https://github.com/go-acme/lego/releases/tag/v5.9.0) | `5.10.0` | [MIT](https://github.com/go-acme/lego/blob/v5.9.0/LICENSE) | 用于申请和续期 TLS 证书的 ACME 客户端。本地已入库 `5.10.2`，待发布 |
| [`wg`](https://git.zx2c4.com/wireguard-tools/tag/?h=v1.0.20260223) | `1.0.20260223-1PGSTY` | [GPL-2.0-only](https://git.zx2c4.com/wireguard-tools/tree/COPYING?h=v1.0.20260223) | WireGuard 用户态工具，与 `wireguard-tools` 冲突。两种架构均已入库。 |
| [`hugo`](https://github.com/gohugoio/hugo)                                              | `0.172.0`       | [Apache-2.0](https://github.com/gohugoio/hugo/blob/master/LICENSE)                      | 快速静态网站生成器。本地已入库 `0.172.1`，待发布 |
| [`cloudflared`](https://github.com/cloudflare/cloudflared)                              | `2026.12.0`     | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/master/LICENSE)             | Cloudflare 隧道客户端 |
| [`headscale`](https://github.com/juanfont/headscale)                                    | `0.29.8`        | [BSD-3](https://github.com/juanfont/headscale/blob/main/LICENSE)                        | 自托管 Tailscale 控制服务器                                                                           |
| [`tailcat`](https://github.com/tailscale/tailcat)                                       | `0.8.0`         | [BSD-3](https://github.com/tailscale/tailcat/blob/main/LICENSE)                         | 无需控制平面的 Tailscale 数据平面 netcat 工具                                                         |
| [`stalwart`](https://github.com/stalwartlabs/stalwart)                                  | `1.2.1`         | [AGPLv3](https://github.com/stalwartlabs/stalwart/blob/main/LICENSE)                    | 邮件与协作服务器；0.16.x 升级需迁移数据库；1.2.3 已构建，含 SELv2 Enterprise 组件，暂缓入库，待确认分发授权 |
| [`maddy`](https://github.com/foxcpp/maddy)                                              | `0.9.8`         | [GPL-3.0](https://github.com/foxcpp/maddy/blob/master/LICENSE)                          | 轻量化邮件服务器                                                                  |
{.wide .expand}




## AI

AI Agent，MCP 工具箱，编码 IDE，Python/Go/Node 工具……

| 名称                                                       | 版本            | 许可证                                                                     | 备注                                                                                                                |
|:-----------------------------------------------------------|:----------------|:---------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------|
| [`claude-code`](https://github.com/anthropics/claude-code) | `2.1.345`       | [Proprietary](https://www.anthropic.com/legal/terms)                       | Anthropic 官方原生包；dist 保留上游原包，仓库 RPM 副本已签署 PGSTY 签名；旧 `claude` 需迁移包名。本地已入库 `2.1.346`，待发布 |
| [`opencode`](https://github.com/anomalyco/opencode)        | `1.19.6-1PGSTY` | [MIT](https://github.com/anomalyco/opencode/blob/main/LICENSE)             | 终端 AI 编程助手。本地已入库 `2.5.1`，待发布 |
| [`codex`](https://github.com/openai/codex)                 | `0.177.1`       | [Apache-2.0](https://github.com/openai/codex/blob/main/LICENSE)            | OpenAI 代理编程工具。本地已入库 `0.177.3`，待发布 |
| [`pi-coding-agent`](https://github.com/earendil-works/pi)  | `1.9.1`         | [MIT](https://github.com/earendil-works/pi/blob/v1.8.0/LICENSE)            | 可扩展终端编程助手。本地已入库 `1.10.0`，待发布 |
| [`crush`](https://github.com/charmbracelet/crush)          | `1.0.0`       | [FSL-1.1-MIT](https://github.com/charmbracelet/crush/blob/main/LICENSE.md) | Charm 出品的终端 AI 代理编程助手 |
| [`agentsview`](https://github.com/kenn-io/agentsview)      | `0.51.0`        | [MIT](https://github.com/kenn-io/agentsview/blob/main/LICENSE)             | 在终端中浏览与回放 AI 编码代理轨迹 |
| [`t3code`](https://github.com/pingdotgg/t3code)            | `0.1.15`        | [MIT](https://github.com/pingdotgg/t3code/blob/v0.1.15/LICENSE)            | T3 Code 桌面。双架构 RPM 和官方 amd64 DEB 要求 glibc 2.34+。官方 arm64 DEB、KDE 截图工具及 arm64 Cursor 沙箱要求 2.39+ |
| [`orca-ide`](https://github.com/stablyai/orca)             | `1.4.305` | [MIT](https://github.com/stablyai/orca/blob/v1.4.301/LICENSE)              | Orca 桌面；双架构官方 DEB/RPM。本地已入库 `1.4.307`，待发布 |
| [`code`](https://code.visualstudio.com/)                   | `1.150.0`       | [Microsoft](https://code.visualstudio.com/license)                         | Visual Studio Code 编辑器 |
| [`code-server`](https://github.com/coder/code-server)      | `4.150.0` | [MIT](https://github.com/coder/code-server/blob/main/LICENSE)              | 浏览器中的 VS Code |
| [`mcp-toolbox`](https://github.com/googleapis/mcp-toolbox) | `1.20.0`        | [Apache-2.0](https://github.com/googleapis/mcp-toolbox/blob/main/LICENSE)  | Google 数据库 MCP 服务器 |
| [`uv`](https://github.com/astral-sh/uv)                    | `0.13.14`       | [MIT](https://github.com/astral-sh/uv/blob/main/LICENSE-MIT)               | 新一代 Python 包管理器 |
| [`golang`](https://golang.org/)                            | `1.27.5`        | [BSD-3](https://github.com/golang/go/blob/master/LICENSE)                  | Go 编译器                                                                                                           |
| [`nodejs`](https://nodejs.org/)                            | `26.15.0`       | [MIT/Mixed](https://github.com/nodejs/node/blob/main/LICENSE)              | Node.js 26 LTS 服务端 JavaScript 运行时 |
{.wide .expand}




## 构建工具链

| 名称              | 版本     | 备注                                         |
|-------------------|----------|----------------------------------------------|
| `rust-toolchain` | `1.100.1` | 当前 Rust 工具链；私有前缀 |
| `cargo-pgrx-0191` | `0.19.1` | 保留的精确版本槽                             |
| `cargo-pgrx-0192` | `0.19.2` | 新增精确版本槽，EL8 原生构建                 |
| `cargo-pgrx-0193` | `0.19.3` | 新增精确版本槽，保留 0191/0192；EL8 原生构建 |
| `cargo-pgrx-0194` | `0.19.4` | Rust >= 1.96.0；PG13–19 |
| `cargo-pgrx-0195` | `0.19.5` | Rust >= 1.96.0, PG13–19 |
| `cargo-pgrx-0200` | `0.20.0` | Rust >= 1.99.1；PG15–19 |
| `cargo-pgrx-0201` | `0.20.1` | Rust >= 1.99.1, PG15–19 |
{.wide .expand}
