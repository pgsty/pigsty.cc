---
title: 别名翻译
weight: 30
description: Pigsty 提供软件包别名翻译机制，可以屏蔽底层操作系统的二进制包细节差异，让安装更简易。
icon: fa-solid fa-square-binary
module: [PGSQL]
categories: [参考]
---



包别名的实际展开结果以所用源码的 `roles/node_id/vars/*.yml` 映射文件为准。

PostgreSQL 在不同操作系统上的软件包命名规则存在显著差异：

- **EL 系统**（RHEL/Rocky/Alma/...）使用 `pgvector_18`，`postgis37_18` 这样的格式
- **Debian/Ubuntu 系统** 使用 `postgresql-18-pgvector`，`postgresql-18-postgis-3` 这样的格式

这种差异给用户带来了额外的认知负担：您需要记住不同系统的包名规则，还要处理 PostgreSQL 版本号嵌入的问题。


## 软件包别名

Pigsty 通过 **软件包别名（Package Alias）** 机制解决了这个问题：您只需使用统一的别名，Pigsty 会处理好所有细节：

```yaml
# 使用别名 —— 简单、统一、跨平台
pg_extensions: [ postgis, pgvector, timescaledb ]
```

```yaml
# 等效于 EL9 + PG18 上的实际包名
pg_extensions: [ postgis37_18, pgvector_18, timescaledb-tsl_18 ]
```

```yaml
# 等效于 Ubuntu 24 + PG18 上的实际包名
pg_extensions: [ postgresql-18-postgis-3, postgresql-18-pgvector, postgresql-18-timescaledb-tsl ]
```

## 别名翻译

