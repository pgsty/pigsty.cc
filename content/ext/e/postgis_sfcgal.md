---
title: "postgis_sfcgal"
linkTitle: "postgis_sfcgal"
description: "PostGIS SFCGAL 函数"
weight: 1503
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://git.osgeo.org/gitea/postgis/postgis">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">https://git.osgeo.org/gitea/postgis/postgis</div>
    <div class="ext-card__desc">https://git.osgeo.org/gitea/postgis/postgis</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/postgis-3.7.0.tar.gz postgis-3.7.0-en.pdf postgis37-filter-requires-perl-Pg.sh">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">postgis-3.7.0.tar.gz postgis-3.7.0-en.pdf postgis37-filter-requires-perl-Pg.sh</div>
    <div class="ext-card__desc">postgis-3.7.0.tar.gz postgis-3.7.0-en.pdf postgis37-filter-requires-perl-Pg.sh</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`postgis`**](/ext/e/postgis) | `3.7.0` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license gpl20orlater" href="/ext/license#gpl20orlater">GPL-2.0-or-later</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1500  | [**`postgis`**](/ext/e/postgis) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
| 1501  | [**`postgis_topology`**](/ext/e/postgis_topology) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `topology` |
| 1502  | [**`postgis_raster`**](/ext/e/postgis_raster) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
| 1503  | [**`postgis_sfcgal`**](/ext/e/postgis_sfcgal) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`postgis`](/ext/e/postgis) [`pointcloud`](/ext/e/pointcloud) [`pg_sphere`](/ext/e/pg_sphere) [`q3c`](/ext/e/q3c) [`earthdistance`](/ext/e/earthdistance) [`pgrouting`](/ext/e/pgrouting) [`h3`](/ext/e/h3) [`mobilitydb`](/ext/e/mobilitydb) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Pigsty fills EL8 gaps.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.7.0` | {{< pgvers "19,18,17,16,15" >}} | `postgis` | `postgis` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.7.0` | {{< pgvers "19,18,17,16,15" >}} | `postgis37_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.7.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-postgis-3` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 |
| el9.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| el9.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| el10.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| el10.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| d12.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| d12.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| d13.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| d13.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u22.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u22.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u24.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u24.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u26.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u26.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
@ el9.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgis37_19-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgis37_19-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgis37_19-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgis37_19-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgis37_19-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgis37_19-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgis37_19-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgis37_19-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgis37_19-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgis37_19-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgis37_19-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgis37_19-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgis37_18-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgis37_18-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgis37_17-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgis37_17-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgis37_16-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgis37_16-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgis37_15-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgis37_15-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `postgis` 扩展的 RPM / DEB 包：

```bash
pig build pkg postgis         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `postgis` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install postgis
```

```bash {tab="pig" value="pig"}
pig ext install -y postgis -v 19  # PG 19
pig ext install -y postgis -v 18  # PG 18
pig ext install -y postgis -v 17  # PG 17
pig ext install -y postgis -v 16  # PG 16
pig ext install -y postgis -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postgis37_19       # PG 19
dnf install -y postgis37_18       # PG 18
dnf install -y postgis37_17       # PG 17
dnf install -y postgis37_16       # PG 16
dnf install -y postgis37_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-postgis-3   # PG 19
apt install -y postgresql-18-postgis-3   # PG 18
apt install -y postgresql-17-postgis-3   # PG 17
apt install -y postgresql-16-postgis-3   # PG 16
apt install -y postgresql-15-postgis-3   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "postgis_sfcgal" CASCADE;  -- 依赖: postgis
```

## 用法

来源：

- [PostGIS 3.7 SFCGAL 函数参考](https://postgis.net/docs/manual-3.7/reference_sfcgal.html)
- [PostGIS 3.7.0 控制文件](https://github.com/postgis/postgis/blob/3.7.0/extensions/postgis_sfcgal/postgis_sfcgal.control.in)
- [拉伸几何对象](https://postgis.net/docs/manual-3.7/CG_Extrude.html)
- [计算体积](https://postgis.net/docs/manual-3.7/CG_Volume.html)

`postgis_sfcgal` 为 `postgis` 提供 SFCGAL 几何运算，包括拉伸、三维求交和体积计算。在数据库中启用前，先为该 PostgreSQL 实例安装支持 SFCGAL 的模块。

### 启用并查询库版本

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_sfcgal;
SELECT postgis_sfcgal_version();
```

### 拉伸底面并计算实体体积

示例将单位正方形沿竖直方向拉伸十个坐标单位。`CG_MakeSolid` 将闭合外壳标记为实体，供 `CG_Volume` 计算体积。三个坐标轴应使用共同的笛卡尔坐标系，并保持单位一致。

```sql
WITH footprint AS (
    SELECT ST_GeomFromText('POLYGON((0 0,1 0,1 1,0 1,0 0))') AS geom
)
SELECT CG_Volume(CG_MakeSolid(CG_Extrude(geom, 0, 0, 10))) AS volume
FROM footprint;
```

### 其他运算

`CG_3DIntersection`、`CG_3DDifference` 和 `CG_3DUnion` 分别用于三维求交、差集和并集。`CG_Tesselate` 将曲面剖分为三角形，`CG_StraightSkeleton` 计算多边形的直骨架。3.7 手册将以 `ST_` 开头的旧 SFCGAL 别名列为已弃用，新写的 SFCGAL 查询宜采用手册中的 `CG_` 名称。
