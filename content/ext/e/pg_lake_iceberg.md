---
title: "pg_lake_iceberg"
linkTitle: "pg_lake_iceberg"
description: "PostgreSQL 中的 Iceberg 实现"
weight: 2565
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_iceberg">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">main/pg_lake_iceberg</div>
    <div class="ext-card__desc">https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_iceberg</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_lake-3.7.4.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_lake-3.7.4.tar.gz</div>
    <div class="ext-card__desc">pg_lake-3.7.4.tar.gz</div>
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

| **相关扩展** | [`pg_lake_engine`](/ext/e/pg_lake_engine) [`plpgsql`](/ext/e/plpgsql) [`pg_ducklake`](/ext/e/pg_ducklake) [`pg_parquet`](/ext/e/pg_parquet) [`pg_duckdb`](/ext/e/pg_duckdb) [`aws_s3`](/ext/e/aws_s3) [`file_fdw`](/ext/e/file_fdw) [`pg_bulkload`](/ext/e/pg_bulkload) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`pg_mooncake`](/ext/e/pg_mooncake) [`pg_fact_loader`](/ext/e/pg_fact_loader) [`pg_clickhouse`](/ext/e/pg_clickhouse) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pg_lake_copy`](/ext/e/pg_lake_copy) [`pg_lake_table`](/ext/e/pg_lake_table) |
{.ext-table .ext-table--rel}


> Install SQL uses PL/pgSQL.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7` | {{< pgvers "19,18,17,16" >}} | `pg_lake` | `pg_lake_engine`, `plpgsql` |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.4` | {{< pgvers "19,18,17,16" >}} | `pg_lake_$v` | - |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.4` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-lake` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_lake_19 pg_lake_19-3.7.4-1PGSTY.el9.x86_64.rpm pigsty 3.7.4 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_19-3.7.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_lake_19 pg_lake_19-3.7.4-1PGSTY.el9.aarch64.rpm pigsty 3.7.4 19.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_19-3.7.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_lake_19 pg_lake_19-3.7.4-1PGSTY.el10.x86_64.rpm pigsty 3.7.4 22.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_19-3.7.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_lake_19 pg_lake_19-3.7.4-1PGSTY.el10.aarch64.rpm pigsty 3.7.4 20.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_19-3.7.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb pigsty 3.7.4 20.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb pigsty 3.7.4 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb pigsty 3.7.4 21.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb pigsty 3.7.4 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb pigsty 3.7.4 20.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb pigsty 3.7.4 19.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~noble_amd64.deb pigsty 3.7.4 20.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~noble_arm64.deb pigsty 3.7.4 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb pigsty 3.7.4 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-lake postgresql-19-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb pigsty 3.7.4 20.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb
@ el9.x86_64 18 pg_lake_18 pg_lake_18-3.7.4-1PGSTY.el9.x86_64.rpm pigsty 3.7.4 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_18-3.7.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_lake_18 pg_lake_18-3.7.4-1PGSTY.el9.aarch64.rpm pigsty 3.7.4 19.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_18-3.7.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_lake_18 pg_lake_18-3.7.4-1PGSTY.el10.x86_64.rpm pigsty 3.7.4 22.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_18-3.7.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_lake_18 pg_lake_18-3.7.4-1PGSTY.el10.aarch64.rpm pigsty 3.7.4 20.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_18-3.7.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb pigsty 3.7.4 20.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb pigsty 3.7.4 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb pigsty 3.7.4 21.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb pigsty 3.7.4 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb pigsty 3.7.4 20.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb pigsty 3.7.4 19.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~noble_amd64.deb pigsty 3.7.4 20.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~noble_arm64.deb pigsty 3.7.4 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb pigsty 3.7.4 21.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-lake postgresql-18-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb pigsty 3.7.4 20.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 pg_lake_17 pg_lake_17-3.7.4-1PGSTY.el9.x86_64.rpm pigsty 3.7.4 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_17-3.7.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_lake_17 pg_lake_17-3.7.4-1PGSTY.el9.aarch64.rpm pigsty 3.7.4 19.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_17-3.7.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_lake_17 pg_lake_17-3.7.4-1PGSTY.el10.x86_64.rpm pigsty 3.7.4 22.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_17-3.7.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_lake_17 pg_lake_17-3.7.4-1PGSTY.el10.aarch64.rpm pigsty 3.7.4 20.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_17-3.7.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb pigsty 3.7.4 20.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb pigsty 3.7.4 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb pigsty 3.7.4 21.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb pigsty 3.7.4 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb pigsty 3.7.4 20.7MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb pigsty 3.7.4 19.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~noble_amd64.deb pigsty 3.7.4 20.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~noble_arm64.deb pigsty 3.7.4 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb pigsty 3.7.4 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-lake postgresql-17-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb pigsty 3.7.4 20.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 pg_lake_16 pg_lake_16-3.7.4-1PGSTY.el9.x86_64.rpm pigsty 3.7.4 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_16-3.7.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_lake_16 pg_lake_16-3.7.4-1PGSTY.el9.aarch64.rpm pigsty 3.7.4 19.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_16-3.7.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_lake_16 pg_lake_16-3.7.4-1PGSTY.el10.x86_64.rpm pigsty 3.7.4 22.2MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_16-3.7.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_lake_16 pg_lake_16-3.7.4-1PGSTY.el10.aarch64.rpm pigsty 3.7.4 20.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_16-3.7.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb pigsty 3.7.4 20.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb pigsty 3.7.4 18.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb pigsty 3.7.4 21.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb pigsty 3.7.4 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb pigsty 3.7.4 20.7MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb pigsty 3.7.4 19.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~noble_amd64.deb pigsty 3.7.4 20.5MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~noble_arm64.deb pigsty 3.7.4 19.2MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb pigsty 3.7.4 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-lake postgresql-16-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb pigsty 3.7.4 20.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake_3.7.4-1PGSTY~resolute_arm64.deb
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


**创建扩展**：

```sql
CREATE EXTENSION "pg_lake_iceberg" CASCADE;  -- 依赖: pg_lake_engine, plpgsql
```

## 用法

来源：

- [pg_lake_iceberg.control (3.7.4)](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pg_lake_iceberg/pg_lake_iceberg.control)
- [pg_lake 3.7.4](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.4)
- [3.7.0 pg_lake_iceberg.control](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.0/pg_lake_iceberg/pg_lake_iceberg.control)
- [3.7.0 v3.7.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.0)
- [3.7.0 table-options.md](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.0/docs/table-options.md)
- [3.7.0 data-types.md](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.0/docs/data-types.md)
- [3.7.0 iceberg-catalogs.md](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.0/docs/iceberg-catalogs.md)

- [3.6.1](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.1)
- [3.6.1](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.1/docs/table-options.md)
- [3.6.1](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.1/docs/iceberg-catalogs.md)

- [官方Iceberg表指南](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/docs/iceberg-tables.md)
- [版本3.6控制文件](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_iceberg/pg_lake_iceberg.control)
- [Iceberg元数据SQL API](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_iceberg/pg_lake_iceberg--3.0.sql)
- [版本3.4目录FDW SQL](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_iceberg/pg_lake_iceberg--3.3--3.4.sql)

- [Upstream 3.6.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.0)
- [3.5 to 3.6 SQL](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_lake_iceberg/pg_lake_iceberg--3.5--3.6.sql)

`pg_lake_iceberg` 在PostgreSQL内部实现了Iceberg的元数据、快照、清单、分区规范和目录集成。依赖它的 `pg_lake_table` 组件提供常用的 `CREATE TABLE ... USING iceberg` 语法；用户通常通过 `pg_lake` 安装这两个组件。

发行包 `3.7.4` 支持 PostgreSQL 16–19。本组件 SQL 版本为 `3.7`。

### 创建并检查一个Iceberg表

```sql
CREATE EXTENSION pg_lake CASCADE;

