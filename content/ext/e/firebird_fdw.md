---
title: "firebird_fdw"
linkTitle: "firebird_fdw"
description: "Firebird外部数据源包装器"
weight: 8750
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/ibarwick/firebird_fdw">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">ibarwick/firebird_fdw</div>
    <div class="ext-card__desc">https://github.com/ibarwick/firebird_fdw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/firebird_fdw-1.4.2.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">firebird_fdw-1.4.2.tar.gz</div>
    <div class="ext-card__desc">firebird_fdw-1.4.2.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`firebird_fdw`**](/ext/e/firebird_fdw) | `1.4.2` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8750  | [**`firebird_fdw`**](/ext/e/firebird_fdw) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`mysql_fdw`](/ext/e/mysql_fdw) [`tds_fdw`](/ext/e/tds_fdw) [`db2_fdw`](/ext/e/db2_fdw) [`oracle_fdw`](/ext/e/oracle_fdw) [`sqlite_fdw`](/ext/e/sqlite_fdw) [`informix_fdw`](/ext/e/informix_fdw) [`postgres_fdw`](/ext/e/postgres_fdw) [`db2fce`](/ext/e/db2fce) [`orafce`](/ext/e/orafce) [`db_migrator`](/ext/e/db_migrator) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.4.2` | {{< pgvers "19,18,17,16,15" >}} | `firebird_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.4.2` | {{< pgvers "19,18,17,16,15" >}} | `firebird_fdw_$v` | `libfq` |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.4.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-firebird-fdw` | `libfq` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.4.2 2 | AVAIL PGDG 1.4.2 2 | AVAIL PGDG 1.4.2 2 | AVAIL PGDG 1.4.2 2 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.4.2 2 | AVAIL PGDG 1.4.2 2 | AVAIL PGDG 1.4.2 2 | AVAIL PGDG 1.4.2 3 |
