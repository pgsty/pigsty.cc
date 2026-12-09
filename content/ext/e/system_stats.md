---
title: "system_stats"
linkTitle: "system_stats"
description: "PostgreSQL 的系统统计函数"
weight: 6420
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/system_stats">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">EnterpriseDB/system_stats</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/system_stats</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/system_stats-4.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">system_stats-4.1.tar.gz</div>
    <div class="ext-card__desc">system_stats-4.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`system_stats`**](/ext/e/system_stats) | `4.1` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6420  | [**`system_stats`**](/ext/e/system_stats) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgnodemx`](/ext/e/pgnodemx) [`pg_stat_kcache`](/ext/e/pg_stat_kcache) [`pgmeminfo`](/ext/e/pgmeminfo) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pgmonitor`](/ext/e/pgmonitor) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pgsentinel`](/ext/e/pgsentinel) [`pgexporter_ext`](/ext/e/pgexporter_ext) [`pg_statvfs`](/ext/e/pg_statvfs) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG RPM and PIGSTY DEB package/source version 4.1 cover PostgreSQL 14-18; SQL/control version is 4.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `4.1` | {{< pgvers "19,18,17,16,15" >}} | `system_stats` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.1` | {{< pgvers "19,18,17,16,15" >}} | `system_stats_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-system-stats` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.1 5 | AVAIL PGDG 4.1 5 | AVAIL PGDG 4.1 6 | AVAIL PGDG 4.1 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.1 5 | AVAIL PGDG 4.1 5 | AVAIL PGDG 4.1 6 | AVAIL PGDG 4.1 7 |
