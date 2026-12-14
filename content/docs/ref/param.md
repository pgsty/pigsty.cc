---
title: 参数列表
weight: 475
description: Pigsty v4.7 配置参数总览、升级变更与模块参数导航
icon: fa-solid fa-sliders
categories: [参考]
---

按 `files/cmdb.sql` 统计，12 个模块合计收录 **406** 个公开配置参数（包含各模块的部署与受保护移除参数）。各模块成熟度详见 [**模块列表**](/docs/ref/module/)。

## 从 v4.6 升级

对比两个版本的 [`files/cmdb.sql`](https://github.com/pgsty/pigsty/blob/main/files/cmdb.sql)，v4.7 新增 12 个参数名，移除 5 个旧名，公开参数从 **399** 个增至 **406** 个。升级时请检查现有清单中的旧参数和显式覆盖值。

| 模块 | 新参数 | 默认行为与迁移要点 |
|:-----|:------|:-----------------|
| INFRA | [`acme_sign`](/docs/infra/param/#acme_sign)、[`acme_curve`](/docs/infra/param/#acme_curve)、[`acme_options`](/docs/infra/param/#acme_options) | 默认不签发，密钥类型为 `ec384`。未指定 `acme_sign` 时兼容 `certbot_sign`。`certbot_email` 和 `certbot_options` 需按 lego 语法迁移。 |
| INFRA | [`dns_upstreams`](/docs/infra/param/#dns_upstreams)、[`grafana_anon_enabled`](/docs/infra/param/#grafana_anon_enabled) | 空列表让 dnsmasq 使用 `/etc/resolv.conf`。Grafana 默认允许匿名查看，`ha/safe` 模板关闭匿名访问。 |
| PGSQL | [`pg_sans`](/docs/pgsql/param/#pg_sans)、[`pg_ssl_groups`](/docs/pgsql/param/#pg_ssl_groups) | 默认不追加服务端证书 SAN。PG 18 及以上的 TLS 密钥交换组默认为 `auto`，可在全局或集群级指定。 |
| PGSQL | [`pg_secret_key`](/docs/pgsql/param/#pg_secret_key)、[`pg_getkey_script`](/docs/pgsql/param/#pg_getkey_script) | Supabase Vault 与 pgsodium 共用。旧密钥参数 `pgsodium_key` 仍可回退使用，`pgsodium_getkey_script` 需改名。迁移时保留原密钥。 |
| PGSQL | [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal) | 默认关闭。Percona TDE 和 Mimus 启用此项后，归档前解密 WAL，恢复时重新加密。请单独保护备份仓库。 |
| DOCKER | [`docker_firewall_backend`](/docs/docker/param/#docker_firewall_backend) | 默认 `auto`，按平台选择防火墙后端。 |
| VAULT | [`vault_audit_retention`](/docs/vault/param/#vault_audit_retention) | OpenBao 审计日志默认保留 7 份轮转文件。 |
{.wide .expand}

已有参数也有以下变化。

- [`pg_role`](/docs/pgsql/param/#pg_role) 取消隐式的 `replica` 默认值。可以在组变量中指定共同角色，再给主库单独设置 `primary`。每个物理集群必须恰有一个 `primary`。
- [`pg_parameters`](/docs/pgsql/param/#pg_parameters) 的登记范围从集群级扩展到全局、集群和实例级。[`pg_default_roles`](/docs/pgsql/param/#pg_default_roles) 为 `dbuser_monitor` 增加 `pg_stat_statements.track: none`。
- [`node_admin_ssh_exchange`](/docs/node/param/#node_admin_ssh_exchange) 默认改为 `false`，节点间不再默认互换管理员 SSH 公钥。
- [`kafka_rm_data`](/docs/kafka/param/#kafka_rm_data) 默认改为 `null`。移除整个集群时默认删除数据，移除单个成员时默认保留。
- [`claude_package`](/docs/vibe/param/#claude_package) 默认软件包名从 `claude` 改为 `claude-code`。

--------

## 模块参数导航

|                 模块                 |  参数组   |   参数量   | 说明                                   |
|:----------------------------------:|:------:|:-------:|:-------------------------------------|
|  [**`PGSQL`**](/docs/pgsql/param)  |   10   |   128   | PostgreSQL 高可用集群、备份与 PITR 配置         |
|  [**`INFRA`**](/docs/infra/param)  |   10   |   75    | 软件仓库与 Victoria 可观测基础设施               |
|   [**`NODE`**](/docs/node/param)   |   11   |   73    | 节点初始化、系统调优与运维基线                      |
|   [**`ETCD`**](/docs/etcd/param)   |   2    |   13    | ETCD 集群与移除保护参数                       |
|  [**`VAULT`**](/docs/vault/param)  |   2    |    9    | OpenBao 密钥管理集群与移除保护参数                |
|  [**`MINIO`**](/docs/minio/param)  |   2    |   22    | Silo 部署、观测与移除参数                      |
|  [**`REDIS`**](/docs/redis/param)  |   2    |   22    | Redis/Valkey 部署与移除参数                 |
| [**`DOCKER`**](/docs/docker/param) |   1    |    9    | Docker 引擎参数                          |
|  [**`JUICE`**](/docs/juice/param)  |   1    |    2    | JuiceFS 实例与缓存参数                      |
|   [**`VIBE`**](/docs/vibe/param)   |   6    |   18    | Code/Jupyter/Node.js/Claude/Codex 配置 |
|  [**`KAFKA`**](/docs/kafka/param)  |   2    |   19    | Kafka 部署参数（含 `kafka_jmx_exporter_enabled`）与移除保护参数 |
|  [**`MYSQL`**](/docs/mysql/param)  |   6    |   16    | 原生 MySQL 8.4 部署、备份、监控与移除参数           |
|              **合计**                | **55** | **406** | `files/cmdb.sql` 默认参数记录总数            |
{.wide .expand}

> CMDB 登记了 54 个参数组。文档将 INFRA 中合并登记的 `INFRA_ID` 和 `INFRA_PACKAGE` 分开列出，因此导航表共有 55 组。`NODE` 角色在 `defaults/main.yml` 中还包含平台派生参数 `node_tuned_profile_dir`（[**NODE 参数列表**](/docs/node/param) 共列 74 项）。原生 [**`MYSQL` 8.4**](/docs/mysql/param/#参数概览) 当前公开 16 个参数（含 `mysql_data`、`mysql_backup_dir`、`mysql_backup_retention` 与 3 个移除保护参数），固定的端口、软件版本和定时器不属于公开参数。

--------

## 参数组速览

|                 模块                 | 主要参数组                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|:----------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  [**`PGSQL`**](/docs/pgsql/param)  | [`PG_ID`](/docs/pgsql/param/#pg_id)、[`PG_BUSINESS`](/docs/pgsql/param/#pg_business)、[`PG_INSTALL`](/docs/pgsql/param/#pg_install)、[`PG_BOOTSTRAP`](/docs/pgsql/param/#pg_bootstrap)、[`PG_PROVISION`](/docs/pgsql/param/#pg_provision)、[`PG_BACKUP`](/docs/pgsql/param/#pg_backup)、[`PG_PITR`](/docs/pgsql/param/#pg_pitr-group)、[`PG_ACCESS`](/docs/pgsql/param/#pg_access)、[`PG_MONITOR`](/docs/pgsql/param/#pg_monitor)、[`PG_REMOVE`](/docs/pgsql/param/#pg_remove)                                |
|  [**`INFRA`**](/docs/infra/param)  | [`META`](/docs/infra/param/#meta)、[`CA`](/docs/infra/param/#ca)、[`INFRA_ID`](/docs/infra/param/#infra_id)、[`REPO`](/docs/infra/param/#repo)、[`INFRA_PACKAGE`](/docs/infra/param/#infra_package)、[`NGINX`](/docs/infra/param/#nginx)、[`DNS`](/docs/infra/param/#dns)、[`VICTORIA`](/docs/infra/param/#victoria)、[`PROMETHEUS`](/docs/infra/param/#prometheus)、[`GRAFANA`](/docs/infra/param/#grafana)                                                                                     |
|   [**`NODE`**](/docs/node/param)   | [`NODE_ID`](/docs/node/param/#node_id)、[`NODE_DNS`](/docs/node/param/#node_dns)、[`NODE_PACKAGE`](/docs/node/param/#node_package)、[`NODE_TUNE`](/docs/node/param/#node_tune)、[`NODE_SEC`](/docs/node/param/#node_sec)、[`NODE_ADMIN`](/docs/node/param/#node_admin)、[`NODE_TIME`](/docs/node/param/#node_time)、[`NODE_VIP`](/docs/node/param/#node_vip)<br>[`HAPROXY`](/docs/node/param/#haproxy)、[`NODE_EXPORTER`](/docs/node/param/#node_exporter)、[`VECTOR`](/docs/node/param/#vector) |
|   [**`ETCD`**](/docs/etcd/param)   | [`ETCD`](/docs/etcd/param/#etcd)、[`ETCD_REMOVE`](/docs/etcd/param/#etcd_remove)                                                                                                                                                                                                                                                                                                                                                                                                         |
|  [**`VAULT`**](/docs/vault/param)  | [`VAULT`](/docs/vault/param/#vault)、[`VAULT_REMOVE`](/docs/vault/param/#vault_remove)                                                                                                                                                                                                                                                                                                                                                                                                   |
|  [**`MINIO`**](/docs/minio/param)  | [`MINIO`](/docs/minio/param/#minio)、[`MINIO_REMOVE`](/docs/minio/param/#minio_remove)                                                                                                                                                                                                                                                                                                                                                                                                   |
|  [**`REDIS`**](/docs/redis/param)  | [`REDIS`](/docs/redis/param/#redis)、[`REDIS_REMOVE`](/docs/redis/param/#redis_remove)                                                                                                                                                                                                                                                                                                                                                                                                   |
| [**`DOCKER`**](/docs/docker/param) | [`DOCKER`](/docs/docker/param)                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|  [**`JUICE`**](/docs/juice/param)  | [`JUICE`](/docs/juice/param)                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|   [**`VIBE`**](/docs/vibe/param)   | [`VIBE`](/docs/vibe/param)（含通用参数、Code-Server、JupyterLab、Node.js、Claude Code、Codex CLI）                                                                                                                                                                                                                                                                                                                                                                                                 |
|  [**`KAFKA`**](/docs/kafka/param)  | [`KAFKA`](/docs/kafka/param/#参数概览)、[`KAFKA_REMOVE`](/docs/kafka/param/#临时受保护运维变量)                                                                                                                                                                                                                                                                                                                                                                                                       |
|  [**`MYSQL`**](/docs/mysql/param)  | [`MYSQL`](/docs/mysql/param/#参数概览)（含身份、目录、凭据、业务对象、备份、监控与受保护移除参数）                                                                                                                                                                                                                                                                                                                                                                                                                |
{.wide .expand}

--------

## 使用建议

- 首次部署优先阅读：[`NODE`](/docs/node/param)、[`INFRA`](/docs/infra/param)、[`PGSQL`](/docs/pgsql/param)
- 生产环境务必审查：`*_safeguard`、密码凭据、端口与网络暴露参数
- 变更前先在单集群小范围验证，再扩展到全局参数