SET pg_lake_iceberg.default_location_prefix =
    's3://analytics-bucket/warehouse';

CREATE TABLE events (
    event_time timestamptz NOT NULL,
    user_id bigint NOT NULL,
    payload jsonb
) USING iceberg
WITH (partition_by = 'day(event_time), bucket(32, user_id)');

SELECT table_namespace, table_name, metadata_location
FROM iceberg_tables
WHERE table_name = 'events';
```

检查Iceberg元数据文件及其引用的状态：

```sql
SELECT lake_iceberg.metadata(metadata_location)
FROM iceberg_tables
WHERE table_name = 'events';

SELECT f.*
FROM iceberg_tables AS t
CROSS JOIN LATERAL lake_iceberg.files(t.metadata_location) AS f
WHERE t.table_name = 'events';
```

### 元数据和目录API

- `iceberg_tables`: `pg_catalog` 视图，结合本地管理表和外部目录条目。
- `iceberg_namespace_properties`: 目录命名空间属性。
- `lake_iceberg.metadata(uri)`: 原始Iceberg元数据JSON。
- `lake_iceberg.files(uri)`: 清单路径、内容类型、数据文件路径/格式、规范ID、记录数和文件大小。
- `lake_iceberg.snapshots(uri)`: 序列号、快照ID、时间戳和清单列表路径。
- `lake_iceberg.data_file_stats(uri)`: 每个文件的序列号及下限/上限；执行权限授予 `lake_read` 而非 `PUBLIC`。
- `iceberg_catalog`: 版本3.4 FDW，用于命名PostgreSQL、对象存储或REST目录配置。

定义一个用户管理的REST目录服务器，并将凭据保存在用户映射中：

```sql
CREATE SERVER my_polaris TYPE 'rest'
FOREIGN DATA WRAPPER iceberg_catalog
OPTIONS (rest_endpoint 'https://polaris.example.com');

