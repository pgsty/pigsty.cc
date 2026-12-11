---
title: "tds_fdw"
linkTitle: "tds_fdw"
description: "TDS 数据库（Sybase/SQL Server）外部数据包装器"
weight: 8620
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/tds-fdw/tds_fdw">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">tds-fdw/tds_fdw</div>
    <div class="ext-card__desc">https://github.com/tds-fdw/tds_fdw</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`tds_fdw`**](/ext/e/tds_fdw) | `2.0.6` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8620  | [**`tds_fdw`**](/ext/e/tds_fdw) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`babelfishpg_tds`](/ext/e/babelfishpg_tds) [`odbc_fdw`](/ext/e/odbc_fdw) [`jdbc_fdw`](/ext/e/jdbc_fdw) [`oracle_fdw`](/ext/e/oracle_fdw) [`wrappers`](/ext/e/wrappers) [`multicorn`](/ext/e/multicorn) [`mysql_fdw`](/ext/e/mysql_fdw) [`orafce`](/ext/e/orafce) [`db2fce`](/ext/e/db2fce) [`db2_fdw`](/ext/e/db2_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0.6` | {{< pgvers "19,18,17,16,15" >}} | `tds_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0.6` | {{< pgvers "19,18,17,16,15" >}} | `tds_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0.6` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-tds-fdw` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.0.6 4 | AVAIL PGDG 2.0.6 5 | AVAIL PGDG 2.0.6 6 | AVAIL PGDG 2.0.6 6 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.0.6 4 | AVAIL PGDG 2.0.6 5 | AVAIL PGDG 2.0.6 7 | AVAIL PGDG 2.0.6 6 |
