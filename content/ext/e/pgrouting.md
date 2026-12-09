---
title: "pgrouting"
linkTitle: "pgrouting"
description: "提供寻路能力"
weight: 1510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgRouting/pgrouting">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgRouting/pgrouting</div>
    <div class="ext-card__desc">https://github.com/pgRouting/pgrouting</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgrouting`**](/ext/e/pgrouting) | `4.0.3` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1510  | [**`pgrouting`**](/ext/e/pgrouting) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`plpgsql`](/ext/e/plpgsql) [`postgis`](/ext/e/postgis) [`postgis`](/ext/e/postgis) [`mobilitydb`](/ext/e/mobilitydb) [`h3`](/ext/e/h3) [`pg_polyline`](/ext/e/pg_polyline) [`q3c`](/ext/e/q3c) [`pointcloud`](/ext/e/pointcloud) [`qdgc`](/ext/e/qdgc) [`pg_geohash`](/ext/e/pg_geohash) [`pg_sphere`](/ext/e/pg_sphere) [`pg_eviltransform`](/ext/e/pg_eviltransform) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.0.3` | {{< pgvers "19,18,17,16,15" >}} | `pgrouting` | `plpgsql`, `postgis` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.0.3` | {{< pgvers "19,18,17,16,15" >}} | `pgrouting_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.0.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgrouting` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.0.3 5 | AVAIL PGDG 4.0.3 10 | AVAIL PGDG 4.0.3 11 | AVAIL PGDG 4.0.3 18 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.0.3 5 | AVAIL PGDG 4.0.3 10 | AVAIL PGDG 4.0.3 11 | AVAIL PGDG 4.0.3 16 |
