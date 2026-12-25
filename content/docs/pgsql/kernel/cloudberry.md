---
title: Cloudberry
weight: 2113
description: 使用 Pigsty 管理 Cloudberry 节点、安装内核包，并按需接入已有协调节点的监控。
icon: fas fa-leaf
module: [PGSQL]
categories: [概念]
---

[Cloudberry](https://cloudberry.apache.org/) 是一个源自 Greenplum 社区的开源 MPP 数据仓库内核，适合大规模并行分析场景。


--------

## 概览

Pigsty v4.7 提供 Cloudberry 软件包。受支持平台的 `node_id` 变量将 `gpsql` 模式的二进制目录映射到 `/usr/cloudberry`。

- 内核包名：`cloudberry`
- 模式标识：`pg_mode: gpsql`
- 角色标识：`gp_role: master | segment`
- 内核版本为 Apache Cloudberry 2.2.0-incubating，基于 PostgreSQL 14.10，构建号为 `13d3c58eaa0`。
- EL10 主包版本为 `2.2.0-1PGSTY.el10`，Debian 13 主包版本为 `2.2.0-1PGSTY~trixie`。
- 默认二进制目录：`/usr/cloudberry`

[**完整版本字符串**](/docs/pgsql/kernel/#cloudberry) · [**Cloudberry 2.2.0-incubating 中文手册**](https://doc.pg.center/cloudberry/zh/v2.2/)

Pigsty 可负责软件包交付和主机管理。数据库监控需要按目标版本验证采集查询。
对于 MPP 集群初始化、扩容、重平衡和上游专有运维动作，仍建议使用 Cloudberry 官方工具链完成。

> 当前 Pigsty 仓库同时提供 DEB 与 RPM 的 `cloudberry`、`cloudberry-backup`、`cloudberry-pxf` 包。


--------

## 安装

先将目标主机纳入 [NODE](/docs/node/) 管理，确认启用的软件仓库提供目标架构的 `cloudberry` 包。下面用一个单独的清单组限定安装范围。

```yaml
# 合并到 all.children
cb-nodes:
  hosts:
    10.10.10.10: { nodename: cb-mdw-1 }
    10.10.10.11: { nodename: cb-sdw-1 }
    10.10.10.12: { nodename: cb-sdw-2 }
  vars:
    node_cluster: cb
    node_packages: [ cloudberry ]
```

```bash
./node.yml -i pigsty.yml -l cb-nodes -t node_pkg_extra --list-hosts
./node.yml -i pigsty.yml -l cb-nodes -t node_pkg_extra
```

`node_pkg_extra` 安装或更新 `node_packages` 中列出的软件包。这里仅安装主包。已有集群请先确认包版本及升级计划，保留原有的部署和初始化方式。


--------

## 配置

[`gp_role`](/docs/pgsql/param/#gp_role) 中的 `master` 和 `segment` 分别表示协调节点和数据节点。v4.7 开源版的 `pgsql.yml` 不会根据这些标签创建 MPP 拓扑。[`pg_instances`](/docs/pgsql/param/#pg_instances) 是预留参数，不能用来部署一台主机上的多个 segment。旧示例中的 `pg_preflight_skip` 也不能跳过身份校验。

接入已有集群时，可以先在 INFRA 节点为协调节点配置独立的 [远程采集器](/docs/pgsql/monitor/#监控rds)。以下片段假定协调节点监听 `10.10.10.10:5432`，INFRA 节点的 `20001` 端口空闲。

```yaml
# 合并到 all.children.infra.vars，保留已有的采集器
pg_exporters:
  20001: { pg_cluster: cb-mdw, pg_seq: 1, pg_host: 10.10.10.10, pg_port: 5432 }
```

先确认监控账号、连接参数和采集 SQL 适用于目标版本，再执行 `./pgsql-monitor.yml -i pigsty.yml -l infra -e clsname=cb-mdw`。此步骤仅配置采集器与监控目标。直接采集 segment 时还需按上游要求配置 utility 模式并验证权限。


--------

## 客户端访问

对业务侧来说，Cloudberry 仍然暴露 PostgreSQL 线缆协议，绝大多数兼容 PostgreSQL 的客户端、驱动与 BI 工具都可以接入。

但需要注意：

- 应用与分析查询应连接到 master / coordinator，而不是直接访问 segment 节点。
- segment 节点更适合承载数据与计算分片，以及被 Pigsty 纳入监控采集。
- 如需统一入口，可通过 DNS 或 [`haproxy_services`](/docs/node/param/#haproxy_services) 对接协调节点。默认 PGSQL 服务依赖 Patroni 健康检查，不能直接套用。


--------

## 扩展与生态

Cloudberry 虽然源自 PostgreSQL 生态，但它不是“原生 PostgreSQL + 若干扩展”那么简单。
对于 Pigsty 主仓库中现成的扩展包，需要分两类看待：

- 纯 SQL 或与内核 ABI 耦合较弱的对象，通常更容易适配。
- 依赖 PGXS / 内核 C ABI 的扩展，往往需要针对 Cloudberry 的版本和编译链重新验证甚至重编译。

如果你的业务依赖 `postgis`、向量、FDW、审计或自定义 C 扩展，请先在目标 Cloudberry 版本上单独做兼容性验证，不要直接照搬原生 PostgreSQL 的扩展清单。


--------

## 注意事项

- v4.7 没有单独的 Cloudberry 部署模板。`pg_mode: gpsql` 不会启动 MPP 初始化流程。
- 当前仓库交付重点是包、配置与监控，并不替代 Cloudberry 官方的 MPP 初始化与扩缩容工具。
- 由于这是 MPP 分布式内核，Patroni / PgBouncer / PgBackRest 的原生 PostgreSQL 经验并不能无条件套用到所有节点角色。
- 如果你只需要 PostgreSQL 水平扩展而不是完整 MPP 数仓，通常应优先考虑 [Citus](/docs/pgsql/kernel/citus/)。


--------

## 相关文档

- [PGSQL 内核总览](/docs/pgsql/kernel/)
- [PGSQL 内核模式配置](/docs/pgsql/config/kernel/)
- [Greenplum / GPSQL 文档](/docs/pgsql/kernel/greenplum/)
