---
title: "h3_postgis"
linkTitle: "h3_postgis"
description: "H3与PostGIS集成的扩展插件"
weight: 1531
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgis/h3-pg">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">postgis/h3-pg</div>
    <div class="ext-card__desc">https://github.com/postgis/h3-pg</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/h3-pg-4.5.0.tar.gz h3-4.5.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">h3-pg-4.5.0.tar.gz h3-4.5.0.tar.gz</div>
    <div class="ext-card__desc">h3-pg-4.5.0.tar.gz h3-4.5.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_h3`**](/ext/e/h3) | `4.5.0` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1530  | [**`h3`**](/ext/e/h3) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 1531  | [**`h3_postgis`**](/ext/e/h3_postgis) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`h3`](/ext/e/h3) [`postgis`](/ext/e/postgis) [`postgis_raster`](/ext/e/postgis_raster) [`postgis`](/ext/e/postgis) [`qdgc`](/ext/e/qdgc) [`pg_geohash`](/ext/e/pg_geohash) [`pgrouting`](/ext/e/pgrouting) [`q3c`](/ext/e/q3c) [`pg_polyline`](/ext/e/pg_polyline) [`pg_eviltransform`](/ext/e/pg_eviltransform) [`earthdistance`](/ext/e/earthdistance) [`mobilitydb`](/ext/e/mobilitydb) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Points use longitude,latitude.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_h3` | `h3`, `postgis`, `postgis_raster` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.5.0` | {{< pgvers "19,18,17,16,15" >}} | `h3-pg_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.5.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-h3` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 4.5.0 2 | AVAIL PGDG 4.5.0 2 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 4.5.0 4 | AVAIL PGDG 4.5.0 4 | AVAIL PGDG 4.5.0 4 | AVAIL PGDG 4.5.0 4 |
| el9.x86_64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 |
| el9.aarch64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 |
| el10.x86_64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 |
| el10.aarch64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 9 | AVAIL PGDG 4.5.0 9 | AVAIL PGDG 4.5.0 9 | AVAIL PGDG 4.5.0 9 |
| d12.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| d12.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| d13.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| d13.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u22.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u22.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u24.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u24.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u26.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u26.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
@ el9.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/h3-pg_19-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/h3-pg_19-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/h3-pg_19-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/h3-pg_19-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/h3-pg_19-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/h3-pg_19-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/h3-pg_19-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/h3-pg_19-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/h3-pg_19-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/h3-pg_19-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/h3-pg_19-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/h3-pg_19-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d13.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg13+3_arm64.deb
@ u22.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 243.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 239.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u24.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u26.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ el8.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/h3-pg_18-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 252.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/h3-pg_18-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/h3-pg_18-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/h3-pg_18-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/h3-pg_18-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 70.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/h3-pg_18-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/h3-pg_18-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/h3-pg_18-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 70.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 260.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/h3-pg_18-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/h3-pg_18-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 243.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 239.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/h3-pg_17-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 252.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/h3-pg_17-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/h3-pg_17-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/h3-pg_17-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/h3-pg_17-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.1.3-3PGDG.rhel8.aarch64.rpm pgdg 4.1.3 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/h3-pg_17-4.1.3-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/h3-pg_17-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.1.3-3PGDG.rhel9.x86_64.rpm pgdg 4.1.3 65.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.1.3-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/h3-pg_17-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.1.3-3PGDG.rhel9.aarch64.rpm pgdg 4.1.3 64.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.1.3-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 260.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/h3-pg_17-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.2.2-1PGDG.rhel10.x86_64.rpm pgdg 4.2.2 71.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.2.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/h3-pg_17-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.2.2-1PGDG.rhel10.aarch64.rpm pgdg 4.2.2 71.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.2.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 257.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 254.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/h3-pg_16-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 252.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/h3-pg_16-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel8.x86_64.rpm pgdg 4.1.3 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/h3-pg_16-4.1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/h3-pg_16-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/h3-pg_16-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/h3-pg_16-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel8.aarch64.rpm pgdg 4.1.3 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/h3-pg_16-4.1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/h3-pg_16-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel9.x86_64.rpm pgdg 4.1.3 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/h3-pg_16-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel9.aarch64.rpm pgdg 4.1.3 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 260.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/h3-pg_16-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.2.2-1PGDG.rhel10.x86_64.rpm pgdg 4.2.2 71.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.2.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/h3-pg_16-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.2.2-1PGDG.rhel10.aarch64.rpm pgdg 4.2.2 71.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.2.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 257.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 254.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 242.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 97.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/h3-pg_15-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 251.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/h3-pg_15-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel8.x86_64.rpm pgdg 4.1.3 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/h3-pg_15-4.1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/h3-pg_15-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/h3-pg_15-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/h3-pg_15-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel8.aarch64.rpm pgdg 4.1.3 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/h3-pg_15-4.1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/h3-pg_15-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel9.x86_64.rpm pgdg 4.1.3 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 94.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 94.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 94.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/h3-pg_15-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel9.aarch64.rpm pgdg 4.1.3 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 99.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 259.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/h3-pg_15-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.2.2-1PGDG.rhel10.x86_64.rpm pgdg 4.2.2 71.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.2.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 97.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 97.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/h3-pg_15-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.2.2-1PGDG.rhel10.aarch64.rpm pgdg 4.2.2 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.2.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 225.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 257.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 254.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_h3` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_h3         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_h3` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_h3
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_h3 -v 19  # PG 19
pig ext install -y pg_h3 -v 18  # PG 18
pig ext install -y pg_h3 -v 17  # PG 17
pig ext install -y pg_h3 -v 16  # PG 16
pig ext install -y pg_h3 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y h3-pg_19       # PG 19
dnf install -y h3-pg_18       # PG 18
dnf install -y h3-pg_17       # PG 17
dnf install -y h3-pg_16       # PG 16
dnf install -y h3-pg_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-h3   # PG 19
apt install -y postgresql-18-h3   # PG 18
apt install -y postgresql-17-h3   # PG 17
apt install -y postgresql-16-h3   # PG 16
apt install -y postgresql-15-h3   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "h3_postgis" CASCADE;  -- 依赖: h3, postgis, postgis_raster
```