| el9.x86_64 | AVAIL PGDG 4.0.3 6 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 17 | AVAIL PGDG 4.0.3 18 | AVAIL PGDG 4.0.3 25 |
| el9.aarch64 | AVAIL PGDG 4.0.3 6 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 17 | AVAIL PGDG 4.0.3 18 | AVAIL PGDG 4.0.3 23 |
| el10.x86_64 | AVAIL PGDG 4.0.3 6 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 12 |
| el10.aarch64 | AVAIL PGDG 4.0.3 6 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 12 | AVAIL PGDG 4.0.3 12 |
| d12.x86_64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| d12.aarch64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| d13.x86_64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| d13.aarch64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| u22.x86_64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| u22.aarch64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| u24.x86_64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| u24.aarch64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| u26.x86_64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
| u26.aarch64 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 | AVAIL PGDG 4.0.3 3 |
@ el9.x86_64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel9.9.x86_64.rpm pgdg 4.0.3 697.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgrouting_19-4.0.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.3 697.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgrouting_19-4.0.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.3 697.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgrouting_19-4.0.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 4.0.2 696.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgrouting_19-4.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 697.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgrouting_19-4.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 697.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgrouting_19-4.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel9.9.aarch64.rpm pgdg 4.0.3 649.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgrouting_19-4.0.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.3 649.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgrouting_19-4.0.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.3 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgrouting_19-4.0.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 4.0.2 649.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgrouting_19-4.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgrouting_19-4.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgrouting_19-4.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel10.3.x86_64.rpm pgdg 4.0.3 729.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgrouting_19-4.0.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.3 729.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgrouting_19-4.0.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.3 728.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgrouting_19-4.0.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 4.0.2 727.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgrouting_19-4.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 728.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgrouting_19-4.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgrouting_19-4.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel10.3.aarch64.rpm pgdg 4.0.3 673.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgrouting_19-4.0.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.3 675.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgrouting_19-4.0.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgrouting_19 pgrouting_19-4.0.3-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.3 674.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgrouting_19-4.0.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgrouting_19-4.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgrouting_19-4.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgrouting_19 pgrouting_19-4.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 672.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgrouting_19-4.0.2-3PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg12+1_amd64.deb pgdg 4.0.3 813.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg12+2_amd64.deb pgdg 4.0.2 814.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg12+1_amd64.deb pgdg 4.0.2 813.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg12+1_arm64.deb pgdg 4.0.3 695.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg12+2_arm64.deb pgdg 4.0.2 695.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg12+1_arm64.deb pgdg 4.0.2 695.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg13+1_amd64.deb pgdg 4.0.3 900.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg13+2_amd64.deb pgdg 4.0.2 902.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg13+1_amd64.deb pgdg 4.0.2 902.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg13+1_arm64.deb pgdg 4.0.3 771.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg13+2_arm64.deb pgdg 4.0.2 772.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg13+1_arm64.deb pgdg 4.0.2 773.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb pgdg 4.0.3 615.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb pgdg 4.0.2 614.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb pgdg 4.0.2 614.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb pgdg 4.0.3 523.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb pgdg 4.0.3 597.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb pgdg 4.0.2 596.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb pgdg 4.0.2 596.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb pgdg 4.0.3 518.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb pgdg 4.0.2 518.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb pgdg 4.0.2 518.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb pgdg 4.0.3 640.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb pgdg 4.0.2 640.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb pgdg 4.0.2 640.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb pgdg 4.0.3 567.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb pgdg 4.0.2 566.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pgrouting postgresql-19-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb pgdg 4.0.2 566.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-19-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.3 907.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgrouting_18-4.0.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgrouting_18-4.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgrouting_18-4.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.1 904.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgrouting_18-4.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgrouting_18 pgrouting_18-3.8.0-1PGDG.rhel8.x86_64.rpm pgdg 3.8.0 943.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgrouting_18-3.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.3 798.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgrouting_18-4.0.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgrouting_18-4.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgrouting_18-4.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.1 797.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgrouting_18-4.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgrouting_18 pgrouting_18-3.8.0-1PGDG.rhel8.aarch64.rpm pgdg 3.8.0 830.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgrouting_18-3.8.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel9.9.x86_64.rpm pgdg 4.0.3 697.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.3 697.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.3 697.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 4.0.2 697.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 697.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 697.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 696.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 696.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.1 696.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.1 696.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0.1 696.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-4.0.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pgrouting_18 pgrouting_18-3.8.0-1PGDG.rhel9.x86_64.rpm pgdg 3.8.0 741.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgrouting_18-3.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel9.9.aarch64.rpm pgdg 4.0.3 650.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.3 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.3 649.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 4.0.2 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 649.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 649.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 648.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 648.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.1 648.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.1 648.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0.1 648.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-4.0.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pgrouting_18 pgrouting_18-3.8.0-1PGDG.rhel9.aarch64.rpm pgdg 3.8.0 693.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgrouting_18-3.8.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel10.3.x86_64.rpm pgdg 4.0.3 729.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.3 729.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.3 728.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 4.0.2 728.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 728.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 727.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.1 728.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.1 727.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0.1 727.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-4.0.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pgrouting_18 pgrouting_18-3.8.0-1PGDG.rhel10.x86_64.rpm pgdg 3.8.0 773.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgrouting_18-3.8.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel10.3.aarch64.rpm pgdg 4.0.3 673.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.3 675.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.3-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.3 674.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 672.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 671.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.1 672.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.1 670.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-4.0.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0.1 671.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-4.0.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgrouting_18 pgrouting_18-3.8.0-1PGDG.rhel10.aarch64.rpm pgdg 3.8.0 718.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgrouting_18-3.8.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg12+1_amd64.deb pgdg 4.0.3 813.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg12+2_amd64.deb pgdg 4.0.2 813.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg12+1_amd64.deb pgdg 4.0.2 814.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg12+1_arm64.deb pgdg 4.0.3 695.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg12+2_arm64.deb pgdg 4.0.2 695.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg12+1_arm64.deb pgdg 4.0.2 695.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg13+1_amd64.deb pgdg 4.0.3 901.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg13+2_amd64.deb pgdg 4.0.2 902.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg13+1_amd64.deb pgdg 4.0.2 902.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg13+1_arm64.deb pgdg 4.0.3 771.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg13+2_arm64.deb pgdg 4.0.2 773.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg13+1_arm64.deb pgdg 4.0.2 773.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb pgdg 4.0.3 615.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb pgdg 4.0.2 614.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb pgdg 4.0.2 614.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb pgdg 4.0.3 523.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb pgdg 4.0.3 597.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb pgdg 4.0.2 596.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb pgdg 4.0.2 596.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb pgdg 4.0.3 518.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb pgdg 4.0.2 518.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb pgdg 4.0.2 518.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb pgdg 4.0.3 640.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb pgdg 4.0.2 640.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb pgdg 4.0.2 640.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb pgdg 4.0.3 567.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb pgdg 4.0.2 566.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgrouting postgresql-18-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb pgdg 4.0.2 566.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-18-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.3 907.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-4.0.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-4.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-4.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.1 904.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-4.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-3.8.0-1PGDG.rhel8.x86_64.rpm pgdg 3.8.0 943.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-3.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-3.7.3-1PGDG.rhel8.x86_64.rpm pgdg 3.7.3 921.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-3.7.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-3.7.1-1PGDG.rhel8.x86_64.rpm pgdg 3.7.1 965.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-3.7.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-3.7.0-1PGDG.rhel8.x86_64.rpm pgdg 3.7.0 968.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-3.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-3.6.3-1PGDG.rhel8.x86_64.rpm pgdg 3.6.3 958.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-3.6.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgrouting_17 pgrouting_17-3.6.2-2PGDG.rhel8.x86_64.rpm pgdg 3.6.2 958.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgrouting_17-3.6.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.3 798.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-4.0.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-4.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-4.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.1 797.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-4.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-3.8.0-1PGDG.rhel8.aarch64.rpm pgdg 3.8.0 830.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-3.8.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-3.7.3-1PGDG.rhel8.aarch64.rpm pgdg 3.7.3 810.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-3.7.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-3.7.1-1PGDG.rhel8.aarch64.rpm pgdg 3.7.1 849.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-3.7.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-3.7.0-1PGDG.rhel8.aarch64.rpm pgdg 3.7.0 852.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-3.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-3.6.3-1PGDG.rhel8.aarch64.rpm pgdg 3.6.3 840.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-3.6.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgrouting_17 pgrouting_17-3.6.2-2PGDG.rhel8.aarch64.rpm pgdg 3.6.2 839.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgrouting_17-3.6.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel9.9.x86_64.rpm pgdg 4.0.3 697.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.3 697.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.3 698.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 4.0.2 697.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 697.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 697.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 696.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 696.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.1 696.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.1 696.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0.1 696.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-4.0.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-3.8.0-1PGDG.rhel9.x86_64.rpm pgdg 3.8.0 741.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-3.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-3.7.3-1PGDG.rhel9.x86_64.rpm pgdg 3.7.3 719.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-3.7.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-3.7.1-1PGDG.rhel9.x86_64.rpm pgdg 3.7.1 748.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-3.7.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-3.7.0-1PGDG.rhel9.x86_64.rpm pgdg 3.7.0 752.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-3.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-3.6.3-1PGDG.rhel9.x86_64.rpm pgdg 3.6.3 738.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-3.6.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgrouting_17 pgrouting_17-3.6.2-2PGDG.rhel9.x86_64.rpm pgdg 3.6.2 737.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgrouting_17-3.6.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel9.9.aarch64.rpm pgdg 4.0.3 649.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.3 648.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.3 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 4.0.2 649.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 648.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 649.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 648.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 648.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.1 648.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.1 648.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0.1 648.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-4.0.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-3.8.0-1PGDG.rhel9.aarch64.rpm pgdg 3.8.0 693.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-3.8.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-3.7.3-1PGDG.rhel9.aarch64.rpm pgdg 3.7.3 671.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-3.7.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-3.7.1-1PGDG.rhel9.aarch64.rpm pgdg 3.7.1 699.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-3.7.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-3.7.0-1PGDG.rhel9.aarch64.rpm pgdg 3.7.0 701.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-3.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-3.6.3-1PGDG.rhel9.aarch64.rpm pgdg 3.6.3 688.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-3.6.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgrouting_17 pgrouting_17-3.6.2-2PGDG.rhel9.aarch64.rpm pgdg 3.6.2 688.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgrouting_17-3.6.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel10.3.x86_64.rpm pgdg 4.0.3 729.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.3 729.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.3 729.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 4.0.2 727.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 728.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 727.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.1 727.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.1 726.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0.1 728.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-4.0.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pgrouting_17 pgrouting_17-3.8.0-1PGDG.rhel10.x86_64.rpm pgdg 3.8.0 772.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgrouting_17-3.8.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel10.3.aarch64.rpm pgdg 4.0.3 673.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.3 675.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.3-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.3 673.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 671.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.1 672.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.1 670.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-4.0.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0.1 671.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-4.0.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgrouting_17 pgrouting_17-3.8.0-1PGDG.rhel10.aarch64.rpm pgdg 3.8.0 719.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgrouting_17-3.8.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg12+1_amd64.deb pgdg 4.0.3 813.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg12+2_amd64.deb pgdg 4.0.2 813.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg12+1_amd64.deb pgdg 4.0.2 813.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg12+1_arm64.deb pgdg 4.0.3 695.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg12+2_arm64.deb pgdg 4.0.2 695.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg12+1_arm64.deb pgdg 4.0.2 696.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg13+1_amd64.deb pgdg 4.0.3 900.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg13+2_amd64.deb pgdg 4.0.2 902.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg13+1_amd64.deb pgdg 4.0.2 902.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg13+1_arm64.deb pgdg 4.0.3 771.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg13+2_arm64.deb pgdg 4.0.2 773.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg13+1_arm64.deb pgdg 4.0.2 773.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb pgdg 4.0.3 615.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb pgdg 4.0.2 614.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb pgdg 4.0.2 614.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb pgdg 4.0.3 523.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb pgdg 4.0.2 521.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb pgdg 4.0.3 596.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb pgdg 4.0.2 596.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb pgdg 4.0.2 596.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb pgdg 4.0.3 518.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb pgdg 4.0.2 518.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb pgdg 4.0.2 518.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb pgdg 4.0.3 640.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb pgdg 4.0.2 640.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb pgdg 4.0.2 640.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb pgdg 4.0.3 567.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb pgdg 4.0.2 566.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgrouting postgresql-17-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb pgdg 4.0.2 566.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-17-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.3 907.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-4.0.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-4.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-4.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.1 904.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-4.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-3.8.0-1PGDG.rhel8.x86_64.rpm pgdg 3.8.0 943.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-3.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-3.7.3-1PGDG.rhel8.x86_64.rpm pgdg 3.7.3 921.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-3.7.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-3.7.1-1PGDG.rhel8.x86_64.rpm pgdg 3.7.1 965.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-3.7.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-3.7.0-1PGDG.rhel8.x86_64.rpm pgdg 3.7.0 968.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-3.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-3.6.3-1PGDG.rhel8.x86_64.rpm pgdg 3.6.3 958.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-3.6.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-3.6.0-1PGDG.rhel8.x86_64.rpm pgdg 3.6.0 956.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-3.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgrouting_16 pgrouting_16-3.5.0-1.rhel8.x86_64.rpm pgdg 3.5.0 939.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgrouting_16-3.5.0-1.rhel8.x86_64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.3 798.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-4.0.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-4.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-4.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.1 797.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-4.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-3.8.0-1PGDG.rhel8.aarch64.rpm pgdg 3.8.0 830.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-3.8.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-3.7.3-1PGDG.rhel8.aarch64.rpm pgdg 3.7.3 810.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-3.7.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-3.7.1-1PGDG.rhel8.aarch64.rpm pgdg 3.7.1 849.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-3.7.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-3.7.0-1PGDG.rhel8.aarch64.rpm pgdg 3.7.0 852.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-3.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-3.6.3-1PGDG.rhel8.aarch64.rpm pgdg 3.6.3 840.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-3.6.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-3.6.0-1PGDG.rhel8.aarch64.rpm pgdg 3.6.0 837.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-3.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgrouting_16 pgrouting_16-3.5.0-1.rhel8.aarch64.rpm pgdg 3.5.0 818.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgrouting_16-3.5.0-1.rhel8.aarch64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel9.9.x86_64.rpm pgdg 4.0.3 697.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.3 697.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.3 697.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 4.0.2 696.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 697.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 697.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 697.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 696.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.1 696.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.1 696.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0.1 696.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-4.0.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-3.8.0-1PGDG.rhel9.x86_64.rpm pgdg 3.8.0 741.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-3.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-3.7.3-1PGDG.rhel9.x86_64.rpm pgdg 3.7.3 719.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-3.7.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-3.7.1-1PGDG.rhel9.x86_64.rpm pgdg 3.7.1 749.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-3.7.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-3.7.0-1PGDG.rhel9.x86_64.rpm pgdg 3.7.0 752.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-3.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-3.6.3-1PGDG.rhel9.x86_64.rpm pgdg 3.6.3 738.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-3.6.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-3.6.0-1PGDG.rhel9.x86_64.rpm pgdg 3.6.0 736.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-3.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgrouting_16 pgrouting_16-3.5.0-1.rhel9.x86_64.rpm pgdg 3.5.0 732.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgrouting_16-3.5.0-1.rhel9.x86_64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel9.9.aarch64.rpm pgdg 4.0.3 649.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.3 649.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.3 650.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 4.0.2 649.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 649.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 649.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 648.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 648.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.1 648.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.1 648.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0.1 648.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-4.0.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-3.8.0-1PGDG.rhel9.aarch64.rpm pgdg 3.8.0 693.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-3.8.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-3.7.3-1PGDG.rhel9.aarch64.rpm pgdg 3.7.3 671.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-3.7.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-3.7.1-1PGDG.rhel9.aarch64.rpm pgdg 3.7.1 698.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-3.7.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-3.7.0-1PGDG.rhel9.aarch64.rpm pgdg 3.7.0 702.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-3.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-3.6.3-1PGDG.rhel9.aarch64.rpm pgdg 3.6.3 688.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-3.6.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-3.6.0-1PGDG.rhel9.aarch64.rpm pgdg 3.6.0 688.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-3.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgrouting_16 pgrouting_16-3.5.0-1.rhel9.aarch64.rpm pgdg 3.5.0 688.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgrouting_16-3.5.0-1.rhel9.aarch64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel10.3.x86_64.rpm pgdg 4.0.3 729.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.3 729.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.3 728.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 4.0.2 728.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 728.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 727.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.1 727.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.1 726.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0.1 727.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-4.0.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pgrouting_16 pgrouting_16-3.8.0-1PGDG.rhel10.x86_64.rpm pgdg 3.8.0 772.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgrouting_16-3.8.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel10.3.aarch64.rpm pgdg 4.0.3 673.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.3 675.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.3-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.3 674.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.1 672.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.1 670.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-4.0.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0.1 671.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-4.0.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgrouting_16 pgrouting_16-3.8.0-1PGDG.rhel10.aarch64.rpm pgdg 3.8.0 718.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgrouting_16-3.8.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg12+1_amd64.deb pgdg 4.0.3 813.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg12+2_amd64.deb pgdg 4.0.2 813.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg12+1_amd64.deb pgdg 4.0.2 813.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg12+1_arm64.deb pgdg 4.0.3 695.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg12+2_arm64.deb pgdg 4.0.2 695.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg12+1_arm64.deb pgdg 4.0.2 695.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg13+1_amd64.deb pgdg 4.0.3 900.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg13+2_amd64.deb pgdg 4.0.2 902.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg13+1_amd64.deb pgdg 4.0.2 902.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg13+1_arm64.deb pgdg 4.0.3 771.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg13+2_arm64.deb pgdg 4.0.2 772.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg13+1_arm64.deb pgdg 4.0.2 773.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb pgdg 4.0.3 614.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb pgdg 4.0.2 614.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb pgdg 4.0.2 614.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb pgdg 4.0.3 523.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb pgdg 4.0.3 597.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb pgdg 4.0.2 597.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb pgdg 4.0.2 596.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb pgdg 4.0.3 518.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb pgdg 4.0.2 518.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb pgdg 4.0.2 518.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb pgdg 4.0.3 640.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb pgdg 4.0.2 640.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb pgdg 4.0.2 640.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb pgdg 4.0.3 567.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb pgdg 4.0.2 566.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgrouting postgresql-16-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb pgdg 4.0.2 566.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-16-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.3 907.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-4.0.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-4.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.2 905.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-4.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0.1 904.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-4.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.8.0-1PGDG.rhel8.x86_64.rpm pgdg 3.8.0 943.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.7.3-1PGDG.rhel8.x86_64.rpm pgdg 3.7.3 921.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.7.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.7.1-1PGDG.rhel8.x86_64.rpm pgdg 3.7.1 965.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.7.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.7.0-1PGDG.rhel8.x86_64.rpm pgdg 3.7.0 968.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.6.3-1PGDG.rhel8.x86_64.rpm pgdg 3.6.3 958.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.6.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.6.0-1PGDG.rhel8.x86_64.rpm pgdg 3.6.0 956.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.5.0-1.rhel8.x86_64.rpm pgdg 3.5.0 938.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.5.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.4.2-2.rhel8.x86_64.rpm pgdg 3.4.2 918.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.4.2-2.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.4.1-1.rhel8.x86_64.rpm pgdg 3.4.1 917.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.4.1-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.4.0-1.rhel8.x86_64.rpm pgdg 3.4.0 915.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.4.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.3.4-1.rhel8.x86_64.rpm pgdg 3.3.4 868.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.3.4-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.3.3-1.rhel8.x86_64.rpm pgdg 3.3.3 868.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.3.3-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.2.2-1.rhel8.x86_64.rpm pgdg 3.2.2 847.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.2.2-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgrouting_15 pgrouting_15-3.1.4-1.rhel8.x86_64.rpm pgdg 3.1.4 789.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgrouting_15-3.1.4-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.3 798.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-4.0.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-4.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.2 798.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-4.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0.1 797.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-4.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.8.0-1PGDG.rhel8.aarch64.rpm pgdg 3.8.0 830.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.8.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.7.3-1PGDG.rhel8.aarch64.rpm pgdg 3.7.3 810.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.7.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.7.1-1PGDG.rhel8.aarch64.rpm pgdg 3.7.1 849.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.7.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.7.0-1PGDG.rhel8.aarch64.rpm pgdg 3.7.0 852.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.6.3-1PGDG.rhel8.aarch64.rpm pgdg 3.6.3 840.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.6.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.6.0-1PGDG.rhel8.aarch64.rpm pgdg 3.6.0 837.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.5.0-1.rhel8.aarch64.rpm pgdg 3.5.0 818.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.5.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.4.2-2.rhel8.aarch64.rpm pgdg 3.4.2 821.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.4.2-2.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.4.1-1.rhel8.aarch64.rpm pgdg 3.4.1 821.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.4.1-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.4.0-1.rhel8.aarch64.rpm pgdg 3.4.0 819.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.4.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.3.4-1.rhel8.aarch64.rpm pgdg 3.3.4 775.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.3.4-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgrouting_15 pgrouting_15-3.1.4-1.rhel8.aarch64.rpm pgdg 3.1.4 710.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgrouting_15-3.1.4-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel9.9.x86_64.rpm pgdg 4.0.3 697.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.3 698.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.3 697.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 4.0.2 697.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 697.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 697.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 4.0.2 696.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.2 696.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 4.0.1 696.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0.1 696.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0.1 697.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-4.0.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.8.0-1PGDG.rhel9.x86_64.rpm pgdg 3.8.0 741.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.7.3-1PGDG.rhel9.x86_64.rpm pgdg 3.7.3 719.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.7.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.7.1-1PGDG.rhel9.x86_64.rpm pgdg 3.7.1 749.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.7.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.7.0-1PGDG.rhel9.x86_64.rpm pgdg 3.7.0 752.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.6.3-1PGDG.rhel9.x86_64.rpm pgdg 3.6.3 738.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.6.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.6.0-1PGDG.rhel9.x86_64.rpm pgdg 3.6.0 736.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.5.0-1.rhel9.x86_64.rpm pgdg 3.5.0 732.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.5.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.4.2-2.rhel9.x86_64.rpm pgdg 3.4.2 733.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.4.2-2.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.4.1-1.rhel9.x86_64.rpm pgdg 3.4.1 732.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.4.1-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.4.0-1.rhel9.x86_64.rpm pgdg 3.4.0 729.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.4.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.3.4-1.rhel9.x86_64.rpm pgdg 3.3.4 698.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.3.4-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.3.3-1.rhel9.x86_64.rpm pgdg 3.3.3 698.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.3.3-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.2.2-1.rhel9.x86_64.rpm pgdg 3.2.2 684.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.2.2-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgrouting_15 pgrouting_15-3.1.4-1.rhel9.x86_64.rpm pgdg 3.1.4 654.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgrouting_15-3.1.4-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel9.9.aarch64.rpm pgdg 4.0.3 649.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.3 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.3 649.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 4.0.2 649.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 649.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 648.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 4.0.2 648.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.2 648.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 4.0.1 648.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0.1 648.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0.1 648.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-4.0.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.8.0-1PGDG.rhel9.aarch64.rpm pgdg 3.8.0 693.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.8.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.7.3-1PGDG.rhel9.aarch64.rpm pgdg 3.7.3 671.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.7.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.7.1-1PGDG.rhel9.aarch64.rpm pgdg 3.7.1 698.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.7.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.7.0-1PGDG.rhel9.aarch64.rpm pgdg 3.7.0 701.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.6.3-1PGDG.rhel9.aarch64.rpm pgdg 3.6.3 688.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.6.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.6.0-1PGDG.rhel9.aarch64.rpm pgdg 3.6.0 689.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.5.0-1.rhel9.aarch64.rpm pgdg 3.5.0 688.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.5.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.4.2-2.rhel9.aarch64.rpm pgdg 3.4.2 686.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.4.2-2.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.4.1-1.rhel9.aarch64.rpm pgdg 3.4.1 688.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.4.1-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.4.0-1.rhel9.aarch64.rpm pgdg 3.4.0 683.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.4.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.3.4-1.rhel9.aarch64.rpm pgdg 3.3.4 654.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.3.4-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgrouting_15 pgrouting_15-3.1.4-1.rhel9.aarch64.rpm pgdg 3.1.4 613.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgrouting_15-3.1.4-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel10.3.x86_64.rpm pgdg 4.0.3 729.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.3 729.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.3 728.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 4.0.2 728.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 728.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 4.0.2 727.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.2 727.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 4.0.1 728.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0.1 726.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0.1 727.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-4.0.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pgrouting_15 pgrouting_15-3.8.0-1PGDG.rhel10.x86_64.rpm pgdg 3.8.0 772.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgrouting_15-3.8.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel10.3.aarch64.rpm pgdg 4.0.3 674.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.3 675.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.3-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.3 674.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 4.0.2 671.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 672.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.0.2 672.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.2 671.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 4.0.1 671.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0.1 670.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-4.0.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0.1 671.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-4.0.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgrouting_15 pgrouting_15-3.8.0-1PGDG.rhel10.aarch64.rpm pgdg 3.8.0 718.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgrouting_15-3.8.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg12+1_amd64.deb pgdg 4.0.3 813.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg12+2_amd64.deb pgdg 4.0.2 813.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg12+1_amd64.deb pgdg 4.0.2 813.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg12+1_arm64.deb pgdg 4.0.3 695.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg12+2_arm64.deb pgdg 4.0.2 695.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg12+1_arm64.deb pgdg 4.0.2 695.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg13+1_amd64.deb pgdg 4.0.3 900.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg13+2_amd64.deb pgdg 4.0.2 902.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg13+1_amd64.deb pgdg 4.0.2 902.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg13+1_arm64.deb pgdg 4.0.3 771.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg13+2_arm64.deb pgdg 4.0.2 773.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg13+1_arm64.deb pgdg 4.0.2 773.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb pgdg 4.0.3 614.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb pgdg 4.0.2 614.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb pgdg 4.0.2 614.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb pgdg 4.0.3 523.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb pgdg 4.0.2 522.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb pgdg 4.0.2 522.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb pgdg 4.0.3 597.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb pgdg 4.0.2 596.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb pgdg 4.0.2 596.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb pgdg 4.0.3 518.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb pgdg 4.0.2 518.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb pgdg 4.0.2 518.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb pgdg 4.0.3 640.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb pgdg 4.0.2 640.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb pgdg 4.0.2 640.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb pgdg 4.0.3 567.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb pgdg 4.0.2 566.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgrouting postgresql-15-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb pgdg 4.0.2 566.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgrouting/postgresql-15-pgrouting_4.0.2-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `pgrouting` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgrouting
```

```bash {tab="pig" value="pig"}
pig ext install -y pgrouting -v 19  # PG 19
pig ext install -y pgrouting -v 18  # PG 18
pig ext install -y pgrouting -v 17  # PG 17
pig ext install -y pgrouting -v 16  # PG 16
pig ext install -y pgrouting -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgrouting_19       # PG 19
dnf install -y pgrouting_18       # PG 18
dnf install -y pgrouting_17       # PG 17
dnf install -y pgrouting_16       # PG 16
dnf install -y pgrouting_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgrouting   # PG 19
apt install -y postgresql-18-pgrouting   # PG 18
apt install -y postgresql-17-pgrouting   # PG 17
apt install -y postgresql-16-pgrouting   # PG 16
apt install -y postgresql-15-pgrouting   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgrouting" CASCADE;  -- 依赖: plpgsql, postgis
```

## 用法

来源：

- [v4.0.3 发布](https://github.com/pgRouting/pgrouting/releases/tag/v4.0.3)
- [v4.0.3 README](https://github.com/pgRouting/pgrouting/blob/v4.0.3/README.md)
- [官方文档](https://docs.pgrouting.org/latest/en/index.html)

pgRouting 4.0.3 扩展 PostGIS/PostgreSQL 地理空间数据库，提供地理空间路径规划和其他网络分析功能。此版本修复了正向和反向代价不同时，无向 `pgr_aStar`、`pgr_bdAstar` 与 `pgr_bdDijkstra` 结果中重复节点和边的问题。若此前曾在该条件下物化结果，应重新验证保存的路径及下游行数。

该库包含以下特性：

- 全对最短路径（Floyd-Warshall、Johnson）
- A* 算法（含双向变体）
- Dijkstra 算法（代价、代价矩阵、行驶距离、K 条最短路径、经由路由、最近点）
- 双向 Dijkstra
- 旅行商问题（TSP）
- 网络流（最大流、Boykov-Kolmogorov、Edmonds-Karp、预流推进）
- 生成树（Kruskal、Prim 及其 BFS/DFS/行驶距离变体）
- 图组件（连通分量、强连通分量、双连通分量、关节点、桥）
- 转弯限制最短路径（TRSP）
- WithPoints 路由（边上任意位置）
- 图压缩与实用函数

### 快速开始

启用扩展（需要 PostGIS）：

```sql
CREATE EXTENSION pgrouting CASCADE;
```

### 图的表示

pgRouting 使用返回边数据的 SQL 查询来表示图。标准边查询格式：

```sql
SELECT id, source, target, cost, reverse_cost FROM edges;
```

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | ANY-INTEGER | 边标识符 |
| `source` | ANY-INTEGER | 起始顶点标识符 |
| `target` | ANY-INTEGER | 终止顶点标识符 |
| `cost` | ANY-NUMERICAL | 权重（source 到 target）；负值表示排除该边 |
| `reverse_cost` | ANY-NUMERICAL | 权重（target 到 source）；默认 -1（不存在） |

### 无几何体的简单示例

创建一个图并查找最短路径：

```sql
CREATE TABLE wiki (
  id SERIAL,
  source INTEGER,
  target INTEGER,
  cost INTEGER
);

