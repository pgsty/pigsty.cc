---
title: "tzf"
linkTitle: "tzf"
description: "快速根据GPS经纬度坐标查找时区"
weight: 1680
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/ringsaturn/pg-tzf">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">ringsaturn/pg-tzf</div>
    <div class="ext-card__desc">https://github.com/ringsaturn/pg-tzf</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg-tzf-0.4.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg-tzf-0.4.0.tar.gz</div>
    <div class="ext-card__desc">pg-tzf-0.4.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_tzf`**](/ext/e/tzf) | `0.4.0` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1680  | [**`tzf`**](/ext/e/tzf) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`postgis_tiger_geocoder`](/ext/e/postgis_tiger_geocoder) [`geoip`](/ext/e/geoip) [`nominatim_fdw`](/ext/e/nominatim_fdw) [`pg_geohash`](/ext/e/pg_geohash) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_tzf` | - |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_tzf_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-tzf` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| el9.aarch64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| el10.x86_64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| el10.aarch64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| d12.x86_64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
@ el9.x86_64 19 pg_tzf_19 pg_tzf_19-0.4.0-1PGSTY.el9.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_tzf_19-0.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_tzf_19 pg_tzf_19-0.4.0-1PGSTY.el9.aarch64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_tzf_19-0.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_tzf_19 pg_tzf_19-0.4.0-1PGSTY.el10.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_tzf_19-0.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_tzf_19 pg_tzf_19-0.4.0-1PGSTY.el10.aarch64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_tzf_19-0.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~bookworm_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~bookworm_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~trixie_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~trixie_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~jammy_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~jammy_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~noble_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~noble_arm64.deb pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~resolute_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-tzf postgresql-19-tzf_0.4.0-1PGSTY~resolute_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-19-tzf_0.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_tzf_18 pg_tzf_18-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 4.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_tzf_18-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_tzf_18 pg_tzf_18-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 3.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_tzf_18-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_tzf_18 pg_tzf_18-0.4.0-1PGSTY.el9.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_tzf_18-0.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_tzf_18 pg_tzf_18-0.4.0-1PGSTY.el9.aarch64.rpm pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_tzf_18-0.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_tzf_18 pg_tzf_18-0.4.0-1PGSTY.el10.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_tzf_18-0.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_tzf_18 pg_tzf_18-0.4.0-1PGSTY.el10.aarch64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_tzf_18-0.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~bookworm_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~bookworm_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~trixie_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~trixie_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~jammy_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~jammy_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~noble_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~noble_arm64.deb pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~resolute_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-tzf postgresql-18-tzf_0.4.0-1PGSTY~resolute_arm64.deb pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-18-tzf_0.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_tzf_17 pg_tzf_17-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 4.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_tzf_17-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_tzf_17 pg_tzf_17-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 3.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_tzf_17-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_tzf_17 pg_tzf_17-0.4.0-1PGSTY.el9.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_tzf_17-0.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_tzf_17 pg_tzf_17-0.4.0-1PGSTY.el9.aarch64.rpm pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_tzf_17-0.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_tzf_17 pg_tzf_17-0.4.0-1PGSTY.el10.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_tzf_17-0.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_tzf_17 pg_tzf_17-0.4.0-1PGSTY.el10.aarch64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_tzf_17-0.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~bookworm_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~bookworm_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~trixie_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~trixie_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~jammy_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~jammy_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~noble_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~noble_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~resolute_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-tzf postgresql-17-tzf_0.4.0-1PGSTY~resolute_arm64.deb pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-17-tzf_0.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_tzf_16 pg_tzf_16-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 4.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_tzf_16-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_tzf_16 pg_tzf_16-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 3.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_tzf_16-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_tzf_16 pg_tzf_16-0.4.0-1PGSTY.el9.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_tzf_16-0.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_tzf_16 pg_tzf_16-0.4.0-1PGSTY.el9.aarch64.rpm pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_tzf_16-0.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_tzf_16 pg_tzf_16-0.4.0-1PGSTY.el10.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_tzf_16-0.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_tzf_16 pg_tzf_16-0.4.0-1PGSTY.el10.aarch64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_tzf_16-0.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~bookworm_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~bookworm_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~trixie_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~trixie_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~jammy_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~jammy_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~noble_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~noble_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~resolute_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-tzf postgresql-16-tzf_0.4.0-1PGSTY~resolute_arm64.deb pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-16-tzf_0.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_tzf_15 pg_tzf_15-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 4.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_tzf_15-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_tzf_15 pg_tzf_15-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 3.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_tzf_15-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_tzf_15 pg_tzf_15-0.4.0-1PGSTY.el9.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_tzf_15-0.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_tzf_15 pg_tzf_15-0.4.0-1PGSTY.el9.aarch64.rpm pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_tzf_15-0.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_tzf_15 pg_tzf_15-0.4.0-1PGSTY.el10.x86_64.rpm pigsty 0.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_tzf_15-0.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_tzf_15 pg_tzf_15-0.4.0-1PGSTY.el10.aarch64.rpm pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_tzf_15-0.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~bookworm_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~bookworm_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~trixie_amd64.deb pigsty 0.4.0 2.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~trixie_arm64.deb pigsty 0.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~jammy_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~jammy_arm64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~noble_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~noble_arm64.deb pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~resolute_amd64.deb pigsty 0.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-tzf postgresql-15-tzf_0.4.0-1PGSTY~resolute_arm64.deb pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/tzf/postgresql-15-tzf_0.4.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_tzf` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_tzf         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_tzf` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_tzf
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_tzf -v 19  # PG 19
pig ext install -y pg_tzf -v 18  # PG 18
pig ext install -y pg_tzf -v 17  # PG 17
pig ext install -y pg_tzf -v 16  # PG 16
pig ext install -y pg_tzf -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_tzf_19       # PG 19
dnf install -y pg_tzf_18       # PG 18
dnf install -y pg_tzf_17       # PG 17
dnf install -y pg_tzf_16       # PG 16
dnf install -y pg_tzf_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-tzf   # PG 19
apt install -y postgresql-18-tzf   # PG 18
apt install -y postgresql-17-tzf   # PG 17
apt install -y postgresql-16-tzf   # PG 16
apt install -y postgresql-15-tzf   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "tzf";
```

