---
title: Greenplum
weight: 2111
description: Greenplum 历史软件包的适用平台，以及在 Pigsty v4.7 中接入已有 MPP 数仓的方式。
icon: fas fa-leaf
module: [PGSQL]
categories: [概念]
toc_hide: true
---

已有 Greenplum 或 YMatrixDB 集群可按需接入 Pigsty 的主机监控。数据库监控需按内核版本核对连接方式和采集 SQL。

--------

## 概览

Greenplum / YMatrix 集群部署能力仅在专业版本/企业版本中提供，目前不对外开源。


--------

## 安装

历史仓库曾在 EL7 提供 `open-source-greenplum-db-6`，在 EL8 提供 `open-source-greenplum-db-7`。EL7 已不在 [v4.7 的操作系统支持列表](/docs/ref/linux/) 内。接管已有部署时，先确认原有软件包、操作系统和架构，继续使用对应发行版的管理工具维护数据库。

对于新建的开源 MPP 环境，可参阅 [Cloudberry 的软件包与节点配置](/docs/pgsql/kernel/cloudberry/)。


--------

## 配置

旧清单用 `pg_mode: gpsql`、`pg_shard` 和 [`gp_role`](/docs/pgsql/param/#gp_role) 描述拓扑。`master` 表示协调节点，`segment` 表示数据节点。迁移到 v4.7 开源版时请区分以下用途。

- **主机监控** 通过 [NODE](/docs/node/) 纳管机器，用 `node_cluster` 和 `nodename` 标识主机。仅纳管主机时无需填写 `pg_cluster`。
- **协调节点监控** 可参照 [远程数据库监控](/docs/pgsql/monitor/#监控rds) 使用 [`pg_exporters`](/docs/pgsql/param/#pg_exporters)。先核对内核兼容的系统视图和监控权限，必要时用 `pg_exporter_config` 指定适配的采集模板。
- **数据节点监控** 需要按实例端口单独配置采集器。直接连接 segment 时，通常需要在连接参数中指定 `gp_role=utility`。请按实际版本、认证和 TLS 策略验证连接。

v4.7 的 [`pg_instances`](/docs/pgsql/param/#pg_instances) 仍是预留参数。`bin/validate` 与 `pg_id` 不会读取旧清单中的 `pg_preflight_skip` 来跳过身份校验。将多个 segment 放入 `pg_instances`，不能代替主机层的 `pg_seq` 和 `pg_role`。