| el9.x86_64 | AVAIL PGDG 2.0.6 4 | AVAIL PGDG 2.0.6 8 | AVAIL PGDG 2.0.6 9 | AVAIL PGDG 2.0.6 10 | AVAIL PGDG 2.0.6 10 |
| el9.aarch64 | AVAIL PGDG 2.0.6 4 | AVAIL PGDG 2.0.6 8 | AVAIL PGDG 2.0.6 9 | AVAIL PGDG 2.0.6 11 | AVAIL PGDG 2.0.6 10 |
| el10.x86_64 | AVAIL PGDG 2.0.6 4 | AVAIL PGDG 2.0.6 8 | AVAIL PGDG 2.0.6 9 | AVAIL PGDG 2.0.6 9 | AVAIL PGDG 2.0.6 9 |
| el10.aarch64 | AVAIL PGDG 2.0.6 4 | AVAIL PGDG 2.0.6 8 | AVAIL PGDG 2.0.6 9 | AVAIL PGDG 2.0.6 9 | AVAIL PGDG 2.0.6 9 |
| d12.x86_64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| d12.aarch64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| d13.x86_64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| d13.aarch64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| u22.x86_64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| u22.aarch64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| u24.x86_64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| u24.aarch64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| u26.x86_64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
| u26.aarch64 | AVAIL PGDG 2.0.6 2 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 | AVAIL PGDG 2.0.6 3 |
@ el9.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0.6 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/tds_fdw_19-2.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel9.9.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/tds_fdw_19-2.0.5-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/tds_fdw_19-2.0.5-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/tds_fdw_19-2.0.5-8PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0.6 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/tds_fdw_19-2.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel9.9.aarch64.rpm pgdg 2.0.5 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/tds_fdw_19-2.0.5-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/tds_fdw_19-2.0.5-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/tds_fdw_19-2.0.5-8PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0.6 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/tds_fdw_19-2.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel10.3.x86_64.rpm pgdg 2.0.5 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/tds_fdw_19-2.0.5-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/tds_fdw_19-2.0.5-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/tds_fdw_19-2.0.5-8PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0.6 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/tds_fdw_19-2.0.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel10.3.aarch64.rpm pgdg 2.0.5 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/tds_fdw_19-2.0.5-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/tds_fdw_19-2.0.5-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 tds_fdw_19 tds_fdw_19-2.0.5-8PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/tds_fdw_19-2.0.5-8PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb pgdg 2.0.6 118.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb pgdg 2.0.5 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb pgdg 2.0.6 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb pgdg 2.0.5 109.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb pgdg 2.0.6 118.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb pgdg 2.0.5 111.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb pgdg 2.0.6 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb pgdg 2.0.5 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb pgdg 2.0.6 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb pgdg 2.0.5 112.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb pgdg 2.0.6 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb pgdg 2.0.5 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb pgdg 2.0.6 116.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb pgdg 2.0.5 110.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb pgdg 2.0.6 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb pgdg 2.0.5 107.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb pgdg 2.0.6 115.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb pgdg 2.0.5 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb pgdg 2.0.6 112.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-tds-fdw postgresql-19-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb pgdg 2.0.5 106.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-19-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.6 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/tds_fdw_18-2.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/tds_fdw_18-2.0.5-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/tds_fdw_18-2.0.5-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-1PGDG.rhel8.x86_64.rpm pgdg 2.0.5 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/tds_fdw_18-2.0.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.6 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/tds_fdw_18-2.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/tds_fdw_18-2.0.5-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/tds_fdw_18-2.0.5-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-1PGDG.rhel8.aarch64.rpm pgdg 2.0.5 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/tds_fdw_18-2.0.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0.6 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel9.9.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.5-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.5-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.5-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.5-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.5-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.5-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-1PGDG.rhel9.x86_64.rpm pgdg 2.0.5 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/tds_fdw_18-2.0.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0.6 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel9.9.aarch64.rpm pgdg 2.0.5 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.5-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.5-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.5-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.5-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.5-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.5-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-1PGDG.rhel9.aarch64.rpm pgdg 2.0.5 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/tds_fdw_18-2.0.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0.6 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel10.3.x86_64.rpm pgdg 2.0.5 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.5-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.5-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.5-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.5-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.5-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.5-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 tds_fdw_18 tds_fdw_18-2.0.5-1PGDG.rhel10.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/tds_fdw_18-2.0.5-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0.6 50.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel10.3.aarch64.rpm pgdg 2.0.5 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.5-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.5-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-7PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.5-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.5-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.5-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.5-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 tds_fdw_18 tds_fdw_18-2.0.5-1PGDG.rhel10.aarch64.rpm pgdg 2.0.5 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/tds_fdw_18-2.0.5-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb pgdg 2.0.6 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb pgdg 2.0.5 111.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb pgdg 2.0.5 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb pgdg 2.0.6 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb pgdg 2.0.5 109.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb pgdg 2.0.5 109.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb pgdg 2.0.6 118.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb pgdg 2.0.5 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb pgdg 2.0.5 111.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb pgdg 2.0.6 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb pgdg 2.0.5 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb pgdg 2.0.5 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb pgdg 2.0.6 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb pgdg 2.0.5 112.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb pgdg 2.0.5 112.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb pgdg 2.0.6 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb pgdg 2.0.5 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb pgdg 2.0.5 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb pgdg 2.0.6 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb pgdg 2.0.5 110.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb pgdg 2.0.5 109.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb pgdg 2.0.6 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb pgdg 2.0.5 107.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb pgdg 2.0.5 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb pgdg 2.0.6 115.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb pgdg 2.0.5 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb pgdg 2.0.5 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb pgdg 2.0.6 112.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb pgdg 2.0.5 106.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-tds-fdw postgresql-18-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb pgdg 2.0.5 106.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-18-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.6 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/tds_fdw_17-2.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/tds_fdw_17-2.0.5-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/tds_fdw_17-2.0.5-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-1PGDG.rhel8.x86_64.rpm pgdg 2.0.5 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/tds_fdw_17-2.0.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.4-1PGDG.rhel8.x86_64.rpm pgdg 2.0.4 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/tds_fdw_17-2.0.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.6 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/tds_fdw_17-2.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/tds_fdw_17-2.0.5-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/tds_fdw_17-2.0.5-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-1PGDG.rhel8.aarch64.rpm pgdg 2.0.5 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/tds_fdw_17-2.0.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.4-1PGDG.rhel8.aarch64.rpm pgdg 2.0.4 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/tds_fdw_17-2.0.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0.6 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel9.9.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.5-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.5-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.5-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.5-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.5-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.5-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-1PGDG.rhel9.x86_64.rpm pgdg 2.0.5 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.5-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.4-1PGDG.rhel9.x86_64.rpm pgdg 2.0.4 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/tds_fdw_17-2.0.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0.6 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel9.9.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.5-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.5-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.5-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.5-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.5-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.5-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-1PGDG.rhel9.aarch64.rpm pgdg 2.0.5 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.5-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.4-1PGDG.rhel9.aarch64.rpm pgdg 2.0.4 45.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/tds_fdw_17-2.0.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0.6 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel10.3.x86_64.rpm pgdg 2.0.5 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.5-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.5-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.5-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.5-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.5-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.5-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.5-1PGDG.rhel10.x86_64.rpm pgdg 2.0.5 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.5-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 tds_fdw_17 tds_fdw_17-2.0.4-2PGDG.rhel10.x86_64.rpm pgdg 2.0.4 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/tds_fdw_17-2.0.4-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0.6 50.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel10.3.aarch64.rpm pgdg 2.0.5 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.5-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.5-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-7PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.5-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.5-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.5-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.5-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.5-1PGDG.rhel10.aarch64.rpm pgdg 2.0.5 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.5-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 tds_fdw_17 tds_fdw_17-2.0.4-2PGDG.rhel10.aarch64.rpm pgdg 2.0.4 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/tds_fdw_17-2.0.4-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb pgdg 2.0.6 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb pgdg 2.0.5 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb pgdg 2.0.5 111.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb pgdg 2.0.6 115.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb pgdg 2.0.5 109.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb pgdg 2.0.5 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb pgdg 2.0.6 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb pgdg 2.0.5 111.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb pgdg 2.0.5 111.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb pgdg 2.0.6 115.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb pgdg 2.0.5 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb pgdg 2.0.5 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb pgdg 2.0.6 134.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb pgdg 2.0.5 127.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb pgdg 2.0.5 127.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb pgdg 2.0.6 131.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb pgdg 2.0.5 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb pgdg 2.0.5 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb pgdg 2.0.6 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb pgdg 2.0.5 110.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb pgdg 2.0.5 110.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb pgdg 2.0.6 113.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb pgdg 2.0.5 107.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb pgdg 2.0.5 107.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb pgdg 2.0.6 114.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb pgdg 2.0.5 108.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb pgdg 2.0.5 108.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb pgdg 2.0.6 112.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb pgdg 2.0.5 106.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-tds-fdw postgresql-17-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb pgdg 2.0.5 106.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-17-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.6 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/tds_fdw_16-2.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/tds_fdw_16-2.0.5-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/tds_fdw_16-2.0.5-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-1PGDG.rhel8.x86_64.rpm pgdg 2.0.5 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/tds_fdw_16-2.0.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.4-1PGDG.rhel8.x86_64.rpm pgdg 2.0.4 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/tds_fdw_16-2.0.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.3-4PGDG.rhel8.x86_64.rpm pgdg 2.0.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/tds_fdw_16-2.0.3-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.6 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/tds_fdw_16-2.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/tds_fdw_16-2.0.5-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/tds_fdw_16-2.0.5-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-1PGDG.rhel8.aarch64.rpm pgdg 2.0.5 47.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/tds_fdw_16-2.0.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.4-1PGDG.rhel8.aarch64.rpm pgdg 2.0.4 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/tds_fdw_16-2.0.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.3-4PGDG.rhel8.aarch64.rpm pgdg 2.0.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/tds_fdw_16-2.0.3-4PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.3-3.rhel8.aarch64.rpm pgdg 2.0.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/tds_fdw_16-2.0.3-3.rhel8.aarch64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0.6 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel9.9.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.5-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.5-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.5-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.5-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.5-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.5-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-1PGDG.rhel9.x86_64.rpm pgdg 2.0.5 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.5-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.4-1PGDG.rhel9.x86_64.rpm pgdg 2.0.4 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.3-4PGDG.rhel9.x86_64.rpm pgdg 2.0.3 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/tds_fdw_16-2.0.3-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0.6 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel9.9.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.5-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.5-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.5-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.5-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.5-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.5-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-1PGDG.rhel9.aarch64.rpm pgdg 2.0.5 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.5-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.4-1PGDG.rhel9.aarch64.rpm pgdg 2.0.4 45.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.3-4PGDG.rhel9.aarch64.rpm pgdg 2.0.3 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.3-4PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.3-3.rhel9.aarch64.rpm pgdg 2.0.3 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/tds_fdw_16-2.0.3-3.rhel9.aarch64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0.6 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel10.3.x86_64.rpm pgdg 2.0.5 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.5-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.5-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.5-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.5-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.5-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.5-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.5-1PGDG.rhel10.x86_64.rpm pgdg 2.0.5 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.5-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 tds_fdw_16 tds_fdw_16-2.0.4-2PGDG.rhel10.x86_64.rpm pgdg 2.0.4 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/tds_fdw_16-2.0.4-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0.6 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel10.3.aarch64.rpm pgdg 2.0.5 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.5-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.5-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-7PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.5-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.5-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.5-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.5-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.5-1PGDG.rhel10.aarch64.rpm pgdg 2.0.5 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.5-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 tds_fdw_16 tds_fdw_16-2.0.4-2PGDG.rhel10.aarch64.rpm pgdg 2.0.4 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/tds_fdw_16-2.0.4-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb pgdg 2.0.6 118.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb pgdg 2.0.5 111.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb pgdg 2.0.5 111.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb pgdg 2.0.6 115.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb pgdg 2.0.5 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb pgdg 2.0.5 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb pgdg 2.0.6 118.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb pgdg 2.0.5 111.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb pgdg 2.0.5 111.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb pgdg 2.0.6 115.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb pgdg 2.0.5 109.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb pgdg 2.0.5 109.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb pgdg 2.0.6 133.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb pgdg 2.0.5 126.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb pgdg 2.0.5 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb pgdg 2.0.6 130.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb pgdg 2.0.5 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb pgdg 2.0.5 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb pgdg 2.0.6 116.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb pgdg 2.0.5 109.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb pgdg 2.0.5 109.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb pgdg 2.0.6 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb pgdg 2.0.5 107.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb pgdg 2.0.5 107.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb pgdg 2.0.6 114.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb pgdg 2.0.5 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb pgdg 2.0.5 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb pgdg 2.0.6 112.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb pgdg 2.0.5 106.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-tds-fdw postgresql-16-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb pgdg 2.0.5 106.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-16-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.6 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/tds_fdw_15-2.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/tds_fdw_15-2.0.5-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0.5 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/tds_fdw_15-2.0.5-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-1PGDG.rhel8.x86_64.rpm pgdg 2.0.5 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/tds_fdw_15-2.0.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.4-1PGDG.rhel8.x86_64.rpm pgdg 2.0.4 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/tds_fdw_15-2.0.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.3-1.rhel8.x86_64.rpm pgdg 2.0.3 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/tds_fdw_15-2.0.3-1.rhel8.x86_64.rpm
@ el8.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.6 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/tds_fdw_15-2.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/tds_fdw_15-2.0.5-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0.5 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/tds_fdw_15-2.0.5-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-1PGDG.rhel8.aarch64.rpm pgdg 2.0.5 47.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/tds_fdw_15-2.0.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.4-1PGDG.rhel8.aarch64.rpm pgdg 2.0.4 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/tds_fdw_15-2.0.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.3-1.rhel8.aarch64.rpm pgdg 2.0.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/tds_fdw_15-2.0.3-1.rhel8.aarch64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0.6 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel9.9.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.5-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.5-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.5-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.5-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.5-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0.5 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.5-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-1PGDG.rhel9.x86_64.rpm pgdg 2.0.5 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.5-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.4-1PGDG.rhel9.x86_64.rpm pgdg 2.0.4 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.3-1.rhel9.x86_64.rpm pgdg 2.0.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/tds_fdw_15-2.0.3-1.rhel9.x86_64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0.6 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel9.9.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.5-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.5-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.5-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.5-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0.5 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.5-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0.5 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.5-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-1PGDG.rhel9.aarch64.rpm pgdg 2.0.5 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.5-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.4-1PGDG.rhel9.aarch64.rpm pgdg 2.0.4 45.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.3-1.rhel9.aarch64.rpm pgdg 2.0.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/tds_fdw_15-2.0.3-1.rhel9.aarch64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0.6 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel10.3.x86_64.rpm pgdg 2.0.5 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.5-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.5-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.5-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.5-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0.5 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.5-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0.5 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.5-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.5-1PGDG.rhel10.x86_64.rpm pgdg 2.0.5 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.5-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 tds_fdw_15 tds_fdw_15-2.0.4-2PGDG.rhel10.x86_64.rpm pgdg 2.0.4 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/tds_fdw_15-2.0.4-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0.6 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel10.3.aarch64.rpm pgdg 2.0.5 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.5-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.5-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-7PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.5-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.5-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0.5 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.5-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0.5 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.5-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.5-1PGDG.rhel10.aarch64.rpm pgdg 2.0.5 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.5-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 tds_fdw_15 tds_fdw_15-2.0.4-2PGDG.rhel10.aarch64.rpm pgdg 2.0.4 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/tds_fdw_15-2.0.4-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb pgdg 2.0.6 118.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb pgdg 2.0.5 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb pgdg 2.0.5 111.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb pgdg 2.0.6 114.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb pgdg 2.0.5 108.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb pgdg 2.0.5 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb pgdg 2.0.6 118.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb pgdg 2.0.5 111.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb pgdg 2.0.5 111.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb pgdg 2.0.6 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb pgdg 2.0.5 109.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb pgdg 2.0.5 109.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb pgdg 2.0.6 133.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb pgdg 2.0.5 126.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb pgdg 2.0.5 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb pgdg 2.0.6 130.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb pgdg 2.0.5 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb pgdg 2.0.5 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb pgdg 2.0.6 116.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb pgdg 2.0.5 109.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb pgdg 2.0.5 109.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb pgdg 2.0.6 112.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb pgdg 2.0.5 107.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb pgdg 2.0.5 107.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb pgdg 2.0.6 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb pgdg 2.0.5 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb pgdg 2.0.5 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb pgdg 2.0.6 112.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb pgdg 2.0.5 106.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-tds-fdw postgresql-15-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb pgdg 2.0.5 105.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/t/tds-fdw/postgresql-15-tds-fdw_2.0.5-2.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `tds_fdw` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install tds_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y tds_fdw -v 19  # PG 19
pig ext install -y tds_fdw -v 18  # PG 18
pig ext install -y tds_fdw -v 17  # PG 17
pig ext install -y tds_fdw -v 16  # PG 16
pig ext install -y tds_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y tds_fdw_19       # PG 19
dnf install -y tds_fdw_18       # PG 18
dnf install -y tds_fdw_17       # PG 17
dnf install -y tds_fdw_16       # PG 16
dnf install -y tds_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-tds-fdw   # PG 19
apt install -y postgresql-18-tds-fdw   # PG 18
apt install -y postgresql-17-tds-fdw   # PG 17
apt install -y postgresql-16-tds-fdw   # PG 16
apt install -y postgresql-15-tds-fdw   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "tds_fdw";
```

## 用法

来源：

- [README.md](https://github.com/tds-fdw/tds_fdw/blob/v2.0.6/README.md)
- [tds_fdw.control](https://github.com/tds-fdw/tds_fdw/blob/v2.0.6/tds_fdw.control)
- [ForeignServerCreation.md](https://github.com/tds-fdw/tds_fdw/blob/v2.0.6/ForeignServerCreation.md)
- [ForeignTableCreation.md](https://github.com/tds-fdw/tds_fdw/blob/v2.0.6/ForeignTableCreation.md)
- [UserMappingCreation.md](https://github.com/tds-fdw/tds_fdw/blob/v2.0.6/UserMappingCreation.md)
- [ForeignSchemaImporting.md](https://github.com/tds-fdw/tds_fdw/blob/v2.0.6/ForeignSchemaImporting.md)
- [Variables.md](https://github.com/tds-fdw/tds_fdw/blob/v2.0.6/Variables.md)

`tds_fdw` 是一个 foreign data wrapper，用于通过 FreeTDS 等 DB-Library 实现查询 Sybase 和 Microsoft SQL Server 等 TDS 数据库。

### 创建服务器

```sql
CREATE EXTENSION tds_fdw;

