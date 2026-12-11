---
title: 模块列表
weight: 460
description: 本文列出了 Pigsty 中可用的功能模块，以及后续的功能模块规划。
icon: fa-solid fa-boxes-stacked
module: [PIGSTY]
categories: [参考]
---


----------------

## 核心与扩展模块

下表列出有独立配置与文档入口的模块；状态分别标明 GA、BETA 或 PILOT，模块数量不代表全部达到生产成熟度。

|              模块              |   类别   |  状态   |      文档入口      | 简介                                                                  |
|:----------------------------:|:------:|:-----:|:--------------:|:--------------------------------------------------------------------|
|  [**`PGSQL`**](/docs/pgsql)  | **核心** |  GA   | `/docs/pgsql`  | 高可用 PostgreSQL 集群，内置备份、监控、SOP 与扩展生态。                                |
|  [**`INFRA`**](/docs/infra)  | **核心** |  GA   | `/docs/infra`  | 本地软件仓库 + VictoriaMetrics/Logs/Traces + Grafana 等基础设施。               |
|   [**`NODE`**](/docs/node)   | **核心** |  GA   |  `/docs/node`  | 节点初始化与收敛：系统调优、管理员、HAProxy、Vector、Keepalived 等。                      |
|   [**`ETCD`**](/docs/etcd)   | **核心** |  GA   |  `/docs/etcd`  | PostgreSQL 高可用 DCS（服务发现、配置、选主元数据）。                                  |
|  [**`MINIO`**](/docs/minio)  |   扩展   |  GA   | `/docs/minio`  | 部署 Silo S3 兼容对象存储，可作为 PostgreSQL 备份仓库。                              |
|  [**`REDIS`**](/docs/redis)  |   扩展   |  GA   | `/docs/redis`  | Redis（默认）或 Valkey 的独立/哨兵/集群模式部署与监控。                                 |
| [**`DOCKER`**](/docs/docker) |   扩展   |  GA   | `/docs/docker` | Docker Daemon 及容器化应用运行基础能力。                                         |
|  [**`VAULT`**](/docs/vault)  |   扩展   | GA  | `/docs/vault`  | 基于 OpenBao 的密钥管理服务（KMS）与机密存储集群（`roles/vault`、`roles/vault_remove`）。 |
|  [**`JUICE`**](/docs/juice)  |   扩展   | BETA  | `/docs/juice`  | JuiceFS 分布式文件系统，使用 PostgreSQL 作为元数据引擎。                              |
|   [**`VIBE`**](/docs/vibe)   |   扩展   | BETA  |  `/docs/vibe`  | 浏览器化开发环境，集成 Code-Server、JupyterLab、Node.js、Claude Code 与 Codex CLI。 |
|  [**`KAFKA`**](/docs/kafka)  |   扩展   | GA | `/docs/kafka`  | Apache Kafka 4.x dynamic KRaft 集群部署、安全基线与监控。                        |
|  [**`MYSQL`**](/docs/mysql)  |   扩展   | PILOT | `/docs/mysql`  | 原生 MySQL 8.4 LTS 单节点或三节点 InnoDB Cluster，内置 TLS、备份与监控。               |
{.wide .expand}


----------------

## 核心模块

Pigsty 提供了四个 <span class="text-primary"><b>基础</b></span> 功能模块，对于提供完整高可用的 PostgreSQL 服务非常重要：

- [**`PGSQL`**](/docs/pgsql)：带有高可用，时间点恢复，IaC，SOP，监控系统，以及 [**{{< param pgext_count >}}**](/ext/list/) 个扩展插件的自治的 PostgreSQL 集群。
- [**`INFRA`**](/docs/infra)：本地软件仓库、VictoriaMetrics、VictoriaLogs、VictoriaTraces、Grafana、Alertmanager、Blackbox Exporter...
- [**`NODE`**](/docs/node)：调整节点到所需状态、名称、时区、NTP、SSH、sudo、HAProxy、Vector、Keepalived
- [**`ETCD`**](/docs/etcd)：分布式键值存储，用作高可用 Postgres 集群的 DCS：共识选主/配置管理/服务发现。

