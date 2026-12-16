---
title: "pg_map"
linkTitle: "pg_map"
description: "pg_lake 内置并依赖的 PostgreSQL Map 数据类型。"
weight: 2563
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_map">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">main/pg_map</div>
    <div class="ext-card__desc">https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_map</div>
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

| **相关扩展** | [`hstore`](/ext/e/hstore) [`pgbson`](/ext/e/pgbson) [`collection`](/ext/e/collection) [`pgjq`](/ext/e/pgjq) [`jsquery`](/ext/e/jsquery) [`intarray`](/ext/e/intarray) [`arraymath`](/ext/e/arraymath) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`pg_projection`](/ext/e/pg_projection) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pg_lake_engine`](/ext/e/pg_lake_engine) |
{.ext-table .ext-table--rel}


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


**创建扩展**：

```sql
CREATE EXTENSION "pg_map";
```

## 用法

来源：

- [pg_map.control (3.7.4)](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pg_map/pg_map.control)
- [pg_lake 3.7.4](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.4)
- [3.7.0 pg_map.control](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.0/pg_map/pg_map.control)
- [3.7.0 v3.7.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.7.0)

- [官方 pg_map README](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_map/README.md)
- [版本 3.6 控制文件](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_map/pg_map.control)
- [基础 SQL 定义](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_map/pg_map--1.2.sql)
- [官方扩展测试和示例](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_map/tests/pytests/extension_test.py)

- [Upstream 3.6.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.0)
- [3.5 to 3.6 SQL](https://github.com/Snowflake-Labs/pg_lake/blob/v3.6.0/pg_map/pg_map--3.5--3.6.sql)

`pg_map` 从 PostgreSQL 类型生成强类型键值对映射域。生成的映射是一个复合键值对数组，具有特定类型的提取、基数、条目和操作符函数。它被 pg_lake 用于嵌套数据，也可以直接使用。


发行包 `3.7.4` 支持 PostgreSQL 16–19。本组件 SQL 版本为 `3.7`。

### 创建并使用一个映射类型

```sql
CREATE EXTENSION pg_map;

-- Requires a privileged role; PUBLIC execution is revoked.
SELECT map_type.create('text', 'integer');
-- map_type.key_text_val_int
```

构造一个值并通过生成的函数或 `->` 操作符读取：

```sql
SELECT map_type.extract(
    '{"(me,1)","(myself,2)","(i,3)"}'::map_type.key_text_val_int,
    'i'
);
-- 3

SELECT
    '{"(me,1)","(myself,2)","(i,3)"}'::map_type.key_text_val_int
    -> 'myself';
-- 2

SELECT key, value
FROM map_type.entries(
    '{"(me,1)","(myself,2)","(i,3)"}'::map_type.key_text_val_int
);
```

### 生成的 API

- `map_type.create(keytype regtype, valtype regtype, typname text default null)`: 以幂等方式创建或返回键/值对的映射类型。
- `map_type.extract(map, key)` 和生成的 `map -> key`：返回指定键的值。
- `map_type.cardinality(map)`: 返回条目数量。
- `map_type.entries(map)`: 将映射扩展为 `key, value` 行。
- 生成的名称通常遵循 `map_type.key_<keytype>_val_<valuetype>`；当需要受控名称时，请提供 `typname`。

### 类型和生命周期注意事项

- 数组类型不能用作映射键。支持数组值和嵌套生成的映射类型。
- 调用 `map_type.create` 会创建 PostgreSQL 类型、函数和操作符。将其视为模式 DDL 并在迁移中运行，而不是每次请求代码中运行。
- 生成的对象作为 `pg_map` 的依赖项进行注册；当使用 `CASCADE` 删除扩展时，它们及其依赖的列可能会被移除。
- 映射值使用 PostgreSQL 复合数组语法。重复键和排序语义应根据应用程序选择的构建路径进行测试，而不是假设来自 JSON 对象。
- 映射组件从 `3.4` 到 `3.5` 的 SQL 迁移脚本为空，生成的映射 API 保持不变。

### 上游 3.6.0

上游 3.6.0 增加 PostgreSQL 19 支持，并使用 DuckDB 1.5.6。应部署匹配动态库与 `pgduck_server`，保持预加载 `pg_extension_base`，重启加载旧库的进程，并执行所提供的 SQL 升级到 3.6。此组件从 3.5 到 3.6 的 SQL 迁移为空，但运行库及依赖仍须按同一发布协调升级。

### 升级到 3.7.4

3.7.0 引入 SQL 版本 3.7。从 3.7.3 安装升级时，一并替换整个包族的动态库与 `pgduck_server`，并重启已载入旧代码的进程。已在 SQL 3.7 的数据库保留该版本。更早的安装应按依赖顺序应用随包脚本，并检查各组件的 `extversion`。
