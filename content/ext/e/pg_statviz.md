---
title: "pg_statviz"
linkTitle: "pg_statviz"
description: "采集 PostgreSQL 统计快照，用于时序分析与可视化"
weight: 6090
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/vyruss/pg_statviz">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">vyruss/pg_statviz</div>
    <div class="ext-card__desc">https://github.com/vyruss/pg_statviz</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_statviz-1.2.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_statviz-1.2.1.tar.gz</div>
    <div class="ext-card__desc">pg_statviz-1.2.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_statviz`**](/ext/e/pg_statviz) | `1.2` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6090  | [**`pg_statviz`**](/ext/e/pg_statviz) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgstatviz` |
{.ext-table .wide .expand}

| **相关扩展** | [`plpgsql`](/ext/e/plpgsql) [`pgmonitor`](/ext/e/pgmonitor) [`timescaledb`](/ext/e/timescaledb) [`pg_stl`](/ext/e/pg_stl) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> No CLI; excluded from default groups.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_statviz` | `plpgsql` |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_statviz_extension_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-statviz` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 3 | AVAIL PIGSTY 1.2.1 5 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 3 | AVAIL PIGSTY 1.2.1 5 |
| el9.x86_64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 8 | AVAIL PIGSTY 1.2.1 10 |
| el9.aarch64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 8 | AVAIL PIGSTY 1.2.1 10 |
| el10.x86_64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 11 | AVAIL PIGSTY 1.2.1 8 | AVAIL PIGSTY 1.2.1 12 | AVAIL PIGSTY 1.2.1 12 |
| el10.aarch64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 9 | AVAIL PIGSTY 1.2.1 7 | AVAIL PIGSTY 1.2.1 10 | AVAIL PIGSTY 1.2.1 10 |
| d12.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| d12.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| d13.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| d13.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u22.x86_64 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 |
| u22.aarch64 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 |
| u24.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u24.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u26.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u26.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.2.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-0.9-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.2.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm pgdg 0.5 11.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm pgdg 0.4 11.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm pgdg 0.5 11.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm pgdg 0.4 11.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm pgdg 0.5 11.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm pgdg 0.4 11.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm pgdg 0.5 11.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm pgdg 0.4 11.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.2.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_statviz` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_statviz         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_statviz` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_statviz
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_statviz -v 19  # PG 19
pig ext install -y pg_statviz -v 18  # PG 18
pig ext install -y pg_statviz -v 17  # PG 17
pig ext install -y pg_statviz -v 16  # PG 16
pig ext install -y pg_statviz -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_statviz_extension_19       # PG 19
dnf install -y pg_statviz_extension_18       # PG 18
dnf install -y pg_statviz_extension_17       # PG 17
dnf install -y pg_statviz_extension_16       # PG 16
dnf install -y pg_statviz_extension_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-statviz   # PG 19
apt install -y postgresql-18-statviz   # PG 18
apt install -y postgresql-17-statviz   # PG 17
apt install -y postgresql-16-statviz   # PG 16
apt install -y postgresql-15-statviz   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_statviz" CASCADE;  -- 依赖: plpgsql
```

## 用法

来源：

- [pg_statviz v1.2.1 发行说明](https://github.com/vyruss/pg_statviz/releases/tag/v1.2.1)
- [pg_statviz v1.2.1 README](https://github.com/vyruss/pg_statviz/blob/v1.2.1/README.md)
- [pg_statviz v1.2 安装 SQL](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pg_statviz--1.2.sql)
- [pg_statviz v1.1 至 v1.2 升级 SQL](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pg_statviz--1.1--1.2.sql)
- [pg_statviz v1.2 控制文件](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pg_statviz.control)
- [pg_statviz v1.2 元数据](https://github.com/vyruss/pg_statviz/blob/v1.2.1/META.json)
- [pg_statviz v1.2.1 Python 软件包元数据](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pyproject.toml)
- [pg_statviz v1.2.1 AI 服务商实现](https://github.com/vyruss/pg_statviz/blob/v1.2.1/src/pg_statviz/libs/ai.py)
- [正式 PGXN v1.2.0 分发](https://pgxn.org/dist/pg_statviz/1.2.0/README.html)

`pg_statviz` v1.2（PGXN 分发版本为 1.2.0）由一个纯 SQL 与 PL/pgSQL 的统计快照扩展和一个单独安装的 Python 可视化工具组成。扩展把 PostgreSQL 的累积及动态统计保存在固定的 `pgstatviz` 模式中；工具读取选定时间范围，并生成图表或可选的 AI 辅助 HTML 报告。它要求 PostgreSQL 13 或以上版本，支持到 PostgreSQL 19，不需要 `shared_preload_libraries`，也无需重启。工具要求 Python 3.11 或以上版本。

### 采集并保留快照

由管理员安装扩展，然后让专用采集角色继承 `pg_monitor`，再通过 cron 或其他外部作业运行器定期调用 `pgstatviz.snapshot()`。

```sql
CREATE EXTENSION pg_statviz;

GRANT pg_monitor TO stats_collector;

SELECT pgstatviz.snapshot();

