---
title: 通过配置清单定制 Pigsty 部署
linkTitle: 定制教程
weight: 270
description: 使用声明式的配置文件，表达你需要的基础设施与集群。
icon: fa-solid fa-code
module: [PIGSTY]
categories: [教程]
---

除了使用 [**配置向导**](/docs/concept/iac/configure) 自动生成配置，您也可以从零开始手工编写 Pigsty 配置文件。
本教程将指导您从头开始，逐步构建一个复杂的 [**配置清单**](/docs/concept/iac/inventory)。

如果您事先在 [**配置清单**](/docs/concept/iac/inventory) 中定义好 NODE、INFRA、ETCD、MINIO 与 PGSQL，那么 `deploy.yml` 可以一次性完成这条核心链路的部署，但它隐藏了所有细节。VAULT、Docker、Redis、Kafka、原生 MySQL、JUICE 与 VIBE 等可选模块需要另行执行各自的剧本。

所以本文档会把所有模块与剧本拆解开来，介绍如何从一个简单的配置，通过增量添加的方式，形成一套复杂完备的部署。


--------

在管理节点的 `~/pigsty` 目录操作。示例按阶段展示清单结构，使用时请合并到现有 `pigsty.yml`，保留已生成的口令和其他全局参数。每次变更后先运行 `bin/validate pigsty.yml`，确认地址、分组和 SSH 访问权限。

## 最小配置