| el9.x86_64 | AVAIL PGDG 1.4.2 4 | AVAIL PGDG 1.4.2 11 | AVAIL PGDG 1.4.2 11 | AVAIL PGDG 1.4.2 11 | AVAIL PGDG 1.4.2 11 |
| el9.aarch64 | AVAIL PGDG 1.4.2 4 | AVAIL PGDG 1.4.2 11 | AVAIL PGDG 1.4.2 11 | AVAIL PGDG 1.4.2 12 | AVAIL PGDG 1.4.2 12 |
| el10.x86_64 | AVAIL PGDG 1.4.2 3 | AVAIL PGDG 1.4.2 5 | AVAIL PGDG 1.4.2 5 | AVAIL PGDG 1.4.2 5 | AVAIL PGDG 1.4.2 5 |
| el10.aarch64 | AVAIL PGDG 1.4.2 3 | AVAIL PGDG 1.4.2 5 | AVAIL PGDG 1.4.2 5 | AVAIL PGDG 1.4.2 5 | AVAIL PGDG 1.4.2 5 |
| d12.x86_64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| d12.aarch64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| d13.x86_64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| d13.aarch64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| u22.x86_64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| u22.aarch64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| u24.x86_64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| u24.aarch64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| u26.x86_64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
| u26.aarch64 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 | AVAIL PIGSTY 1.4.2 1 |
@ el9.x86_64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/firebird_fdw_19-1.4.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/firebird_fdw_19-1.4.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/firebird_fdw_19-1.4.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-1PGSTY.el9.x86_64.rpm pigsty 1.4.2 142.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/firebird_fdw_19-1.4.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4.2 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/firebird_fdw_19-1.4.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/firebird_fdw_19-1.4.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/firebird_fdw_19-1.4.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-1PGSTY.el9.aarch64.rpm pigsty 1.4.2 141.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/firebird_fdw_19-1.4.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4.2 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/firebird_fdw_19-1.4.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/firebird_fdw_19-1.4.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-1PGSTY.el10.x86_64.rpm pigsty 1.4.2 144.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/firebird_fdw_19-1.4.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/firebird_fdw_19-1.4.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/firebird_fdw_19-1.4.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 firebird_fdw_19 firebird_fdw_19-1.4.2-1PGSTY.el10.aarch64.rpm pigsty 1.4.2 142.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/firebird_fdw_19-1.4.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb pigsty 1.4.2 139.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb pigsty 1.4.2 136.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb pigsty 1.4.2 139.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb pigsty 1.4.2 136.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb pigsty 1.4.2 148.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb pigsty 1.4.2 147.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb pigsty 1.4.2 142.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb pigsty 1.4.2 141.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb pigsty 1.4.2 141.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-firebird-fdw postgresql-19-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb pigsty 1.4.2 139.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-19-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/firebird_fdw_18-1.4.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGSTY.el8.x86_64.rpm pigsty 1.4.2 140.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/firebird_fdw_18-1.4.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4.2 51.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/firebird_fdw_18-1.4.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGSTY.el8.aarch64.rpm pigsty 1.4.2 138.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/firebird_fdw_18-1.4.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGSTY.el9.x86_64.rpm pigsty 1.4.2 142.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/firebird_fdw_18-1.4.2-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel9.7.x86_64.rpm pgdg 1.4.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.1-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel9.6.x86_64.rpm pgdg 1.4.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.1-3PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/firebird_fdw_18-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGSTY.el9.aarch64.rpm pigsty 1.4.2 141.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/firebird_fdw_18-1.4.2-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 51.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 51.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.2 51.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel9.7.aarch64.rpm pgdg 1.4.1 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.1-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel9.6.aarch64.rpm pgdg 1.4.1 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.1-3PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/firebird_fdw_18-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4.2 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/firebird_fdw_18-1.4.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/firebird_fdw_18-1.4.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGSTY.el10.x86_64.rpm pigsty 1.4.2 144.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/firebird_fdw_18-1.4.2-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/firebird_fdw_18-1.4.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/firebird_fdw_18-1.4.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/firebird_fdw_18-1.4.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/firebird_fdw_18-1.4.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGSTY.el10.aarch64.rpm pigsty 1.4.2 142.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/firebird_fdw_18-1.4.2-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/firebird_fdw_18-1.4.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 firebird_fdw_18 firebird_fdw_18-1.4.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/firebird_fdw_18-1.4.1-3PGDG.rhel10.2.aarch64.rpm
@ d12.x86_64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb pigsty 1.4.2 139.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb pigsty 1.4.2 136.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb pigsty 1.4.2 139.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb pigsty 1.4.2 136.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb pigsty 1.4.2 148.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb pigsty 1.4.2 147.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb pigsty 1.4.2 142.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb pigsty 1.4.2 141.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb pigsty 1.4.2 141.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-firebird-fdw postgresql-18-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb pigsty 1.4.2 139.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-18-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/firebird_fdw_17-1.4.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGSTY.el8.x86_64.rpm pigsty 1.4.2 140.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/firebird_fdw_17-1.4.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4.2 50.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/firebird_fdw_17-1.4.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGSTY.el8.aarch64.rpm pigsty 1.4.2 137.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/firebird_fdw_17-1.4.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGSTY.el9.x86_64.rpm pigsty 1.4.2 142.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/firebird_fdw_17-1.4.2-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel9.7.x86_64.rpm pgdg 1.4.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.1-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel9.6.x86_64.rpm pgdg 1.4.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.1-3PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.0-3PGDG.rhel9.x86_64.rpm pgdg 1.4.0 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/firebird_fdw_17-1.4.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGSTY.el9.aarch64.rpm pigsty 1.4.2 141.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/firebird_fdw_17-1.4.2-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 51.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 51.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.2 51.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel9.7.aarch64.rpm pgdg 1.4.1 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.1-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel9.6.aarch64.rpm pgdg 1.4.1 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.1-3PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.0-3PGDG.rhel9.aarch64.rpm pgdg 1.4.0 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/firebird_fdw_17-1.4.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4.2 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/firebird_fdw_17-1.4.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/firebird_fdw_17-1.4.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGSTY.el10.x86_64.rpm pigsty 1.4.2 144.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/firebird_fdw_17-1.4.2-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/firebird_fdw_17-1.4.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/firebird_fdw_17-1.4.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4.2 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/firebird_fdw_17-1.4.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/firebird_fdw_17-1.4.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGSTY.el10.aarch64.rpm pigsty 1.4.2 141.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/firebird_fdw_17-1.4.2-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/firebird_fdw_17-1.4.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 firebird_fdw_17 firebird_fdw_17-1.4.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/firebird_fdw_17-1.4.1-3PGDG.rhel10.2.aarch64.rpm
@ d12.x86_64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb pigsty 1.4.2 139.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb pigsty 1.4.2 136.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb pigsty 1.4.2 139.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb pigsty 1.4.2 136.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb pigsty 1.4.2 167.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb pigsty 1.4.2 166.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb pigsty 1.4.2 142.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb pigsty 1.4.2 141.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb pigsty 1.4.2 140.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-firebird-fdw postgresql-17-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb pigsty 1.4.2 139.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-17-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/firebird_fdw_16-1.4.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGSTY.el8.x86_64.rpm pigsty 1.4.2 140.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/firebird_fdw_16-1.4.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4.2 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/firebird_fdw_16-1.4.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGSTY.el8.aarch64.rpm pigsty 1.4.2 137.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/firebird_fdw_16-1.4.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGSTY.el9.x86_64.rpm pigsty 1.4.2 142.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/firebird_fdw_16-1.4.2-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel9.7.x86_64.rpm pgdg 1.4.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.1-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel9.6.x86_64.rpm pgdg 1.4.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.4.1-3PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.3.1-1PGDG.rhel9.x86_64.rpm pgdg 1.3.1 51.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/firebird_fdw_16-1.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGSTY.el9.aarch64.rpm pigsty 1.4.2 141.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/firebird_fdw_16-1.4.2-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 51.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 51.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.2 51.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel9.7.aarch64.rpm pgdg 1.4.1 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.1-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel9.6.aarch64.rpm pgdg 1.4.1 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.1-3PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.0-1PGDG.rhel9.aarch64.rpm pgdg 1.4.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.3.1-1PGDG.rhel9.aarch64.rpm pgdg 1.3.1 49.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/firebird_fdw_16-1.3.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4.2 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/firebird_fdw_16-1.4.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/firebird_fdw_16-1.4.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGSTY.el10.x86_64.rpm pigsty 1.4.2 144.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/firebird_fdw_16-1.4.2-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/firebird_fdw_16-1.4.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/firebird_fdw_16-1.4.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4.2 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/firebird_fdw_16-1.4.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/firebird_fdw_16-1.4.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGSTY.el10.aarch64.rpm pigsty 1.4.2 142.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/firebird_fdw_16-1.4.2-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/firebird_fdw_16-1.4.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 firebird_fdw_16 firebird_fdw_16-1.4.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/firebird_fdw_16-1.4.1-3PGDG.rhel10.2.aarch64.rpm
@ d12.x86_64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb pigsty 1.4.2 139.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb pigsty 1.4.2 136.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb pigsty 1.4.2 139.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb pigsty 1.4.2 136.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb pigsty 1.4.2 167.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb pigsty 1.4.2 165.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb pigsty 1.4.2 142.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb pigsty 1.4.2 141.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb pigsty 1.4.2 141.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-firebird-fdw postgresql-16-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb pigsty 1.4.2 139.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-16-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4.2 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/firebird_fdw_15-1.4.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGSTY.el8.x86_64.rpm pigsty 1.4.2 140.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/firebird_fdw_15-1.4.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4.2 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/firebird_fdw_15-1.4.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGSTY.el8.aarch64.rpm pigsty 1.4.2 138.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/firebird_fdw_15-1.4.2-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.3.0-1.rhel8.aarch64.rpm pgdg 1.3.0 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/firebird_fdw_15-1.3.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4.2 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGSTY.el9.x86_64.rpm pigsty 1.4.2 143.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/firebird_fdw_15-1.4.2-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.2 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.2 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel9.7.x86_64.rpm pgdg 1.4.1 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.1-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel9.6.x86_64.rpm pgdg 1.4.1 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.4.1-3PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.3.0-1.rhel9.x86_64.rpm pgdg 1.3.0 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/firebird_fdw_15-1.3.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGSTY.el9.aarch64.rpm pigsty 1.4.2 142.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/firebird_fdw_15-1.4.2-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.2 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel9.7.aarch64.rpm pgdg 1.4.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.1-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel9.6.aarch64.rpm pgdg 1.4.1 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.1-3PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.0-1PGDG.rhel9.aarch64.rpm pgdg 1.4.0 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.3.0-1.rhel9.aarch64.rpm pgdg 1.3.0 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/firebird_fdw_15-1.3.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4.2 54.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/firebird_fdw_15-1.4.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 54.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/firebird_fdw_15-1.4.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGSTY.el10.x86_64.rpm pigsty 1.4.2 145.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/firebird_fdw_15-1.4.2-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/firebird_fdw_15-1.4.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/firebird_fdw_15-1.4.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4.2 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/firebird_fdw_15-1.4.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/firebird_fdw_15-1.4.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGSTY.el10.aarch64.rpm pigsty 1.4.2 143.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/firebird_fdw_15-1.4.2-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/firebird_fdw_15-1.4.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 firebird_fdw_15 firebird_fdw_15-1.4.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/firebird_fdw_15-1.4.1-3PGDG.rhel10.2.aarch64.rpm
@ d12.x86_64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb pigsty 1.4.2 139.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb pigsty 1.4.2 136.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb pigsty 1.4.2 139.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb pigsty 1.4.2 136.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb pigsty 1.4.2 168.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb pigsty 1.4.2 166.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb pigsty 1.4.2 143.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb pigsty 1.4.2 142.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb pigsty 1.4.2 141.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-firebird-fdw postgresql-15-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb pigsty 1.4.2 140.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/f/firebird-fdw/postgresql-15-firebird-fdw_1.4.2-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `firebird_fdw` 扩展的 RPM / DEB 包：