CREATE USER MAPPING FOR app_role SERVER my_polaris
OPTIONS (client_id 'app', client_secret 'secret');

CREATE TABLE catalog_events (id bigint)
USING iceberg
WITH (catalog = 'my_polaris');
```

### 目录和存储注意事项

- 用户创建的目录服务器需要自己的 `USER MAPPING` 凭证，不会回退到内置的REST目录凭证GUC。
- 内置的 `postgres`、`object_store` 和 `rest` 目录映射到不可变的扩展拥有者服务器。通过文档中的GUC进行配置，而不是修改这些服务器。
- 对 `iceberg_tables` 的外部修改默认被阻止，因为更改元数据可能会破坏pg_lake的事务和查询引擎一致性。
- Iceberg写操作应分批执行。每次语句可以添加Parquet文件和快照；常规 `VACUUM` 会压缩小文件并根据表/GUC策略过期数据。
- Iceberg对某些PostgreSQL值有更窄的表现形式。默认的 `out_of_range_values = 'error'` 保持完整性；`clamp` 默默改变超出范围的时间戳值，并用 `NULL` 替换一些不支持的值。

Iceberg 从 `3.4` 到 `3.5` 的 SQL 迁移脚本为空；补丁级目录与对象删除修复仍须依靠匹配的 `3.5.3` 二进制。

### 上游 3.6.0

上游 3.6.0 增加 PostgreSQL 19 支持，并使用 DuckDB 1.5.6。应部署匹配动态库与 `pgduck_server`，保持预加载 `pg_extension_base`，重启加载旧库的进程，并执行所提供的 SQL 升级到 3.6。此组件从 3.5 到 3.6 的 SQL 迁移为空，但运行库及依赖仍须按同一发布协调升级。

### 上游 3.6.1 目录行为

通过 `catalog = 'snowflake'` 挂接且自动推断列的只读表，现在默认将 `lowercase_column_names` 设为 true。其他文档描述的只读目录场景保留原有默认值；该选项在建表时固定，不会重命名已有列。挂接新表时应检查推断列名与大小写冲突。

整个家族的 SQL 版本仍为 3.6。扩展库与 `pgduck_server` 需要匹配部署，该补丁也在查询服务中包含 Brotli 解码器安全修正。既有软件包版本单独记录，不能证明已安装这一上游补丁。

### 升级到 3.7.4

3.7.0 引入 SQL 版本 3.7。从 3.7.3 安装升级时，一并替换整个包族的动态库与 `pgduck_server`，并重启已载入旧代码的进程。已在 SQL 3.7 的数据库保留该版本。更早的安装应按依赖顺序应用随包脚本，并检查各组件的 `extversion`。

新挂接的只读 `catalog = 'snowflake'` 表默认启用 `lowercase_column_names`，该选项在建表时固定，大小写折叠冲突会报错。对于 PostgreSQL 17+ 的无限间隔，`out_of_range_values = 'error'` 会拒绝写入，`clamp` 则静默保存为 NULL。启用前应评估这种信息丢失。

`lake_iceberg.catalog_stats()` 返回服务器启动以来非零的 REST 目录计数器，包括请求、重试、扫描和凭据结果，不暴露表名或命名空间名。
