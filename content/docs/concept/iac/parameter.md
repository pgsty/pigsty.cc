---
title: 配置参数
weight: 213
description: 使用配置参数对 Pigsty 进行精细化定制
icon: fa-solid fa-code
module: [PIGSTY]
categories: [概念]
---

在 **配置清单** 中，您可以使用各种参数对 Pigsty 进行精细化定制。这些参数涵盖了从基础设施设置到数据库配置的各个方面。


------

## 参数列表

按 `files/cmdb.sql` 统计，Pigsty v4.7 的 12 个模块共有 **406** 个公开配置参数。请参阅 [**参数列表与升级变更**](/docs/ref/param/)。

| 模块                               | 参数组 | 参数数 | 说明                                   |
|:---------------------------------|:---:|:---:|:-------------------------------------|
| [**PGSQL**](/docs/pgsql/param)   | 10  | 128 | PostgreSQL 高可用集群、备份与 PITR 配置         |
| [**INFRA**](/docs/infra/param)   | 10  | 75  | 软件仓库与 Victoria 可观测基础设施               |
| [**NODE**](/docs/node/param)     | 11  | 73  | 节点初始化、系统调优与运维基线                      |
| [**ETCD**](/docs/etcd/param)     |  2  | 13  | ETCD 集群与移除保护参数                       |
| [**VAULT**](/docs/vault/param)   |  2  |  9  | OpenBao 密钥管理集群与移除保护参数                |
| [**MINIO**](/docs/minio/param)   |  2  | 22  | Silo 部署、观测与移除参数                      |
| [**REDIS**](/docs/redis/param)   |  2  | 22  | Redis/Valkey 部署与移除参数                 |
| [**DOCKER**](/docs/docker/param) |  1  |  9  | Docker 引擎参数                          |
| [**JUICE**](/docs/juice/param)   |  1  |  2  | JuiceFS 实例与缓存参数                      |
| [**VIBE**](/docs/vibe/param)     |  6  | 18  | Code/Jupyter/Node.js/Claude/Codex 配置 |
| [**KAFKA**](/docs/kafka/param)   |  2  | 19  | Kafka 部署参数与移除保护参数                    |
| [**MYSQL**](/docs/mysql/param)   |  6  | 16  | 原生 MySQL 8.4 部署、备份、监控与移除参数           |
| **合计**                           | **55** | **406** | `files/cmdb.sql` 默认参数记录总数        |
{.wide .expand}

> CMDB 登记了 54 个参数组。文档将 INFRA 中合并登记的 `INFRA_ID` 和 `INFRA_PACKAGE` 分开列出，因此导航表共有 55 组。`NODE` 角色在 `defaults/main.yml` 中还包含平台派生参数 `node_tuned_profile_dir`（[**NODE 参数列表**](/docs/node/param) 共列 74 项）。


------

## 参数形式

**参数** 是用于描述实体的 **键值对**。**键**（Key）是字符串，**值**（Value）可以是五种类型之一：布尔值、字符串、数字、数组或对象。

```yaml
all:                            # <------- 顶级对象：all
  vars:
    admin_ip: 10.10.10.10       # <------- 全局配置参数
  children:
    pg-meta:                    # <------- pg-meta 分组
      vars:
        pg_cluster: pg-meta     # <------- 集群级别参数
      hosts:
        10.10.10.10:            # <------- 主机节点 IP
          pg_seq: 1
          pg_role: primary      # <------- 实例级别参数
```

------

## 参数优先级

在清单和命令行中配置同一个参数时，常用的优先级从高到低如下。

| 级别        | 位置                         | 描述           | 优先级    |
|:----------|:---------------------------|:-------------|:-------|
| **命令行**   | `-e` 命令行参数                 | 通过命令行传入      | 最高 (5) |
| **主机/实例** | `<group>.hosts.<host>`     | 特定于单个主机的参数   | 较高 (4) |
| **分组/集群** | `<group>.vars`             | 组/集群中主机共享的参数 | 中等 (3) |
| **全局**    | `all.vars`                 | 所有主机共享的参数    | 较低 (2) |
| **默认**    | `<roles>/defaults/main.yml` | 角色实现默认值      | 最低 (1) |

