---
title: "mobilitydb_datagen"
linkTitle: "mobilitydb_datagen"
description: "MobilityDB随机数据生成函数"
weight: 1651
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/MobilityDB/MobilityDB">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">MobilityDB/MobilityDB</div>
    <div class="ext-card__desc">https://github.com/MobilityDB/MobilityDB</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/mobilitydb-1.3.3.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">mobilitydb-1.3.3.tar.gz</div>
    <div class="ext-card__desc">mobilitydb-1.3.3.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`mobilitydb`**](/ext/e/mobilitydb) | `1.3.3` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1650  | [**`mobilitydb`**](/ext/e/mobilitydb) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
| 1651  | [**`mobilitydb_datagen`**](/ext/e/mobilitydb_datagen) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`mobilitydb`](/ext/e/mobilitydb) [`pgrouting`](/ext/e/pgrouting) [`faker`](/ext/e/faker) [`random`](/ext/e/random) [`h3`](/ext/e/h3) [`pg_polyline`](/ext/e/pg_polyline) [`dbt2`](/ext/e/dbt2) [`tsm_system_time`](/ext/e/tsm_system_time) [`tsm_system_rows`](/ext/e/tsm_system_rows) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> DataGen 1.3.3 ships fresh-install SQL only. MobilityDB 1.2 to 1.3 requires backup/restore.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.3` | {{< pgvers "19,18,17,16,15" >}} | `mobilitydb` | `mobilitydb` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.3` | {{< pgvers "19,18,17,16,15" >}} | `mobilitydb_$v` | `postgis37_$v` |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-mobilitydb` | `postgresql-$v-postgis-3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el9.x86_64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el9.aarch64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el10.x86_64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el10.aarch64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| d12.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| d12.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| d13.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| d13.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u22.x86_64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 |
| u22.aarch64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 |
| u24.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u24.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u26.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u26.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
@ el9.x86_64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 693.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mobilitydb_19-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mobilitydb_19-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 710.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mobilitydb_19-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mobilitydb_19-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 718.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 717.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 650.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 717.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 660.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 660.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 658.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 583.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 662.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mobilitydb_18-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 739.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mobilitydb_18-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mobilitydb_18-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mobilitydb_18-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 709.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mobilitydb_18-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mobilitydb_18-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 717.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 716.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 717.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 650.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 650.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 717.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 718.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 660.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 660.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 660.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 657.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 619.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 663.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 582.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 624.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 624.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 582.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mobilitydb_17-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 739.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mobilitydb_17-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mobilitydb_17-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mobilitydb_17-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 709.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mobilitydb_17-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mobilitydb_17-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 717.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 716.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 716.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 650.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 649.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 717.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 716.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 660.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 660.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 659.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb pgdg 1.2.0 574.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 656.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u22.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb pgdg 1.2.0 535.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 619.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 662.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 581.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 623.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 624.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 581.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mobilitydb_16-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 739.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mobilitydb_16-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mobilitydb_16-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mobilitydb_16-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 709.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mobilitydb_16-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mobilitydb_16-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 716.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 717.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 716.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 649.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 649.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 718.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 716.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 659.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 660.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 660.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb pgdg 1.2.0 574.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 663.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u22.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb pgdg 1.2.0 535.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 619.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 663.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 581.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 623.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 622.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 581.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mobilitydb_15-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 738.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mobilitydb_15-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mobilitydb_15-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mobilitydb_15-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 708.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mobilitydb_15-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mobilitydb_15-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 717.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 716.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 716.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 649.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 649.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 718.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 717.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 717.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 661.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 659.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 659.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb pgdg 1.2.0 573.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 657.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u22.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb pgdg 1.2.0 536.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 663.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 618.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 661.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 582.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 623.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 661.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 623.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 622.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 584.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `mobilitydb` 扩展的 RPM / DEB 包：

```bash
pig build pkg mobilitydb         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `mobilitydb` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install mobilitydb
```