| el9.x86_64 | AVAIL PGDG 4.1 3 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 12 | AVAIL PGDG 4.1 13 |
| el9.aarch64 | AVAIL PGDG 4.1 3 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 12 | AVAIL PGDG 4.1 13 |
| el10.x86_64 | AVAIL PGDG 4.1 3 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 |
| el10.aarch64 | AVAIL PGDG 4.1 3 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 | AVAIL PGDG 4.1 11 |
| d12.x86_64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| d12.aarch64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| d13.x86_64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| d13.aarch64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| u22.x86_64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| u22.aarch64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| u24.x86_64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| u24.aarch64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| u26.x86_64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
| u26.aarch64 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 | AVAIL PIGSTY 4.1 1 |
@ el9.x86_64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel9.9.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/system_stats_19-4.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel9.8.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/system_stats_19-4.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel9.7.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/system_stats_19-4.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel9.9.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/system_stats_19-4.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel9.8.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/system_stats_19-4.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel9.7.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/system_stats_19-4.1-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel10.3.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/system_stats_19-4.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel10.2.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/system_stats_19-4.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel10.1.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/system_stats_19-4.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel10.3.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/system_stats_19-4.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel10.2.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/system_stats_19-4.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 system_stats_19 system_stats_19-4.1-5PGDG.rhel10.1.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/system_stats_19-4.1-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~bookworm_amd64.deb pigsty 4.1 67.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~bookworm_arm64.deb pigsty 4.1 66.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~trixie_amd64.deb pigsty 4.1 67.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~trixie_arm64.deb pigsty 4.1 66.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~jammy_amd64.deb pigsty 4.1 70.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~jammy_arm64.deb pigsty 4.1 70.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~noble_amd64.deb pigsty 4.1 70.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~noble_arm64.deb pigsty 4.1 69.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~resolute_amd64.deb pigsty 4.1 70.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-system-stats postgresql-19-system-stats_4.1-1PGSTY~resolute_arm64.deb pigsty 4.1 69.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-19-system-stats_4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel8.10.x86_64.rpm pgdg 4.1 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/system_stats_18-4.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.1 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/system_stats_18-4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/system_stats_18-4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 3.2.1 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/system_stats_18-3.2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 system_stats_18 system_stats_18-3.2-2PGDG.rhel8.x86_64.rpm pgdg 3.2 28.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/system_stats_18-3.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel8.10.aarch64.rpm pgdg 4.1 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/system_stats_18-4.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/system_stats_18-4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/system_stats_18-4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 3.2.1 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/system_stats_18-3.2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 system_stats_18 system_stats_18-3.2-2PGDG.rhel8.aarch64.rpm pgdg 3.2 28.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/system_stats_18-3.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel9.9.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel9.8.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel9.7.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 4.1 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.1 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-3.2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel9.6.x86_64.rpm pgdg 3.2.1 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-3.2.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 system_stats_18 system_stats_18-3.2-2PGDG.rhel9.x86_64.rpm pgdg 3.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/system_stats_18-3.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel9.9.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel9.8.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel9.7.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 4.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.1 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 3.2.1 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-3.2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel9.6.aarch64.rpm pgdg 3.2.1 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-3.2.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 system_stats_18 system_stats_18-3.2-2PGDG.rhel9.aarch64.rpm pgdg 3.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/system_stats_18-3.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel10.3.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel10.2.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel10.1.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.1 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 3.2.1 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-3.2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel10.0.x86_64.rpm pgdg 3.2.1 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-3.2.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 system_stats_18 system_stats_18-3.2-2PGDG.rhel10.x86_64.rpm pgdg 3.2 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/system_stats_18-3.2-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel10.3.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel10.2.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.1-5PGDG.rhel10.1.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-3.2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-3.2.1-1PGDG.rhel10.0.aarch64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-3.2.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 system_stats_18 system_stats_18-3.2-2PGDG.rhel10.aarch64.rpm pgdg 3.2 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/system_stats_18-3.2-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~bookworm_amd64.deb pigsty 4.1 67.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~bookworm_arm64.deb pigsty 4.1 66.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~trixie_amd64.deb pigsty 4.1 67.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~trixie_arm64.deb pigsty 4.1 66.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~jammy_amd64.deb pigsty 4.1 70.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~jammy_arm64.deb pigsty 4.1 70.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~noble_amd64.deb pigsty 4.1 70.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~noble_arm64.deb pigsty 4.1 69.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~resolute_amd64.deb pigsty 4.1 70.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-system-stats postgresql-18-system-stats_4.1-1PGSTY~resolute_arm64.deb pigsty 4.1 69.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-18-system-stats_4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel8.10.x86_64.rpm pgdg 4.1 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/system_stats_17-4.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.1 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/system_stats_17-4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/system_stats_17-4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 3.2.1 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/system_stats_17-3.2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 system_stats_17 system_stats_17-3.2-1PGDG.rhel8.x86_64.rpm pgdg 3.2 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/system_stats_17-3.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel8.10.aarch64.rpm pgdg 4.1 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/system_stats_17-4.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/system_stats_17-4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/system_stats_17-4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 3.2.1 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/system_stats_17-3.2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 system_stats_17 system_stats_17-3.2-1PGDG.rhel8.aarch64.rpm pgdg 3.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/system_stats_17-3.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel9.9.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel9.8.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel9.7.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 4.1 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.1 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-3.2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel9.6.x86_64.rpm pgdg 3.2.1 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-3.2.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 system_stats_17 system_stats_17-3.2-1PGDG.rhel9.x86_64.rpm pgdg 3.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/system_stats_17-3.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel9.9.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel9.8.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel9.7.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 4.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.1 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 3.2.1 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-3.2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel9.6.aarch64.rpm pgdg 3.2.1 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-3.2.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 system_stats_17 system_stats_17-3.2-1PGDG.rhel9.aarch64.rpm pgdg 3.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/system_stats_17-3.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel10.3.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel10.2.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel10.1.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 4.1 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.1 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 3.2.1 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-3.2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel10.0.x86_64.rpm pgdg 3.2.1 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-3.2.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 system_stats_17 system_stats_17-3.2-2PGDG.rhel10.x86_64.rpm pgdg 3.2 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/system_stats_17-3.2-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel10.3.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel10.2.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.1-5PGDG.rhel10.1.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-3.2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-3.2.1-1PGDG.rhel10.0.aarch64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-3.2.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 system_stats_17 system_stats_17-3.2-2PGDG.rhel10.aarch64.rpm pgdg 3.2 28.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/system_stats_17-3.2-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~bookworm_amd64.deb pigsty 4.1 67.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~bookworm_arm64.deb pigsty 4.1 66.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~trixie_amd64.deb pigsty 4.1 67.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~trixie_arm64.deb pigsty 4.1 66.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~jammy_amd64.deb pigsty 4.1 77.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~jammy_arm64.deb pigsty 4.1 77.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~noble_amd64.deb pigsty 4.1 70.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~noble_arm64.deb pigsty 4.1 69.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~resolute_amd64.deb pigsty 4.1 70.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-system-stats postgresql-17-system-stats_4.1-1PGSTY~resolute_arm64.deb pigsty 4.1 69.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-17-system-stats_4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel8.10.x86_64.rpm pgdg 4.1 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/system_stats_16-4.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.1 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/system_stats_16-4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/system_stats_16-4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 3.2.1 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/system_stats_16-3.2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 system_stats_16 system_stats_16-3.2-1PGDG.rhel8.x86_64.rpm pgdg 3.2 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/system_stats_16-3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 system_stats_16 system_stats_16-2.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/system_stats_16-2.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel8.10.aarch64.rpm pgdg 4.1 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/system_stats_16-4.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/system_stats_16-4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/system_stats_16-4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 3.2.1 29.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/system_stats_16-3.2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 system_stats_16 system_stats_16-3.2-1PGDG.rhel8.aarch64.rpm pgdg 3.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/system_stats_16-3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 system_stats_16 system_stats_16-2.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/system_stats_16-2.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel9.9.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel9.8.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel9.7.x86_64.rpm pgdg 4.1 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 4.1 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.1 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-3.2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel9.6.x86_64.rpm pgdg 3.2.1 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-3.2.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-3.2-1PGDG.rhel9.x86_64.rpm pgdg 3.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 system_stats_16 system_stats_16-2.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/system_stats_16-2.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel9.9.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel9.8.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel9.7.aarch64.rpm pgdg 4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 4.1 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.1 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-3.2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel9.6.aarch64.rpm pgdg 3.2.1 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-3.2.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-3.2-1PGDG.rhel9.aarch64.rpm pgdg 3.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 system_stats_16 system_stats_16-2.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/system_stats_16-2.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel10.3.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel10.2.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel10.1.x86_64.rpm pgdg 4.1 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 4.1 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.1 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.1 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 3.2.1 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-3.2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel10.0.x86_64.rpm pgdg 3.2.1 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-3.2.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 system_stats_16 system_stats_16-3.2-2PGDG.rhel10.x86_64.rpm pgdg 3.2 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/system_stats_16-3.2-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel10.3.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel10.2.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.1-5PGDG.rhel10.1.aarch64.rpm pgdg 4.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-3.2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-3.2.1-1PGDG.rhel10.0.aarch64.rpm pgdg 3.2.1 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-3.2.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 system_stats_16 system_stats_16-3.2-2PGDG.rhel10.aarch64.rpm pgdg 3.2 28.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/system_stats_16-3.2-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~bookworm_amd64.deb pigsty 4.1 67.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~bookworm_arm64.deb pigsty 4.1 66.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~trixie_amd64.deb pigsty 4.1 67.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~trixie_arm64.deb pigsty 4.1 66.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~jammy_amd64.deb pigsty 4.1 77.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~jammy_arm64.deb pigsty 4.1 77.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~noble_amd64.deb pigsty 4.1 70.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~noble_arm64.deb pigsty 4.1 69.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~resolute_amd64.deb pigsty 4.1 69.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-system-stats postgresql-16-system-stats_4.1-1PGSTY~resolute_arm64.deb pigsty 4.1 69.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-16-system-stats_4.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel8.10.x86_64.rpm pgdg 4.1 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/system_stats_15-4.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.1 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/system_stats_15-4.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.0 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/system_stats_15-4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 3.2.1 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/system_stats_15-3.2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 system_stats_15 system_stats_15-3.2-1PGDG.rhel8.x86_64.rpm pgdg 3.2 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/system_stats_15-3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 system_stats_15 system_stats_15-2.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1 28.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/system_stats_15-2.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 system_stats_15 system_stats_15-1.0-2.rhel8.x86_64.rpm pgdg 1.0 74.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/system_stats_15-1.0-2.rhel8.x86_64.rpm
@ el8.aarch64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel8.10.aarch64.rpm pgdg 4.1 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/system_stats_15-4.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.1 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/system_stats_15-4.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.0 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/system_stats_15-4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 3.2.1 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/system_stats_15-3.2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 system_stats_15 system_stats_15-3.2-1PGDG.rhel8.aarch64.rpm pgdg 3.2 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/system_stats_15-3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 system_stats_15 system_stats_15-2.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/system_stats_15-2.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 system_stats_15 system_stats_15-1.0-2.rhel8.aarch64.rpm pgdg 1.0 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/system_stats_15-1.0-2.rhel8.aarch64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel9.9.x86_64.rpm pgdg 4.1 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel9.8.x86_64.rpm pgdg 4.1 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel9.7.x86_64.rpm pgdg 4.1 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 4.1 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel9.7.x86_64.rpm pgdg 4.1 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel9.6.x86_64.rpm pgdg 4.1 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 4.0 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 4.0 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel9.7.x86_64.rpm pgdg 3.2.1 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-3.2.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel9.6.x86_64.rpm pgdg 3.2.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-3.2.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-3.2-1PGDG.rhel9.x86_64.rpm pgdg 3.2 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-2.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-2.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 system_stats_15 system_stats_15-1.0-2.rhel9.x86_64.rpm pgdg 1.0 76.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/system_stats_15-1.0-2.rhel9.x86_64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel9.9.aarch64.rpm pgdg 4.1 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel9.8.aarch64.rpm pgdg 4.1 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel9.7.aarch64.rpm pgdg 4.1 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 4.1 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel9.7.aarch64.rpm pgdg 4.1 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel9.6.aarch64.rpm pgdg 4.1 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 4.0 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 4.0 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel9.7.aarch64.rpm pgdg 3.2.1 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-3.2.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel9.6.aarch64.rpm pgdg 3.2.1 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-3.2.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-3.2-1PGDG.rhel9.aarch64.rpm pgdg 3.2 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-2.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-2.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 system_stats_15 system_stats_15-1.0-2.rhel9.aarch64.rpm pgdg 1.0 75.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/system_stats_15-1.0-2.rhel9.aarch64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel10.3.x86_64.rpm pgdg 4.1 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel10.2.x86_64.rpm pgdg 4.1 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel10.1.x86_64.rpm pgdg 4.1 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 4.1 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel10.1.x86_64.rpm pgdg 4.1 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel10.0.x86_64.rpm pgdg 4.1 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 4.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 4.0 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel10.1.x86_64.rpm pgdg 3.2.1 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-3.2.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel10.0.x86_64.rpm pgdg 3.2.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-3.2.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 system_stats_15 system_stats_15-3.2-2PGDG.rhel10.x86_64.rpm pgdg 3.2 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/system_stats_15-3.2-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel10.3.aarch64.rpm pgdg 4.1 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel10.2.aarch64.rpm pgdg 4.1 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.1-5PGDG.rhel10.1.aarch64.rpm pgdg 4.1 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 4.1 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.1 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.1 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.0 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.0 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel10.1.aarch64.rpm pgdg 3.2.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-3.2.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-3.2.1-1PGDG.rhel10.0.aarch64.rpm pgdg 3.2.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-3.2.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 system_stats_15 system_stats_15-3.2-2PGDG.rhel10.aarch64.rpm pgdg 3.2 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/system_stats_15-3.2-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~bookworm_amd64.deb pigsty 4.1 68.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~bookworm_arm64.deb pigsty 4.1 67.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~trixie_amd64.deb pigsty 4.1 68.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~trixie_arm64.deb pigsty 4.1 67.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~jammy_amd64.deb pigsty 4.1 79.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~jammy_arm64.deb pigsty 4.1 79.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~noble_amd64.deb pigsty 4.1 71.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~noble_arm64.deb pigsty 4.1 71.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~resolute_amd64.deb pigsty 4.1 71.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-system-stats postgresql-15-system-stats_4.1-1PGSTY~resolute_arm64.deb pigsty 4.1 70.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/s/system-stats/postgresql-15-system-stats_4.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `system_stats` 扩展的 RPM / DEB 包：

