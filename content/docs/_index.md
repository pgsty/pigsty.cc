---
title: Pigsty 中文文档 v4.7
body_class: pigsty-docs-home
weight: 10
module: [PIGSTY]
categories: [参考]
linkTitle: 文档
icon: fa-solid fa-book
sidebar_root_for: self
no_list: true
feedback: false
footer_style: slim
outputs:
  - HTML
  - RSS
  - markdown
cascade:
  params:
    footer_style: slim
  outputs:
    - HTML
    - markdown
---

"<strong>P</strong>ostgreSQL <strong>I</strong>n <strong>G</strong>reat <strong>STY</strong>le": <strong>P</strong>ostgres, <strong>I</strong>nfras, <strong>G</strong>raphics, <strong>S</strong>ervice, <strong>T</strong>oolbox, it's all <strong>Y</strong>ours.

—— **开源免费、开箱即用、本地优先、自主可控的企业级 PostgreSQL 发行版与 RDS 方案**

{{< badge text="开源免费" tone="success" >}} {{< badge text="本地优先" tone="info" >}} {{< badge text="生产可用" tone="warning" >}}

> [仓库](https://github.com/pgsty/pigsty) | [演示](https://demo.pigsty.cc) | [博客](/blog) | [论坛](https://github.com/pgsty/pigsty/discussions) | [微信](https://mp.weixin.qq.com/s/-E_-HZ7LvOze5lmzy3QbQA) | [EN Docs](https://pigsty.io/docs/)

按 {{< kbd "⌘" "K" >}}（macOS）或 {{< kbd "Ctrl" "K" >}} 可随时打开本地搜索与命令面板。

## 版本范围

本文档按 **Pigsty {{< param docs_version >}}** 编写。默认大版本为 PostgreSQL 18，{{< param pg_version >}} 是当前基线，小版本随所选仓库更新。原生 PostgreSQL 支持 PG15–19，EL8 最高支持 PG18。

`/get` 默认安装最新稳定版 [**v4.7.0**](https://github.com/pgsty/pigsty/releases/tag/v4.7.0)。下方命令用 `-s {{< param version >}}` 固定版本。需要 Git 工作树时，请按 [**手动安装**](/docs/deploy/install/#source-v47) 获取同版源码。已有部署请先阅读 [**升级说明**](/docs/about/release/#v470-upgrade)。

- [**{{< param module_count >}} 个模块**](/docs/ref/module/) 共提供 [**{{< param parameter_count >}} 个公开参数**](/docs/ref/param/)。[**{{< param playbook_count >}} 个顶层剧本**](/docs/ref/playbook/) 包含部署、运维与辅助任务。
- Git 工作树有 [**{{< param template_count >}} 份独立配置模板**](/docs/conf/)。标准源码包不含 `build/oss`，有 53 份。`app/supa` 是 `supabase` 的别名。
- [**监控系统**](/docs/concept/monitor/) 提供 {{< param dashboard_count >}} 个仪表盘、{{< param recording_rule_count >}} 条预计算规则和 {{< param alert_rule_count >}} 条告警规则。

## 简介

从了解项目、理解概念，到单机上手、生产部署，四步掌握 Pigsty：

{{< cards >}}
{{< card title="关于" link="/docs/about/" icon="fa-solid fa-circle-info" >}}
了解 Pigsty 项目本身的方方面面：功能特性、历史沿革、开源协议、隐私政策与社区动态。

[功能特性](/docs/about/feature) [历史沿革](/docs/about/history) [活动新闻](/docs/about/event) [加入社区](/docs/about/community) [开源协议](/docs/about/license) [服务订阅](/docs/about/service)
{{< /card >}}
{{< card title="概念" link="/docs/concept/" icon="fa-solid fa-compass" >}}
理解 Pigsty 的核心概念、架构设计与设计理念，掌握高可用、备份恢复、安全合规等关键能力。

[系统架构](/docs/concept/arch) [集群模型](/docs/concept/model) [监控系统](/docs/concept/monitor) [IaC](/docs/concept/iac) [高可用](/docs/concept/ha) [PITR](/docs/concept/pitr) [服务接入](/docs/pgsql/misc/svc) [安全加固](/docs/concept/sec)
{{< /card >}}
{{< card title="上手" link="/docs/setup/" icon="fa-solid fa-rocket" >}}
在你的笔记本或云服务器上拉起 Pigsty 单机版本，访问数据库服务与 Web 管理界面。

[单机安装](/docs/setup/install) [离线安装](/docs/setup/offline) [声明配置](/docs/setup/config) [执行剧本](/docs/setup/playbook) [图形界面](/docs/setup/webui) [常见问题](/docs/pgsql/faq)
{{< /card >}}
{{< card title="部署" link="/docs/deploy/" icon="fa-solid fa-download" >}}
在生产环境中进行多节点、高可用的 Pigsty 架构规划、资源准备与正式部署。

[架构规划](/docs/deploy/planning) [资源准备](/docs/deploy/prepare) [生产部署](/docs/deploy/install) [沙箱环境](/docs/deploy/sandbox) [Vagrant](/docs/deploy/vagrant) [OpenTofu](/docs/deploy/terraform)
{{< /card >}}
{{< /cards >}}

## 安装

[**快速上手**](/docs/setup/install)：[**准备**](/docs/deploy/prepare) 一台全新安装 [**Linux**](/docs/ref/linux) 操作系统的节点，使用具有免密 `ssh` 与 `sudo` 权限的用户运行：

```bash {title="Terminal" copy="all" label="Pigsty 快速安装"}
curl -fsSL https://repo.pigsty.cc/get | bash -s {{< param version >}}   # 下载 Pigsty 源码包
cd ~/pigsty      # 进入源码目录
./configure -g   # 全新安装时生成清单和随机密码
./deploy.yml     # 执行安装部署
```

[**下载**](/docs/setup/install#安装)、[**配置**](/docs/setup/install#配置) 与 [**部署**](/docs/setup/install#部署)，Pigsty 会在几分钟内完成安装！您可以稍后 [**添加更多节点**](/docs/deploy/install) 与数据库集群。

安装后，您可通过 `5432` 端口访问 [**PostgreSQL 服务**](/docs/pgsql/service/)，也可通过 [**门户**](/docs/setup/webui/) 的 `/ui/` 路径访问 Grafana。默认用户名为 `admin`，密码请查看清单中的 `grafana_admin_password`。

除原生 PostgreSQL 外，您还可以使用 [**{{< param pg_kernel_count >}} 种内核与方案**](/docs/pgsql/kernel/)，包括 [**Citus**](/docs/pgsql/kernel/citus/)、[**Supabase**](/docs/pgsql/kernel/supabase)、[**Mimus**](/docs/pgsql/kernel/mimus)、[**Babelfish**](/docs/pgsql/kernel/babelfish)、[**IvorySQL**](/docs/pgsql/kernel/ivorysql)、[**OpenHalo**](/docs/pgsql/kernel/openhalo)、[**DocumentDB**](/docs/pgsql/kernel/documentdb)、[**OrioleDB**](/docs/pgsql/kernel/orioledb)、[**pgEdge**](/docs/pgsql/kernel/pgedge)、[**Percona**](/docs/pgsql/kernel/percona)、[**PolarDB**](/docs/pgsql/kernel/polardb)、[**AgensGraph**](/docs/pgsql/kernel/agensgraph)，以及 [**Cloudberry**](/docs/pgsql/kernel/cloudberry)。


## 模块

Pigsty 由多个 [**模块**](/docs/ref/module) 组成。其中 `PGSQL` / `INFRA` / `NODE` / `ETCD`（PINE 组合）是自建 PostgreSQL RDS 服务的 **必选** 模块：

{{< cards >}}
{{< card title="PGSQL" link="/docs/pgsql/" icon="fa-brands fa-postgresql" badge="核心" >}}
自治自愈的高可用 PostgreSQL 集群：HA、PITR、IaC、ACL 与监控齐备，海量扩展开箱即用。

[集群配置](/docs/pgsql/config/) [日常管理](/docs/pgsql/admin/) [备份恢复](/docs/pgsql/backup/) [服务接入](/docs/pgsql/service/) [内核分支](/docs/pgsql/kernel/) [参数列表](/docs/pgsql/param/)
{{< /card >}}
{{< card title="INFRA" link="/docs/infra/" icon="fa-solid fa-bank" badge="核心" >}}
Nginx、本地软件仓库、DNS、NTP，以及 VictoriaMetrics 与 Grafana 可观测性技术栈。

[配置](/docs/infra/config) [管理](/docs/infra/admin/) [剧本](/docs/infra/playbook) [监控](/docs/infra/monitor) [参数](/docs/infra/param)
{{< /card >}}
{{< card title="NODE" link="/docs/node/" icon="fa-solid fa-server" badge="核心" >}}
将主机节点纳管调整至期望状态：主机监控、日志收集、VIP 与 HAProxy 负载均衡。

[配置](/docs/node/config) [管理](/docs/node/admin) [剧本](/docs/node/playbook) [监控](/docs/node/monitor) [参数](/docs/node/param)
{{< /card >}}
{{< card title="ETCD" link="/docs/etcd/" icon="fa-solid fa-gears" badge="核心" >}}
可靠的分布式共识存储（DCS），为 PostgreSQL 高可用提供集群元数据支撑。

[配置](/docs/etcd/config) [管理](/docs/etcd/admin) [剧本](/docs/etcd/playbook) [监控](/docs/etcd/monitor) [参数](/docs/etcd/param)
{{< /card >}}
{{< /cards >}}

此外还有一些 **可选** 模块，它们与 PostgreSQL 配合良好，可为你的数据基础设施带来额外价值：

{{< cards >}}
{{< card title="MINIO" link="/docs/minio/" icon="fa-solid fa-boxes-stacked" badge="可选" >}}
S3 兼容的对象存储，可用作数据库备份的集中存储仓库。
{{< /card >}}
{{< card title="REDIS" link="/docs/redis/" icon="fa-solid fa-layer-group" badge="可选" >}}
高性能内存数据结构服务器，主从、集群、哨兵三种模式。
{{< /card >}}
{{< card title="DOCKER" link="/docs/docker/" icon="fa-brands fa-docker" badge="可选" >}}
容器运行时，一键拉起容器化的无状态软件与应用模板。
{{< /card >}}
{{< card title="JUICE" link="/docs/juice/" icon="fa-solid fa-folder-tree" badge="可选" >}}
JuiceFS 分布式文件系统，将 PostgreSQL 挂载为文件系统
{{< /card >}}
{{< card title="VIBE" link="/docs/vibe/" icon="fa-solid fa-laptop-code" badge="可选" >}}
AI 编程沙箱，Claude/Codex 开发环境，Agent 运行时
{{< /card >}}
{{< card title="KAFKA" link="/docs/kafka/" icon="fa-solid fa-share-nodes" badge="可选" >}}
Apache Kafka 4.x dynamic KRaft 消息队列集群，安全与监控齐备。
{{< /card >}}
{{< card title="MYSQL" link="/docs/mysql/" icon="fa-solid fa-fish" badge="可选" >}}
原生 MySQL 8.4 LTS 单机或三节点 InnoDB Cluster，TLS、备份与监控齐备。
{{< /card >}}
{{< card title="VAULT" link="/docs/vault/" icon="fa-solid fa-vault" badge="可选" >}}
OpenBao 密钥管理集群，提供统一的 KMS、自动解封、TLS 与快照备份。
{{< /card >}}
{{< card title="PILOT" link="/docs/pilot/" icon="fa-solid fa-flask-vial" badge="试点" >}}
试点功能模组：Kubernetes、DuckDB、TigerBeetle……供尝鲜探索。
{{< /card >}}
{{< /cards >}}


## 参考信息

详尽的参考资料、扩展目录、开箱即用的模板，以及周边组件的中文文档：

{{< cards >}}
{{< card title="参考手册" link="/docs/ref/" icon="fa-solid fa-map" >}}
详尽的参考信息列表：操作系统、文件结构、参数、监控指标与同类产品对比。

[操作系统](/docs/ref/linux) [模块列表](/docs/ref/module) [文件结构](/docs/ref/fhs) [端口列表](/docs/ref/port) [同类产品](/docs/about/compare) [成本参考](/docs/about/compare/cost) [运维 SOP](/docs/sop/)
{{< /card >}}
{{< card title="已打包扩展" link="/ext/" icon="fa-solid fa-puzzle-piece" >}}
{{< param pgext_count >}} 个已打包 PostgreSQL 生态扩展：元数据、文档、下载与支持矩阵。

[扩展列表](/ext/list) [系统支持](/ext/os) [软件仓库](/docs/repo/)
{{< /card >}}
{{< card title="开箱模板" link="/docs/conf/" icon="fa-solid fa-cubes" >}}
开箱即用的集群配置模板，以及容器化的软件与应用模板。

[配置模板](/docs/conf/) [应用模板](/docs/app/)
{{< /card >}}
{{< card title="组件手册" link="https://doc.pg.center/zh/" icon="fa-solid fa-toolbox" >}}
按版本查阅 Pigsty 常用工具的中文手册，涵盖包管理、高可用、连接池、备份与监控。

[PIG 命令手册](https://pig.pgsty.com/zh/docs/) [piglet](/docs/piglet/) [Patroni 5.0.0](https://doc.pg.center/patroni/zh/v5.0/) [PgBouncer 1.26.2](https://doc.pg.center/pgbouncer/zh/v1.26/) [pgBackRest 2.60.2](https://doc.pg.center/pgbackrest/zh/v2.60/) [pg_exporter](https://exp.pgsty.com/zh/docs/)
{{< /card >}}
{{< /cards >}}