```bash {tab="pig" value="pig"}
pig ext install -y mobilitydb -v 19  # PG 19
pig ext install -y mobilitydb -v 18  # PG 18
pig ext install -y mobilitydb -v 17  # PG 17
pig ext install -y mobilitydb -v 16  # PG 16
pig ext install -y mobilitydb -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y mobilitydb_19       # PG 19
dnf install -y mobilitydb_18       # PG 18
dnf install -y mobilitydb_17       # PG 17
dnf install -y mobilitydb_16       # PG 16
dnf install -y mobilitydb_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-mobilitydb   # PG 19
apt install -y postgresql-18-mobilitydb   # PG 18
apt install -y postgresql-17-mobilitydb   # PG 17
apt install -y postgresql-16-mobilitydb   # PG 16
apt install -y postgresql-15-mobilitydb   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "mobilitydb_datagen" CASCADE;  -- 依赖: mobilitydb
```

## 用法

来源：

- [1.3.3 数据生成器手册](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/doc/data_generator.xml)
- [扩展控制文件](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/mobilitydb_datagen.in.control)
- [DataGen 安装 SQL 的生成规则](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/CMakeLists.txt)
- [时态值生成器](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/temporal/random_temporal.sql)
- [时态点生成器](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/geo/random_tpoint.sql)

`mobilitydb_datagen` 1.3.3 提供 PL/pgSQL 函数，用来生成合成的 PostgreSQL、PostGIS 和 MobilityDB 值。它主要适用于需要随机时态值或轨迹的回归数据、演示和基准测试数据集。

```sql
-- After the main MobilityDB extension is loaded:
CREATE EXTENSION mobilitydb_datagen;
```

### 生成随机时态值

```sql
-- A random temporal float sequence.
SELECT random_tfloat_seq(
    -100.0, 100.0,                                  -- value bounds
    '2025-06-01 00:00+00', '2025-06-02 00:00+00',  -- time bounds
    10.0,                                           -- max value delta
    10,                                             -- max minutes between instants
    5, 10                                           -- min/max instants
);

-- Step interpolation instead of the default linear interpolation.
SELECT random_tfloat_seq(
    -100.0, 100.0,
    '2025-06-01 00:00+00', '2025-06-02 00:00+00',
    10.0, 10, 5, 10,
    false
);

-- A random temporal geometry point sequence.
SELECT asEWKT(
    random_tgeompoint_contseq(
        2.20, 2.50, 48.80, 48.95,                  -- x/y bounds
        '2025-06-01 08:00+00', '2025-06-01 18:00+00',
        0.02, 5, 20, 40,                           -- max delta, max minutes, min/max instants
        srid => 4326
    )
);
```

其他已确认的生成器家族包括 `random_bool`、`random_int`、`random_float`、`random_text`、`random_timestamptz` 等标量辅助函数；数组、集合、span 和 range 辅助函数；`random_tbool_inst`、`random_tint_discseq`、`random_tfloat_seq`、`random_tfloat_seqset` 等 temporal 辅助函数；以及 `random_geom_point`、`random_geom_linestring`、`random_tgeompoint_contseq`、`random_tgeompoint_seqset`、`random_tgeogpoint_contseq`、`random_tgeogpoint_seqset` 等空间/temporal-point 辅助函数。

### 生成测试数据集

为 trip 查询基准测试创建批量测试数据：

```sql
CREATE TABLE trip_samples AS
SELECT
    vehicle_id,
    random_tgeompoint_contseq(
        2.20, 2.50, 48.80, 48.95,
        '2025-06-01 08:00+00', '2025-06-01 18:00+00',
        0.02, 5, 20, 40,
        srid => 4326
    ) AS trip
FROM generate_series(1, 1000) AS vehicle_id;
```

### 注意事项

- control file 要求主 `mobilitydb` 扩展已存在；`mobilitydb_datagen` 不是独立扩展。
- MobilityDB 附带 `mobilitydb_datagen` `1.3.3` 的全新安装脚本。上游缺少 DataGen 从 `1.3.2` 到 `1.3.3` 的升级脚本。可用的可选类型取决于构建配置。
- 上游文档有意省略许多生成器函数的详细参数列表，并让用户查看 SQL 源文件确认精确签名。

生成器默认产生随机合成值，并不保证应用数据集可重现。比较多次运行时应设置明确的随机种子，并核对边界、时区、插值方式和 SRID 是否符合工作负载。