CREATE SERVER mssql_svr
  FOREIGN DATA WRAPPER tds_fdw
  OPTIONS (servername '127.0.0.1', port '1433',
           database 'tds_fdw_test', tds_version '7.1');
```

**服务器选项：** `servername`（服务器地址或 DSN，支持逗号分隔 failover list）、`port`、`database`、`dbuse`（0 表示 direct connection，非 0 表示 dbuse()）、`tds_version`（protocol version）、`language`、`character_set`、`msg_handler`（`notice` 或 `blackhole`）、`sqlserver_ansi_mode`、`fdw_startup_cost`、`fdw_tuple_cost`。

### 创建用户映射

```sql
CREATE USER MAPPING FOR postgres
  SERVER mssql_svr
  OPTIONS (username 'sa', password 'secret');
```

对于 Azure SQL databases，`username` 选项使用 `username@servername` 格式。

### 创建外部表

直接映射远端表：

```sql
CREATE FOREIGN TABLE mssql_table (
  id integer,
  name varchar(255),
  value numeric(10,2)
)
SERVER mssql_svr
OPTIONS (schema_name 'dbo', table_name 'mytable');
```

或使用自定义 SQL 查询：

```sql
CREATE FOREIGN TABLE mssql_query (
  id integer,
  name varchar(255),
  total numeric(10,2)
)
SERVER mssql_svr
OPTIONS (query 'SELECT id, name, SUM(amount) AS total FROM orders GROUP BY id, name');
```

**表选项：** `table_name` 或 `query`（二者必选其一，且互斥）、`schema_name`、`match_column_names`（按名称还是按位置映射）、`use_remote_estimate`、`local_tuple_estimate`、`row_estimate_method`（`execute` 或 `showplan_all`）。

**列选项：** `column_name`（远端列名不同于本地列名时使用）。

### 查询与调试

```sql
SELECT * FROM mssql_table WHERE id > 100;