INSERT INTO wiki (source, target, cost) VALUES
  (1, 2, 7),  (1, 3, 9), (1, 6, 14),
  (2, 3, 10), (2, 4, 15),
  (3, 6, 2),  (3, 4, 11),
  (4, 5, 6),
  (5, 6, 9);

SELECT * FROM pgr_dijkstra(
  'SELECT id, source, target, cost FROM wiki',
  1, 5, false);
```

--------

### 函数族

### Dijkstra - 最短路径

核心路由函数。支持一对一、一对多、多对一、多对多及组合签名。

```sql
pgr_dijkstra(Edges SQL, start_vid,  end_vid,  [directed])
pgr_dijkstra(Edges SQL, start_vid,  end_vids, [directed])
pgr_dijkstra(Edges SQL, start_vids, end_vid,  [directed])
pgr_dijkstra(Edges SQL, start_vids, end_vids, [directed])
pgr_dijkstra(Edges SQL, Combinations SQL,     [directed])
```

返回：`(seq, path_seq, start_vid, end_vid, node, edge, cost, agg_cost)`

**一对一：**

```sql
SELECT * FROM pgr_dijkstra(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  6, 10, true);
```

**一对多：**

```sql
SELECT * FROM pgr_dijkstra(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  6, ARRAY[10, 17]);
```

**多对多（无向）：**

```sql
SELECT * FROM pgr_dijkstra(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  ARRAY[6, 1], ARRAY[10, 17],
  directed => false);