## 用法

来源：

- [README](https://github.com/ringsaturn/pg-tzf/blob/v0.4.0/README.md)
- [Control](https://github.com/ringsaturn/pg-tzf/blob/v0.4.0/tzf.control)
- [Cargo](https://github.com/ringsaturn/pg-tzf/blob/v0.4.0/Cargo.toml)
- [Rust API](https://github.com/ringsaturn/pg-tzf/blob/v0.4.0/src/lib.rs)
- [Release](https://github.com/ringsaturn/pg-tzf/releases/tag/v0.4.0)

`tzf` 0.4.0 根据经纬度查询时区名称。源码包名为 `pg_tzf`，SQL 扩展名为 `tzf`。当前版本支持 PostgreSQL 15–19，PostgreSQL 14 由较早发行版支持。安装需要超级用户，无需预加载或重启。

### 创建扩展

```sql
CREATE EXTENSION tzf;
```

上游项目按 PostgreSQL major version 提供一个构建产物。

### 函数

坐标查询：

```sql
SELECT tzf_tzname(116.3883, 39.9289) AS timezone;
```

批量坐标查询：

```sql
SELECT unnest(
  tzf_tzname_batch(
    ARRAY[-74.0060, -118.2437, 139.6917],
    ARRAY[40.7128, 34.0522, 35.6895]
  )
) AS timezones;
```

Point 查询：

```sql
SELECT tzf_tzname_point(point(-74.0060, 40.7128)) AS timezone;
```

批量 point 查询：

```sql
SELECT unnest(
  tzf_tzname_batch_points(
    ARRAY[
      point(-74.0060, 40.7128),
      point(-118.2437, 34.0522),
      point(139.6917, 35.6895)
    ]
  )
) AS timezones;
```


### 兼容性

坐标顺序为经度在前、纬度在后；批量数组须逐项对应。0.4.0 使用 pgrx 0.20.1 新增 PostgreSQL 19 支持，上述四个查询 API 保持可用。选择与服务器主版本匹配的制品。