```bash
pig build pkg system_stats         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `system_stats` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install system_stats
```

```bash {tab="pig" value="pig"}
pig ext install -y system_stats -v 19  # PG 19
pig ext install -y system_stats -v 18  # PG 18
pig ext install -y system_stats -v 17  # PG 17
pig ext install -y system_stats -v 16  # PG 16
pig ext install -y system_stats -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y system_stats_19       # PG 19
dnf install -y system_stats_18       # PG 18
dnf install -y system_stats_17       # PG 17
dnf install -y system_stats_16       # PG 16
dnf install -y system_stats_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-system-stats   # PG 19
apt install -y postgresql-18-system-stats   # PG 18
apt install -y postgresql-17-system-stats   # PG 17
apt install -y postgresql-16-system-stats   # PG 16
apt install -y postgresql-15-system-stats   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "system_stats";
```




## 用法

来源：[README](https://github.com/EnterpriseDB/system_stats/blob/master/README.md), [Release v4.0](https://github.com/EnterpriseDB/system_stats/releases/tag/v4.0), [SQL install script](https://github.com/EnterpriseDB/system_stats/blob/master/system_stats--4.0.sql)

`system_stats` 通过 SQL 函数暴露操作系统指标。它支持 Linux、macOS 和 Windows；对于当前平台没有意义的字段，会返回 `NULL`。

### 主要函数

```sql
CREATE EXTENSION system_stats;

SELECT * FROM pg_sys_os_info();
SELECT * FROM pg_sys_cpu_info();
SELECT * FROM pg_sys_cpu_usage_info();
SELECT * FROM pg_sys_memory_info();
SELECT * FROM pg_sys_io_analysis_info();
SELECT * FROM pg_sys_disk_info();
SELECT * FROM pg_sys_load_avg_info();
SELECT * FROM pg_sys_process_info();
SELECT * FROM pg_sys_network_info();
SELECT * FROM pg_sys_cpu_memory_by_process();
```

这些函数覆盖操作系统身份、CPU 清单与使用率、内存、块设备 I/O、磁盘、负载均值、进程数量、网络接口，以及各进程的 CPU 与内存使用情况。

### 访问控制

```sql
GRANT monitor_system_stats TO nagios;
GRANT EXECUTE ON FUNCTION pg_sys_os_info() TO pg_monitor;
```

- 扩展会创建 `monitor_system_stats` 角色，并把随扩展提供的函数执行权授予该角色。
- 函数会从 `PUBLIC` 撤销权限。

### 注意事项

- 删除扩展时，`monitor_system_stats` 角色不会自动删除。
- macOS 无法暴露其他用户所拥有进程的完整详情；这些行可能只包含 PID 和进程名。
- Pigsty 元数据跟踪 `system_stats` 4.0，覆盖 PostgreSQL 14-18；RPM 和 DEB 包名不同（`system_stats_$v` 与 `postgresql-$v-system-stats`）。
- 当前 v4.0 上游文档保留了相同的用户侧函数家族和安全模型；本次刷新主要是让名称、权限和平台说明与当前 README 和 SQL 脚本对齐。
