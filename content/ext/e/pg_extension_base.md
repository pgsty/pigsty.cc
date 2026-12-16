---
title: "pg_extension_base"
linkTitle: "pg_extension_base"
description: "Snowflake 提供的 PostgreSQL 扩展开发基础设施，支持库预加载、扩展生命周期后台工作进程和依赖管理"
weight: 2561
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_extension_base">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">main/pg_extension_base</div>
    <div class="ext-card__desc">https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_extension_base</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_lake-3.7.5.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_lake-3.7.5.tar.gz</div>
    <div class="ext-card__desc">pg_lake-3.7.5.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_lake`**](/ext/e/pg_lake) | `3.7` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2560  | [**`pg_lake`**](/ext/e/pg_lake) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `lake` |
| 2561  | [**`pg_extension_base`**](/ext/e/pg_extension_base) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `extension_base` |
| 2562  | [**`pg_extension_updater`**](/ext/e/pg_extension_updater) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `extension_updater` |
| 2563  | [**`pg_map`**](/ext/e/pg_map) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `map_type` |
| 2564  | [**`pg_lake_engine`**](/ext/e/pg_lake_engine) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `__lake__internal__nsp__` |
| 2565  | [**`pg_lake_iceberg`**](/ext/e/pg_lake_iceberg) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `lake_iceberg` |
| 2566  | [**`pg_lake_table`**](/ext/e/pg_lake_table) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `__pg_lake_table_writes` |
| 2567  | [**`pg_lake_copy`**](/ext/e/pg_lake_copy) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
| 2569  | [**`pg_lake_spatial`**](/ext/e/pg_lake_spatial) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_tle`](/ext/e/pg_tle) [`pg_readme`](/ext/e/pg_readme) [`pgextwlist`](/ext/e/pgextwlist) [`ddlx`](/ext/e/ddlx) [`pgdd`](/ext/e/pgdd) [`meta`](/ext/e/meta) [`pg_command_fw`](/ext/e/pg_command_fw) [`supautils`](/ext/e/supautils) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pg_extension_updater`](/ext/e/pg_extension_updater) [`pg_lake_engine`](/ext/e/pg_lake_engine) |
{.ext-table .ext-table--rel}


> Preload.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7` | {{< pgvers "19,18,17,16" >}} | `pg_lake` | - |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.5` | {{< pgvers "19,18,17,16" >}} | `pg_lake_$v` | - |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.5` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-lake` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | AVAIL PIGSTY 3.7.5 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_lake_19 pg_lake_19-3.7.5-1PGSTY.el9.x86_64.rpm pigsty 3.7.5 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_19-3.7.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_lake_19 pg_lake_19-3.7.5-1PGSTY.el9.aarch64.rpm pigsty 3.7.5 19.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_19-3.7.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_lake_19 pg_lake_19-3.7.5-1PGSTY.el10.x86_64.rpm pigsty 3.7.5 22.4MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_19-3.7.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_lake_19 pg_lake_19-3.7.5-1PGSTY.el10.aarch64.rpm pigsty 3.7.5 20.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_19-3.7.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb pigsty 3.7.5 20.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb pigsty 3.7.5 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb pigsty 3.7.5 21.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb pigsty 3.7.5 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb pigsty 3.7.5 20.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb pigsty 3.7.5 19.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~noble_amd64.deb pigsty 3.7.5 20.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~noble_arm64.deb pigsty 3.7.5 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb pigsty 3.7.5 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb pigsty 3.7.5 20.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb
@ el9.x86_64 18 pg_lake_18 pg_lake_18-3.7.5-1PGSTY.el9.x86_64.rpm pigsty 3.7.5 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_18-3.7.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_lake_18 pg_lake_18-3.7.5-1PGSTY.el9.aarch64.rpm pigsty 3.7.5 19.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_18-3.7.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_lake_18 pg_lake_18-3.7.5-1PGSTY.el10.x86_64.rpm pigsty 3.7.5 22.4MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_18-3.7.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_lake_18 pg_lake_18-3.7.5-1PGSTY.el10.aarch64.rpm pigsty 3.7.5 20.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_18-3.7.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb pigsty 3.7.5 20.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb pigsty 3.7.5 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb pigsty 3.7.5 21.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb pigsty 3.7.5 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb pigsty 3.7.5 20.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb pigsty 3.7.5 19.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~noble_amd64.deb pigsty 3.7.5 20.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~noble_arm64.deb pigsty 3.7.5 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb pigsty 3.7.5 21.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb pigsty 3.7.5 20.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 pg_lake_17 pg_lake_17-3.7.5-1PGSTY.el9.x86_64.rpm pigsty 3.7.5 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_17-3.7.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_lake_17 pg_lake_17-3.7.5-1PGSTY.el9.aarch64.rpm pigsty 3.7.5 19.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_17-3.7.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_lake_17 pg_lake_17-3.7.5-1PGSTY.el10.x86_64.rpm pigsty 3.7.5 22.4MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_17-3.7.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_lake_17 pg_lake_17-3.7.5-1PGSTY.el10.aarch64.rpm pigsty 3.7.5 20.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_17-3.7.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb pigsty 3.7.5 20.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb pigsty 3.7.5 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb pigsty 3.7.5 21.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb pigsty 3.7.5 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb pigsty 3.7.5 20.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb pigsty 3.7.5 19.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~noble_amd64.deb pigsty 3.7.5 20.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~noble_arm64.deb pigsty 3.7.5 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb pigsty 3.7.5 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb pigsty 3.7.5 20.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 pg_lake_16 pg_lake_16-3.7.5-1PGSTY.el9.x86_64.rpm pigsty 3.7.5 21.2MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_16-3.7.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_lake_16 pg_lake_16-3.7.5-1PGSTY.el9.aarch64.rpm pigsty 3.7.5 19.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_16-3.7.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_lake_16 pg_lake_16-3.7.5-1PGSTY.el10.x86_64.rpm pigsty 3.7.5 22.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_16-3.7.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_lake_16 pg_lake_16-3.7.5-1PGSTY.el10.aarch64.rpm pigsty 3.7.5 20.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_16-3.7.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb pigsty 3.7.5 20.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb pigsty 3.7.5 18.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb pigsty 3.7.5 21.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb pigsty 3.7.5 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb pigsty 3.7.5 20.7MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb pigsty 3.7.5 19.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~noble_amd64.deb pigsty 3.7.5 20.5MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~noble_arm64.deb pigsty 3.7.5 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb pigsty 3.7.5 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb pigsty 3.7.5 20.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.5-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_lake` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_lake         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_lake` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_lake
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_lake -v 19  # PG 19
pig ext install -y pg_lake -v 18  # PG 18
pig ext install -y pg_lake -v 17  # PG 17
pig ext install -y pg_lake -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_lake_19       # PG 19
dnf install -y pg_lake_18       # PG 18
dnf install -y pg_lake_17       # PG 17
dnf install -y pg_lake_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-lake   # PG 19
apt install -y postgresql-18-pg-lake   # PG 18
apt install -y postgresql-17-pg-lake   # PG 17
apt install -y postgresql-16-pg-lake   # PG 16
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_extension_base'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_extension_base";
```

