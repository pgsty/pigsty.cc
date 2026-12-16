---
title: "pg_mooncake"
linkTitle: "pg_mooncake"
description: "为 PostgreSQL 表创建只读列存镜像"
weight: 2440
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgsty/pg_mooncake">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgsty/pg_mooncake</div>
    <div class="ext-card__desc">https://github.com/pgsty/pg_mooncake</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_mooncake-0.3.5-source.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_mooncake-0.3.5-source.tar.gz</div>
    <div class="ext-card__desc">pg_mooncake-0.3.5-source.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_mooncake`**](/ext/e/pg_mooncake) | `0.3.5` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2440  | [**`pg_mooncake`**](/ext/e/pg_mooncake) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_ducklake`](/ext/e/pg_ducklake) [`columnar`](/ext/e/columnar) [`citus_columnar`](/ext/e/citus_columnar) [`pg_lake`](/ext/e/pg_lake) [`pg_parquet`](/ext/e/pg_parquet) [`orioledb`](/ext/e/orioledb) [`storage_engine`](/ext/e/storage_engine) [`pg_sorted_heap`](/ext/e/pg_sorted_heap) [`duckdb_fdw`](/ext/e/duckdb_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires pg_duckdb ≥1.2.3 and scanner 0.0.6.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.5` | {{< pgvers "19,18,17,16,15" >}} | `pg_mooncake` | `pg_duckdb` |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.5` | {{< pgvers "19,18,17,16,15" >}} | `pg_mooncake_$v` | `pg_duckdb_$v` |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-mooncake` | `postgresql-$v-pg-duckdb` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el9.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| el9.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| el10.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| el10.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d12.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d12.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d13.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d13.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u22.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u22.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u24.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u24.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u26.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u26.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
@ el9.x86_64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_mooncake_19-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_mooncake_19-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_mooncake_19-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_mooncake_19-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_mooncake_18 pg_mooncake_18-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 16.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_mooncake_18-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_mooncake_18 pg_mooncake_18-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_mooncake_18-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.7MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_mooncake_18-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_mooncake_18-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_mooncake_18-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_mooncake_18-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_mooncake_17 pg_mooncake_17-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 19.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_mooncake_17-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_mooncake_17 pg_mooncake_17-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_mooncake_17-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_mooncake_17-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_mooncake_17-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_mooncake_17-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_mooncake_17-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_mooncake_16 pg_mooncake_16-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 16.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_mooncake_16-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_mooncake_16 pg_mooncake_16-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_mooncake_16-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_mooncake_16-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_mooncake_16-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_mooncake_16-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_mooncake_16-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_mooncake_15 pg_mooncake_15-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 16.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_mooncake_15-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_mooncake_15 pg_mooncake_15-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_mooncake_15-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.7MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_mooncake_15-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_mooncake_15-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_mooncake_15-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_mooncake_15-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_mooncake` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_mooncake         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_mooncake` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_mooncake
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_mooncake -v 19  # PG 19
pig ext install -y pg_mooncake -v 18  # PG 18
pig ext install -y pg_mooncake -v 17  # PG 17
pig ext install -y pg_mooncake -v 16  # PG 16
pig ext install -y pg_mooncake -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_mooncake_19       # PG 19
dnf install -y pg_mooncake_18       # PG 18
dnf install -y pg_mooncake_17       # PG 17
dnf install -y pg_mooncake_16       # PG 16
dnf install -y pg_mooncake_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-mooncake   # PG 19
apt install -y postgresql-18-pg-mooncake   # PG 18
apt install -y postgresql-17-pg-mooncake   # PG 17
apt install -y postgresql-16-pg-mooncake   # PG 16
apt install -y postgresql-15-pg-mooncake   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_duckdb, pg_mooncake'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_mooncake" CASCADE;  -- 依赖: pg_duckdb
```

## 用法

来源：

- [PGSTY pg_mooncake](https://github.com/pgsty/pg_mooncake)
- [pg_duckdb 1.2.3](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/sql/pg_duckdb--1.2.2--1.2.3.sql)
- [0.3.4 setup and upgrades](https://github.com/pgsty/pg_mooncake/blob/v0.3.4/README.md)
- [0.3.4 SQL procedures](https://github.com/pgsty/pg_mooncake/blob/v0.3.4/src/functions.rs)
- [0.3.4 dependency guard](https://github.com/pgsty/pg_mooncake/blob/v0.3.4/src/sql/bootstrap.sql)
- [0.3.4 release](https://github.com/pgsty/pg_mooncake/releases/tag/v0.3.4)

`pg_mooncake` 通过逻辑复制，在 Arrow 和 Parquet/Iceberg 存储中维护 PostgreSQL 表的只读列存镜像。PGSTY 本地候选版 0.3.5 支持 PostgreSQL 15–19，要求 `pg_duckdb` 1.2.3 或更高版本，并配套使用扫描器 0.0.6。扫描器需要与平台和内嵌的 DuckDB 版本匹配，参考构建使用 DuckDB 2.0.1。上方的 0.3.4 发布说明对应此前的公开版本。

### 配置与启用

管理员应保留已有预加载项，按以下顺序加入两个库并重启 PostgreSQL：

```ini
shared_preload_libraries = 'pg_duckdb,pg_mooncake'
wal_level = logical
duckdb.allow_unsigned_extensions = true
mooncake.extension_repository = '/usr/pgsql-17/share/extension/pg_mooncake'
```

实际路径应取目标服务器的 `pg_config --sharedir` 并追加 `/extension/pg_mooncake`；示例使用 EL 的 PostgreSQL 17 路径。本地 scanner 可在禁用社区扩展时加载。在新会话中以超级用户安装：

```sql
CREATE EXTENSION pg_mooncake CASCADE;
```

安装会检查依赖版本。须配置足够的复制槽、WAL sender 和 worker；源连接须具备认证、表读取以及复制和发布所需权限。

### 创建与检查镜像

源表 DDL 提交后，在可写会话中以独立命令创建镜像：

```sql
CREATE TABLE trades (id bigint PRIMARY KEY, symbol text, price real);
CALL mooncake.create_table('trades_analytics', 'trades');
INSERT INTO trades VALUES (1, 'AMZN', 207), (2, 'AMZN', 210);
SELECT symbol, avg(price) FROM trades_analytics GROUP BY symbol;
SELECT * FROM mooncake.list_tables();
CALL mooncake.create_snapshot('trades_analytics');
CALL mooncake.optimize_table('trades_analytics', 'full');
```

写入应发往源表，镜像不可写。远程源使用 `src_uri` 参数；新鲜读取与快照以源服务器的 WAL 位置同步。外部 Iceberg 读取者只看到已发布快照，本地查询还可读取缓冲数据。

### 持久性与升级

0.3.5 包含从 0.3.0 至 0.3.4 直接升级的脚本。使用 0.3.0 时，请先完成下文的 WAL 保护步骤再更换二进制文件。备份数据库和镜像存储，安装匹配的包，检查 `mooncake.extension_repository` 并重启 PostgreSQL。逐库更新旧版 `pg_duckdb`。使用旧扫描器的会话退出后，逐个刷新缓存至 0.0.6。如果依赖已是 1.2.3 或更高的兼容版本，跳过第一条语句。

```sql
ALTER EXTENSION pg_duckdb UPDATE TO '1.2.3';
SELECT duckdb.raw_query(format('FORCE INSTALL mooncake FROM %L', current_setting('mooncake.extension_repository')));
```

重新连接后再更新镜像扩展，并检查两个扩展的 SQL 版本。

```sql
ALTER EXTENSION pg_mooncake UPDATE TO '0.3.5';
SELECT extname, extversion FROM pg_extension WHERE extname IN ('pg_mooncake', 'pg_duckdb');
```

用于备份或迁移前，须为每个镜像重新创建快照。从基于 WAL 的 0.3.0 升级时，先停止源写入，在旧二进制下逐一比较镜像与源并验证快照，再干净停止 PostgreSQL；启动新 worker 前须完整备份存储，并离线保留旧 `_wal`。应遵循 tag 中逐库升级步骤；新快照无法补回已经丢失的旧 WAL。无法验证的镜像应从权威源重建。

### 存储与生命周期

采用物理备份或流复制备库时，应在创建镜像前将 `mooncake.data_directory` 放在 `PGDATA` 外，为每个实例使用私有存储并单独备份。逻辑转储不会保存 Moonlink 数据或复制状态；源连接字符串和元数据文件也须妥善保护。

重命名或删除含镜像的数据库前，应删除镜像并提交，再在 worker 可用时执行 `SELECT mooncake._reconcile_drops()`。初始化会为已有叶分区设置完整副本标识，后续分区变更须另行处理。应监控复制槽延迟与保留 WAL，并在丢弃源数据前验证清理结果。

### 0.3.5 的镜像导出

本地候选版允许直接对镜像执行 `COPY TO`。导出数据可以装入列定义匹配的普通可写表。镜像拒绝 `COPY FROM`。灾难恢复时，请先还原源表，再重建镜像。

```sql
COPY trades_analytics (id, symbol, price) TO STDOUT WITH (FORMAT csv, HEADER);
```