## 用法

来源：

- [4.5.0 PostGIS API](https://github.com/postgis/h3-pg/blob/v4.5.0/docs/api.md)
- [Dependencies and extension definition](https://github.com/postgis/h3-pg/blob/v4.5.0/h3_postgis/CMakeLists.txt)
- [4.5.0 migration SQL](https://github.com/postgis/h3-pg/blob/v4.5.0/h3_postgis/sql/updates/h3_postgis--4.2.3--4.5.0.sql)
- [4.5.0 release](https://github.com/postgis/h3-pg/releases/tag/v4.5.0)

`h3_postgis` 将 H3 单元格与 PostGIS 几何、地理及栅格数据连接起来。它依赖 `h3`、`postgis` 和 `postgis_raster`，即便仅处理几何也需要这些依赖。输入几何必须使用 SRID 4326，坐标顺序为经度、纬度；这些函数不会自动重新投影输入。

### 点与单元格转换

```sql
CREATE EXTENSION h3_postgis CASCADE;
SET h3.strict = true;

SELECT h3_latlng_to_cell(
    ST_SetSRID(ST_MakePoint(-122.0553238, 37.3615593), 4326), 9
);
SELECT h3_cell_to_geometry('85283473fffffff'::h3index);
SELECT h3_cell_to_boundary_geometry('85283473fffffff'::h3index);
```

其他坐标系应先通过 PostGIS 转换到 SRID 4326，再调用 H3 函数。仅设置 SRID 标签不会转换坐标。

### 核心接口

| 任务 | 函数 |
| --- | --- |
| 点转单元格 | `h3_latlng_to_cell(geometry, integer)`、`h3_latlng_to_cell(geography, integer)` |
| 单元格中心 | `h3_cell_to_geometry`、`h3_cell_to_geography` |
| 单元格边界 | `h3_cell_to_boundary_geometry`、`h3_cell_to_boundary_geography` |
| 多边形覆盖 | `h3_polygon_to_cells`、`h3_cells_to_multi_polygon_geometry`、`h3_cells_to_multi_polygon_geography` |
| 连续栅格统计 | `h3_raster_summary`、`h3_raster_summary_stats_agg` |
| 分类栅格统计 | `h3_raster_class_summary`、`h3_raster_class_summary_item_agg` |

几何与分辨率之间的 `@` 运算符也能将位置映射到 H3 单元格。使用 `ST_IsValid()` 检查多边形；`ST_MakeValid()` 修复可能改变拓扑并产生几何集合，应在覆盖计算前提取并检查多边形部分。无效多边形的行为未定义。

### 汇总栅格数据

```sql
SELECT (summary).h3,
       (h3_raster_summary_stats_agg((summary).stats)).*
FROM (
    SELECT h3_raster_summary(rast, 8) AS summary
    FROM rasters
) AS r
GROUP BY (summary).h3;
```

默认汇总函数会自动选择方法，也可显式使用裁剪、像素中心或子像素变体控制像素如何分配到单元格。应结合栅格分辨率和目标 H3 分辨率检查所选方法。

### 升级与边界

```sql
ALTER EXTENSION h3 UPDATE TO '4.5.0';
ALTER EXTENSION h3_postgis UPDATE TO '4.5.0';
```

基础扩展更新会重建受影响的 btree 索引并刷新距离依赖对象，应先安排维护窗口，再更新伴随扩展。4.5.0 修复 PostgreSQL 17+ 受限搜索路径下的维护、表达式索引导出恢复，以及多项几何和多边形生成错误。两个扩展版本应保持一致。更新任一扩展前，先安装匹配的 4.5.0 软件包文件。

平面叠加运算通常应保持 `h3.extend_antimeridian` 为 false。两个扩展都可重定位；执行未限定模式的 SQL 时，应确保 H3 和 PostGIS 所在模式可见。两者均无需共享预加载。