## 用法

来源：

- [pg_extension_base.control (3.7.4)](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pg_extension_base/pg_extension_base.control)
- [pg_lake 3.7.4](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.4)
- [3.7.0 pg_extension_base.control](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.0/pg_extension_base/pg_extension_base.control)
- [3.7.0 v3.7.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.0)

- [官方 pg_extension_base README](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_extension_base/README.md)
- [版本 3.6 控制文件](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_extension_base/pg_extension_base.control)
- [SQL API 定义](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_extension_base/pg_extension_base--1.6.sql)
- [3.4 至 3.5 工作进程状态升级](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_extension_base/pg_extension_base--3.4--3.5.sql)
- [pg_lake 构建和预加载指南](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/docs/building-from-source.md)

- [Upstream 3.6.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.0)
- [3.5 to 3.6 SQL](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_extension_base/pg_extension_base--3.5--3.6.sql)

`pg_extension_base` 是 Snowflake 为其他 PostgreSQL 扩展提供的基础设施扩展。它提供了基于控制文件的库预加载、数据库级生命周期工作进程、依赖感知型更新以及短期附加工作进程。应用程序用户通常将其作为 `pg_lake` 的依赖项安装；扩展开发人员可以直接使用其 C 和 SQL API。

发行包 `3.7.4` 支持 PostgreSQL 16–19。本组件 SQL 版本为 `3.7`。

