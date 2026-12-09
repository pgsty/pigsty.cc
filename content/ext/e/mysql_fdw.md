---
title: "mysql_fdw"
linkTitle: "mysql_fdw"
description: "MySQL外部数据包装器"
weight: 8600
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/mysql_fdw">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">EnterpriseDB/mysql_fdw</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/mysql_fdw</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`mysql_fdw`**](/ext/e/mysql_fdw) | `2.10.0` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8600  | [**`mysql_fdw`**](/ext/e/mysql_fdw) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`postgres_fdw`](/ext/e/postgres_fdw) [`oracle_fdw`](/ext/e/oracle_fdw) [`tds_fdw`](/ext/e/tds_fdw) [`db2_fdw`](/ext/e/db2_fdw) [`sqlite_fdw`](/ext/e/sqlite_fdw) [`informix_fdw`](/ext/e/informix_fdw) [`firebird_fdw`](/ext/e/firebird_fdw) [`odbc_fdw`](/ext/e/odbc_fdw) [`jdbc_fdw`](/ext/e/jdbc_fdw) [`db_migrator`](/ext/e/db_migrator) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.10.0` | {{< pgvers "19,18,17,16,15" >}} | `mysql_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.10.0` | {{< pgvers "19,18,17,16,15" >}} | `mysql_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.10.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-mysql-fdw` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 4 | AVAIL PGDG 2.10.0 5 | AVAIL PGDG 2.10.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 4 | AVAIL PGDG 2.10.0 5 | AVAIL PGDG 2.10.0 6 |
| el9.x86_64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 10 | AVAIL PGDG 2.10.0 12 |
| el9.aarch64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 10 | AVAIL PGDG 2.10.0 11 |
| el10.x86_64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 |
| el10.aarch64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 |
| d12.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| d12.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| d13.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| d13.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u22.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u22.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u24.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u24.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u26.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u26.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
@ el9.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 138.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 138.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 140.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 140.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 140.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 138.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 138.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 125.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 129.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 133.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 128.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/mysql_fdw_18-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 137.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/mysql_fdw_18-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 139.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 139.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 140.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 135.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 133.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 133.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 140.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 140.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 135.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 136.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 137.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 136.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 139.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 139.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 135.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 124.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 125.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 120.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 133.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 129.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 130.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 130.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 126.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 128.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 128.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 122.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 134.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel8.x86_64.rpm pgdg 2.9.2 139.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.9.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 136.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel8.aarch64.rpm pgdg 2.9.2 137.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.9.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 138.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 138.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 140.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel9.x86_64.rpm pgdg 2.9.2 139.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 132.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 133.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel9.aarch64.rpm pgdg 2.9.2 138.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 139.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 140.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 136.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 136.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-3PGDG.rhel10.x86_64.rpm pgdg 2.9.2 136.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 138.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 138.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 133.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 134.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-3PGDG.rhel10.aarch64.rpm pgdg 2.9.2 134.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 124.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 120.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 124.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 152.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 150.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 146.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 149.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 147.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 143.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 128.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 127.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 134.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel8.x86_64.rpm pgdg 2.9.2 139.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel8.x86_64.rpm pgdg 2.9.1 155.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 136.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel8.aarch64.rpm pgdg 2.9.2 137.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel8.aarch64.rpm pgdg 2.9.1 152.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 138.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 138.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 139.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 135.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel9.x86_64.rpm pgdg 2.9.2 139.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel9.x86_64.rpm pgdg 2.9.1 155.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 132.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 133.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel9.aarch64.rpm pgdg 2.9.2 138.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel9.aarch64.rpm pgdg 2.9.1 154.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 139.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 139.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 136.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 136.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-3PGDG.rhel10.x86_64.rpm pgdg 2.9.2 136.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 138.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 138.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 133.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 134.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-3PGDG.rhel10.aarch64.rpm pgdg 2.9.2 134.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 124.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 120.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 128.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 151.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 149.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 145.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 148.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 147.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 142.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 127.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 127.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 121.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 135.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel8.x86_64.rpm pgdg 2.9.2 139.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel8.x86_64.rpm pgdg 2.9.1 155.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel8.x86_64.rpm pgdg 2.9.0 155.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.8.0-2.rhel8.x86_64.rpm pgdg 2.8.0 138.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.8.0-2.rhel8.x86_64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 136.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel8.aarch64.rpm pgdg 2.9.2 137.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel8.aarch64.rpm pgdg 2.9.1 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel8.aarch64.rpm pgdg 2.9.0 152.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 139.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 139.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 141.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 135.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 135.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 136.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel9.x86_64.rpm pgdg 2.9.2 140.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel9.x86_64.rpm pgdg 2.9.1 156.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel9.x86_64.rpm pgdg 2.9.0 156.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.8.0-2.rhel9.x86_64.rpm pgdg 2.8.0 140.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.8.0-2.rhel9.x86_64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 133.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 133.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 134.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel9.aarch64.rpm pgdg 2.9.2 138.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel9.aarch64.rpm pgdg 2.9.1 136.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel9.aarch64.rpm pgdg 2.9.0 154.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 140.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 141.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 142.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 136.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 136.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 137.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 136.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 137.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-3PGDG.rhel10.x86_64.rpm pgdg 2.9.2 137.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 139.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 139.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 140.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 134.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 134.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 135.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-3PGDG.rhel10.aarch64.rpm pgdg 2.9.2 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 129.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 125.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 125.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 121.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 129.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 125.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 152.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 150.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 146.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 148.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 147.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 142.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 129.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 128.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 124.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `mysql_fdw` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install mysql_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y mysql_fdw -v 19  # PG 19
pig ext install -y mysql_fdw -v 18  # PG 18
pig ext install -y mysql_fdw -v 17  # PG 17
pig ext install -y mysql_fdw -v 16  # PG 16
pig ext install -y mysql_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y mysql_fdw_19       # PG 19
dnf install -y mysql_fdw_18       # PG 18
dnf install -y mysql_fdw_17       # PG 17
dnf install -y mysql_fdw_16       # PG 16
dnf install -y mysql_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-mysql-fdw   # PG 19
apt install -y postgresql-18-mysql-fdw   # PG 18
apt install -y postgresql-17-mysql-fdw   # PG 17
apt install -y postgresql-16-mysql-fdw   # PG 16
apt install -y postgresql-15-mysql-fdw   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "mysql_fdw";
```

