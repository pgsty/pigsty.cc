---
title: "pg_dbms_job"
linkTitle: "pg_dbms_job"
description: "添加 Oracle DBMS_JOB 兼容性支持的扩展"
weight: 9260
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/HexaCluster/pg_dbms_job">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">HexaCluster/pg_dbms_job</div>
    <div class="ext-card__desc">https://github.com/HexaCluster/pg_dbms_job</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_dbms_job-2.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_dbms_job-2.1.tar.gz</div>
    <div class="ext-card__desc">pg_dbms_job-2.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_dbms_job`**](/ext/e/pg_dbms_job) | `2.1.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9260  | [**`pg_dbms_job`**](/ext/e/pg_dbms_job) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `dbms_job` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_cron`](/ext/e/pg_cron) [`pg_task`](/ext/e/pg_task) [`pgagent`](/ext/e/pgagent) [`pg_dispatch`](/ext/e/pg_dispatch) [`pg_later`](/ext/e/pg_later) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`pg_dbms_lock`](/ext/e/pg_dbms_lock) [`pg_dbms_errlog`](/ext/e/pg_dbms_errlog) [`orafce`](/ext/e/orafce) [`pg_utl_smtp`](/ext/e/pg_utl_smtp) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Background worker; requires shared_preload_libraries=pg_dbms_job and restart. Worker connections also require valid database, user, and authentication settings.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `2.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_dbms_job` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_dbms_job_$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-dbms-job` | `libpq5` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 |
| el9.x86_64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| el9.aarch64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| el10.x86_64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| el10.aarch64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| d12.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| d12.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| d13.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| d13.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u22.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u22.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u24.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u24.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u26.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u26.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 46.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 49.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 48.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel8.x86_64.rpm pgdg 1.5 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-1.5-5PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel8.aarch64.rpm pgdg 1.5 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-1.5-5PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel9.x86_64.rpm pgdg 1.5 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-1.5-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel9.aarch64.rpm pgdg 1.5 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-1.5-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 46.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 49.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 48.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel8.x86_64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-1.5-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel8.aarch64.rpm pgdg 1.5 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-1.5-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel9.x86_64.rpm pgdg 1.5 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-1.5-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel9.aarch64.rpm pgdg 1.5 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-1.5-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 51.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 50.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel8.x86_64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-1.5-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel8.aarch64.rpm pgdg 1.5 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-1.5-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel9.x86_64.rpm pgdg 1.5 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-1.5-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel9.aarch64.rpm pgdg 1.5 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-1.5-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 51.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 50.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel8.x86_64.rpm pgdg 1.5 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-1.5-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel8.aarch64.rpm pgdg 1.5 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-1.5-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel9.x86_64.rpm pgdg 1.5 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-1.5-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel9.aarch64.rpm pgdg 1.5 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-1.5-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 51.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 50.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_dbms_job` 扩展的 DEB 包：

```bash
pig build pkg pg_dbms_job         # 构建 DEB 包
```


## 安装

您可以直接安装 `pg_dbms_job` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_dbms_job
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_dbms_job -v 19  # PG 19
pig ext install -y pg_dbms_job -v 18  # PG 18
pig ext install -y pg_dbms_job -v 17  # PG 17
pig ext install -y pg_dbms_job -v 16  # PG 16
pig ext install -y pg_dbms_job -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_dbms_job_19       # PG 19
dnf install -y pg_dbms_job_18       # PG 18
dnf install -y pg_dbms_job_17       # PG 17
dnf install -y pg_dbms_job_16       # PG 16
dnf install -y pg_dbms_job_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-dbms-job   # PG 19
apt install -y postgresql-18-pg-dbms-job   # PG 18
apt install -y postgresql-17-pg-dbms-job   # PG 17
apt install -y postgresql-16-pg-dbms-job   # PG 16
apt install -y postgresql-15-pg-dbms-job   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_dbms_job'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_dbms_job";
```

