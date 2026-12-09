---
title: "aux_mysql"
linkTitle: "aux_mysql"
description: "MySQL兼容辅助扩展模块"
weight: 9420
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgsty/openhalo">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgsty/openhalo</div>
    <div class="ext-card__desc">https://github.com/pgsty/openhalo</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/openhalodb-19.0.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">openhalodb-19.0.0.tar.gz</div>
    <div class="ext-card__desc">openhalodb-19.0.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`openhalo`**](/ext/e/aux_mysql) | `2.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license gpl30orlater" href="/ext/license#gpl30orlater">GPL-3.0-or-later</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9420  | [**`aux_mysql`**](/ext/e/aux_mysql) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `mysql` |
{.ext-table .wide .expand}

| **相关扩展** | [`mysql_fdw`](/ext/e/mysql_fdw) [`db_migrator`](/ext/e/db_migrator) [`postgres_fdw`](/ext/e/postgres_fdw) [`orafce`](/ext/e/orafce) [`db2fce`](/ext/e/db2fce) [`tds_fdw`](/ext/e/tds_fdw) [`db2_fdw`](/ext/e/db2_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires the OpenHalo kernel. OpenHalo 19 bundles aux_mysql 2.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19" >}} | `openhalo` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `19.0.0` | {{< pgvers "19" >}} | `openhalodb-19` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `19.0.0` | {{< pgvers "19" >}} | `openhalodb-19` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el9.x86_64.rpm pigsty 19.0.0 24.2MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/openhalodb-19-19.0.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el9.aarch64.rpm pigsty 19.0.0 23.8MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/openhalodb-19-19.0.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el10.x86_64.rpm pigsty 19.0.0 24.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/openhalodb-19-19.0.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el10.aarch64.rpm pigsty 19.0.0 23.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/openhalodb-19-19.0.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~bookworm_amd64.deb pigsty 19.0.0 24.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~bookworm_arm64.deb pigsty 19.0.0 23.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~trixie_amd64.deb pigsty 19.0.0 21.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~trixie_arm64.deb pigsty 19.0.0 21.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~jammy_amd64.deb pigsty 19.0.0 26.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~jammy_arm64.deb pigsty 19.0.0 25.7MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~noble_amd64.deb pigsty 19.0.0 24.2MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~noble_arm64.deb pigsty 19.0.0 23.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~resolute_amd64.deb pigsty 19.0.0 23.7MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~resolute_arm64.deb pigsty 19.0.0 23.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `openhalo` 扩展的 RPM / DEB 包：

```bash
pig build pkg openhalo         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `openhalo` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install openhalo
```

```bash {tab="pig" value="pig"}
pig ext install -y openhalo -v 19  # PG 19
```

```bash {tab="dnf" value="dnf"}
dnf install -y openhalodb-19       # PG 19
```

```bash {tab="apt" value="apt"}
apt install -y openhalodb-19   # PG 19
```


**预加载配置**：

```ini
shared_preload_libraries = 'aux_mysql'
```


**创建扩展**：

```sql
CREATE EXTENSION "aux_mysql";
```

## 用法

来源：

- [19.0.0 使用说明](https://github.com/pgsty/openhalo/blob/v19.0.0/README.md)
- [2.0 控制文件](https://github.com/pgsty/openhalo/blob/v19.0.0/contrib/aux_mysql/aux_mysql.control)

`aux_mysql` 2.0 随 OpenHalo 19.0.0 提供，支持 MySQL 线协议、语法和函数。运行 `pig install openhalo-19` 安装内核包 `openhalodb-19`。即使当前使用其他 PostgreSQL 大版本，这条命令也会选择 PG19。

### 启用与连接

OpenHalo 19 的新实例默认在 `shared_preload_libraries` 中加载 `aux_mysql`。扩展会创建 ICU 排序规则，数据库编码需支持 ICU，例如 `UTF8`。管理员通过 PostgreSQL 接口连接 `mysql.database` 指定的数据库（默认为 `postgres`），然后创建扩展。

```sql
CREATE EXTENSION aux_mysql;
SELECT extversion FROM pg_extension WHERE extname = 'aux_mysql';
```

在 OpenHalo 19 上查询应返回 `2.0`。启用 `mysql.listener_on` 后，MySQL 客户端可连接 `mysql.port`（默认 3306）。MySQL 数据库映射到该 PostgreSQL 数据库中的模式。扩展在安装库中注册类型转换，需要原生转换行为的工作负载可使用独立数据库。