## 用法

来源：

- [Official source](https://github.com/EnterpriseDB/mysql_fdw/blob/REL-2_10_0/README.md)
- [Official source](https://github.com/EnterpriseDB/mysql_fdw/blob/REL-2_10_0/mysql_fdw.control)
- [Official source](https://github.com/EnterpriseDB/mysql_fdw/blob/REL-2_10_0/mysql_fdw--1.2.sql)
- [Official source](https://github.com/EnterpriseDB/mysql_fdw/releases/tag/REL-2_10_0)

`mysql_fdw` 2.10.0 通过 PostgreSQL 14–19 访问 MySQL 表，SQL/control 版本为 1.2。服务器需要兼容的 MySQL 客户端库。使用超级用户安装，无需共享预加载。

### 连接与映射

为已有表创建服务器和权限受限的远端账户映射：

```sql
CREATE EXTENSION mysql_fdw;
CREATE SERVER mysql_server FOREIGN DATA WRAPPER mysql_fdw
  OPTIONS (host '127.0.0.1', port '3306');
CREATE USER MAPPING FOR CURRENT_USER SERVER mysql_server
  OPTIONS (username 'mysql_user', password 'replace_with_remote_password');
CREATE FOREIGN TABLE warehouse (warehouse_id integer, warehouse_name text)
  SERVER mysql_server OPTIONS (dbname 'mydb', table_name 'warehouse');
SELECT * FROM warehouse;
```

必须指定 `dbname`，`table_name` 默认使用外部表名。该 FDW 也支持 `IMPORT FOREIGN SCHEMA`。仅向预期角色授予服务器和表访问权，保护映射凭据，并在不可信网络上使用验证证书的 TLS。

### 写入与下推

`UPDATE` 和 `DELETE` 使用外部表第一列作为行标识，该列必须唯一确定远端行。2.10.0 在该列属于复合键时拒绝这两种操作，因为旧版本可能影响共享该列值的多行。本地约束应与远端数据一致。远端写入有独立的事务及故障边界。

该 FDW 可下推过滤、连接、聚合、排序及行数限制，依赖索引或下推行为前应检查 `EXPLAIN`。`fetch_size`、`use_remote_estimate`、`reconnect` 影响远端访问。排序优化信任本地 NOT NULL 声明，如果远端列可为空而本地声明不一致，排序结果可能不同。

### 升级与安全变化

2.10.0 修复远端及本地 SQL 注入、生成列 INSERT 处理、重复参数查询以及二进制和文本缓冲区读取。`init_command`、`mysql_default_file` 和 SSL 路径及选项仅限超级用户设置。其他用户创建且包含受限选项的已有外部服务器，需要超级用户修改或重建。

远端 `sql_mode` 始终加入 `NO_BACKSLASH_ESCAPES`。导入的默认值现在是字符串字面量，导入后需在外部表上重新设置 `CURRENT_TIMESTAMP` 等表达式默认值。安装新库并重连已有会话，SQL 版本 1.2 不变。恢复应用访问前，应复核可写表的键、默认值、转义行为和影响行数。