```

**组合：**

```sql
SELECT * FROM pgr_dijkstra(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  'SELECT source, target FROM combinations',
  false);
```

#### Dijkstra 代价

仅返回聚合代价，不含路径详情：

```sql
pgr_dijkstraCost(Edges SQL, start_vid, end_vid, [directed])
```

返回：`(start_vid, end_vid, agg_cost)`

#### Dijkstra 代价矩阵

为一组顶点生成代价矩阵：

```sql
pgr_dijkstraCostMatrix(Edges SQL, vids, [directed])
```

#### Dijkstra 经由

按有序顶点序列规划路径：

```sql
pgr_dijkstraVia(Edges SQL, via_vertices, [directed, strict, U_turn_on_edge])
```

#### Dijkstra 最近点

查找距离一组目标最近的顶点：

```sql
pgr_dijkstraNear(Edges SQL, start_vid, end_vids, [directed])
```

### A* - 最短路径

使用 A* 启发式算法。需要边查询中包含额外的坐标列（`x1`、`y1`、`x2`、`y2`）。

```sql
pgr_aStar(Edges SQL, start_vid, end_vid, [directed, heuristic, factor, epsilon])
```

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `directed` | BOOLEAN | `true` | 图方向 |
| `heuristic` | INTEGER | `5` | 距离启发式（0-5） |
| `factor` | FLOAT | `1` | 单位换算因子 |
| `epsilon` | FLOAT | `1` | 近似因子 |

```sql
SELECT * FROM pgr_aStar(
  'SELECT id, source, target, cost, reverse_cost, x1, y1, x2, y2 FROM edges',
  6, 12,
  directed => true, heuristic => 2);
