---
title: "pglogical_origin"
linkTitle: "pglogical_origin"
description: "用于从 Postgres 9.4 升级时的兼容性虚拟扩展"
weight: 9501
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/2ndQuadrant/pglogical">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">2ndQuadrant/pglogical</div>
    <div class="ext-card__desc">https://github.com/2ndQuadrant/pglogical</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pglogical`**](/ext/e/pglogical) | `1.0.0` | <a class="ext-badge ext-badge--cate etl" href="/ext/cate/etl">ETL</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9500  | [**`pglogical`**](/ext/e/pglogical) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pglogical` |
| 9501  | [**`pglogical_origin`**](/ext/e/pglogical_origin) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pglogical_origin` |
{.ext-table .wide .expand}

| **相关扩展** | [`spock`](/ext/e/spock) [`pgactive`](/ext/e/pgactive) [`pgoutput`](/ext/e/pgoutput) [`mimeo`](/ext/e/mimeo) [`wal2json`](/ext/e/wal2json) [`test_decoding`](/ext/e/test_decoding) [`postgres_fdw`](/ext/e/postgres_fdw) [`pgl_ddl_deploy`](/ext/e/pgl_ddl_deploy) [`logical_ddl`](/ext/e/logical_ddl) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG companion in pglogical 2.4.8; SQL/control 1.0.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.0` | {{< pgvers "19,18,17,16,15" >}} | `pglogical` | - |
| [**RPM**](/ext/rpm#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.8` | {{< pgvers "19,18,17,16,15" >}} | `pglogical_$v` | - |
| [**DEB**](/ext/deb#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.8` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pglogical` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 4 |
| el9.x86_64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 8 |
| el9.aarch64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 8 |
| el10.x86_64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 |
| el10.aarch64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 | AVAIL PGDG 2.4.8 7 |
| d12.x86_64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| d12.aarch64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| d13.x86_64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| d13.aarch64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| u22.x86_64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| u22.aarch64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| u24.x86_64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| u24.aarch64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| u26.x86_64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
| u26.aarch64 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 | AVAIL PGDG 2.4.8 3 |
@ el9.x86_64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel9.9.x86_64.rpm pgdg 2.4.8 152.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pglogical_19-2.4.8-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 152.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pglogical_19-2.4.8-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 152.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pglogical_19-2.4.8-6PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel9.9.aarch64.rpm pgdg 2.4.8 148.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pglogical_19-2.4.8-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 147.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pglogical_19-2.4.8-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 148.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pglogical_19-2.4.8-6PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel10.3.x86_64.rpm pgdg 2.4.8 153.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pglogical_19-2.4.8-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 153.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pglogical_19-2.4.8-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 153.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pglogical_19-2.4.8-6PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel10.3.aarch64.rpm pgdg 2.4.8 150.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pglogical_19-2.4.8-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 150.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pglogical_19-2.4.8-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pglogical_19 pglogical_19-2.4.8-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 150.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pglogical_19-2.4.8-6PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg12+1_amd64.deb pgdg 2.4.8 368.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg12+2_amd64.deb pgdg 2.4.8 368.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg12+1_amd64.deb pgdg 2.4.8 368.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg12+1_arm64.deb pgdg 2.4.8 358.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg12+2_arm64.deb pgdg 2.4.8 358.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg12+1_arm64.deb pgdg 2.4.8 357.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg13+1_amd64.deb pgdg 2.4.8 370.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg13+2_amd64.deb pgdg 2.4.8 369.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg13+1_amd64.deb pgdg 2.4.8 369.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg13+1_arm64.deb pgdg 2.4.8 360.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg13+2_arm64.deb pgdg 2.4.8 360.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg13+1_arm64.deb pgdg 2.4.8 359.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb pgdg 2.4.8 380.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb pgdg 2.4.8 380.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb pgdg 2.4.8 379.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb pgdg 2.4.8 368.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb pgdg 2.4.8 367.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb pgdg 2.4.8 367.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb pgdg 2.4.8 367.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb pgdg 2.4.8 367.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb pgdg 2.4.8 367.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb pgdg 2.4.8 357.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb pgdg 2.4.8 357.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb pgdg 2.4.8 357.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb pgdg 2.4.8 365.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb pgdg 2.4.8 365.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb pgdg 2.4.8 364.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb pgdg 2.4.8 353.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb pgdg 2.4.8 353.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pglogical postgresql-19-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb pgdg 2.4.8 352.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-19-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 160.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pglogical_18-2.4.8-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 159.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pglogical_18-2.4.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pglogical_18 pglogical_18-2.4.6-1PGDG.rhel8.x86_64.rpm pgdg 2.4.6 154.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pglogical_18-2.4.6-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 153.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pglogical_18-2.4.8-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 152.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pglogical_18-2.4.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pglogical_18 pglogical_18-2.4.6-1PGDG.rhel8.aarch64.rpm pgdg 2.4.6 148.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pglogical_18-2.4.6-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel9.9.x86_64.rpm pgdg 2.4.8 151.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pglogical_18-2.4.8-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 151.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pglogical_18-2.4.8-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 151.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pglogical_18-2.4.8-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 150.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pglogical_18-2.4.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 150.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pglogical_18-2.4.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pglogical_18 pglogical_18-2.4.6-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.6 146.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pglogical_18-2.4.6-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pglogical_18 pglogical_18-2.4.6-1PGDG.rhel9.x86_64.rpm pgdg 2.4.6 146.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pglogical_18-2.4.6-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel9.9.aarch64.rpm pgdg 2.4.8 147.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pglogical_18-2.4.8-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 147.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pglogical_18-2.4.8-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 147.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pglogical_18-2.4.8-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 146.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pglogical_18-2.4.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 147.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pglogical_18-2.4.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pglogical_18 pglogical_18-2.4.6-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.6 142.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pglogical_18-2.4.6-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pglogical_18 pglogical_18-2.4.6-1PGDG.rhel9.aarch64.rpm pgdg 2.4.6 143.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pglogical_18-2.4.6-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel10.3.x86_64.rpm pgdg 2.4.8 152.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pglogical_18-2.4.8-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 152.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pglogical_18-2.4.8-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 152.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pglogical_18-2.4.8-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 151.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pglogical_18-2.4.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 151.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pglogical_18-2.4.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pglogical_18 pglogical_18-2.4.6-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.6 148.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pglogical_18-2.4.6-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pglogical_18 pglogical_18-2.4.6-1PGDG.rhel10.x86_64.rpm pgdg 2.4.6 148.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pglogical_18-2.4.6-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel10.3.aarch64.rpm pgdg 2.4.8 149.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pglogical_18-2.4.8-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 149.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pglogical_18-2.4.8-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pglogical_18 pglogical_18-2.4.8-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 149.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pglogical_18-2.4.8-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 148.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pglogical_18-2.4.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pglogical_18 pglogical_18-2.4.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 148.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pglogical_18-2.4.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pglogical_18 pglogical_18-2.4.6-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.6 145.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pglogical_18-2.4.6-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pglogical_18 pglogical_18-2.4.6-1PGDG.rhel10.aarch64.rpm pgdg 2.4.6 145.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pglogical_18-2.4.6-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg12+1_amd64.deb pgdg 2.4.8 365.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg12+2_amd64.deb pgdg 2.4.8 365.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg12+1_amd64.deb pgdg 2.4.8 365.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg12+1_arm64.deb pgdg 2.4.8 356.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg12+2_arm64.deb pgdg 2.4.8 355.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg12+1_arm64.deb pgdg 2.4.8 355.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg13+1_amd64.deb pgdg 2.4.8 367.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg13+2_amd64.deb pgdg 2.4.8 366.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg13+1_amd64.deb pgdg 2.4.8 366.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg13+1_arm64.deb pgdg 2.4.8 358.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg13+2_arm64.deb pgdg 2.4.8 357.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg13+1_arm64.deb pgdg 2.4.8 357.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb pgdg 2.4.8 377.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb pgdg 2.4.8 376.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb pgdg 2.4.8 376.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb pgdg 2.4.8 365.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb pgdg 2.4.8 365.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb pgdg 2.4.8 364.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb pgdg 2.4.8 364.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb pgdg 2.4.8 364.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb pgdg 2.4.8 364.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb pgdg 2.4.8 355.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb pgdg 2.4.8 354.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb pgdg 2.4.8 355.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb pgdg 2.4.8 362.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb pgdg 2.4.8 362.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb pgdg 2.4.8 361.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb pgdg 2.4.8 350.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb pgdg 2.4.8 350.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pglogical postgresql-18-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb pgdg 2.4.8 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-18-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 160.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pglogical_17-2.4.8-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 159.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pglogical_17-2.4.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pglogical_17 pglogical_17-2.4.5-1PGDG.rhel8.x86_64.rpm pgdg 2.4.5 153.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pglogical_17-2.4.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 153.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pglogical_17-2.4.8-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 152.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pglogical_17-2.4.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pglogical_17 pglogical_17-2.4.5-1PGDG.rhel8.aarch64.rpm pgdg 2.4.5 147.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pglogical_17-2.4.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel9.9.x86_64.rpm pgdg 2.4.8 151.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pglogical_17-2.4.8-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 151.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pglogical_17-2.4.8-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 151.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pglogical_17-2.4.8-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 150.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pglogical_17-2.4.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 150.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pglogical_17-2.4.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pglogical_17 pglogical_17-2.4.6-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.6 146.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pglogical_17-2.4.6-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pglogical_17 pglogical_17-2.4.5-1PGDG.rhel9.x86_64.rpm pgdg 2.4.5 146.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pglogical_17-2.4.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel9.9.aarch64.rpm pgdg 2.4.8 147.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pglogical_17-2.4.8-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 147.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pglogical_17-2.4.8-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 147.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pglogical_17-2.4.8-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 147.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pglogical_17-2.4.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 146.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pglogical_17-2.4.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pglogical_17 pglogical_17-2.4.6-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.6 143.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pglogical_17-2.4.6-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pglogical_17 pglogical_17-2.4.5-1PGDG.rhel9.aarch64.rpm pgdg 2.4.5 143.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pglogical_17-2.4.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel10.3.x86_64.rpm pgdg 2.4.8 152.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pglogical_17-2.4.8-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 152.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pglogical_17-2.4.8-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 152.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pglogical_17-2.4.8-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 151.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pglogical_17-2.4.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 151.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pglogical_17-2.4.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pglogical_17 pglogical_17-2.4.6-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.6 148.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pglogical_17-2.4.6-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pglogical_17 pglogical_17-2.4.5-3PGDG.rhel10.x86_64.rpm pgdg 2.4.5 148.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pglogical_17-2.4.5-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel10.3.aarch64.rpm pgdg 2.4.8 149.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pglogical_17-2.4.8-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 149.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pglogical_17-2.4.8-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pglogical_17 pglogical_17-2.4.8-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 149.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pglogical_17-2.4.8-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 148.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pglogical_17-2.4.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pglogical_17 pglogical_17-2.4.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 148.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pglogical_17-2.4.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pglogical_17 pglogical_17-2.4.6-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.6 144.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pglogical_17-2.4.6-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pglogical_17 pglogical_17-2.4.5-3PGDG.rhel10.aarch64.rpm pgdg 2.4.5 144.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pglogical_17-2.4.5-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg12+1_amd64.deb pgdg 2.4.8 365.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg12+2_amd64.deb pgdg 2.4.8 365.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg12+1_amd64.deb pgdg 2.4.8 364.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg12+1_arm64.deb pgdg 2.4.8 355.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg12+2_arm64.deb pgdg 2.4.8 355.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg12+1_arm64.deb pgdg 2.4.8 354.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg13+1_amd64.deb pgdg 2.4.8 366.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg13+2_amd64.deb pgdg 2.4.8 366.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg13+1_amd64.deb pgdg 2.4.8 365.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg13+1_arm64.deb pgdg 2.4.8 357.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg13+2_arm64.deb pgdg 2.4.8 357.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg13+1_arm64.deb pgdg 2.4.8 357.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb pgdg 2.4.8 454.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb pgdg 2.4.8 454.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb pgdg 2.4.8 453.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb pgdg 2.4.8 442.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb pgdg 2.4.8 442.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb pgdg 2.4.8 441.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb pgdg 2.4.8 364.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb pgdg 2.4.8 364.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb pgdg 2.4.8 364.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb pgdg 2.4.8 354.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb pgdg 2.4.8 354.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb pgdg 2.4.8 354.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb pgdg 2.4.8 361.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb pgdg 2.4.8 361.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb pgdg 2.4.8 360.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb pgdg 2.4.8 350.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb pgdg 2.4.8 351.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pglogical postgresql-17-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb pgdg 2.4.8 349.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-17-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pglogical_16-2.4.8-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 157.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pglogical_16-2.4.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pglogical_16 pglogical_16-2.4.4-1PGDG.rhel8.x86_64.rpm pgdg 2.4.4 152.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pglogical_16-2.4.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 151.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pglogical_16-2.4.8-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 150.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pglogical_16-2.4.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pglogical_16 pglogical_16-2.4.4-1PGDG.rhel8.aarch64.rpm pgdg 2.4.4 145.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pglogical_16-2.4.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel9.9.x86_64.rpm pgdg 2.4.8 151.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pglogical_16-2.4.8-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 151.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pglogical_16-2.4.8-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 151.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pglogical_16-2.4.8-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 150.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pglogical_16-2.4.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 150.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pglogical_16-2.4.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pglogical_16 pglogical_16-2.4.6-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.6 146.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pglogical_16-2.4.6-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pglogical_16 pglogical_16-2.4.4-1PGDG.rhel9.x86_64.rpm pgdg 2.4.4 146.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pglogical_16-2.4.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel9.9.aarch64.rpm pgdg 2.4.8 148.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pglogical_16-2.4.8-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 148.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pglogical_16-2.4.8-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 147.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pglogical_16-2.4.8-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 147.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pglogical_16-2.4.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 147.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pglogical_16-2.4.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pglogical_16 pglogical_16-2.4.6-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.6 143.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pglogical_16-2.4.6-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pglogical_16 pglogical_16-2.4.4-1PGDG.rhel9.aarch64.rpm pgdg 2.4.4 143.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pglogical_16-2.4.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel10.3.x86_64.rpm pgdg 2.4.8 152.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pglogical_16-2.4.8-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 152.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pglogical_16-2.4.8-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 152.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pglogical_16-2.4.8-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 151.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pglogical_16-2.4.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 152.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pglogical_16-2.4.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pglogical_16 pglogical_16-2.4.6-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.6 148.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pglogical_16-2.4.6-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pglogical_16 pglogical_16-2.4.5-3PGDG.rhel10.x86_64.rpm pgdg 2.4.5 148.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pglogical_16-2.4.5-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel10.3.aarch64.rpm pgdg 2.4.8 149.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pglogical_16-2.4.8-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 149.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pglogical_16-2.4.8-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pglogical_16 pglogical_16-2.4.8-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 149.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pglogical_16-2.4.8-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 148.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pglogical_16-2.4.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pglogical_16 pglogical_16-2.4.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 148.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pglogical_16-2.4.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pglogical_16 pglogical_16-2.4.6-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.6 145.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pglogical_16-2.4.6-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pglogical_16 pglogical_16-2.4.5-3PGDG.rhel10.aarch64.rpm pgdg 2.4.5 144.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pglogical_16-2.4.5-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg12+1_amd64.deb pgdg 2.4.8 364.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg12+2_amd64.deb pgdg 2.4.8 364.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg12+1_amd64.deb pgdg 2.4.8 364.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg12+1_arm64.deb pgdg 2.4.8 354.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg12+2_arm64.deb pgdg 2.4.8 354.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg12+1_arm64.deb pgdg 2.4.8 353.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg13+1_amd64.deb pgdg 2.4.8 365.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg13+2_amd64.deb pgdg 2.4.8 365.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg13+1_amd64.deb pgdg 2.4.8 364.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg13+1_arm64.deb pgdg 2.4.8 356.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg13+2_arm64.deb pgdg 2.4.8 356.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg13+1_arm64.deb pgdg 2.4.8 355.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb pgdg 2.4.8 452.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb pgdg 2.4.8 451.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb pgdg 2.4.8 450.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb pgdg 2.4.8 440.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb pgdg 2.4.8 440.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb pgdg 2.4.8 439.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb pgdg 2.4.8 363.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb pgdg 2.4.8 363.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb pgdg 2.4.8 362.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb pgdg 2.4.8 353.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb pgdg 2.4.8 353.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb pgdg 2.4.8 353.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb pgdg 2.4.8 360.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb pgdg 2.4.8 360.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb pgdg 2.4.8 359.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb pgdg 2.4.8 348.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb pgdg 2.4.8 348.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pglogical postgresql-16-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb pgdg 2.4.8 348.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-16-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 160.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pglogical_15-2.4.8-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.8 159.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pglogical_15-2.4.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pglogical_15 pglogical_15-2.4.3-1.rhel8.x86_64.rpm pgdg 2.4.3 153.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pglogical_15-2.4.3-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pglogical_15 pglogical_15-2.4.2-1.rhel8.x86_64.rpm pgdg 2.4.2 152.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pglogical_15-2.4.2-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 153.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pglogical_15-2.4.8-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.8 152.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pglogical_15-2.4.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pglogical_15 pglogical_15-2.4.3-1.rhel8.aarch64.rpm pgdg 2.4.3 146.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pglogical_15-2.4.3-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pglogical_15 pglogical_15-2.4.2-1.rhel8.aarch64.rpm pgdg 2.4.2 145.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pglogical_15-2.4.2-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel9.9.x86_64.rpm pgdg 2.4.8 155.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.8-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 155.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.8-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 155.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.8-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.8 154.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.8 154.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.6-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.6 151.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.6-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.3-1.rhel9.x86_64.rpm pgdg 2.4.3 150.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.3-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pglogical_15 pglogical_15-2.4.2-1.rhel9.x86_64.rpm pgdg 2.4.2 150.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pglogical_15-2.4.2-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel9.9.aarch64.rpm pgdg 2.4.8 151.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.8-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 152.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.8-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 151.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.8-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.8 150.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.8 150.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.6-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.6 146.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.6-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.3-1.rhel9.aarch64.rpm pgdg 2.4.3 146.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.3-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pglogical_15 pglogical_15-2.4.2-1.rhel9.aarch64.rpm pgdg 2.4.2 146.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pglogical_15-2.4.2-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel10.3.x86_64.rpm pgdg 2.4.8 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pglogical_15-2.4.8-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pglogical_15-2.4.8-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pglogical_15-2.4.8-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.8 156.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pglogical_15-2.4.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.8 156.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pglogical_15-2.4.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pglogical_15 pglogical_15-2.4.6-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.6 152.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pglogical_15-2.4.6-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pglogical_15 pglogical_15-2.4.5-3PGDG.rhel10.x86_64.rpm pgdg 2.4.5 151.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pglogical_15-2.4.5-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel10.3.aarch64.rpm pgdg 2.4.8 154.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pglogical_15-2.4.8-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 154.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pglogical_15-2.4.8-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pglogical_15 pglogical_15-2.4.8-6PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 154.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pglogical_15-2.4.8-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.8 153.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pglogical_15-2.4.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pglogical_15 pglogical_15-2.4.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.8 153.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pglogical_15-2.4.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pglogical_15 pglogical_15-2.4.6-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.6 149.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pglogical_15-2.4.6-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pglogical_15 pglogical_15-2.4.5-3PGDG.rhel10.aarch64.rpm pgdg 2.4.5 149.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pglogical_15-2.4.5-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg12+1_amd64.deb pgdg 2.4.8 366.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg12+2_amd64.deb pgdg 2.4.8 365.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg12+1_amd64.deb pgdg 2.4.8 366.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg12+1_arm64.deb pgdg 2.4.8 354.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg12+2_arm64.deb pgdg 2.4.8 355.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg12+1_arm64.deb pgdg 2.4.8 354.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg13+1_amd64.deb pgdg 2.4.8 367.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg13+2_amd64.deb pgdg 2.4.8 367.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg13+1_amd64.deb pgdg 2.4.8 367.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg13+1_arm64.deb pgdg 2.4.8 356.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg13+2_arm64.deb pgdg 2.4.8 356.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg13+1_arm64.deb pgdg 2.4.8 356.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb pgdg 2.4.8 455.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb pgdg 2.4.8 455.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb pgdg 2.4.8 456.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb pgdg 2.4.8 444.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb pgdg 2.4.8 443.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb pgdg 2.4.8 444.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb pgdg 2.4.8 366.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb pgdg 2.4.8 366.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb pgdg 2.4.8 366.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb pgdg 2.4.8 355.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb pgdg 2.4.8 355.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb pgdg 2.4.8 355.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb pgdg 2.4.8 362.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb pgdg 2.4.8 363.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb pgdg 2.4.8 362.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb pgdg 2.4.8 351.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb pgdg 2.4.8 350.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pglogical postgresql-15-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb pgdg 2.4.8 351.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pglogical/postgresql-15-pglogical_2.4.8-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `pglogical` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pglogical
```

```bash {tab="pig" value="pig"}
pig ext install -y pglogical -v 19  # PG 19
pig ext install -y pglogical -v 18  # PG 18
pig ext install -y pglogical -v 17  # PG 17
pig ext install -y pglogical -v 16  # PG 16
pig ext install -y pglogical -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pglogical_19       # PG 19
dnf install -y pglogical_18       # PG 18
dnf install -y pglogical_17       # PG 17
dnf install -y pglogical_16       # PG 16
dnf install -y pglogical_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pglogical   # PG 19
apt install -y postgresql-18-pglogical   # PG 18
apt install -y postgresql-17-pglogical   # PG 17
apt install -y postgresql-16-pglogical   # PG 16
apt install -y postgresql-15-pglogical   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pglogical_origin";
```




## 用法

> [pglogical_origin: 从 Postgres 9.4 升级时的兼容性虚拟扩展](https://github.com/2ndQuadrant/pglogical)

`pglogical_origin` 扩展是随 pglogical 提供的兼容性填充。它的存在仅仅是为了方便从 PostgreSQL 9.4 升级，在该版本中复制源追踪由 pglogical 扩展本身处理而非 PostgreSQL 核心。

### 启用

```sql
CREATE EXTENSION pglogical_origin;
```

### 概述

从 PostgreSQL 9.5 开始，复制源追踪成为 PostgreSQL 内置功能（`pg_replication_origin`）。`pglogical_origin` 扩展是一个空/虚拟扩展：

- 防止升级之前依赖它的数据库时出错
- 提供从 PostgreSQL 9.4 上 pglogical 到新版本的平滑迁移路径
- 不包含实际功能 —— 所有源追踪由 PostgreSQL 核心处理

### 何时使用

仅在以下情况下需要此扩展：

- 从使用了 pglogical 的 PostgreSQL 9.4 数据库升级
- 数据库中有对 `pglogical_origin` 扩展的现有引用

对于新安装，不需要此扩展。直接使用 pglogical，它利用了 PostgreSQL 内置的复制源支持。