### 启用基础设施

在其他扩展可以使用 `pg_extension_base` 的启动机制之前，必须预加载它：

```ini
shared_preload_libraries = 'pg_extension_base'
```

重启 PostgreSQL，然后在一个托管依赖扩展的数据库中创建它：

```sql
CREATE EXTENSION pg_extension_base;

SELECT * FROM extension_base.list_preload_libraries();
SELECT * FROM extension_base.list_base_workers();
```

### 扩展开发人员工作流

一个依赖扩展可以使用控制文件指令请求启动加载：

```text
requires = 'pg_extension_base'
module_pathname = '$libdir/my_extension'
#!shared_preload_libraries
```

要附加数据库生命周期工作者，定义一个内部 C 函数并在扩展安装期间注册它：

```sql
CREATE FUNCTION my_extension.main_worker(internal)
RETURNS internal
LANGUAGE C
AS 'MODULE_PATHNAME', 'my_extension_main_worker';

SELECT extension_base.register_worker(
    'my_extension_main',
    'my_extension.main_worker'
);
```

基础设施在服务器启动、`CREATE EXTENSION` 或从模板创建数据库后会启动该工作者，并尝试在 `DROP EXTENSION` 或 `DROP DATABASE` 时停止它。

### SQL API 索引

- `extension_base.list_preload_libraries()`: 报告发现用于启动加载的扩展/库对。
- `extension_base.register_worker(name, regproc)` 和 `deregister_worker(name)`: 管理生命周期工作者注册；公共执行被撤销。
- `extension_base.list_base_workers()`: 报告基础工作者的数据库、扩展、PID 及重启状态。
- `extension_base.list_database_starters()`: 报告每个数据库的启动进程。
- `extension_base.run_attached(command, dbname)`: 在短生命周期工作者中运行命令，可选地在另一个数据库中，并返回命令 ID 和标签。

### 运维边界

- 生命周期工作者函数以超级用户身份运行且在事务之外。它们必须开始自己的事务、检查中断并避免信任用户控制的 SQL。
- 关于失败 `DROP` 操作的工作者终止是尽力而为；工作者代码必须容忍扩展短暂消失或停止被撤销。
- `run_attached` 用于独立工作的有界任务，可能独立于调用者提交。它不是长时间运行任务的分离作业队列。
- 版本 `3.5` 在 `extension_base.list_base_workers()` 中新增 `failure_count`，便于观察工作进程的重启退避。升级会删除并重建该函数；迁移前应检查依赖对象及显式授权。

### 上游 3.6.0

上游 3.6.0 增加 PostgreSQL 19 支持，并使用 DuckDB 1.5.6。应部署匹配动态库与 `pgduck_server`，保持预加载 `pg_extension_base`，重启加载旧库的进程，并执行所提供的 SQL 升级到 3.6。此组件从 3.5 到 3.6 的 SQL 迁移为空，但运行库及依赖仍须按同一发布协调升级。

### 升级到 3.7.4

3.7.0 引入 SQL 版本 3.7。从 3.7.3 安装升级时，一并替换整个包族的动态库与 `pgduck_server`，并重启已载入旧代码的进程。已在 SQL 3.7 的数据库保留该版本。更早的安装应按依赖顺序应用随包脚本，并检查各组件的 `extversion`。