```

另有：`pgr_aStarCost`、`pgr_aStarCostMatrix`

### 双向算法

双向变体从两端同时搜索：

- `pgr_bdDijkstra`、`pgr_bdDijkstraCost`、`pgr_bdDijkstraCostMatrix`
- `pgr_bdAstar`、`pgr_bdAstarCost`、`pgr_bdAstarCostMatrix`

```sql
SELECT * FROM pgr_bdDijkstra(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  6, 10);
```

### K 条最短路径（Yen 算法）

查找两个顶点之间的 K 条最短路径：

```sql
pgr_KSP(Edges SQL, start_vid, end_vid, K, [directed, heap_paths])
```

返回：`(seq, path_id, path_seq, start_vid, end_vid, node, edge, cost, agg_cost)`

```sql
SELECT * FROM pgr_KSP(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  6, 17, 2);
```

### 行驶距离

查找给定距离内可达的所有顶点：

```sql
pgr_drivingDistance(Edges SQL, start_vid, distance, [directed])
pgr_drivingDistance(Edges SQL, start_vids, distance, [directed, equicost])
```

返回：`(seq, depth, start_vid, pred, node, edge, cost, agg_cost)`

```sql
SELECT * FROM pgr_drivingDistance(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  11, 3.0);
```

### 旅行商问题

**基于矩阵的 TSP：**

```sql
pgr_TSP(Matrix SQL, [start_id, end_id])
```

返回：`(seq, node, cost, agg_cost)`

```sql
SELECT * FROM pgr_TSP(
  $$SELECT * FROM pgr_dijkstraCostMatrix(
    'SELECT id, source, target, cost, reverse_cost FROM edges',
    ARRAY[1, 3, 5, 6, 7, 8, 9, 10, 11, 15, 16, 17],
    directed => false)$$,
  start_id => 1);
