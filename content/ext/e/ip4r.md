---
title: "ip4r"
linkTitle: "ip4r"
description: "PostgreSQL 的 IPv4/v6 和 IPv4/v6 范围索引类型"
weight: 3790
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/RhodiumToad/ip4r">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">RhodiumToad/ip4r</div>
    <div class="ext-card__desc">https://github.com/RhodiumToad/ip4r</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`ip4r`**](/ext/e/ip4r) | `2.4.3` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3790  | [**`ip4r`**](/ext/e/ip4r) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`prefix`](/ext/e/prefix) [`geoip`](/ext/e/geoip) [`postgis`](/ext/e/postgis) [`uri`](/ext/e/uri) [`nominatim_fdw`](/ext/e/nominatim_fdw) [`pg_sphere`](/ext/e/pg_sphere) [`earthdistance`](/ext/e/earthdistance) [`q3c`](/ext/e/q3c) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`geoip`](/ext/e/geoip) |
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.3` | {{< pgvers "19,18,17,16,15" >}} | `ip4r` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.3` | {{< pgvers "19,18,17,16,15" >}} | `ip4r_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-ip4r` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.4.3 4 | AVAIL PGDG 2.4.3 4 | AVAIL PGDG 2.4.3 4 | AVAIL PGDG 2.4.3 5 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.4.3 4 | AVAIL PGDG 2.4.3 4 | AVAIL PGDG 2.4.3 4 | AVAIL PGDG 2.4.3 5 |
| el9.x86_64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 12 |
| el9.aarch64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 12 |
| el10.x86_64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 11 | AVAIL PGDG 2.4.3 11 |
| el10.aarch64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 10 | AVAIL PGDG 2.4.3 10 | AVAIL PGDG 2.4.3 10 | AVAIL PGDG 2.4.3 10 |
| d12.x86_64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| d12.aarch64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| d13.x86_64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| d13.aarch64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| u22.x86_64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| u22.aarch64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| u24.x86_64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| u24.aarch64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| u26.x86_64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
| u26.aarch64 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 | AVAIL PGDG 2.4.3 3 |
@ el9.x86_64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel9.9.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/ip4r_19-2.4.3-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 77.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/ip4r_19-2.4.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/ip4r_19-2.4.3-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel9.9.aarch64.rpm pgdg 2.4.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/ip4r_19-2.4.3-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/ip4r_19-2.4.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/ip4r_19-2.4.3-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel10.3.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/ip4r_19-2.4.3-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/ip4r_19-2.4.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/ip4r_19-2.4.3-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel10.3.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/ip4r_19-2.4.3-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/ip4r_19-2.4.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 ip4r_19 ip4r_19-2.4.3-5PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/ip4r_19-2.4.3-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg12+1_amd64.deb pgdg 2.4.3 181.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg12+3_amd64.deb pgdg 2.4.3 181.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg12+2_amd64.deb pgdg 2.4.3 181.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg12+1_arm64.deb pgdg 2.4.3 174.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg12+3_arm64.deb pgdg 2.4.3 174.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg12+2_arm64.deb pgdg 2.4.3 174.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg13+1_amd64.deb pgdg 2.4.3 181.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg13+3_amd64.deb pgdg 2.4.3 181.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg13+2_amd64.deb pgdg 2.4.3 181.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg13+1_arm64.deb pgdg 2.4.3 175.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg13+3_arm64.deb pgdg 2.4.3 175.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg13+2_arm64.deb pgdg 2.4.3 175.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb pgdg 2.4.3 182.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb pgdg 2.4.3 182.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb pgdg 2.4.3 182.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb pgdg 2.4.3 176.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb pgdg 2.4.3 176.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb pgdg 2.4.3 176.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb pgdg 2.4.3 177.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb pgdg 2.4.3 177.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb pgdg 2.4.3 177.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb pgdg 2.4.3 172.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb pgdg 2.4.3 172.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb pgdg 2.4.3 172.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb pgdg 2.4.3 175.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb pgdg 2.4.3 175.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb pgdg 2.4.3 175.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb pgdg 2.4.3 170.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb pgdg 2.4.3 170.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-ip4r postgresql-19-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb pgdg 2.4.3 170.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-19-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 79.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/ip4r_18-2.4.3-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/ip4r_18-2.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.2 78.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/ip4r_18-2.4.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 ip4r_18 ip4r_18-2.4.2-3PGDG.rhel8.x86_64.rpm pgdg 2.4.2 78.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/ip4r_18-2.4.2-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/ip4r_18-2.4.3-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/ip4r_18-2.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.2 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/ip4r_18-2.4.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 ip4r_18 ip4r_18-2.4.2-3PGDG.rhel8.aarch64.rpm pgdg 2.4.2 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/ip4r_18-2.4.2-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel9.9.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.3-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.3-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel9.6.x86_64.rpm pgdg 2.4.3 77.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.2 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel9.6.x86_64.rpm pgdg 2.4.2 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.2-6PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 76.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 ip4r_18 ip4r_18-2.4.2-3PGDG.rhel9.x86_64.rpm pgdg 2.4.2 76.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/ip4r_18-2.4.2-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel9.9.aarch64.rpm pgdg 2.4.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.3-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.3-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel9.6.aarch64.rpm pgdg 2.4.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.2 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel9.6.aarch64.rpm pgdg 2.4.2 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.2-6PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 ip4r_18 ip4r_18-2.4.2-3PGDG.rhel9.aarch64.rpm pgdg 2.4.2 72.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/ip4r_18-2.4.2-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel10.3.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.3-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.3-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 79.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 79.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel10.0.x86_64.rpm pgdg 2.4.3 79.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel10.0.x86_64.rpm pgdg 2.4.2 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.2-6PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 ip4r_18 ip4r_18-2.4.2-3PGDG.rhel10.x86_64.rpm pgdg 2.4.2 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/ip4r_18-2.4.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel10.3.aarch64.rpm pgdg 2.4.3 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.3-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.3-5PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.3-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.3-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 75.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.3-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.2 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.2-6PGDG.rhel10.0.aarch64.rpm pgdg 2.4.2 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.2-6PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 ip4r_18 ip4r_18-2.4.2-3PGDG.rhel10.aarch64.rpm pgdg 2.4.2 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/ip4r_18-2.4.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg12+1_amd64.deb pgdg 2.4.3 181.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg12+3_amd64.deb pgdg 2.4.3 181.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg12+2_amd64.deb pgdg 2.4.3 180.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg12+1_arm64.deb pgdg 2.4.3 174.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg12+3_arm64.deb pgdg 2.4.3 174.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg12+2_arm64.deb pgdg 2.4.3 174.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg13+1_amd64.deb pgdg 2.4.3 181.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg13+3_amd64.deb pgdg 2.4.3 181.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg13+2_amd64.deb pgdg 2.4.3 181.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg13+1_arm64.deb pgdg 2.4.3 175.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg13+3_arm64.deb pgdg 2.4.3 175.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg13+2_arm64.deb pgdg 2.4.3 175.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb pgdg 2.4.3 182.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb pgdg 2.4.3 182.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb pgdg 2.4.3 182.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb pgdg 2.4.3 176.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb pgdg 2.4.3 176.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb pgdg 2.4.3 176.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb pgdg 2.4.3 177.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb pgdg 2.4.3 177.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb pgdg 2.4.3 177.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb pgdg 2.4.3 172.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb pgdg 2.4.3 172.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb pgdg 2.4.3 172.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb pgdg 2.4.3 175.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb pgdg 2.4.3 175.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb pgdg 2.4.3 175.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb pgdg 2.4.3 170.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb pgdg 2.4.3 170.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-ip4r postgresql-18-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb pgdg 2.4.3 170.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-18-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 79.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/ip4r_17-2.4.3-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/ip4r_17-2.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.2 78.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/ip4r_17-2.4.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 ip4r_17 ip4r_17-2.4.2-2PGDG.rhel8.x86_64.rpm pgdg 2.4.2 77.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/ip4r_17-2.4.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/ip4r_17-2.4.3-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/ip4r_17-2.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.2 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/ip4r_17-2.4.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 ip4r_17 ip4r_17-2.4.2-2PGDG.rhel8.aarch64.rpm pgdg 2.4.2 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/ip4r_17-2.4.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel9.9.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.3-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 78.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 78.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.3-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel9.6.x86_64.rpm pgdg 2.4.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 77.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.2 77.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel9.6.x86_64.rpm pgdg 2.4.2 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.2-6PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 ip4r_17 ip4r_17-2.4.2-2PGDG.rhel9.x86_64.rpm pgdg 2.4.2 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/ip4r_17-2.4.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel9.9.aarch64.rpm pgdg 2.4.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.3-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.3-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel9.6.aarch64.rpm pgdg 2.4.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.2 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel9.6.aarch64.rpm pgdg 2.4.2 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.2-6PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 ip4r_17 ip4r_17-2.4.2-2PGDG.rhel9.aarch64.rpm pgdg 2.4.2 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/ip4r_17-2.4.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel10.3.x86_64.rpm pgdg 2.4.3 79.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.3-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.3-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel10.0.x86_64.rpm pgdg 2.4.3 79.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel10.0.x86_64.rpm pgdg 2.4.2 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.2-6PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 ip4r_17 ip4r_17-2.4.2-3PGDG.rhel10.x86_64.rpm pgdg 2.4.2 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/ip4r_17-2.4.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel10.3.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.3-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.3-5PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.3-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.3-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 75.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.3-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 74.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.2 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.2-6PGDG.rhel10.0.aarch64.rpm pgdg 2.4.2 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.2-6PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 ip4r_17 ip4r_17-2.4.2-3PGDG.rhel10.aarch64.rpm pgdg 2.4.2 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/ip4r_17-2.4.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg12+1_amd64.deb pgdg 2.4.3 181.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg12+3_amd64.deb pgdg 2.4.3 181.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg12+2_amd64.deb pgdg 2.4.3 181.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg12+1_arm64.deb pgdg 2.4.3 174.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg12+3_arm64.deb pgdg 2.4.3 174.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg12+2_arm64.deb pgdg 2.4.3 174.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg13+1_amd64.deb pgdg 2.4.3 181.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg13+3_amd64.deb pgdg 2.4.3 181.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg13+2_amd64.deb pgdg 2.4.3 181.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg13+1_arm64.deb pgdg 2.4.3 175.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg13+3_arm64.deb pgdg 2.4.3 175.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg13+2_arm64.deb pgdg 2.4.3 175.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb pgdg 2.4.3 195.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb pgdg 2.4.3 195.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb pgdg 2.4.3 195.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb pgdg 2.4.3 190.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb pgdg 2.4.3 190.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb pgdg 2.4.3 190.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb pgdg 2.4.3 177.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb pgdg 2.4.3 177.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb pgdg 2.4.3 177.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb pgdg 2.4.3 172.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb pgdg 2.4.3 172.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb pgdg 2.4.3 172.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb pgdg 2.4.3 174.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb pgdg 2.4.3 174.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb pgdg 2.4.3 174.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb pgdg 2.4.3 170.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb pgdg 2.4.3 170.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-ip4r postgresql-17-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb pgdg 2.4.3 170.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-17-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 79.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/ip4r_16-2.4.3-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/ip4r_16-2.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.2 78.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/ip4r_16-2.4.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 ip4r_16 ip4r_16-2.4.2-1PGDG.rhel8.x86_64.rpm pgdg 2.4.2 77.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/ip4r_16-2.4.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/ip4r_16-2.4.3-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/ip4r_16-2.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.2 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/ip4r_16-2.4.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 ip4r_16 ip4r_16-2.4.2-1PGDG.rhel8.aarch64.rpm pgdg 2.4.2 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/ip4r_16-2.4.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel9.9.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.3-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.3-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 77.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel9.6.x86_64.rpm pgdg 2.4.3 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.2 77.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel9.6.x86_64.rpm pgdg 2.4.2 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.2-6PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 76.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 ip4r_16 ip4r_16-2.4.2-1PGDG.rhel9.x86_64.rpm pgdg 2.4.2 76.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/ip4r_16-2.4.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel9.9.aarch64.rpm pgdg 2.4.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.3-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.3-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel9.6.aarch64.rpm pgdg 2.4.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.2 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel9.6.aarch64.rpm pgdg 2.4.2 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.2-6PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 ip4r_16 ip4r_16-2.4.2-1PGDG.rhel9.aarch64.rpm pgdg 2.4.2 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/ip4r_16-2.4.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel10.3.x86_64.rpm pgdg 2.4.3 79.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.3-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 79.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 79.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.3-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel10.0.x86_64.rpm pgdg 2.4.3 79.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel10.0.x86_64.rpm pgdg 2.4.2 79.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.2-6PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 ip4r_16 ip4r_16-2.4.2-3PGDG.rhel10.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/ip4r_16-2.4.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel10.3.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.3-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.3-5PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.3-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.3-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 75.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.3-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 74.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.2 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.2-6PGDG.rhel10.0.aarch64.rpm pgdg 2.4.2 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.2-6PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 ip4r_16 ip4r_16-2.4.2-3PGDG.rhel10.aarch64.rpm pgdg 2.4.2 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/ip4r_16-2.4.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg12+1_amd64.deb pgdg 2.4.3 181.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg12+3_amd64.deb pgdg 2.4.3 180.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg12+2_amd64.deb pgdg 2.4.3 180.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg12+1_arm64.deb pgdg 2.4.3 174.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg12+3_arm64.deb pgdg 2.4.3 174.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg12+2_arm64.deb pgdg 2.4.3 174.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg13+1_amd64.deb pgdg 2.4.3 181.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg13+3_amd64.deb pgdg 2.4.3 181.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg13+2_amd64.deb pgdg 2.4.3 181.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg13+1_arm64.deb pgdg 2.4.3 175.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg13+3_arm64.deb pgdg 2.4.3 175.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg13+2_arm64.deb pgdg 2.4.3 175.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb pgdg 2.4.3 195.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb pgdg 2.4.3 195.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb pgdg 2.4.3 195.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb pgdg 2.4.3 189.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb pgdg 2.4.3 189.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb pgdg 2.4.3 189.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb pgdg 2.4.3 177.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb pgdg 2.4.3 177.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb pgdg 2.4.3 177.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb pgdg 2.4.3 172.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb pgdg 2.4.3 172.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb pgdg 2.4.3 172.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb pgdg 2.4.3 175.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb pgdg 2.4.3 174.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb pgdg 2.4.3 174.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb pgdg 2.4.3 170.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb pgdg 2.4.3 170.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-ip4r postgresql-16-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb pgdg 2.4.3 170.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-16-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/ip4r_15-2.4.3-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.3 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/ip4r_15-2.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.2 77.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/ip4r_15-2.4.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 ip4r_15 ip4r_15-2.4.2-1PGDG.rhel8.x86_64.rpm pgdg 2.4.2 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/ip4r_15-2.4.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 ip4r_15 ip4r_15-2.4.1-2.rhel8.x86_64.rpm pgdg 2.4.1 208.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/ip4r_15-2.4.1-2.rhel8.x86_64.rpm
@ el8.aarch64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 73.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/ip4r_15-2.4.3-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.3 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/ip4r_15-2.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.2 72.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/ip4r_15-2.4.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 ip4r_15 ip4r_15-2.4.2-1PGDG.rhel8.aarch64.rpm pgdg 2.4.2 72.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/ip4r_15-2.4.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 ip4r_15 ip4r_15-2.4.1-2.rhel8.aarch64.rpm pgdg 2.4.1 203.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/ip4r_15-2.4.1-2.rhel8.aarch64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel9.9.x86_64.rpm pgdg 2.4.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.3-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.3-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.3 76.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.3 76.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel9.6.x86_64.rpm pgdg 2.4.3 76.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.3-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 76.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.2 76.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel9.6.x86_64.rpm pgdg 2.4.2 76.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.2-6PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.4.2 75.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.2-1PGDG.rhel9.x86_64.rpm pgdg 2.4.2 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 ip4r_15 ip4r_15-2.4.1-2.rhel9.x86_64.rpm pgdg 2.4.1 209.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/ip4r_15-2.4.1-2.rhel9.x86_64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel9.9.aarch64.rpm pgdg 2.4.3 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.3-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.3-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel9.6.aarch64.rpm pgdg 2.4.3 72.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.3-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 71.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.2 71.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel9.6.aarch64.rpm pgdg 2.4.2 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.2-6PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.4.2 71.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.2-1PGDG.rhel9.aarch64.rpm pgdg 2.4.2 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 ip4r_15 ip4r_15-2.4.1-2.rhel9.aarch64.rpm pgdg 2.4.1 204.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/ip4r_15-2.4.1-2.rhel9.aarch64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel10.3.x86_64.rpm pgdg 2.4.3 79.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.3-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 79.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 79.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.3-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.3 78.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel10.0.x86_64.rpm pgdg 2.4.3 79.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.3-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.2 78.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel10.0.x86_64.rpm pgdg 2.4.2 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.2-6PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.4.2 78.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 ip4r_15 ip4r_15-2.4.2-3PGDG.rhel10.x86_64.rpm pgdg 2.4.2 78.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/ip4r_15-2.4.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel10.3.aarch64.rpm pgdg 2.4.3 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.3-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.3-5PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.3-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.3-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.3 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.3-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 73.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.2 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.2-6PGDG.rhel10.0.aarch64.rpm pgdg 2.4.2 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.2-6PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.4.2 73.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 ip4r_15 ip4r_15-2.4.2-3PGDG.rhel10.aarch64.rpm pgdg 2.4.2 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/ip4r_15-2.4.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg12+1_amd64.deb pgdg 2.4.3 179.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg12+3_amd64.deb pgdg 2.4.3 179.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg12+2_amd64.deb pgdg 2.4.3 179.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg12+1_arm64.deb pgdg 2.4.3 173.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg12+3_arm64.deb pgdg 2.4.3 173.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg12+2_arm64.deb pgdg 2.4.3 173.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg13+1_amd64.deb pgdg 2.4.3 180.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg13+3_amd64.deb pgdg 2.4.3 180.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg13+2_amd64.deb pgdg 2.4.3 180.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg13+1_arm64.deb pgdg 2.4.3 174.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg13+3_arm64.deb pgdg 2.4.3 174.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg13+2_arm64.deb pgdg 2.4.3 174.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb pgdg 2.4.3 193.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb pgdg 2.4.3 193.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb pgdg 2.4.3 193.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb pgdg 2.4.3 188.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb pgdg 2.4.3 188.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb pgdg 2.4.3 188.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb pgdg 2.4.3 175.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb pgdg 2.4.3 175.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb pgdg 2.4.3 175.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb pgdg 2.4.3 170.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb pgdg 2.4.3 170.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb pgdg 2.4.3 170.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb pgdg 2.4.3 172.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb pgdg 2.4.3 173.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb pgdg 2.4.3 173.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb pgdg 2.4.3 169.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb pgdg 2.4.3 168.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-ip4r postgresql-15-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb pgdg 2.4.3 168.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/i/ip4r/postgresql-15-ip4r_2.4.3-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `ip4r` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install ip4r
```

```bash {tab="pig" value="pig"}
pig ext install -y ip4r -v 19  # PG 19
pig ext install -y ip4r -v 18  # PG 18
pig ext install -y ip4r -v 17  # PG 17
pig ext install -y ip4r -v 16  # PG 16
pig ext install -y ip4r -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y ip4r_19       # PG 19
dnf install -y ip4r_18       # PG 18
dnf install -y ip4r_17       # PG 17
dnf install -y ip4r_16       # PG 16
dnf install -y ip4r_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-ip4r   # PG 19
apt install -y postgresql-18-ip4r   # PG 18
apt install -y postgresql-17-ip4r   # PG 17
apt install -y postgresql-16-ip4r   # PG 16
apt install -y postgresql-15-ip4r   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "ip4r";
```




## 用法

> [ip4r: 支持 GiST 索引的 IPv4/IPv6 地址与范围类型](https://github.com/RhodiumToad/ip4r)

`ip4r` 扩展提供了专用的 IPv4/IPv6 地址和范围数据类型，具有优秀的包含查询索引支持。

```sql
CREATE EXTENSION ip4r;
```

### 数据类型

| 类型 | 描述 |
|------|------|
| `ip4` | 单个 IPv4 地址（32 位） |
| `ip6` | 单个 IPv6 地址（双 64 位） |
| `ip4r` | IPv4 地址范围 |
| `ip6r` | IPv6 地址范围 |
| `ipaddress` | 混合 IPv4/IPv6 地址 |
| `iprange` | 混合 IPv4/IPv6 范围 |

### 地址输入

```sql
SELECT '192.168.1.1'::ip4;
SELECT '2001:db8::1'::ip6;
SELECT '10.0.0.0/24'::ip4r;                   -- CIDR 表示法
SELECT '192.168.1.100-192.168.1.200'::ip4r;   -- 显式范围
```

### 地址运算符

- **比较**：`=`、`<>`、`<`、`>`、`<=`、`>=`
- **算术**：`+`、`-`（与整数运算）
- **位运算**：`&`（AND）、`|`（OR）、`#`（XOR）、`~`（NOT）