DELETE FROM pgstatviz.snapshots
WHERE snapshot_tstamp < CURRENT_DATE - 90;
```

删除父表行会级联删除相应样本；`pgstatviz.delete_snapshots()` 则会截断全部历史。应根据需要观测的最短事件与相应表增长量选择采集间隔和保留窗口；PostgreSQL 原始计数器是累积值且可能独立重置，因此应分析带时间戳的增量，不能把存储值直接当作速率。

### 存储数据与版本边界

主要关系包括 `pgstatviz.snapshots`、`pgstatviz.blocking`、`pgstatviz.buf`、`pgstatviz.conf`、`pgstatviz.conn`、`pgstatviz.db`、`pgstatviz.io`、`pgstatviz.lock`、`pgstatviz.repl`、`pgstatviz.slru`、`pgstatviz.wait` 和 `pgstatviz.wal`。样本会包含配置值、连接用户名与时长、复制应用及槽名称、等待、阻塞锁与普通锁、I/O、数据库计数器和 WAL 计数器。应把这些表、转储、图表与报告作为运维数据加以保护。

配置只在发生变化时保存，因此 `pgstatviz.conf` 不一定对应每次快照都有一行。PostgreSQL 14 及以上版本采集 `pg_stat_wal`，PostgreSQL 16 及以上版本采集 `pg_stat_io`，并单独处理 PostgreSQL 18 基于字节的字段。版本 1.2 还会记录 PostgreSQL 19 的 `wal_fpi_bytes`，并在相应设置存在时采集 PostgreSQL 18/19 新增的 I/O 工作进程、有效 WAL 级别与 autovacuum 评分设置。较早的受支持版本仍会创建这些表，但会跳过不可用的采集器与设置。

扩展把快照表标记为可感知扩展的转储对象，因此可以用 `pg_dump` 搬迁历史，但仍需主动限制保留量与备份大小。

### 可视化时间范围

可视化工具需要单独安装，并接受常规 libpq 连接选项。`analyze` 命令会运行全部分析模块；只需要较窄的报告时，可以选择 `blocking`、`conn`、`io`、`wait` 和 `wal` 等单个模块。v1.2 的 `blocking` 模块通过基于 `pg_blocking_pids()` 的快照，按锁类型汇总被阻塞与阻塞其他会话的数量，因此同时包含软阻塞与硬锁冲突。

```bash
pip install pg_statviz

pg_statviz analyze \
  -h /var/run/postgresql -d mydb -U stats_reader \
  -D 2026-08-01T00:00 2026-08-02T00:00 \
  -O /srv/pg_statviz/reports
```

应限制数据库凭据与报告目录的访问权限。可视化角色只需读取已采集模式，不需要采集或删除快照的权限。

### 权限边界

v1.2 安装 SQL 会向 `pg_monitor` 的所有成员授予模式使用权、函数执行权，以及全部 `pgstatviz` 表上的 `SELECT`、`INSERT`、`DELETE` 与 `TRUNCATE`。因此，该成员身份同时允许采集快照，并能通过 `pgstatviz.delete_snapshots()` 删除全部历史；它并不是只读可视化角色。

如果必须分离采集、可视化和保留管理，应在安装后修订默认授权，只向专用角色授予所需函数与表权限。扩展升级后应再次检查这些授权。

### 升级到 v1.2

安装 v1.2 扩展文件后，需要在每个已经安装 `pg_statviz` 的数据库中执行升级：

```sql
ALTER EXTENSION pg_statviz UPDATE TO '1.2';
```

v1.1 至 v1.2 的迁移会添加 `pgstatviz.blocking` 与 `pgstatviz.wal.wal_fpi_bytes`，替换快照函数，向 `pg_monitor` 授予新表权限，并把该表标记为可感知扩展的转储对象。只替换软件包文件不会应用这些数据库变更。升级前应备份运维历史，并检查任何假定 v1.1 模式结构的外部报告或恢复流程能否处理新增表和字段。

### 可选 AI 与云端数据审查

普通图表生成不会请求 LLM。AI 模式需要可选的 `pg_statviz[ai]` 依赖，并显式使用 `--ai` 参数。Claude 是默认云服务商并读取 `ANTHROPIC_API_KEY`；Gemini 读取 `GOOGLE_API_KEY`；OpenAI 或 OpenAI 兼容端点读取 `OPENAI_API_KEY`，并可通过 `OPENAI_BASE_URL` 重定向；`--ai local` 使用本地 Ollama 服务。当前默认模型为 `claude-sonnet-5`、`gemini-3.7-flash`、`gpt-5.6-luna` 与 `gemma4:e4b`；`OPENAI_MODEL` 可以覆盖 OpenAI 兼容模型。这些只是实现默认值，并不保证服务商账户或本地运行时会持续提供相应模型。

```bash
pip install 'pg_statviz[ai]'

pg_statviz analyze \
  -h /var/run/postgresql -d mydb -U stats_reader \
  -D 2026-08-01T00:00 2026-08-02T00:00 \
  -O /srv/pg_statviz/reports \
  --ai gemini
```

使用云服务商时，请求可能包含图表图像和汇总时间序列，以及采集到的 PostgreSQL 版本、主库/备库角色、主机名、相关配置值、确定性检查结果、用户或角色名称和复制标识符。应把这视为一次明确的运维数据导出：审查服务商保留与区域政策，缩小所选时间范围，保护生成的 HTML 与 PNG 文件，并使用获准的出站路径。提示词中的数据封装可以降低提示注入风险，但不提供机密性或授权能力，也不能替代服务商治理。

### 1.2.1 配套工具修复

源码标签 1.2.1 保持 SQL/控制文件版本 1.2，以及 Python 包元数据版本 1.2。与 1.2 相比，唯一的代码变化是本地 Ollama 客户端兼容修复：ollama-python 低于 0.5.0 或无法读取版本元数据时，工具省略 `think` 参数。安装更新后的工具即可解决这个失败；不需要在 1.2 之外再执行 SQL 扩展升级。