## 用法

来源：

- [README.md](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/README.md)
- [pg_dbms_job.control](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/pg_dbms_job.control)
- [sql/pg_dbms_job--2.1.0.sql](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/sql/pg_dbms_job--2.1.0.sql)
- [updates/pg_dbms_job--2.0.0--2.1.0.sql](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/updates/pg_dbms_job--2.0.0--2.1.0.sql)
- [ChangeLog](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/ChangeLog)

`pg_dbms_job` 2.1.0 通过类似 Oracle DBMS_JOB 的接口调度 SQL 与 PL/pgSQL 作业。上游文档要求 PostgreSQL 10 及以上版本。从 2.0 起，调度器改用 PostgreSQL 后台工作进程；旧的外部调度器命令不适用于本版。

### 启用调度器

安装匹配文件，保留其他必要的预加载项，并配置作业数据库和调度器角色：

```ini
shared_preload_libraries = 'pg_dbms_job'
pg_dbms_job.database = 'jobs'
pg_dbms_job.username = 'jobs_owner'
pg_dbms_job.job_queue_interval = 5
pg_dbms_job.job_queue_processes = 10
pg_dbms_job.naptime = 100
```

修改预加载设置后重启 PostgreSQL。在配置的数据库中，由超级用户安装固定且不可重定位的模式：

```sql
CREATE EXTENSION pg_dbms_job;
```

调度器角色必须拥有扩展表或具备超级用户权限，才能绕过其行级安全策略，并且必须能够通过 SET ROLE 切换为作业所有者。应为 libpq LISTEN/NOTIFY 连接配置认证，使用受保护的密码凭据，不宜广泛开放 trust。只向应用角色授予必要的模式、表与例程权限；安装 SQL 会撤销 PUBLIC 对作业接口的访问。

### 提交与检查作业

submit 入口是返回 bigint 作业 ID 的函数。作业文本会包装到 PL/pgSQL 块中，必须包含末尾分号。以下示例假定 public.accounts 表已经存在：

```sql
BEGIN;
SELECT dbms_job.submit(
  'ANALYZE public.accounts;',
  current_timestamp + interval '1 minute',
  'current_timestamp + ''1 day''::interval'
) AS job_id;
COMMIT;
SELECT * FROM dbms_job.all_jobs;
SELECT * FROM dbms_job.all_scheduler_job_run_details;
```

省略日期与间隔会请求在提交后立即异步执行。未来日期搭配 NULL 间隔会安排一次性作业。重复间隔是 SQL 文本，必须计算出未来时间戳。作业使用提交角色及保存的搜索路径运行，可见性受行级安全策略限制。提交成功不代表执行成功，应检查历史与失败记录。

### 管理作业

执行以下调用时，应使用实际返回的作业 ID：

```sql
CALL dbms_job.broken(12345, true);
CALL dbms_job.next_date(12345, current_timestamp + interval '1 hour');
CALL dbms_job.what(12345, 'ANALYZE public.accounts;');
CALL dbms_job.broken(12345, false);
CALL dbms_job.run(12345);
CALL dbms_job.remove(12345);
```

interval 与 change 过程可调整周期或多个作业属性。通知轮询使用以毫秒计的 naptime，后备队列轮询使用以秒计的 job_queue_interval。应结合 PostgreSQL 后台工作进程容量与负载配置 job_queue_processes。

### 升级到 2.1.0

2.1.0 修复了服务器继续运行时调度器被终止后的恢复行为。postmaster 可在工作进程重启间隔后重新启动调度器；关闭服务器时仍会正常停止。安装匹配的库与 SQL 文件，通过计划内服务器重启重新加载预加载库，再使用随附升级链：

```sql
ALTER EXTENSION pg_dbms_job UPDATE TO '2.1.0';
```

升级后应检查调度器活动与代表性作业，尤其是作业数据库曾被删除或调度器曾被终止的情况。
