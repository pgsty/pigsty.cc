---
title: "pg_lake_engine"
linkTitle: "pg_lake_engine"
description: "用于数据湖查询的查询引擎"
weight: 2564
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_engine">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">main/pg_lake_engine</div>
    <div class="ext-card__desc">https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_engine</div>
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

| **相关扩展** | [`pg_extension_base`](/ext/e/pg_extension_base) [`pg_map`](/ext/e/pg_map) [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_ducklake`](/ext/e/pg_ducklake) [`pg_mooncake`](/ext/e/pg_mooncake) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`pg_parquet`](/ext/e/pg_parquet) [`pg_clickhouse`](/ext/e/pg_clickhouse) [`columnar`](/ext/e/columnar) [`storage_engine`](/ext/e/storage_engine) [`orioledb`](/ext/e/orioledb) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pg_lake_copy`](/ext/e/pg_lake_copy) [`pg_lake_iceberg`](/ext/e/pg_lake_iceberg) [`pg_lake_table`](/ext/e/pg_lake_table) |
{.ext-table .ext-table--rel}


> Matching pgduck_server required.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7` | {{< pgvers "19,18,17,16" >}} | `pg_lake` | `pg_extension_base`, `pg_map` |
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
CREATE EXTENSION "pg_lake_engine" CASCADE;  -- 依赖: pg_extension_base, pg_map
```

## 用法

来源：

- [pg_lake_engine.control (3.7.4)](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pg_lake_engine/pg_lake_engine.control)
- [pg_lake 3.7.4](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.4)
- [3.7.0 pg_lake_engine.control](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.0/pg_lake_engine/pg_lake_engine.control)
- [3.7.0 v3.7.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.0)

- [Upstream source](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.2)

- [3.6.1](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.1)
- [3.6.1](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.1/docs/table-options.md)
- [3.6.1](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.1/docs/iceberg-catalogs.md)

- [官方pg_lake架构概述](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/README.md#architecture)
- [版本3.6控制文件](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_engine/pg_lake_engine.control)
- [基础SQL对象](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_engine/pg_lake_engine--3.0.sql)
- [3.5 清理重试状态迁移](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_engine/pg_lake_engine--3.4--3.5.sql)

- [Upstream 3.6.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.0)
- [3.5 to 3.6 SQL](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_engine/pg_lake_engine--3.5--3.6.sql)

`pg_lake_engine` 是pg_lake表、复制和Iceberg扩展共享的执行层。它重写符合条件的PostgreSQL工作以供 `pgduck_server` 使用，映射PostgreSQL和DuckDB值，并跟踪在中止或表变更后必须删除的远程文件。它是内部依赖项而非独立的分析接口。

发行包 `3.7.4` 支持 PostgreSQL 16–19。本组件 SQL 版本为 `3.7`。

### 部署边界

通过顶级扩展安装它，使其依赖图和预加载指令保持一致：

```ini
shared_preload_libraries = 'pg_extension_base'
```

```sql
CREATE EXTENSION pg_lake CASCADE;
```

`pg_lake_engine` 需要 `pg_extension_base` 和 `pg_map`。查询执行还需要一个运行中的本地 `pgduck_server`；仅创建此扩展不会提供可用的湖表。

### 用户可见对象

- 角色 `lake_read`、`lake_write` 和 `lake_read_write`：被其他组件消费的共享权限组。
- `to_postgres(any)`：返回其输入并强制该表达式在PostgreSQL中而不是推送到湖引擎中进行评估。
- `to_date(double precision)`：将常见的Parquet中的天数自Unix纪元值转换为PostgreSQL `date`。
- `lake_engine.deletion_queue`：跟踪已提交的孤儿文件清理；可由 `lake_write` 读取。
- `lake_engine.in_progress_files`：跟踪未提交事务产生的文件。
- `lake_engine.flush_deletion_queue(regclass)` 和 `flush_in_progress_queue()`：用于维护路径的特权清理函数。

```sql
SELECT to_postgres(application_only_function(payload))
FROM external_events;
```

仅在表达式无法或不应下推时使用 `to_postgres()`；将数据拉回PostgreSQL可能会显著增加传输和执行成本。

### 内部状态与注意事项

- `__lake__internal__nsp__` 函数是规划器/解析器占位符，不是受支持的直接SQL API。
- 不要手动更新或删除队列行。清理函数需要扩展的对象存储凭证和特权角色，并且仅应在操作工具文档中指定的情况下调用。
- 版本 `3.5` 在 `lake_engine.deletion_queue` 中新增 `last_attempt_at`。清理重试由 `pg_lake_engine.vacuum_file_remove_retry_interval` 控制间隔，`pg_lake_engine.vacuum_file_remove_max_retries` 限制实际尝试次数，而不是统计无关的 VACUUM 执行轮次。
- 角色是集群范围的对象，在一个数据库中可能会超出扩展实例的存在；在移除pg_lake时需单独审查成员资格。

### 上游 3.6.0

上游 3.6.0 增加 PostgreSQL 19 支持，并使用 DuckDB 1.5.6。应部署匹配动态库与 `pgduck_server`，保持预加载 `pg_extension_base`，重启加载旧库的进程，并执行所提供的 SQL 升级到 3.6。引擎迁移增加内部 UUID 下推包装函数，用于规划与反解析，不是通用应用 API。

### 上游 3.6.1 运行时更新

将匹配的 3.6.1 `pgduck_server` 与扩展库一同部署。本补丁回移 Brotli 解码器安全修正，并将查询服务 S3 上传器的最大文件大小降至 50 GB。SQL 版本仍为 3.6，SQL 版本不变不能证明已部署修补后的查询服务。C 层 COPY 查询导出接口属于内部集成工作，不是该组件新增的 SQL 函数。

### 上游 3.6.2

3.6.2 补丁修正 pgduck_server 逐字节传输 CSV 值的处理。应部署与扩展库匹配的查询服务二进制，并重新连接或重启仍持有旧代码的进程。组件 SQL 版本仍为 3.6，extversion 不变不能证明查询服务修复已经安装。软件包可用性仍是单独的目录事实。

### 升级到 3.7.4

3.7.0 引入 SQL 版本 3.7。从 3.7.3 安装升级时，一并替换整个包族的动态库与 `pgduck_server`，并重启已载入旧代码的进程。已在 SQL 3.7 的数据库保留该版本。更早的安装应按依赖顺序应用随包脚本，并检查各组件的 `extversion`。
