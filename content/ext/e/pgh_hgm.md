---
title: "pgh_hgm"
linkTitle: "pgh_hgm"
description: "PgHydro 水文地貌分析扩展"
weight: 1602
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pghydro/pghydro">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pghydro/pghydro</div>
    <div class="ext-card__desc">https://github.com/pghydro/pghydro</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pghydro-v.7.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pghydro-v.7.1.tar.gz</div>
    <div class="ext-card__desc">pghydro-v.7.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pghydro`**](/ext/e/pghydro) | `2.2.6` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1600  | [**`pghydro`**](/ext/e/pghydro) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pghydro` |
| 1601  | [**`pgh_raster`**](/ext/e/pgh_raster) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgh_raster` |
| 1602  | [**`pgh_hgm`**](/ext/e/pgh_hgm) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgh_hgm` |
| 1603  | [**`pgh_output`**](/ext/e/pgh_output) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgh_output` |
| 1604  | [**`pgh_output_en_au`**](/ext/e/pgh_output_en_au) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgh_output_en_au` |
| 1605  | [**`pgh_output_pt_br`**](/ext/e/pgh_output_pt_br) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgh_output_pt_br` |
| 1606  | [**`pgh_consistency`**](/ext/e/pgh_consistency) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgh_consistency` |
{.ext-table .wide .expand}

| **相关扩展** | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`postgis_raster`](/ext/e/postgis_raster) [`pghydro`](/ext/e/pghydro) [`pgh_raster`](/ext/e/pgh_raster) [`pgrouting`](/ext/e/pgrouting) [`postgis_raster`](/ext/e/postgis_raster) [`pointcloud`](/ext/e/pointcloud) [`h3`](/ext/e/h3) [`q3c`](/ext/e/q3c) [`mobilitydb`](/ext/e/mobilitydb) [`pg_sphere`](/ext/e/pg_sphere) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Extension version is 2.2.6, shipped inside pghydro package version 6.6.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.2.6` | {{< pgvers "19,18,17,16,15" >}} | `pghydro` | `plpgsql`, `postgis`, `postgis_raster`, `pghydro`, `pgh_raster` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `6.6` | {{< pgvers "19,18,17,16,15" >}} | `pghydro_$v` | `postgis37_$v` |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `6.6` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pghydro` | `postgresql-$v-postgis-3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| el9.x86_64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| el9.aarch64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| el10.x86_64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| el10.aarch64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| d12.x86_64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| d12.aarch64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| d13.x86_64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| d13.aarch64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| u22.x86_64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| u22.aarch64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| u24.x86_64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| u24.aarch64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| u26.x86_64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
| u26.aarch64 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 | AVAIL PIGSTY 6.6 1 |
@ el9.x86_64 19 pghydro_19 pghydro_19-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pghydro_19-6.6-3PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pghydro_19 pghydro_19-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pghydro_19-6.6-3PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pghydro_19 pghydro_19-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pghydro_19-6.6-3PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pghydro_19 pghydro_19-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pghydro_19-6.6-3PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pghydro postgresql-19-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-19-pghydro_6.6-2PGSTY~resolute_all.deb
@ el8.x86_64 18 pghydro_18 pghydro_18-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pghydro_18-6.6-2PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pghydro_18 pghydro_18-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pghydro_18-6.6-2PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pghydro_18 pghydro_18-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pghydro_18-6.6-3PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pghydro_18 pghydro_18-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pghydro_18-6.6-3PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pghydro_18 pghydro_18-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pghydro_18-6.6-3PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pghydro_18 pghydro_18-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pghydro_18-6.6-3PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pghydro postgresql-18-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-18-pghydro_6.6-2PGSTY~resolute_all.deb
@ el8.x86_64 17 pghydro_17 pghydro_17-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pghydro_17-6.6-2PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pghydro_17 pghydro_17-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pghydro_17-6.6-2PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pghydro_17 pghydro_17-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pghydro_17-6.6-3PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pghydro_17 pghydro_17-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pghydro_17-6.6-3PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pghydro_17 pghydro_17-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pghydro_17-6.6-3PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pghydro_17 pghydro_17-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pghydro_17-6.6-3PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pghydro postgresql-17-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-17-pghydro_6.6-2PGSTY~resolute_all.deb
@ el8.x86_64 16 pghydro_16 pghydro_16-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pghydro_16-6.6-2PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pghydro_16 pghydro_16-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pghydro_16-6.6-2PGSTY.el8.noarch.rpm
@ el9.x86_64 16 pghydro_16 pghydro_16-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pghydro_16-6.6-3PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pghydro_16 pghydro_16-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pghydro_16-6.6-3PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pghydro_16 pghydro_16-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pghydro_16-6.6-3PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pghydro_16 pghydro_16-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pghydro_16-6.6-3PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 135.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pghydro postgresql-16-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 135.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-16-pghydro_6.6-2PGSTY~resolute_all.deb
@ el8.x86_64 15 pghydro_15 pghydro_15-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pghydro_15-6.6-2PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pghydro_15 pghydro_15-6.6-2PGSTY.el8.noarch.rpm pigsty 6.6 145.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pghydro_15-6.6-2PGSTY.el8.noarch.rpm
@ el9.x86_64 15 pghydro_15 pghydro_15-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pghydro_15-6.6-3PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pghydro_15 pghydro_15-6.6-3PGSTY.el9.noarch.rpm pigsty 6.6 138.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pghydro_15-6.6-3PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pghydro_15 pghydro_15-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pghydro_15-6.6-3PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pghydro_15 pghydro_15-6.6-3PGSTY.el10.noarch.rpm pigsty 6.6 138.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pghydro_15-6.6-3PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~bookworm_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~trixie_all.deb pigsty 6.6 135.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~jammy_all.deb pigsty 6.6 135.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~noble_all.deb pigsty 6.6 135.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pghydro postgresql-15-pghydro_6.6-2PGSTY~resolute_all.deb pigsty 6.6 136.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pghydro/postgresql-15-pghydro_6.6-2PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pghydro` 扩展的 RPM / DEB 包：

