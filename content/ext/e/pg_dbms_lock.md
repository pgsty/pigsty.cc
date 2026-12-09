---
title: "pg_dbms_lock"
linkTitle: "pg_dbms_lock"
description: "为PG添加对 Oracle DBMS_LOCK 的完整兼容性支持"
weight: 9250
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/HexaCluster/pg_dbms_lock">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">HexaCluster/pg_dbms_lock</div>
    <div class="ext-card__desc">https://github.com/HexaCluster/pg_dbms_lock</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_dbms_lock-2.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_dbms_lock-2.0.tar.gz</div>
    <div class="ext-card__desc">pg_dbms_lock-2.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_dbms_lock`**](/ext/e/pg_dbms_lock) | `2.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9250  | [**`pg_dbms_lock`**](/ext/e/pg_dbms_lock) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `dbms_lock` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_background`](/ext/e/pg_background) [`pg_dbms_job`](/ext/e/pg_dbms_job) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`pg_utl_smtp`](/ext/e/pg_utl_smtp) [`pg_dbms_errlog`](/ext/e/pg_dbms_errlog) [`orafce`](/ext/e/orafce) [`pg_cron`](/ext/e/pg_cron) [`pgagent`](/ext/e/pgagent) [`pg_task`](/ext/e/pg_task) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> pkg 2.0; SQL 2.0.0; pg_background>=2.0; Pigsty DEB patches the v2 API.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_dbms_lock` | `pg_background` |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_dbms_lock_$v` | `pg_background_$v` |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-dbms-lock` | `postgresql-$v-pg-background` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| el9.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| el9.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| el10.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| el10.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| d12.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
@ el9.x86_64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_lock_19-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_lock_19-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_lock_19-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_lock_19-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_lock_19-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_lock_19-2.0-2PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_lock_19-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_lock_19-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_lock_19-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_lock_19-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_lock_19-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pg_dbms_lock_19 pg_dbms_lock_19-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_lock_19-2.0-2PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-dbms-lock postgresql-19-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-19-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_lock_18-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_lock_18-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel8.noarch.rpm pgdg 1.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_lock_18-1.0-3PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_lock_18-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_lock_18-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel8.noarch.rpm pgdg 1.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_lock_18-1.0-3PGDG.rhel8.noarch.rpm
@ el9.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_lock_18-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_lock_18-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_lock_18-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_lock_18-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_lock_18-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_lock_18-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel9.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_lock_18-1.0-3PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_lock_18-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_lock_18-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_lock_18-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_lock_18-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_lock_18-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_lock_18-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel9.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_lock_18-1.0-3PGDG.rhel9.noarch.rpm
@ el10.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_lock_18-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_lock_18-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_lock_18-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_lock_18-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_lock_18-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_lock_18-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel10.noarch.rpm pgdg 1.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_lock_18-1.0-3PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_lock_18-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_lock_18-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_lock_18-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_lock_18-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_lock_18-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_lock_18-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_dbms_lock_18 pg_dbms_lock_18-1.0-3PGDG.rhel10.noarch.rpm pgdg 1.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_lock_18-1.0-3PGDG.rhel10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-dbms-lock postgresql-18-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-18-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_lock_17-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_lock_17-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-1PGDG.rhel8.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_lock_17-1.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_lock_17-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_lock_17-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-1PGDG.rhel8.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_lock_17-1.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_lock_17-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_lock_17-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_lock_17-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_lock_17-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_lock_17-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_lock_17-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-1PGDG.rhel9.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_lock_17-1.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_lock_17-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_lock_17-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_lock_17-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_lock_17-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_lock_17-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_lock_17-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-1PGDG.rhel9.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_lock_17-1.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_lock_17-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_lock_17-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_lock_17-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_lock_17-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_lock_17-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_lock_17-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-2PGDG.rhel10.noarch.rpm pgdg 1.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_lock_17-1.0-2PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_lock_17-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_lock_17-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_lock_17-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_lock_17-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_lock_17-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_lock_17-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_dbms_lock_17 pg_dbms_lock_17-1.0-2PGDG.rhel10.noarch.rpm pgdg 1.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_lock_17-1.0-2PGDG.rhel10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-dbms-lock postgresql-17-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-17-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_lock_16-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_lock_16-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-1PGDG.rhel8.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_lock_16-1.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_lock_16-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_lock_16-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-1PGDG.rhel8.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_lock_16-1.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_lock_16-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_lock_16-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_lock_16-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_lock_16-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_lock_16-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_lock_16-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-1PGDG.rhel9.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_lock_16-1.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_lock_16-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_lock_16-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_lock_16-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_lock_16-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_lock_16-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_lock_16-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-1PGDG.rhel9.noarch.rpm pgdg 1.0 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_lock_16-1.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_lock_16-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_lock_16-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_lock_16-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_lock_16-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_lock_16-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_lock_16-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-2PGDG.rhel10.noarch.rpm pgdg 1.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_lock_16-1.0-2PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_lock_16-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_lock_16-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_lock_16-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_lock_16-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_lock_16-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_lock_16-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_dbms_lock_16 pg_dbms_lock_16-1.0-2PGDG.rhel10.noarch.rpm pgdg 1.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_lock_16-1.0-2PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-dbms-lock postgresql-16-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-16-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_lock_15-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_lock_15-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-1PGDG.rhel8.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_lock_15-1.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_lock_15-2.0-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel8.10.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_lock_15-2.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-1PGDG.rhel8.noarch.rpm pgdg 1.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_lock_15-1.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_lock_15-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_lock_15-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_lock_15-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_lock_15-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_lock_15-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_lock_15-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-1PGDG.rhel9.noarch.rpm pgdg 1.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_lock_15-1.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel9.9.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_lock_15-2.0-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel9.8.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_lock_15-2.0-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel9.7.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_lock_15-2.0-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel9.8.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_lock_15-2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel9.7.noarch.rpm pgdg 2.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_lock_15-2.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-3PGDG.rhel9.8.noarch.rpm pgdg 1.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_lock_15-1.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-1PGDG.rhel9.noarch.rpm pgdg 1.0 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_lock_15-1.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_lock_15-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_lock_15-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_lock_15-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_lock_15-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_lock_15-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_lock_15-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-2PGDG.rhel10.noarch.rpm pgdg 1.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_lock_15-1.0-2PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel10.3.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_lock_15-2.0-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_lock_15-2.0-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-2PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_lock_15-2.0-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel10.2.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_lock_15-2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-2.0-1PGDG.rhel10.1.noarch.rpm pgdg 2.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_lock_15-2.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-3PGDG.rhel10.2.noarch.rpm pgdg 1.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_lock_15-1.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_dbms_lock_15 pg_dbms_lock_15-1.0-2PGDG.rhel10.noarch.rpm pgdg 1.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_lock_15-1.0-2PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb pigsty 2.0 8.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~noble_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-dbms-lock postgresql-15-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb pigsty 2.0 8.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-lock/postgresql-15-pg-dbms-lock_2.0-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_dbms_lock` 扩展的 DEB 包：

```bash
pig build pkg pg_dbms_lock         # 构建 DEB 包
```


## 安装

您可以直接安装 `pg_dbms_lock` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_dbms_lock
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_dbms_lock -v 19  # PG 19
pig ext install -y pg_dbms_lock -v 18  # PG 18
pig ext install -y pg_dbms_lock -v 17  # PG 17
pig ext install -y pg_dbms_lock -v 16  # PG 16
pig ext install -y pg_dbms_lock -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_dbms_lock_19       # PG 19
dnf install -y pg_dbms_lock_18       # PG 18
dnf install -y pg_dbms_lock_17       # PG 17
dnf install -y pg_dbms_lock_16       # PG 16
dnf install -y pg_dbms_lock_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-dbms-lock   # PG 19
apt install -y postgresql-18-pg-dbms-lock   # PG 18
apt install -y postgresql-17-pg-dbms-lock   # PG 17
apt install -y postgresql-16-pg-dbms-lock   # PG 16
apt install -y postgresql-15-pg-dbms-lock   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_dbms_lock" CASCADE;  -- 依赖: pg_background
```