### 地址函数

```sql
SELECT family('192.168.1.1'::ipaddress);       -- 4
SELECT ip4_netmask(24);                         -- 255.255.255.0
```

### 范围运算符

| 运算符 | 描述 |
|--------|------|
| `>>=` | 包含或等于 |
| `>>` | 严格包含 |
| `<<=` | 被包含或等于 |
| `<<` | 严格被包含 |
| `&&` | 重叠 |

### 范围函数

```sql
SELECT lower('10.0.0.0/24'::ip4r);           -- 10.0.0.0
SELECT upper('10.0.0.0/24'::ip4r);           -- 10.0.0.255
SELECT is_cidr('10.0.0.0/24'::ip4r);         -- true
SELECT cidr_split('10.0.0.0-10.0.0.5'::ip4r); -- 分解为 CIDR
SELECT @ '10.0.0.0/24'::ip4r;                 -- 近似大小
```

### 索引

```sql
-- 用于包含查询的 GiST 索引
CREATE INDEX idx ON ipranges USING gist (range);

-- 查找包含特定 IP 的范围
SELECT * FROM ipranges WHERE range >>= '10.0.1.15'::ip4;

-- 查找最精确匹配
SELECT * FROM ipranges
WHERE range >>= '10.0.1.15'::ip4
ORDER BY @ range LIMIT 1;
```