别名还可以将一组软件包归类为一个整体，例如 Pigsty 默认安装的软件包 —— [**`pg_packages`**](/docs/pgsql/param#pg_packages) 的默认值是：

```yaml
pg_packages:                      # pg packages to be installed, alias can be used
  - pgsql-main pgsql-common
```

Pigsty 将查询当前的操作系统别名清单（假设为 [**`el10.x86_64`**](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el10.x86_64.yml)），将其翻译为 PGSQL 内核，扩展，以及工具包：

```yaml
pgsql-main:    "postgresql$v postgresql$v-server postgresql$v-libs postgresql$v-contrib postgresql$v-plperl postgresql$v-plpython3 postgresql$v-pltcl pg_repack_$v wal2json_$v pgvector_$v"
pgsql-common:  "patroni patroni-etcd pgbouncer pgbackrest pg-exporter pgbackrest-exporter vip-manager"
```

接下来，Pigsty 又进一步通过当前指定的 PG 大版本（假设 [**`pg_version`**](/docs/pgsql/param#pg_version) = `18`），将 `pgsql-main` 翻译为：

```yaml
pg18-main:   "postgresql18 postgresql18-server postgresql18-libs postgresql18-contrib postgresql18-plperl postgresql18-plpython3 postgresql18-pltcl pg_repack_18 wal2json_18 pgvector_18"
```

通过这种方式，Pigsty 屏蔽了软件包的复杂性，让用户可以简单的指定自己想要的功能组件。


----------------

## 哪些变量可以使用别名？

您可以在以下四个参数中使用包别名，别名会根据翻译流程自动转换为实际的软件包名称：

- [**`pg_extensions`**](/docs/pgsql/param#pg_extensions) - PG 扩展软件包
- [**`pg_packages`**](/docs/pgsql/param#pg_packages) - PG 内核/基础工具软件包
- [**`repo_packages`**](/docs/infra/param#repo_packages) - 软件包下载参数：下载到本地软件仓库的软件包
- [**`repo_extra_packages`**](/docs/infra/param#repo_extra_packages) - 扩展安装参数：额外下载到本地软件仓库的软件包


--------

## 别名列表

v4.7.0 的 PG19 分类包组加入 Citus（`pg19-olap`）、PL/JS（`pg19-lang`）和 tds_fdw（`pg19-fdw`）。Debian 和 Ubuntu 的映射还覆盖 jsquery、PL/Lua、PL/Profiler、pgpool 和 pg_failover_slots。原生 PG19 包组适用于 EL9/10、Debian 12/13 和 Ubuntu 22.04/24.04/26.04。EL8 使用 PG15–18。PG19 的 `pg19-fts` 包组包含 `pg_search`。EL9/10 的 `db2_fdw` 增加了 PG19 包别名，但默认 `pg19-fdw` 组跳过此包；EL9/10 x86_64 需要时可启用 `extra` 仓库并单独指定。

`pg19-olap` 还包含 [**pg_ducklake 1.1.0**](/ext/e/pg_ducklake/)。PG19 上建议将它和 `pg_duckdb` 放在不同的 PostgreSQL 实例中运行。

通用节点包组 `node-package2` 加入 `wg`。默认缓存组精简了部分重依赖工具；使用 OpenBao、KES、JuiceFS、DuckDB 或 vray 的离线环境，可用 `repo_extra_packages` 指定所需包或整个 `infra-extra` 包组。类别映射行末的注释列出了未纳入默认组的包。

你可以在 Pigsty 项目源代码的 [`roles/node_id/vars/`](https://github.com/pgsty/pigsty/tree/main/roles/node_id/vars) 目录下，找到各操作系统与架构对应的别名映射文件：

- [`el10.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el10.x86_64.yml)
- [`el10.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el10.aarch64.yml)
- [`el9.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el9.x86_64.yml)
- [`el9.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el9.aarch64.yml)
- [`el8.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el8.x86_64.yml)
- [`el8.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/el8.aarch64.yml)
- [`u26.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u26.x86_64.yml)
- [`u26.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u26.aarch64.yml)
- [`u24.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u24.x86_64.yml)
- [`u24.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u24.aarch64.yml)
- [`u22.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u22.x86_64.yml)
- [`u22.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/u22.aarch64.yml)
- [`d13.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/d13.x86_64.yml)
- [`d13.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/d13.aarch64.yml)
- [`d12.x86_64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/d12.x86_64.yml)
- [`d12.aarch64`](https://github.com/pgsty/pigsty/blob/main/roles/node_id/vars/d12.aarch64.yml)



----------------

## 工作原理


### 别名翻译流程

```bash
用户配置别名 --> 检测操作系统 -->  查找别名映射表 ---> 替换$v占位符 ---> 安装实际软件包
     ↓              ↓               ↓                               ↓
  postgis      el9.x86_64      postgis37_$v                 postgis37_18
  postgis      u24.x86_64      postgresql-$v-postgis-3      postgresql-18-postgis-3
```



### 版本占位符

Pigsty 的别名系统使用 `$v` 作为 PostgreSQL 版本号的占位符。当您使用 [`pg_version`](/docs/pgsql/param#pg_version) 指定了 PostgreSQL 版本后，所有别名中的 `$v` 都会被替换为实际版本号。

例如，当 `pg_version: 18` 时：

| 别名定义 (EL)             | 展开结果                  |
|-----------------------|-----------------------|
| `postgresql$v*`       | `postgresql18*`       |
| `pgvector_$v`         | `pgvector_18`         |
| `timescaledb-tsl_$v`  | `timescaledb-tsl_18`  |
{.full-width}

| 别名定义 (Debian/Ubuntu)            | 展开结果                            |
|---------------------------------|---------------------------------|
| `postgresql-$v`                 | `postgresql-18`                 |
| `postgresql-$v-pgvector`        | `postgresql-18-pgvector`        |
| `postgresql-$v-timescaledb-tsl` | `postgresql-18-timescaledb-tsl` |
{.full-width}


### 精确包名与通配符

EL 映射使用精确包名，例如 `postgis` → `postgis37_$v`、`pgvector` → `pgvector_$v`，不会自动追加 `*`。显式使用通配符可能安装更多子包；具体展开以对应平台的 `package_map` 为准。

别名展开只做名称映射与版本占位符替换，不会保证所选 PostgreSQL 版本、架构及仓库存在这个包。类别组也会按平台调整成员，使用前应核对 [**扩展可用性矩阵**](/ext/os/)。
