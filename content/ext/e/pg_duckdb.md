---
title: "pg_duckdb"
linkTitle: "pg_duckdb"
description: "在PostgreSQL中的嵌入式DuckDB扩展"
weight: 2430
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/duckdb/pg_duckdb">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">duckdb/pg_duckdb</div>
    <div class="ext-card__desc">https://github.com/duckdb/pg_duckdb</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_duckdb-1.2.3.tar.gz curl-8.23.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_duckdb-1.2.3.tar.gz curl-8.23.0.tar.gz</div>
    <div class="ext-card__desc">pg_duckdb-1.2.3.tar.gz curl-8.23.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_duckdb`**](/ext/e/pg_duckdb) | `1.2.3` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2430  | [**`pg_duckdb`**](/ext/e/pg_duckdb) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `duckdb` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_mooncake`](/ext/e/pg_mooncake) [`pg_ducklake`](/ext/e/pg_ducklake) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`pg_parquet`](/ext/e/pg_parquet) [`pg_lake`](/ext/e/pg_lake) [`pg_clickhouse`](/ext/e/pg_clickhouse) [`aws_s3`](/ext/e/aws_s3) [`file_fdw`](/ext/e/file_fdw) [`pg_bulkload`](/ext/e/pg_bulkload) [`columnar`](/ext/e/columnar) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pg_mooncake`](/ext/e/pg_mooncake) |
{.ext-table .ext-table--rel}


> Embeds DuckDB 2.0.1. Preload required. Conflicts with duckdb_fdw.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_duckdb` | - |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_duckdb_$v` | - |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-duckdb` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el9.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el9.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el10.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el10.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d12.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d12.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d13.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d13.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u22.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u22.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u24.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u24.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u26.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u26.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
@ el9.x86_64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 26.9MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_duckdb_19-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.7MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_duckdb_19-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_duckdb_19-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_duckdb_19-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 22.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 22.7MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 20.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_duckdb_18 pg_duckdb_18-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.8MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_duckdb_18-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_duckdb_18 pg_duckdb_18-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.3MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_duckdb_18-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 26.9MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_duckdb_18-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_duckdb_18-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_duckdb_18-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_duckdb_18-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 22.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 22.7MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 20.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_duckdb_17 pg_duckdb_17-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_duckdb_17-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_duckdb_17 pg_duckdb_17-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.3MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_duckdb_17-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 27.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_duckdb_17-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_duckdb_17-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_duckdb_17-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_duckdb_17-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 21.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 23.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 21.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_duckdb_16 pg_duckdb_16-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_duckdb_16-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_duckdb_16 pg_duckdb_16-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.2MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_duckdb_16-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 27.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_duckdb_16-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_duckdb_16-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_duckdb_16-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_duckdb_16-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 21.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 23.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 21.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_duckdb_15 pg_duckdb_15-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_duckdb_15-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_duckdb_15 pg_duckdb_15-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.2MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_duckdb_15-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 27.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_duckdb_15-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_duckdb_15-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 27.9MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_duckdb_15-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_duckdb_15-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 21.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 23.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 21.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_duckdb` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_duckdb         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_duckdb` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_duckdb
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_duckdb -v 19  # PG 19
pig ext install -y pg_duckdb -v 18  # PG 18
pig ext install -y pg_duckdb -v 17  # PG 17
pig ext install -y pg_duckdb -v 16  # PG 16
pig ext install -y pg_duckdb -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_duckdb_19       # PG 19
dnf install -y pg_duckdb_18       # PG 18
dnf install -y pg_duckdb_17       # PG 17
dnf install -y pg_duckdb_16       # PG 16
dnf install -y pg_duckdb_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-duckdb   # PG 19
apt install -y postgresql-18-pg-duckdb   # PG 18
apt install -y postgresql-17-pg-duckdb   # PG 17
apt install -y postgresql-16-pg-duckdb   # PG 16
apt install -y postgresql-15-pg-duckdb   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_duckdb'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_duckdb";
```

## 用法

来源：

- [README.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/README.md)
- [pg_duckdb.control](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/pg_duckdb.control)
- [sql/pg_duckdb--1.2.2--1.2.3.sql](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/sql/pg_duckdb--1.2.2--1.2.3.sql)
- [docs/settings.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/settings.md)
- [docs/foreign_tables.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/foreign_tables.md)
- [docs/transactions.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/transactions.md)
- [docs/gotchas_and_syntax.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/gotchas_and_syntax.md)

`pg_duckdb` 1.2.3 内嵌 DuckDB 2.0.1，用于分析 PostgreSQL 表和外部文件。应安装与服务端主版本匹配的文件；上游支持 PostgreSQL 14–19。扩展需要集群预加载，且不可迁移模式。

### 启用与查询

将库加入现有设置并重启 PostgreSQL：

```ini
shared_preload_libraries = 'pg_duckdb'
```

以超级用户安装扩展，并检查具有代表性的查询：

```sql
CREATE EXTENSION pg_duckdb;
CREATE TABLE orders (category text, amount numeric);
INSERT INTO orders VALUES ('a', 10), ('a', 20), ('b', 5);
SET duckdb.force_execution = true;
EXPLAIN SELECT category, sum(amount) FROM orders GROUP BY category;
SELECT category, sum(amount) FROM orders GROUP BY category;
SET duckdb.force_execution = false;
```

DuckDB 专用函数和远程操作可自动选择 DuckDB 执行。`read_parquet`、`read_csv` 与 `read_json` 用于读取外部文件；`duckdb.create_simple_secret` 用于配置存储凭据。

### 1.2.3 的外部表

SQL 升级会创建 `duckdb` 外部服务器，并向 PUBLIC 授予使用权限。只读外部表支持 Parquet、CSV 和 JSON，必须指定位置，可选指定格式与读取选项：

```sql
CREATE FOREIGN TABLE external_orders (
  category text,
  amount double precision
) SERVER duckdb OPTIONS (location 's3://example-bucket/orders.parquet');
SELECT * FROM external_orders;
```

空列列表会请求推断结构，并在创建时访问目标位置；显式声明列则不需要该推断访问。文件访问与凭据按查询角色解析，拥有 SQL 表权限并不代表拥有远程凭据。数据库权限和外部存储权限应分别限制。

### 配置与边界

`duckdb.postgres_role` 控制哪些角色能执行 DuckDB 和管理其凭据；默认仅超级用户允许执行。访问本地文件系统还受到 PostgreSQL 服务端文件角色及 DuckDB 设置的约束。应审慎授予角色成员资格，避免在共享查询历史中暴露凭据。

`duckdb.async_threads` 独立于工作线程控制异步 I/O，默认值为 -1，零会禁用其线程池。`duckdb.ieee_floating_point_ops` 默认为 false。在 PostgreSQL 15 及以上版本中，保留的设置前缀会拒绝未知 DuckDB 参数；过期的启动选项可能导致会话启动失败。

同一事务不能同时写 PostgreSQL 与 DuckDB 表，也不能混合两种引擎的 DDL。应保持 `duckdb.unsafe_allow_mixed_transactions` 关闭，否则可能因部分提交破坏一致性。在 PostgreSQL 函数中执行 DuckDB 仍默认禁用，其不安全模式可能导致崩溃。

### 升级

安装匹配的共享库，遵循预加载重启要求，再逐库更新扩展。1.2.3 将类型 `duckdb.json` 重命名为 `duckdb.any_json`，应检查依赖 SQL。如果已存在名为 `duckdb` 的外部服务器，升级会被阻止，必须先解决名称冲突再执行 SQL 更新。上游发布与软件包可用性应分别确认。
