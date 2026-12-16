---
title: "pg_ducklake"
linkTitle: "pg_ducklake"
description: "基于 DuckDB 与 Parquet 的 DuckLake 湖仓一体扩展"
weight: 2490
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/relytcloud/pg_ducklake">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">relytcloud/pg_ducklake</div>
    <div class="ext-card__desc">https://github.com/relytcloud/pg_ducklake</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_ducklake-1.1.0.tar.gz CRoaring-4.7.2-amalgamation.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_ducklake-1.1.0.tar.gz CRoaring-4.7.2-amalgamation.tar.gz</div>
    <div class="ext-card__desc">pg_ducklake-1.1.0.tar.gz CRoaring-4.7.2-amalgamation.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_ducklake`**](/ext/e/pg_ducklake) | `1.1.0` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2490  | [**`pg_ducklake`**](/ext/e/pg_ducklake) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `ducklake` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_lake`](/ext/e/pg_lake) [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_mooncake`](/ext/e/pg_mooncake) [`pg_parquet`](/ext/e/pg_parquet) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`aws_s3`](/ext/e/aws_s3) [`file_fdw`](/ext/e/file_fdw) [`pg_bulkload`](/ext/e/pg_bulkload) [`columnar`](/ext/e/columnar) [`pg_clickhouse`](/ext/e/pg_clickhouse) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> On PG19, isolate pg_duckdb or test ducklake.threads=1.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_ducklake` | - |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_ducklake_$v` | - |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-ducklake` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el9.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el10.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el10.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d12.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d12.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d13.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d13.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u22.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u22.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u24.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u24.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u26.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u26.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
@ el9.x86_64 19 pg_ducklake_19 pg_ducklake_19-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 20.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_ducklake_19-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_ducklake_19 pg_ducklake_19-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 18.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_ducklake_19-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_ducklake_19 pg_ducklake_19-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 21.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_ducklake_19-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_ducklake_19 pg_ducklake_19-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 19.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_ducklake_19-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 15.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 16.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 19.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 17.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 19.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 20.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-ducklake postgresql-19-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 19.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-19-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 18 pg_ducklake_18 pg_ducklake_18-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 20.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_ducklake_18-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_ducklake_18 pg_ducklake_18-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 18.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_ducklake_18-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_ducklake_18 pg_ducklake_18-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 21.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_ducklake_18-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_ducklake_18 pg_ducklake_18-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 19.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_ducklake_18-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 15.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 16.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 19.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 17.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 19.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 20.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-ducklake postgresql-18-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 19.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-18-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 pg_ducklake_17 pg_ducklake_17-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 20.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_ducklake_17-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_ducklake_17 pg_ducklake_17-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 18.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_ducklake_17-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_ducklake_17 pg_ducklake_17-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 21.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_ducklake_17-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_ducklake_17 pg_ducklake_17-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 19.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_ducklake_17-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 15.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 19.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 16.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 19.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 17.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 19.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 20.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-ducklake postgresql-17-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 19.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-17-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 pg_ducklake_16 pg_ducklake_16-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 20.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_ducklake_16-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_ducklake_16 pg_ducklake_16-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 18.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_ducklake_16-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_ducklake_16 pg_ducklake_16-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 21.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_ducklake_16-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_ducklake_16 pg_ducklake_16-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 19.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_ducklake_16-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 15.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 19.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 16.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 19.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 17.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 19.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 20.7MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-ducklake postgresql-16-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 19.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-16-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 15 pg_ducklake_15 pg_ducklake_15-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 20.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_ducklake_15-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_ducklake_15 pg_ducklake_15-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 18.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_ducklake_15-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_ducklake_15 pg_ducklake_15-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 21.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_ducklake_15-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_ducklake_15 pg_ducklake_15-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 19.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_ducklake_15-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 15.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 19.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 16.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 19.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 17.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 19.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 18.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 20.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-ducklake postgresql-15-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 19.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-ducklake/postgresql-15-pg-ducklake_1.1.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_ducklake` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_ducklake         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_ducklake` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_ducklake
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_ducklake -v 19  # PG 19
pig ext install -y pg_ducklake -v 18  # PG 18
pig ext install -y pg_ducklake -v 17  # PG 17
pig ext install -y pg_ducklake -v 16  # PG 16
pig ext install -y pg_ducklake -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_ducklake_19       # PG 19
dnf install -y pg_ducklake_18       # PG 18
dnf install -y pg_ducklake_17       # PG 17
dnf install -y pg_ducklake_16       # PG 16
dnf install -y pg_ducklake_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-ducklake   # PG 19
apt install -y postgresql-18-pg-ducklake   # PG 18
apt install -y postgresql-17-pg-ducklake   # PG 17
apt install -y postgresql-16-pg-ducklake   # PG 16
apt install -y postgresql-15-pg-ducklake   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_ducklake'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_ducklake";
```

## 用法

来源：

- [README](https://github.com/relytcloud/pg_ducklake/blob/v1.1.0/README.md)
- [Release 1.1.0](https://github.com/relytcloud/pg_ducklake/releases/tag/v1.1.0)
- [Documentation](https://github.com/relytcloud/pg_ducklake/tree/v1.1.0/pg_ducklake/docs)
- [pg_ducklake.control](https://github.com/relytcloud/pg_ducklake/blob/v1.1.0/pg_ducklake/pg_ducklake.control)
- [pg_ducklake--1.0.3--1.1.0.sql](https://github.com/relytcloud/pg_ducklake/blob/v1.1.0/pg_ducklake/sql/pg_ducklake--1.0.3--1.1.0.sql)
- [settings.md](https://github.com/relytcloud/pg_ducklake/blob/v1.1.0/pg_ducklake/docs/settings.md)

`pg_ducklake` 为 PostgreSQL 增加 DuckLake 表。DuckLake 元数据存储在 PostgreSQL 中，表数据以 Parquet 格式存储并通过 DuckDB 查询，让 PostgreSQL SQL 客户端可以使用快照、时间旅行查询、分区、排序键和外部对象存储等湖仓功能。

1.1.0 新增 PostgreSQL 19 支持，PGSTY 包覆盖 PostgreSQL 15–19。将 `pg_ducklake` 加入 `shared_preload_libraries`，重启 PostgreSQL 后再创建扩展。

在 PostgreSQL 19 上同时预加载 `pg_duckdb` 1.2.3 和 `pg_ducklake` 1.1.0 时，PGSTY 测试中出现过间歇性的目录初始化失败。建议分实例运行。必须共用实例时，请先验证 `ducklake.threads = 1`。本批 40 次单线程测试均通过。

### 创建 DuckLake 表

```sql
CREATE EXTENSION pg_ducklake;

CREATE TABLE events (
  id int,
  kind text,
  ts timestamptz
) USING ducklake;

INSERT INTO events VALUES
  (1, 'login', now()),
  (2, 'click', now());

SELECT * FROM events ORDER BY id;
```

当数据需要放在默认路径之外时，应显式设置表路径：

```sql
CREATE TABLE lake_events (
  id int,
  payload jsonb
) USING ducklake WITH (
  ducklake.table_path = 's3://my-bucket/prefix/'
);
```

### 时间旅行查询

在开启自动提交的 `psql` 中，先记下快照，再删除一行并读取旧值。按上例插入的两行数据，历史快照中的行数为 2，ID 之和为 3。

```sql
SELECT max(snapshot_id) AS before_delete
FROM ducklake.ducklake_snapshot \gset

DELETE FROM events WHERE id = 1;

SELECT count(*), sum(r['id']::integer)
FROM ducklake.time_travel('events', :before_delete::bigint) AS r;
```

### 转换与加载数据

可以从已有的 PostgreSQL 堆表或外部数据读取器创建 DuckLake 表：

```sql
CREATE TABLE row_store AS
SELECT i AS id, 'hello pg_ducklake' AS msg
FROM generate_series(1, 10000) AS i;

CREATE TABLE col_store USING ducklake AS
SELECT * FROM row_store;

CREATE TABLE titanic USING ducklake AS
SELECT * FROM ducklake.read_csv('https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv');
```

### 内联、分区与维护

小批量写入默认内联到元数据中，避免产生大量小 Parquet 文件。可以调整行数限制或显式刷出数据：

```sql
CALL ducklake.set_option('data_inlining_row_limit', 100);
SELECT * FROM ducklake.flush_inlined_data('events'::regclass);
```

为表设置分区键和排序键，以便执行裁剪和分析：

```sql
CALL ducklake.set_partition('events'::regclass, 'bucket(4, id)', 'month(ts)');
CREATE INDEX ON events USING ducklake_sorted (id, ts);
```

当自动后台维护不足时，可以按需执行维护：

```sql
SELECT * FROM ducklake.merge_adjacent_files('events'::regclass);
CALL ducklake.set_option('expire_older_than', '7 days');
SELECT * FROM ducklake.expire_snapshots();
SELECT * FROM ducklake.cleanup_old_files();
```

### 外部 DuckDB 访问

DuckDB 客户端可以挂载同一份 DuckLake 元数据：

```sql
INSTALL ducklake;
LOAD ducklake;
ATTACH 'ducklake:postgres:dbname=postgres host=localhost' AS my_ducklake
  (METADATA_SCHEMA 'ducklake');

SELECT * FROM my_ducklake.public.events;
```

### 注意事项

- 云凭据通过 `ducklake_secret` 外部服务器和逐用户映射存储；应像保护其他数据库密钥一样保护这些目录对象。
- 对于从堆表到 DuckLake 的增量转换，上游指向单独的 `pg_duckpipe` 项目。

### 1.0.3 的正确性与快照修复

1.0.3 修复 auto_explain 导致查询失败、INSERT 执行两次或进程崩溃的问题，并修复非 C 文本排序规则下的过滤、连接及 real 列裁剪。后台维护会将替换后的文件保留到 delete_older_than 允许删除，以保护旧快照读者。直接插入及 COPY FROM STDIN 现在正确保存 numeric、数组值并维护列统计信息。再次运行凭据辅助函数会替换同类型、同范围的 secret，避免旧副本遮蔽新凭据。

### 升级到 1.1.0

更换匹配的二进制文件并重启 PostgreSQL 后，在各个运行 1.0.3 的数据库中执行 `ALTER EXTENSION pg_ducklake UPDATE TO '1.1.0'`，然后核对原有数据和历史快照。升级脚本为使用 `r['id']` 等字段的表达式增加运算符，新版本也支持对 DuckLake 表执行 `TRUNCATE`。