```

**欧几里得 TSP**（直接使用坐标）：

```sql
pgr_TSPeuclidean(Coordinates SQL, [start_id, end_id])
```

### 网络流

计算最大流及相关属性：

```sql
-- Maximum flow
pgr_maxFlow(Edges SQL, source, sink)

-- Specific algorithms
pgr_boykovKolmogorov(Edges SQL, source, sink)
pgr_edmondsKarp(Edges SQL, source, sink)
pgr_pushRelabel(Edges SQL, source, sink)

-- Edge-disjoint paths
pgr_edgeDisjointPaths(Edges SQL, source, sink)

-- Maximum cardinality matching
pgr_maxCardinalityMatch(Edges SQL, [directed])
```

网络流的边 SQL 使用 `capacity` 和 `reverse_capacity` 替代 `cost`/`reverse_cost`。

### 生成树

**Kruskal 算法：**

```sql
pgr_kruskal(Edges SQL)         -- minimum spanning tree
pgr_kruskalBFS(Edges SQL, root_vid, [max_depth])
pgr_kruskalDFS(Edges SQL, root_vid, [max_depth])
pgr_kruskalDD(Edges SQL, root_vid, distance)
```

**Prim 算法：**

```sql
pgr_prim(Edges SQL)            -- minimum spanning tree
pgr_primBFS(Edges SQL, root_vid, [max_depth])
pgr_primDFS(Edges SQL, root_vid, [max_depth])
pgr_primDD(Edges SQL, root_vid, distance)
```

### 图组件

```sql
-- Connected components (undirected)
pgr_connectedComponents(Edges SQL)