最简单的有效配置文件可能如下所示，唯一的内容是定义 [**`admin_ip`**](/docs/infra/param#admin_ip) 变量，这是当前安装 Pigsty 节点的 IP 地址（**管理节点**）

```yaml {tab="最简配置" group="tab1-tab2" value="tab1"}
all: { vars: { admin_ip: 10.10.10.10 } }
```

```yaml {tab="中国特色" value="tab2"}
# 天朝自有国情在此，额外配置 region: china 以使用国内的镜像源加速下载
all: { vars: { admin_ip: 10.10.10.10, region: china } }
```


这个配置不会部署任何东西，但是执行 `./deploy.yml` 剧本时，会在 `files/pki/ca` 生成一套自签名的 **CA**，用于签发证书。

为了方便起见，我们还可以额外设置 [**`region`**](/docs/infra/param/#region) 参数，指定使用哪个区域的软件镜像源（`default`，`china`，`europe`）。


--------

## 加入节点

Pigsty 的 [**`NODE`**](/docs/node/) 模块负责管理集群中的节点。配置清单里存在的 IP 地址，都会被 Pigsty 纳入管理，安装 NODE 模块。

```yaml {tab="最简配置" group="tab1-tab2" value="tab1"}
all:  # 不要忘了将 10.10.10.10 替换为您的实际 IP 地址
  children: { nodes: { hosts: { 10.10.10.10: {} } } }
  vars:
    admin_ip: 10.10.10.10                   # 当前节点 IP 地址
    region: default                         # 全球默认软件仓库
    node_repo_modules: node,pgsql,infra     # 添加 node, pgsql, infra 软件仓库
```

```yaml {tab="中国特色" value="tab2"}
all:  # 不要忘了将 10.10.10.10 替换为您的实际 IP 地址
  children: { nodes: { hosts: { 10.10.10.10: {} } } }
  vars:
    admin_ip: 10.10.10.10                 # 当前节点 IP 地址
    region: china                         # 使用中国镜像
    node_repo_modules: node,pgsql,infra   # 添加 node, pgsql, infra 软件仓库
```

为了让这个配置更有用，我们添加了两个 [**全局参数**](/docs/concept/iac/parameter)：
指定该节点要添加的软件源 [**`node_repo_modules`**](/docs/node/param/#node_repo_modules)；
以及使用哪个区域的镜像的 [**`region`**](/docs/infra/param/#region)。

上面的两个参数能够让节点使用正确的软件仓库，安装默认指定的必须包。
在 NODE 模块中有许多可用的 [**定制项**](/docs/node/param)：您可以定制节点的名称、DNS、软件仓库、要安装的软件包、NTP、内核参数、调优模板、监控、日志采集等各种细节。
但即使您什么都不改，默认配置也足够了。

首次在空白环境中单独纳管节点时，先初始化本地 CA。`node.yml` 会把 `files/pki/ca/ca.crt` 分发到目标节点。以下命令对应上面定义的 `nodes` 组。

```bash
./deploy.yml -i pigsty.yml -l localhost,nodes -t ca
./node.yml -i pigsty.yml -l nodes
```

如果已有 CA，请沿用原管理节点的 PKI。若准备直接部署下一节的 INFRA，可以跳过这两条命令，`infra.yml` 自带 CA 和节点初始化步骤。

| ID | [NODE](/docs/node/) | [INFRA](/docs/infra/) | [**ETCD**](/docs/etcd/) | [PGSQL](/docs/pgsql/) | 说明   |
|:--:|:-------------------:|:---------------------:|:-----------------------:|:---------------------:|:-----|
| 1  |    `10.10.10.10`    |           -           |            -            |           -           | 添加节点 |
{.full-width .wide .expand}


--------

## 加入基础设施

一套功能完备的 RDS 云数据库服务需要基础设施的支持，例如，监控系统（指标/日志采集，告警，可视化），NTP，DNS 等各种基础性服务。

现在，我们通过定义一个特殊的分组 `infra`，来部署 [**`INFRA`**](/docs/infra/) 模块。为 Pigsty 添加基础设施支持。

```yaml {tab="最简配置" group="tab1-tab2" value="tab1"}
all:  # 只是简单的改了个分组名 nodes -> infra，并添加新的实例变量 infra_seq
  children: { infra: { hosts: { 10.10.10.10: { infra_seq: 1 } } } }
  vars:
    admin_ip: 10.10.10.10
    region: default
    node_repo_modules: node,pgsql,infra
```

```yaml {tab="中国特色" value="tab2"}
all:  # 只是简单的改了个分组名 nodes -> infra，并添加新的实例变量 infra_seq
  children: { infra: { hosts: { 10.10.10.10: { infra_seq: 1 } } } }
  vars:
    admin_ip: 10.10.10.10
    region: china
    node_repo_modules: node,pgsql,infra
```


同时，我们还分配了一个 [**身份参数**](/docs/concept/iac/parameter#身份参数)：[**`infra_seq`**](/docs/infra/param/#infra_seq)，这是为了在多节点部署高可用 **INFRA** 模块时将不同的节点区分开来。

执行 `infra.yml` 剧本，将在 `10.10.10.10` 上安装 [**INFRA**](/docs/infra/) 和 [**NODE**](/docs/node/) 模块。

```bash title="~/pigsty"
./infra.yml -i pigsty.yml -l localhost,infra   # 在管理节点准备 CA，初始化 infra 组
```

{{< asciinema file="demo/infra.cast" markers="4:执行" speed="1.3" autoplay="true" loop="true" >}}


> `infra.yml` 会再次应用 NODE 配置。若该节点已有自定义软件源、网络或系统调优设置，请先核对清单。限定主机时保留 `localhost`，以便执行 CA 任务。

安装完成后，您将拥有一套完整的可观测性基础设施，以及节点监控功能，但 PostgreSQL 数据库服务尚未部署。

如果您的目的就是设置这一套监控系统（Grafana + Victoria），那么到此为止就大功告成了！[**`infra`**](/docs/conf/infra) 模板就是为此设计的。
Pigsty 中的一切都是 **模块化** 的：您可以只部署监控基础设施，而不部署数据库服务；
或者反过来 —— 在没有基础设施的情况下，运行高可用 PostgreSQL 集群 —— [**精简安装**](/docs/setup/slim)。

| ID | [NODE](/docs/node/) | [INFRA](/docs/infra/) | [**ETCD**](/docs/etcd/) | [PGSQL](/docs/pgsql/) | 说明       |
|:--:|:-------------------:|:---------------------:|:-----------------------:|:---------------------:|:---------|
| 1  |    `10.10.10.10`    |       `infra-1`       |            -            |           -           | 添加基础设施模块 |
{.full-width .wide .expand}

--------

## 部署数据库集群

要提供 PostgreSQL 服务，您还需要额外安装 [**PGSQL**](/docs/pgsql/) 模块和它所依赖的 [**ETCD**](/docs/etcd/) 模块，这并不复杂，两行配置而已：

```yaml {tab="最简配置" group="tab1-tab2" value="tab1"}
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq:  1 } } } # 新增 etcd 集群
    pg-meta: { hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }, vars: { pg_cluster: pg-meta } } # 新增 pg 集群
  vars: { admin_ip: 10.10.10.10, region: default, node_repo_modules: 'node,pgsql,infra' }
```

```yaml {tab="中国特色" value="tab2"}
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq:  1 } } } # 新增 etcd 集群
    pg-meta: { hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }, vars: { pg_cluster: pg-meta } } # 新增 pg 集群
  vars: { admin_ip: 10.10.10.10, region: china, node_repo_modules: 'node,pgsql,infra' }
```


我们在这里添加了两个新的分组：`etcd` 与 `pg-meta`，分别定义了一个单节点的 etcd 集群和一个单节点的 PostgreSQL 集群。

在已运行的环境中，请只对新增分组执行相应的模块剧本。先用 `--list-hosts` 核对目标，再按依赖顺序部署，避免重跑整个 `deploy.yml` 影响已有服务。

```bash title="~/pigsty"
./etcd.yml  -i pigsty.yml -l etcd      # 在 etcd 组上安装 ETCD 模块
./pgsql.yml -i pigsty.yml -l pg-meta   # 在 pg-meta 组上安装 PGSQL 模块
```

[**PGSQL**](/docs/pgsql/) 模块依赖 [**ETCD**](/docs/etcd/) 进行高可用共识，因此请确保先安装 ETCD 模块。
执行完毕后，您就拥有一个可用的 PostgreSQL 服务了！

| ID | [NODE](/docs/node/) | [INFRA](/docs/infra/) | [**ETCD**](/docs/etcd/) | [PGSQL](/docs/pgsql/) | 说明                      |
|:--:|:-------------------:|:---------------------:|:-----------------------:|:---------------------:|:------------------------|
| 1  |    `10.10.10.10`    |       `infra-1`       |        `etcd-1`         |      `pg-meta-1`      | 添加 etcd 与 PostgreSQL 集群 |
{.full-width .wide .expand}

至此，我们用 [**`node.yml`**](/docs/node/playbook#nodeyml), [**`infra.yml`**](/docs/infra/playbook#infrayml), [**`etcd.yml`**](/docs/etcd/playbook#etcdyml) 和 [**`pgsql.yml`**](/docs/pgsql/playbook#pgsqlyml) 四个 [**剧本**](/docs/setup/playbook)，
在单机上部署了完整的四个核心功能模块。


--------

## 定义数据库与用户

本节只展示 `pg-meta` 的变更。保留上一节的 `infra`、`etcd` 和 `all.vars`，先定义用户和数据库，再按依赖顺序创建。

您不仅可以定制在哪些节点上安装哪些模块，还可以定制 PostgreSQL 集群的内部细节，例如 [**数据库**](/docs/pgsql/config/db) 与 [**用户**](/docs/pgsql/config/user)。

```yaml title="~/pigsty/pigsty.yml"
all:
  children:
    # 隐藏其他分组与变量以简化展示
    pg-meta:
      hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
      vars:
        pg_cluster: pg-meta
        pg_users:       # 定义数据库用户
          - { name: dbuser_meta ,password: DBUser.Meta ,pgbouncer: true ,roles: [dbrole_admin] ,comment: admin user  }
        pg_databases:   # 定义业务数据库
          - { name: meta ,comment: pigsty meta database }
```

- [**`pg_users`**](/docs/pgsql/param/#pg_users)：这里定义一个名为 `dbuser_meta` 的新用户，密码为 `DBUser.Meta`
- [**`pg_databases`**](/docs/pgsql/param/#pg_databases)：定义名为 `meta` 的数据库。

Pigsty 提供了非常丰富的定制参数，覆盖了数据库与用户的方方面面。
如果您事先定义好了上面两个参数描述所需的数据库与用户，那么它们会在 [**`./pgsql.yml`**](/docs/pgsql/playbook#pgsqlyml) 剧本执行时被自动创建。
如果集群已经创建，您也可以进行增量变更，在现有集群上创建或修改 [**用户**](/docs/pgsql/admin/user) 与 [**数据库**](/docs/pgsql/admin/db)。

> [!WARNING] 已有 `meta` 库先检查基线
> 本例没有指定 `baseline`。如果沿用 `conf/meta.yml`，请检查 `pg_databases` 中的 `meta` 条目。再次置备时，`baseline: cmdb.sql` 会删除并重建 `pigsty` 和 `pglog` 两个模式。要保留已有数据，先移除该字段，或按 [基线说明](/docs/pgsql/config/db/#baseline) 跳过本次加载。需要新建 [CMDB](/docs/concept/iac/cmdb/) 时再单独初始化。

```bash title="~/pigsty"
bin/pgsql-user pg-meta dbuser_meta      # 确保 pg-meta 集群中有用户 dbuser_meta
bin/pgsql-db   pg-meta meta             # 确保 pg-meta 集群中有数据库 meta
```


--------

## 配置 PG 版本与扩展

您可以安装 [**不同大版本**](/docs/pgsql/config/kernel) 的 PostgreSQL，以及多达 [**{{< param pgext_count >}}**](/ext/list/) 种 [**扩展插件**](/docs/pgsql/ext)。

以下示例在可重建的实验环境中将 PG 18 换成 PG 16，需要先移除旧集群再创建新集群。已有业务数据的集群请先制定迁移方案。

> [!WARNING] 先核对目标和独立备份
> `pgsql-rm.yml` 默认删除数据，并会尝试删除 pgBackRest 备份。下面的示例只列出目标并预览任务。请确认旧集群可以丢弃、备份可以独立恢复，再按 [移除剧本](/docs/pgsql/playbook#pgsql-rmyml) 完成移除。

```bash
./pgsql-rm.yml -l pg-meta --list-hosts
./pgsql-rm.yml -l pg-meta --check
```

我们可以通过定制参数，让集群默认安装并启用一些常用的扩展：`timescaledb`、`postgis` 和 `pgvector`：

- [**`pg_extensions`**](/docs/pgsql/param/#pg_extensions)：[**安装**](/docs/pgsql/ext/install) `timescaledb`、`postgis`、`pgvector` 扩展。
- [**`pg_libs`**](/docs/pgsql/param/#pg_libs)：[**配置加载**](/docs/pgsql/ext/config) `timescaledb`、`pg_stat_statements`、`auto_explain` 扩展动态库。
- [**`pg_databases`**](/docs/pgsql/param/#pg_databases)：为 `meta` 数据库 [**创建启用**](/docs/pgsql/ext/create) `vector`、`postgis`、`timescaledb` 扩展。

```yaml
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq:  1 } } } # 新增 etcd 集群
    pg-meta:
      hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
      vars:
        pg_cluster: pg-meta
        pg_version: 16   # 指定 PG 版本为 16
        pg_extensions: [ timescaledb, postgis, pgvector ]      # 安装这些扩展
        pg_libs: 'timescaledb, pg_stat_statements, auto_explain'  # 预加载这些扩展动态库
        pg_databases:
          - { name: meta ,comment: pigsty meta database ,extensions: [vector, postgis, timescaledb ] }
        pg_users:
          - { name: dbuser_meta ,password: DBUser.Meta ,pgbouncer: true ,roles: [dbrole_admin] ,comment: admin user }

  vars:
    admin_ip: 10.10.10.10
    region: default
    node_repo_modules: node,pgsql,infra

```


```bash
./pgsql.yml -i pigsty.yml -l pg-meta   # 安装 PG16 和扩展重新创建 pg-meta 集群
```


--------

## 添加更多节点

先把 `pg-test` 组加入现有清单。下例展示各组的相对位置，请保留原有的用户、数据库和全局配置。三台新机器都需要能从管理节点通过 SSH 访问。

```yaml
all:
  children:
    infra:   { hosts: { 10.10.10.10: { infra_seq: 1 } } }
    etcd:    { hosts: { 10.10.10.10: { etcd_seq: 1 } }, vars: { etcd_cluster: etcd } }
    pg-meta: { hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }, vars: { pg_cluster: pg-meta } }
    pg-test:
      hosts:
        10.10.10.11: { pg_seq: 1, pg_role: primary }
        10.10.10.12: { pg_seq: 2, pg_role: replica  }
        10.10.10.13: { pg_seq: 3, pg_role: replica  }
      vars: { pg_cluster: pg-test }
```

核对 `pg-test` 只包含这三台新机器，再初始化节点。也可以按 IP 逐台执行 `bin/node-add 10.10.10.11`。

```bash
bin/validate pigsty.yml
./node.yml -i pigsty.yml -l pg-test --list-hosts
bin/node-add pg-test
```

{{< asciinema file="demo/node.cast" markers="4:执行" speed="1.3" autoplay="true" loop="true" >}}


--------

## 部署高可用PG集群

节点初始化完成后，使用 PGSQL 剧本部署 `pg-test`，也可使用封装脚本 `bin/pgsql-add pg-test`。两种方式选一种。

```bash
./pgsql.yml -i pigsty.yml -l pg-test
```

此时 PostgreSQL 有一主两从，示例中的 etcd 仍为单节点。生产环境请按 [高可用要求](/docs/concept/ha/) 规划 etcd 多数派与故障域，或参考 [四节点模板](/docs/conf/full/)。

{{< asciinema file="demo/pgsql.cast" markers="4:执行" speed="1.3" autoplay="true" loop="true" >}}


--------

## 部署 Redis 集群

以下命令使用 [Redis 演示模板](/docs/conf/redis/) 中的三个分组。请先合并需要的组、配置访问凭据并纳管对应节点。按需部署主从、哨兵或分片集群。

```bash
bin/redis-add redis-ms
bin/redis-add redis-meta
bin/redis-add redis-test
```

Redis 高可用设置需要使用集群模式或哨兵模式，详情请参阅 [**Redis 配置**](/docs/redis/config/)。


--------

## 部署 Silo 对象存储集群

Pigsty 的 [**MINIO 模块**](/docs/minio) 当前部署 Silo S3 兼容对象存储，可作为 PostgreSQL 的 [**备份存储仓库**](/docs/pgsql/backup/repository)。模块、清单分组与剧本继续沿用 `minio` 兼容名称。

先参考 [对象存储演示模板](/docs/conf/minio/) 定义 `minio` 组、数据盘挂载点和服务入口，核对目录归属与可用空间。

```bash
./minio.yml -l minio
```

Silo 可按容量与容错需求选择拓扑：`ha/trio` 提供三节点、每节点单盘的 EC:1 紧凑池；`ha/simu` 提供四节点、每节点四盘（4N/16D）的独立对象存储池。应结合所选纠删码、故障域与可用磁盘确认容错能力。


--------

## 部署 Docker 模块

要在 `infra` 组运行容器应用，先在该组的 `vars` 下显式设置 [`docker_enabled: true`](/docs/docker/param/#docker_enabled)。默认值为 `false`，直接运行剧本会跳过 Docker 安装。

```bash
./docker.yml -l infra
```

先按 [pgAdmin 部署说明](/docs/app/pgadmin/) 配置 `apps.pgadmin` 的登录信息，核对挂载文件和端口，再在相同的节点组部署应用。

```bash
./app.yml -l infra -e app=pgadmin
```

也可以参考 [Supabase 部署说明](/docs/app/supabase/)，将应用容器连接到独立的 PostgreSQL 高可用集群。