```bash
pig build pkg pghydro         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pghydro` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pghydro
```

```bash {tab="pig" value="pig"}
pig ext install -y pghydro -v 19  # PG 19
pig ext install -y pghydro -v 18  # PG 18
pig ext install -y pghydro -v 17  # PG 17
pig ext install -y pghydro -v 16  # PG 16
pig ext install -y pghydro -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pghydro_19       # PG 19
dnf install -y pghydro_18       # PG 18
dnf install -y pghydro_17       # PG 17
dnf install -y pghydro_16       # PG 16
dnf install -y pghydro_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pghydro   # PG 19
apt install -y postgresql-18-pghydro   # PG 18
apt install -y postgresql-17-pghydro   # PG 17
apt install -y postgresql-16-pghydro   # PG 16
apt install -y postgresql-15-pghydro   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgh_hgm" CASCADE;  -- 依赖: plpgsql, postgis, postgis_raster, pghydro, pgh_raster
```




## 用法

来源：[PGHydro README](https://github.com/pghydro/pghydro/blob/master/README.md)，[pgh_hgm SQL](https://github.com/pghydro/pghydro/blob/master/pgh_hgm--2.2.6.sql)

`pgh_hgm` 为 PgHydro 增加水文地貌分析函数。它结合排水线、排水区、DEM 以及派生栅格产品，计算水资源分析中常用的流域和河网指标。

### 启用

在核心 PgHydro 和栅格扩展之后安装：

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_raster;
CREATE EXTENSION pghydro;
CREATE EXTENSION pgh_raster;
CREATE EXTENSION pgh_hgm;
```

### 初始化对象

扩展创建 `pgh_hgm` schema，其中包括 `pghft_drn_elevationprofile`、`pghft_upn_elevationprofile`、`pghft_hydro_intel` 等表。

```sql
SELECT pgh_hgm.pghfn_tables_initialize();
```

### 指标

SQL 对象包括高程剖面、排水区高程摘要、坡面流平均长度、轴长、圆形度、紧凑度、排水密度、高程统计、形状因子、水文密度、Kirpich 时间、周长、河段坡降、相对起伏、汇流时间、坡度方法、弯曲度、波速传播，以及 AMHG 深度/宽度估计等函数。

```sql
SELECT nspname, proname
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE nspname = 'pgh_hgm'
ORDER BY proname;
```

### 注意事项

运行指标计算前，需要先加载并校验 DEM、flow direction、flow accumulation 以及 PgHydro 排水图层。`pgh_hgm` 依赖 `pgh_raster` 提供栅格派生水文产品。
