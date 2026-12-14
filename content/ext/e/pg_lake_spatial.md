---
title: "pg_lake_spatial"
linkTitle: "pg_lake_spatial"
description: "通过 PostGIS 与基于 GDAL 的流程为 pg_lake 增加地理空间文件格式和空间函数支持。"
weight: 2569
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_spatial">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">main/pg_lake_spatial</div>
    <div class="ext-card__desc">https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_spatial</div>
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
| [**`pg_lake`**](/ext/e/pg_lake) | `3.7` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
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

| **相关扩展** | [`pg_lake`](/ext/e/pg_lake) [`postgis`](/ext/e/postgis) [`postgis`](/ext/e/postgis) [`qdgc`](/ext/e/qdgc) [`pg_geohash`](/ext/e/pg_geohash) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires DuckDB spatial plugin.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7` | {{< pgvers "19,18,17,16" >}} | `pg_lake` | `pg_lake`, `postgis` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.4` | {{< pgvers "19,18,17,16" >}} | `pg_lake_spatial_$v` | `pg_lake_$v`, `postgis3_$v` |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.4` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-lake-spatial` | `postgresql-$v-pg-lake`, `postgresql-$v-postgis-3` |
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
@ el9.x86_64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_spatial_19-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_spatial_19-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_spatial_19-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_spatial_19-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
@ el9.x86_64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_spatial_18-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_spatial_18-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_spatial_18-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_spatial_18-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
@ el9.x86_64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_spatial_17-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_spatial_17-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_spatial_17-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_spatial_17-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
@ el9.x86_64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lake_spatial_16-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lake_spatial_16-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lake_spatial_16-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lake_spatial_16-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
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
dnf install -y pg_lake_spatial_19       # PG 19
dnf install -y pg_lake_spatial_18       # PG 18
dnf install -y pg_lake_spatial_17       # PG 17
dnf install -y pg_lake_spatial_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-lake-spatial   # PG 19
apt install -y postgresql-18-pg-lake-spatial   # PG 18
apt install -y postgresql-17-pg-lake-spatial   # PG 17
apt install -y postgresql-16-pg-lake-spatial   # PG 16
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_extension_base'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_lake_spatial" CASCADE;  -- 依赖: pg_lake, postgis
```

## 用法

来源：

- [pg_lake_spatial.control](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pg_lake_spatial/pg_lake_spatial.control)
- [docs/spatial.md](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/docs/spatial.md)
- [pgduck_server](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pgduck_server/README.md)

`pg_lake_spatial` 把 `pg_lake` 分析表与 PostGIS geometry、DuckDB spatial/GDAL 读取器连接起来。它可以从空间文件推断模式，直接查询远程 GeoParquet 或 GeoJSON，也能把支持的文件加载到普通分析表。它同时依赖 `pg_lake` 与 `postgis`。

在 PostgreSQL 16–19 上，3.7.4 版将空间模块单独打包为 `pg_lake_spatial_N`（RPM）或 `postgresql-N-pg-lake-spatial`（DEB）。把 N 换成 PostgreSQL 主版本。它依赖同一上游版本的主包和 PostGIS，SQL 版本为 3.7。

将 `pg_extension_base` 加入 `shared_preload_libraries` 并重启 PostgreSQL。启动配套的 `pgduck_server`。离线部署时，需预先把与 DuckDB 版本和平台匹配的 `spatial.duckdb_extension` 放入服务使用的扩展缓存中。空间子包不含这个插件。

### 核心流程

创建依赖链，然后定义一个从远程文件推断字段的外部表：

```sql
CREATE EXTENSION IF NOT EXISTS pg_extension_updater CASCADE;
CREATE EXTENSION IF NOT EXISTS pg_lake CASCADE;
CREATE EXTENSION pg_lake_spatial CASCADE;

CREATE FOREIGN TABLE world ()
SERVER pg_lake
OPTIONS (path 's3://my-bucket/world.parquet');

SELECT ST_GeometryType(geom), count(*)
FROM world
GROUP BY 1;
```

如需持久化副本，可按 `pg_lake` 文档用 `load_from = '...'` 创建普通分析表，或使用 `COPY`。对于 GDAL 支持的归档格式，应设置文档规定的 `format 'gdal'`，必要时再加 `zip_path` 选项。

### 格式与执行

扩展覆盖 GeoParquet、GeoJSON/GeoJSONSeq、WKB/WKT，以及 GDAL 可读取的格式。DuckDB 能执行的空间表达式会下推到分析引擎；不支持或语义不兼容的操作会回退到 PostgreSQL 中的 PostGIS。

### 注意事项

GeoParquet 当前只支持 WKB geometry。GDAL 资源可能被下载并缓存，因此远程访问需要可用的网络/对象存储凭据与可预测的缓存空间。不支持通过 GDAL 写入。分析表可能报告 SRID `0`；QGIS 等客户端可能需要显式设置 SRID。

空间下推并不完整。回退到 PostGIS 虽然结果正确，却可能增加数据传输与执行开销，不同表类型之间的连接也可能效率较低。应为每个重要函数核对执行计划与结果，保持两个依赖版本兼容，并使用有代表性的文件大小与坐标系做基准测试。