尽管这四个模块通常会同时安装，但单独使用也是可行的 —— 只有 NODE 模块通常是必选的。


----------------

## 扩展模块

Pigsty 提供了八个 <span class="text-secondary"><b>扩展</b></span> 功能模块，它们对于核心功能来说并非必须，但可以用于增强数据基础设施能力：

- [**`MINIO`**](/docs/minio)：S3 兼容对象存储模块，通过统一清单部署 Silo，可作为 PostgreSQL 备份仓库并提供对应监控。
- [**`REDIS`**](/docs/redis)：Redis 服务器，高性能数据结构服务器，支持独立主从、哨兵、集群模式生产部署，并带有完善的监控支持。
- [**`DOCKER`**](/docs/docker)：Docker Daemon 服务，允许用户一键拉起容器化的无状态软件工具模板，为 Pigsty 加装各种功能！
- [**`VAULT`**](/docs/vault)：密钥管理与 KMS 模块（`roles/vault` + `roles/vault_remove`），基于 OpenBao（Raft + 强制 TLS 1.3 + 自动解封）为透明加密、对象存储与业务应用提供机密存储。
- [**`JUICE`**](/docs/juice)：JuiceFS 分布式文件系统模块，以 PostgreSQL 作为元数据引擎，提供可共享的 POSIX 存储能力。
- [**`VIBE`**](/docs/vibe)：浏览器化开发环境模块，集成 Code-Server、JupyterLab、Node.js、Claude Code 与 Codex CLI。
- [**`KAFKA`**](/docs/kafka)：Apache Kafka 4.x dynamic KRaft 集群，提供 TLS/SCRAM/ACL 安全基线、声明式 Topic/User 与完整监控。
- [**`MYSQL`**](/docs/mysql)：原生 MySQL 8.4 LTS 数据库模块（`roles/mysql` + `roles/mysql_remove`），支持单节点或三节点单主 InnoDB Cluster，集成强制 TLS、节点 VIP、XtraBackup 物理备份与监控告警。


----------------

## 生态模块

以下模块与 PostgreSQL 生态紧密相关，属于可选内核兼容层或实验性能力，不计入上述 12 个核心与扩展模块：

- [**`SUPABASE`**](/docs/pgsql/kernel/supabase)、[**`DUCKDB`**](/docs/pilot/duckdb)：外围生态整合能力。
- [**`MIMUS`**](/docs/pgsql/kernel/mimus)、[**`MSSQL`**](/docs/pgsql/kernel/babelfish)、[**`IVORY`**](/docs/pgsql/kernel/ivorysql)、[**`POLAR`**](/docs/pgsql/kernel/polardb)、[**`CITUS`**](/docs/pgsql/kernel/citus)、[**`CLOUDBERRY`**](/docs/pgsql/kernel/cloudberry)、[**`PGEDGE`**](/docs/pgsql/kernel/pgedge)：内核替代、分布式与 MPP 形态。
- [**`MYSQL` 兼容内核（OpenHalo）**](/docs/pgsql/kernel/openhalo)、[**`DOCUMENTDB`**](/docs/pgsql/kernel/documentdb)、[**`ORIOLE`**](/docs/pgsql/kernel/orioledb)、[**`PGTDE`**](/docs/pgsql/kernel/percona)、[**`AGENS`**](/docs/pgsql/kernel/agensgraph)：协议兼容、文档数据库、存储引擎、透明加密与图数据库内核。这里的 `pg_mode: mysql` 是基于 PostgreSQL 的 OpenHalo 兼容内核，不同于独立的 [**`MYSQL`**](/docs/mysql/) 原生 MySQL 8.4 模块。
- [**`GREENPLUM`**](/docs/pgsql/kernel/greenplum)、[**`NEON`**](/docs/pgsql/kernel/neon)：保留历史文档，不再作为默认开放能力。
- [**`KUBE`**](/docs/pilot/kube/)、[**`VICTORIA`**](/blog/db/victoria-stack/)、[**`JUPYTER`**](/docs/app/jupyter/)：其他试点模块，当前不对外开放使用。