-- View the remote query sent to SQL Server
EXPLAIN (VERBOSE) SELECT * FROM mssql_table WHERE id > 100;
```

### 导入外部模式

```sql
IMPORT FOREIGN SCHEMA dbo
  FROM SERVER mssql_svr
  INTO public
  OPTIONS (import_default 'true');
```

**导入选项：** `import_default`、`import_not_null`，以及 `keep_custom_types`，后者用于在已存在匹配 PostgreSQL domains 时保留 Sybase user-defined types。

### Planner 与运行时说明

上游 README 说明当前版本不支持 join pushdown 或写操作。当 `match_column_names` 启用时，它支持 `WHERE` 和列下推。

使用 PostgreSQL `SET` 设置诊断 memory-stat variables，例如：

```sql
SET tds_fdw.show_finished_memory_stats = 1;
```

可用变量包括 `tds_fdw.show_before_row_memory_stats`、`tds_fdw.show_after_row_memory_stats` 和 `tds_fdw.show_finished_memory_stats`。

### 2.0.6 版本

本版新增 PostgreSQL 19 构建兼容性，同时保留上游文档描述的历史支持。它改进 Sybase 用户定义类型处理、外表行数估算与 EXPLAIN VERBOSE 诊断，并在 IMPORT FOREIGN SCHEMA 时转换部分默认值。字符集转换问题现在发出警告，而非终止整个查询；应检查警告并验证返回文本。上述只读与下推限制仍然适用。应使用匹配的 FreeTDS 和扩展文件，安装后替换仍加载旧库的会话。