## 用法

> [pg_dbms_lock: 为 PostgreSQL 添加 Oracle DBMS_LOCK 完整兼容的扩展](https://github.com/HexaCluster/pg_dbms_lock)

使用 PostgreSQL 咨询锁模拟 Oracle DBMS_LOCK 行为。

### 启用

```sql
CREATE EXTENSION pg_dbms_lock;
```

### ALLOCATE_UNIQUE

为命名锁分配唯一锁标识符：

```sql
DO $$
DECLARE
    lockhandle varchar;
BEGIN
    CALL dbms_lock.allocate_unique(
        lockname => 'printer_lock',
        lockhandle => lockhandle
    );
    RAISE NOTICE 'Handle: %', lockhandle;
END;
$$;
```

### REQUEST

以指定模式请求锁（Exclusive=6，Shared=4）：

```sql
DO $$
DECLARE
    lock_res int;
BEGIN
    lock_res := dbms_lock.request(
        id => 123,
        lockmode => 6,           -- 排他锁
        timeout => 300,
        release_on_commit => false
    );
    IF lock_res <> 0 THEN
        RAISE EXCEPTION 'Lock request failed: %', lock_res;
    END IF;
END;
$$;
```

返回值：0=成功，1=超时，3=参数错误，4=已持有锁，5=非法句柄。

### RELEASE

显式释放之前获取的锁：

```sql
DO $$
DECLARE
    lock_res int;
BEGIN
    lock_res := dbms_lock.release(id => 123);
    IF lock_res <> 0 THEN
        RAISE EXCEPTION 'Release failed: %', lock_res;
    END IF;
END;
$$;
```

### SLEEP

暂停会话指定时长：

```sql
CALL dbms_lock.sleep(0.70);  -- 休眠 0.7 秒
```

### 完整示例

```sql
DO $$
DECLARE
    lock_res int;
    printer_lockhandle varchar;
BEGIN
    CALL dbms_lock.allocate_unique('printer_lock', printer_lockhandle);
    lock_res := dbms_lock.request(lockhandle => printer_lockhandle, lockmode => 6, timeout => 5);
    IF lock_res <> 0 THEN
        RAISE EXCEPTION 'REQUEST failed: %', lock_res;
    END IF;
    -- 在此执行排他操作
    lock_res := dbms_lock.release(lockhandle => printer_lockhandle);
END;
$$;
```