-- Strongly connected components (directed)
pgr_strongComponents(Edges SQL)

-- Biconnected components
pgr_biconnectedComponents(Edges SQL)

-- Articulation points (cut vertices)
pgr_articulationPoints(Edges SQL)

-- Bridges (cut edges)
pgr_bridges(Edges SQL)
```

### 转弯限制最短路径（TRSP）

带禁止路径限制的路由：

```sql
pgr_trsp(Edges SQL, Restrictions SQL, start_vid, end_vid, [directed])
pgr_trspVia(Edges SQL, Restrictions SQL, via_vertices, [directed, strict, U_turn_on_edge])
pgr_trsp_withPoints(Edges SQL, Restrictions SQL, Points SQL, start_pid, end_pid, [options])
```

限制条件 SQL 格式：

| 列 | 类型 | 说明 |
|----|------|------|
| `path` | ARRAY[ANY-INTEGER] | 禁止的边 ID 序列 |
| `cost` | ANY-NUMERICAL | 禁止路径的代价 |

### WithPoints - 任意位置路由

在边上任意点（不仅是顶点）之间路由：

```sql
pgr_withPoints(Edges SQL, Points SQL, start_pid, end_pid, [options])
pgr_withPointsCost(Edges SQL, Points SQL, start_pid, end_pid, [options])
pgr_withPointsCostMatrix(Edges SQL, Points SQL, pids, [options])
pgr_withPointsKSP(Edges SQL, Points SQL, start_pid, end_pid, K, [options])
pgr_withPointsDD(Edges SQL, Points SQL, start_pid, distance, [options])
```

点 SQL 格式：

| 列 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `pid` | ANY-INTEGER | | 点标识符 |
| `edge_id` | ANY-INTEGER | | 最近的边 |
| `fraction` | ANY-NUMERICAL | | 在边上的位置（0-1） |
| `side` | CHAR | `b` | `r`(右侧)、`l`(左侧)、`b`(两侧) |

### 图压缩

通过压缩顶点简化图：

```sql
pgr_contraction(Edges SQL, contraction_order, [options])
```

### 实用函数

```sql
-- Extract vertices from edge data
pgr_extractVertices(Edges SQL)