以下是关于参数优先级的一些示例：

- 执行剧本时，使用命令行参数 [**`-e grafana_clean=true`**](/docs/infra/param#grafana_clean) 来抹除 Grafana 数据
- 使用主机变量上的实例级别参数 `pg_role` 覆盖 pg 实例角色
- 使用组变量上的集群级别参数 `pg_cluster` 覆盖 pg 集群名称。
- 使用全局变量上的全局参数 `node_ntp_servers` 指定全局 NTP 服务器
- 如果没有设置 [**`pg_version`**](/docs/pgsql/param#pg_version)，Pigsty 将使用 [**`pgsql`**](https://github.com/pgsty/pigsty/blob/main/roles/pgsql/defaults/main.yml#L43) 角色实现的默认值（默认为 `18`）

`bin/validate` 校验 PostgreSQL 身份时，先合并 `all.vars` 与各组变量。同级组按 `ansible_group_priority` 从小到大排序，优先级相同则按组名排序。最后按 YAML 声明顺序合并各组的主机变量。同名参数以后合并的值为准。

`files/cmdb.sql` 登记公开参数、类型和默认值。实际部署还会读取角色默认值、平台变量和清单覆盖值，部分值由任务动态计算。例如 `pg_version` 默认为 `18`，具体软件包由目标平台和启用的仓库决定。


------

## 身份参数

身份参数用于标识集群、实例或节点。各模块的必填项不同，有些身份可从组变量继承或由任务自动生成。

| 模块                                        | 身份参数                                             |
|:------------------------------------------|:-------------------------------------------------|
| [**`PGSQL`**](/docs/pgsql/param#pg_id)    | `pg_cluster`, `pg_seq`, `pg_role`, ...           |
| [**`NODE`**](/docs/node/param#node_id)    | `nodename`, `node_cluster`                       |
| [**`ETCD`**](/docs/etcd/param#etcd)       | `etcd_cluster`, `etcd_seq`                       |
| [**`VAULT`**](/docs/vault/param#vault)    | `vault_cluster`, `vault_seq`                     |
| [**`MINIO`**](/docs/minio/param#minio)    | `minio_cluster`, `minio_seq`                     |
| [**`REDIS`**](/docs/redis/param/)         | `redis_cluster`, `redis_node`, `redis_instances` |
| [**`KAFKA`**](/docs/kafka/param/)         | `kafka_cluster`, `kafka_seq`                     |
| [**`MYSQL`**](/docs/mysql/param/)         | `mysql_cluster`, `mysql_seq`                     |
| [**`INFRA`**](/docs/infra/param#infra_id) | `infra_seq`                                      |

PostgreSQL 主机合并变量后必须有 `pg_cluster`、`pg_seq` 和 `pg_role`。每个物理集群内的序号必须是互不重复的非负整数，且恰有一个 `primary`。详见 [**PGSQL 身份参数**](/docs/pgsql/param/#pg_id)。

[**节点身份**](/docs/node/param/#node_id) 默认从 PostgreSQL 实例派生。若需保留清单中的自定义 `nodename`，请设置 `node_id_from_pg: false`。

运行在固定分组上的 [**`etcd_cluster`**](/docs/etcd/param#etcd_cluster) 与 [**`vault_cluster`**](/docs/vault/param#vault_cluster)，分别提供默认值 `etcd` 与 `vault`（实例序号 `etcd_seq`、`vault_seq` 仍须显式指定）。

对象存储的 [**`minio_cluster`**](/docs/minio/param#minio_cluster) 没有默认值，必须在每个对象存储集群的变量中显式定义。不要放在 `all.vars` 中，否则会把所有主机标记为 MINIO 模块成员。
