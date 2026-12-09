---
title: "nominatim_fdw"
linkTitle: "nominatim_fdw"
description: "Nominatim 地理编码接口的 FDW 扩展"
weight: 8680
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/jimjonesbr/nominatim_fdw">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">jimjonesbr/nominatim_fdw</div>
    <div class="ext-card__desc">https://github.com/jimjonesbr/nominatim_fdw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/nominatim_fdw-2.3.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">nominatim_fdw-2.3.tar.gz</div>
    <div class="ext-card__desc">nominatim_fdw-2.3.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`nominatim_fdw`**](/ext/e/nominatim_fdw) | `2.3` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8680  | [**`nominatim_fdw`**](/ext/e/nominatim_fdw) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`postgis`](/ext/e/postgis) [`ogr_fdw`](/ext/e/ogr_fdw) [`geoip`](/ext/e/geoip) [`tzf`](/ext/e/tzf) [`pg_geohash`](/ext/e/pg_geohash) [`rdf_fdw`](/ext/e/rdf_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL/tag 2.3; PGXN 2.3.0; foreign-server USAGE required.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `2.3` | {{< pgvers "19,18,17,16,15" >}} | `nominatim_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.3` | {{< pgvers "19,18,17,16,15" >}} | `nominatim_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-nominatim-fdw` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.3 7 | AVAIL PGDG 2.3 7 | AVAIL PGDG 2.3 7 | AVAIL PGDG 2.3 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.3 7 | AVAIL PGDG 2.3 7 | AVAIL PGDG 2.3 7 | AVAIL PGDG 2.3 7 |
| el9.x86_64 | AVAIL PGDG 2.3 3 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 |
| el9.aarch64 | AVAIL PGDG 2.3 3 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 |
| el10.x86_64 | AVAIL PGDG 2.3 3 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 |
| el10.aarch64 | AVAIL PGDG 2.3 3 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 | AVAIL PGDG 2.3 19 |
| d12.x86_64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| d12.aarch64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| d13.x86_64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| d13.aarch64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| u22.x86_64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| u22.aarch64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| u24.x86_64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| u24.aarch64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| u26.x86_64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
| u26.aarch64 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 | AVAIL PIGSTY 2.3 1 |
@ el9.x86_64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel9.9.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/nominatim_fdw_19-2.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/nominatim_fdw_19-2.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/nominatim_fdw_19-2.3-3PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel9.9.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/nominatim_fdw_19-2.3-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/nominatim_fdw_19-2.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel9.7.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/nominatim_fdw_19-2.3-3PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel10.3.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/nominatim_fdw_19-2.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/nominatim_fdw_19-2.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel10.1.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/nominatim_fdw_19-2.3-3PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel10.3.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/nominatim_fdw_19-2.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/nominatim_fdw_19-2.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 nominatim_fdw_19 nominatim_fdw_19-2.3-3PGDG.rhel10.1.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/nominatim_fdw_19-2.3-3PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb pigsty 2.3 88.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb pigsty 2.3 86.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb pigsty 2.3 88.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb pigsty 2.3 86.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb pigsty 2.3 85.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb pigsty 2.3 84.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb pigsty 2.3 82.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb pigsty 2.3 81.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb pigsty 2.3 81.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-nominatim-fdw postgresql-19-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb pigsty 2.3 80.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-19-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/nominatim_fdw_18-2.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGSTY.el8.x86_64.rpm pigsty 2.3 89.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/nominatim_fdw_18-2.3-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/nominatim_fdw_18-2.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel8.10.x86_64.rpm pgdg 1.3 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/nominatim_fdw_18-1.3-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/nominatim_fdw_18-1.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.2 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/nominatim_fdw_18-1.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.1.0 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/nominatim_fdw_18-1.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel8.10.aarch64.rpm pgdg 2.3 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/nominatim_fdw_18-2.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGSTY.el8.aarch64.rpm pigsty 2.3 87.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/nominatim_fdw_18-2.3-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/nominatim_fdw_18-2.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel8.10.aarch64.rpm pgdg 1.3 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/nominatim_fdw_18-1.3-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/nominatim_fdw_18-1.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.2 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/nominatim_fdw_18-1.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.1.0 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/nominatim_fdw_18-1.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel9.9.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.3-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGSTY.el9.x86_64.rpm pigsty 2.3 91.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/nominatim_fdw_18-2.3-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel9.8.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.3-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.3-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.3-2PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.2 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.2 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.1.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/nominatim_fdw_18-1.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel9.9.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.3-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel9.7.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.3-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGSTY.el9.aarch64.rpm pigsty 2.3 89.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/nominatim_fdw_18-2.3-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel9.8.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.3-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.3-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.3-2PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.2 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.2 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.1.0 29.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.1.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/nominatim_fdw_18-1.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel10.3.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel10.1.x86_64.rpm pgdg 2.3 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.3-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGSTY.el10.x86_64.rpm pigsty 2.3 91.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/nominatim_fdw_18-2.3-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.3-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.3-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.3-2PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.2 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel10.0.x86_64.rpm pgdg 1.2 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.1.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.1.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/nominatim_fdw_18-1.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel10.3.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-3PGDG.rhel10.1.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.3-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGSTY.el10.aarch64.rpm pigsty 2.3 90.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/nominatim_fdw_18-2.3-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.3-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel10.2.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.3-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-2PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.3-2PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.3-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.3-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.2 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.2-1PGDG.rhel10.0.aarch64.rpm pgdg 1.2 30.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 nominatim_fdw_18 nominatim_fdw_18-1.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/nominatim_fdw_18-1.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb pigsty 2.3 88.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb pigsty 2.3 86.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb pigsty 2.3 88.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb pigsty 2.3 86.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb pigsty 2.3 85.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb pigsty 2.3 84.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb pigsty 2.3 82.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb pigsty 2.3 81.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb pigsty 2.3 81.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-nominatim-fdw postgresql-18-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb pigsty 2.3 80.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-18-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/nominatim_fdw_17-2.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGSTY.el8.x86_64.rpm pigsty 2.3 89.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/nominatim_fdw_17-2.3-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/nominatim_fdw_17-2.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel8.10.x86_64.rpm pgdg 1.3 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/nominatim_fdw_17-1.3-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/nominatim_fdw_17-1.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.2 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/nominatim_fdw_17-1.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.1.0 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/nominatim_fdw_17-1.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel8.10.aarch64.rpm pgdg 2.3 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/nominatim_fdw_17-2.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGSTY.el8.aarch64.rpm pigsty 2.3 87.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/nominatim_fdw_17-2.3-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/nominatim_fdw_17-2.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel8.10.aarch64.rpm pgdg 1.3 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/nominatim_fdw_17-1.3-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/nominatim_fdw_17-1.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.2 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/nominatim_fdw_17-1.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.1.0 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/nominatim_fdw_17-1.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel9.9.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.3-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGSTY.el9.x86_64.rpm pigsty 2.3 91.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/nominatim_fdw_17-2.3-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel9.8.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.3-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.3-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.3-2PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.2 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.2 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.1.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/nominatim_fdw_17-1.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel9.9.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.3-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel9.7.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.3-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGSTY.el9.aarch64.rpm pigsty 2.3 89.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/nominatim_fdw_17-2.3-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2 39.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel9.8.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.3-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.3-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.3-2PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.2 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.2 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.1.0 29.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.1.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/nominatim_fdw_17-1.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel10.3.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel10.1.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.3-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGSTY.el10.x86_64.rpm pigsty 2.3 91.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/nominatim_fdw_17-2.3-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.3-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.3-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.3-2PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.2 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel10.0.x86_64.rpm pgdg 1.2 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.1.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.1.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/nominatim_fdw_17-1.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel10.3.aarch64.rpm pgdg 2.3 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-3PGDG.rhel10.1.aarch64.rpm pgdg 2.3 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.3-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGSTY.el10.aarch64.rpm pigsty 2.3 90.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/nominatim_fdw_17-2.3-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.3-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel10.2.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.3-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-2PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.3-2PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.3-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.3-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.2 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.2-1PGDG.rhel10.0.aarch64.rpm pgdg 1.2 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 nominatim_fdw_17 nominatim_fdw_17-1.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/nominatim_fdw_17-1.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb pigsty 2.3 88.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb pigsty 2.3 86.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb pigsty 2.3 88.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb pigsty 2.3 86.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb pigsty 2.3 94.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb pigsty 2.3 92.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb pigsty 2.3 82.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb pigsty 2.3 81.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb pigsty 2.3 81.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-nominatim-fdw postgresql-17-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb pigsty 2.3 80.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-17-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/nominatim_fdw_16-2.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGSTY.el8.x86_64.rpm pigsty 2.3 89.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/nominatim_fdw_16-2.3-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/nominatim_fdw_16-2.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel8.10.x86_64.rpm pgdg 1.3 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/nominatim_fdw_16-1.3-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/nominatim_fdw_16-1.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.2 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/nominatim_fdw_16-1.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.1.0 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/nominatim_fdw_16-1.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel8.10.aarch64.rpm pgdg 2.3 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/nominatim_fdw_16-2.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGSTY.el8.aarch64.rpm pigsty 2.3 87.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/nominatim_fdw_16-2.3-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/nominatim_fdw_16-2.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel8.10.aarch64.rpm pgdg 1.3 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/nominatim_fdw_16-1.3-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/nominatim_fdw_16-1.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.2 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/nominatim_fdw_16-1.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.1.0 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/nominatim_fdw_16-1.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel9.9.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.3-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGSTY.el9.x86_64.rpm pigsty 2.3 91.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/nominatim_fdw_16-2.3-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel9.8.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.3-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.3-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.3-2PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.2 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.2 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.1.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/nominatim_fdw_16-1.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel9.9.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.3-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel9.7.aarch64.rpm pgdg 2.3 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.3-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGSTY.el9.aarch64.rpm pigsty 2.3 89.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/nominatim_fdw_16-2.3-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3 44.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3 44.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel9.8.aarch64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.3-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.3-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.3-2PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.2 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.2 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.1.0 29.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.1.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/nominatim_fdw_16-1.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel10.3.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel10.1.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.3-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGSTY.el10.x86_64.rpm pigsty 2.3 91.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/nominatim_fdw_16-2.3-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.3-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.3-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.3-2PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.2 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel10.0.x86_64.rpm pgdg 1.2 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.1.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.1.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/nominatim_fdw_16-1.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel10.3.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-3PGDG.rhel10.1.aarch64.rpm pgdg 2.3 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.3-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGSTY.el10.aarch64.rpm pigsty 2.3 90.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/nominatim_fdw_16-2.3-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.3-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel10.2.aarch64.rpm pgdg 1.3 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.3-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-2PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.3-2PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.3-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.3-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.2 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.2-1PGDG.rhel10.0.aarch64.rpm pgdg 1.2 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.1.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 nominatim_fdw_16 nominatim_fdw_16-1.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.1.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/nominatim_fdw_16-1.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb pigsty 2.3 88.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb pigsty 2.3 86.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb pigsty 2.3 88.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb pigsty 2.3 86.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb pigsty 2.3 94.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb pigsty 2.3 92.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb pigsty 2.3 82.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb pigsty 2.3 81.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb pigsty 2.3 81.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-nominatim-fdw postgresql-16-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb pigsty 2.3 80.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-16-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/nominatim_fdw_15-2.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGSTY.el8.x86_64.rpm pigsty 2.3 89.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/nominatim_fdw_15-2.3-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.3 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/nominatim_fdw_15-2.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel8.10.x86_64.rpm pgdg 1.3 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/nominatim_fdw_15-1.3-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/nominatim_fdw_15-1.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.2 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/nominatim_fdw_15-1.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.1.0 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/nominatim_fdw_15-1.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel8.10.aarch64.rpm pgdg 2.3 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/nominatim_fdw_15-2.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGSTY.el8.aarch64.rpm pigsty 2.3 87.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/nominatim_fdw_15-2.3-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.3 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/nominatim_fdw_15-2.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel8.10.aarch64.rpm pgdg 1.3 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/nominatim_fdw_15-1.3-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/nominatim_fdw_15-1.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.2 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/nominatim_fdw_15-1.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.1.0 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/nominatim_fdw_15-1.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel9.9.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.3-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGSTY.el9.x86_64.rpm pigsty 2.3 91.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/nominatim_fdw_15-2.3-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel9.8.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.3-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.3-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.3-2PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.2 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.2 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.1.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/nominatim_fdw_15-1.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel9.9.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.3-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel9.7.aarch64.rpm pgdg 2.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.3-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGSTY.el9.aarch64.rpm pigsty 2.3 89.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/nominatim_fdw_15-2.3-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.3 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.3 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2 39.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2 39.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel9.8.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.3-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.3-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.3-2PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.2 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.2 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.1.0 29.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.1.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/nominatim_fdw_15-1.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel10.3.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel10.1.x86_64.rpm pgdg 2.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.3-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGSTY.el10.x86_64.rpm pigsty 2.3 91.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/nominatim_fdw_15-2.3-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.3-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.3-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.3-2PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.2 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel10.0.x86_64.rpm pgdg 1.2 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.1.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.1.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/nominatim_fdw_15-1.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel10.3.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-3PGDG.rhel10.1.aarch64.rpm pgdg 2.3 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.3-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGSTY.el10.aarch64.rpm pigsty 2.3 90.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/nominatim_fdw_15-2.3-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.3-1PGDG.rhel10.1.aarch64.rpm pgdg 2.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel10.2.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.3-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-2PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.3-2PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.3-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.3-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.2 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.2-1PGDG.rhel10.0.aarch64.rpm pgdg 1.2 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 nominatim_fdw_15 nominatim_fdw_15-1.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.1.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/nominatim_fdw_15-1.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb pigsty 2.3 88.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb pigsty 2.3 86.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb pigsty 2.3 88.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb pigsty 2.3 86.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb pigsty 2.3 94.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb pigsty 2.3 92.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb pigsty 2.3 82.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb pigsty 2.3 81.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb pigsty 2.3 81.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-nominatim-fdw postgresql-15-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb pigsty 2.3 80.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/n/nominatim-fdw/postgresql-15-nominatim-fdw_2.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `nominatim_fdw` 扩展的 RPM / DEB 包：

```bash
pig build pkg nominatim_fdw         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `nominatim_fdw` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install nominatim_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y nominatim_fdw -v 19  # PG 19
pig ext install -y nominatim_fdw -v 18  # PG 18
pig ext install -y nominatim_fdw -v 17  # PG 17
pig ext install -y nominatim_fdw -v 16  # PG 16
pig ext install -y nominatim_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y nominatim_fdw_19       # PG 19
dnf install -y nominatim_fdw_18       # PG 18
dnf install -y nominatim_fdw_17       # PG 17
dnf install -y nominatim_fdw_16       # PG 16
dnf install -y nominatim_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-nominatim-fdw   # PG 19
apt install -y postgresql-18-nominatim-fdw   # PG 18
apt install -y postgresql-17-nominatim-fdw   # PG 17
apt install -y postgresql-16-nominatim-fdw   # PG 16
apt install -y postgresql-15-nominatim-fdw   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "nominatim_fdw";
```

## 用法

来源：

- [nominatim_fdw v2.3 README](https://github.com/jimjonesbr/nominatim_fdw/blob/v2.3/README.md)
- [nominatim_fdw v2.1 变更日志](https://github.com/jimjonesbr/nominatim_fdw/blob/v2.3/CHANGELOG.md)
- [nominatim_fdw v2.1 控制文件](https://github.com/jimjonesbr/nominatim_fdw/blob/v2.3/nominatim_fdw.control)
- [官方Nominatim API概览](https://nominatim.org/release-docs/develop/api/Overview/)
- [OpenStreetMap Nominatim使用政策](https://operations.osmfoundation.org/policies/nominatim/)

`nominatim_fdw` 从PostgreSQL调用一个Nominatim地理编码服务。与传统的FDW不同，它暴露了用于搜索、逆向地理编码和OSM对象查找的函数；它不会创建可查询的外部表。

### 配置服务器

```sql
CREATE EXTENSION nominatim_fdw;

CREATE SERVER osm
  FOREIGN DATA WRAPPER nominatim_fdw
  OPTIONS (
    url 'https://nominatim.openstreetmap.org',
    connect_timeout '10',
    max_connect_retry '2',
    max_connect_redirect '1',
    accept_language 'en'
  );
```

公共OpenStreetMap端点有一个官方使用政策。对于持续或批量工作负载，请使用授权提供商或运行自己的Nominatim服务，根据要求标识应用程序，并遵守速率限制。

2.1 支持通过逐用户映射配置 HTTP Basic 认证：

```sql
CREATE USER MAPPING FOR app_user
SERVER osm
OPTIONS (user 'remote_user', password 'secret');
```

应把 endpoint 与 proxy 凭据放在 `USER MAPPING` 中，以便 PostgreSQL 应用其凭据可见性规则，而不是写进 foreign-server options。

### 核心流程

自由文本搜索：

```sql
SELECT osm_id, display_name, lon, lat
FROM nominatim_search(
  server_name => 'osm',
  q => 'Neubrückenstraße 63, Münster, Germany'
);
```

逆向地理编码和对象查找：

```sql
SELECT osm_id, display_name, addressdetails
FROM nominatim_reverse(
  server_name => 'osm',
  lon => 7.6293,
  lat => 51.9648,
  addressdetails => true
);

SELECT osm_id, display_name
FROM nominatim_lookup(
  server_name => 'osm',
  osm_ids => 'W121736959'
);
```

### 重要对象

- `nominatim_search(...)` 实现了自由文本或结构化前向搜索。
- `nominatim_reverse(...)` 将经度和纬度解析为最近的合适OSM地址。
- `nominatim_lookup(...)` 获取节点、方式或关系标识符，如 `N123`、`W456` 或 `R789`。
- `nominatim_fdw_version()` 报告扩展和主库版本。
- `nominatim_fdw_settings` 以行的形式暴露依赖和构建版本。
- 服务器选项包括 `url`、代理配置、超时设置、重试和重定向限制，以及默认的 `accept_language`。

所有端点函数都是 `STRICT`：显式SQL中的 `NULL` 参数返回空结果而不发送请求。在2.0中它们正确声明为 `VOLATILE`，因为响应是远程的且可以更改。

### 2.1 版本变更和注意事项

2.0版本验证逆向坐标、添加了 `email`、`polygon_threshold` 和 `entrances`，暴露依赖设置，并修复了返回详细字段中的JSON转义。它还具有用户可见的变化：逆向输出使用 `display_name`；`addressparts` 变为 `addressdetails`；地址细节默认为真用于逆向和查找；版本输出更短。

安装 2.3 扩展文件后，在已有数据库中升级：

```sql
ALTER EXTENSION nominatim_fdw UPDATE TO '2.3';
```

2.1 增加 Basic-auth 映射，并把 libcurl 初始化改为每个 PostgreSQL backend 一次，不再依赖每次请求的隐式初始化。libcurl 修复不要求新增 SQL 或预加载设置。

每次调用都会在网络语句中执行网络I/O操作。请使用有限的超时设置，限制谁可以创建或修改服务器，并避免在一个大型查询中的每一行都调用公共服务。上游构建需要PostgreSQL 10或更高版本、libxml2 2.6.0或更高版本以及libcurl 7.74或更高版本。

### 2.3 权限与请求限制

SQL/control 版本为 2.3，PGXN 发行版本为 2.3.0。查询函数现在检查外部服务器的 `USAGE` 权限；需要访问的角色必须获得授权：

```sql
GRANT USAGE ON FOREIGN SERVER osm TO app_user;
ALTER SERVER osm OPTIONS (ADD max_response_size '10485760');
```

`max_response_size` 以字节为单位，默认 0 表示不额外限制；可配置上限为 1 GiB。2.3 仅允许 HTTP/HTTPS，请求头禁止 CR/LF；`polygon_threshold` 必须有限且非负，`zoom` 保留 -1 默认值，其余值限制在 0–18。新版还修复响应编码、XML 根元素校验及取消请求时的资源释放。目录版本不表示当前 2.2.0 软件包已经包含这些修复。