```bash
pig build pkg firebird_fdw         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `firebird_fdw` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install firebird_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y firebird_fdw -v 19  # PG 19
pig ext install -y firebird_fdw -v 18  # PG 18
pig ext install -y firebird_fdw -v 17  # PG 17
pig ext install -y firebird_fdw -v 16  # PG 16
pig ext install -y firebird_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y firebird_fdw_19       # PG 19
dnf install -y firebird_fdw_18       # PG 18
dnf install -y firebird_fdw_17       # PG 17
dnf install -y firebird_fdw_16       # PG 16
dnf install -y firebird_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-firebird-fdw   # PG 19
apt install -y postgresql-18-firebird-fdw   # PG 18
apt install -y postgresql-17-firebird-fdw   # PG 17
apt install -y postgresql-16-firebird-fdw   # PG 16
apt install -y postgresql-15-firebird-fdw   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "firebird_fdw";
```




## 用法

来源：[upstream README](https://github.com/ibarwick/firebird_fdw)、[1.4.2 README](https://github.com/ibarwick/firebird_fdw/blob/REL_1_4_STABLE/README.md)、[1.4.2 tag](https://github.com/ibarwick/firebird_fdw/tree/1.4.2)。

`firebird_fdw` 通过外部数据包装器 API 将 PostgreSQL 连接到 Firebird 数据库。它支持读取、写入、`IMPORT FOREIGN SCHEMA`、受支持表达式的谓词下推、连接缓存，以及 PostgreSQL 14+ 上的外部表 `TRUNCATE`。

### 创建服务器

```sql
CREATE EXTENSION firebird_fdw;

CREATE SERVER firebird_server FOREIGN DATA WRAPPER firebird_fdw
  OPTIONS (address 'localhost', database '/path/to/database.fdb');
```

服务器选项包括：

- `address`，默认 `localhost`。
- `port`，默认 `3050`。
- `database`，Firebird 数据库名称或路径。
- `updatable`，默认 `true`；表级设置可以覆盖它。
- `disable_pushdowns`，用于调试或基准测试。
- `quote_identifiers`，默认引用表名和列名标识符。
- `implicit_bool_type`，用于由整数承载的 Firebird 布尔列。
- `batch_size`，用于 PostgreSQL 14+ 上的多行插入。

### 创建用户映射

```sql
CREATE USER MAPPING FOR CURRENT_USER SERVER firebird_server
  OPTIONS (username 'sysdba', password 'masterke');
```

### 创建外部表

```sql
CREATE FOREIGN TABLE fb_test (
  id smallint,
  val varchar(2048)
)
SERVER firebird_server
OPTIONS (table_name 'fdw_test');
```

使用列名映射：

```sql
CREATE FOREIGN TABLE fb_mapped (
  id smallint OPTIONS (column_name 'test_id'),
  val varchar(2048) OPTIONS (column_name 'test_val')
)
SERVER firebird_server
OPTIONS (table_name 'fdw_test');
```

使用自定义查询时，外部表是只读的：

```sql
CREATE FOREIGN TABLE fb_query (
  id smallint,
  val varchar(2048)
)
SERVER firebird_server
OPTIONS (query $$ SELECT id, val FROM fdw_test WHERE id > 10 $$);
```

表选项包括 `table_name`、`query`、`updatable`、`estimated_row_count`、`quote_identifier` 和 `batch_size`。列选项包括 `column_name`、`quote_identifier` 和 `implicit_bool_type`。

### 导入外部模式

```sql
IMPORT FOREIGN SCHEMA someschema
  FROM SERVER firebird_server
  INTO public
  OPTIONS (import_views 'true', verbose 'true');
```

导入选项包括 `import_not_null`、`import_views`、`updatable` 和 `verbose`。模式名在 Firebird 中没有特殊含义，可以是 PostgreSQL `IMPORT FOREIGN SCHEMA` 语法接受的任意值。

### CRUD 操作

```sql
SELECT * FROM fb_test WHERE id > 5;
INSERT INTO fb_test VALUES (10, 'new record');
UPDATE fb_test SET val = 'updated' WHERE id = 10;
DELETE FROM fb_test WHERE id = 10;
TRUNCATE fb_test;
```

`UPDATE` 和 `DELETE` 使用 Firebird 的 `RDB$DB_KEY`。由于 Firebird 没有原生 `TRUNCATE` 语句，`TRUNCATE` 会实现为不带条件的 Firebird `DELETE`。

### 工具函数

- `firebird_fdw_version()` 返回 FDW 版本整数。
- `firebird_fdw_close_connections()` 关闭当前 PostgreSQL 会话中缓存的 Firebird 连接。
- `firebird_fdw_server_options(servername text)` 显示有效服务器选项值，以及每个选项是否由用户显式提供。
- `firebird_fdw_diag()` 返回诊断键值数据，包括 FDW 和 `libfq` 版本。
- `firebird_version()` 报告已配置外部服务器的 Firebird 服务端版本；为此它可能会打开连接。

### 注意事项

- Pigsty 为 PostgreSQL 14-18 打包 `firebird_fdw` 1.4.2。上游文档声明兼容 PostgreSQL 10-19，其中较新的 FDW API 功能只在较新的 PostgreSQL 版本中可用。
- 上游支持 Firebird 2.5 及更高版本；更旧的 Firebird 版本不是已测试目标。
- `firebird_fdw` 与 `libfq` 共同开发，因此包兼容性取决于这些库是否匹配。
- 基于自定义查询的外部表不能更新。
- `implicit_bool_type` 功能仍属实验性质，面向使用整数列表示布尔值的场景。