-- Find edges near a point
pgr_findCloseEdges(Edges SQL, point, tolerance, [options])

-- Separate crossing geometries
pgr_separateCrossing(Edges SQL)

-- Separate touching geometries
pgr_separateTouching(Edges SQL)

-- Version info
pgr_version()
pgr_full_version()
```

--------

### 使用几何体

### 构建路由拓扑

从空间边中提取顶点并构建拓扑：

```sql
-- Extract vertices from edge geometries
SELECT * INTO vertices
FROM pgr_extractVertices('SELECT id, geom FROM edges ORDER BY id');

-- Set source vertex
UPDATE edges AS e
SET source = v.id, x1 = x, y1 = y
FROM vertices AS v
WHERE ST_StartPoint(e.geom) = v.geom;

-- Set target vertex
UPDATE edges AS e
SET target = v.id, x2 = x, y2 = y
FROM vertices AS v
WHERE ST_EndPoint(e.geom) = v.geom;
```

### 基于几何体长度设置代价

```sql
UPDATE edges SET
  cost = sign(cost) * ST_Length(geom),
  reverse_cost = sign(reverse_cost) * ST_Length(geom);
```

### 获取路径几何体

将路由结果与边几何体结合：

```sql
SELECT seq, node, edge, cost, agg_cost, geom
FROM pgr_dijkstra(
  'SELECT id, source, target, cost, reverse_cost FROM edges',
  6, 10
) AS r
LEFT JOIN edges AS e ON r.edge = e.id;
```

--------

### 性能优化

将查询限制在感兴趣的区域内，减少处理的边数：

```sql
SELECT * FROM pgr_dijkstra($$
  SELECT id, source, target, cost, reverse_cost
  FROM edges
  WHERE geom && (
    SELECT ST_Buffer(ST_Union(geom), 1)
    FROM edges WHERE source IN (7) OR target IN (8))$$,
  7, 8);
```

--------

### 全对最短路径

用于计算所有顶点对之间的距离：

```sql
-- Floyd-Warshall (no edge id required)
pgr_floydWarshall(Edges SQL, [directed])

-- Johnson (no edge id required)
pgr_johnson(Edges SQL, [directed])
```

返回：`(start_vid, end_vid, agg_cost)`

```sql
SELECT * FROM pgr_floydWarshall(
  'SELECT id, source, target, cost, reverse_cost FROM edges');
```

### 升级至 4.0.3

保持 PostgreSQL、PostGIS 与 pgRouting 库版本兼容。替换服务器文件后，使用可用的 `ALTER EXTENSION pgrouting UPDATE` 路径，并重连仍持有旧库的会话。保留拓扑、代价单位及依赖对象；替换物化结果前，测试有代表性的有向与无向路径。无需共享预加载。
