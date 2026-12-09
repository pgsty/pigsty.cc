---
title: "mimeo"
linkTitle: "mimeo"
description: "在PostgreSQL实例间进行表级复制"
weight: 9700
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/omniti-labs/mimeo">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">omniti-labs/mimeo</div>
    <div class="ext-card__desc">https://github.com/omniti-labs/mimeo</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/mimeo-1.5.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">mimeo-1.5.1.tar.gz</div>
    <div class="ext-card__desc">mimeo-1.5.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`mimeo`**](/ext/e/mimeo) | `1.5.1` | <a class="ext-badge ext-badge--cate etl" href="/ext/cate/etl">ETL</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9700  | [**`mimeo`**](/ext/e/mimeo) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`dblink`](/ext/e/dblink) [`pglogical`](/ext/e/pglogical) [`spock`](/ext/e/spock) [`db_migrator`](/ext/e/db_migrator) [`pgactive`](/ext/e/pgactive) [`postgres_fdw`](/ext/e/postgres_fdw) [`pgoutput`](/ext/e/pgoutput) [`pgclone`](/ext/e/pgclone) [`repmgr`](/ext/e/repmgr) [`pg_failover_slots`](/ext/e/pg_failover_slots) [`pgspider_ext`](/ext/e/pgspider_ext) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> name conflict with pg_partman


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#etl) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.5.1` | {{< pgvers "19,18,17,16,15" >}} | `mimeo` | `dblink` |
| [**RPM**](/ext/rpm#etl) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.1` | {{< pgvers "19,18,17,16,15" >}} | `mimeo_$v` | - |
| [**DEB**](/ext/deb#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-mimeo` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 |
| el9.x86_64 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 |
| el9.aarch64 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 |
| el10.x86_64 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 |
| el10.aarch64 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 | AVAIL PIGSTY 1.5.1 1 |
| d12.x86_64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| d12.aarch64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| d13.x86_64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| d13.aarch64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| u22.x86_64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| u22.aarch64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| u24.x86_64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| u24.aarch64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| u26.x86_64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
| u26.aarch64 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 | AVAIL PGDG 1.5.1 3 |
@ el9.x86_64 19 mimeo_19 mimeo_19-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mimeo_19-1.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 mimeo_19 mimeo_19-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mimeo_19-1.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 mimeo_19 mimeo_19-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mimeo_19-1.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 mimeo_19 mimeo_19-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mimeo_19-1.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d13.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg13+1_all.deb
@ u22.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u24.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u26.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.x86_64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.aarch64 19 postgresql-19-mimeo postgresql-19-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-19-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ el8.x86_64 18 mimeo_18 mimeo_18-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mimeo_18-1.5.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 mimeo_18 mimeo_18-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mimeo_18-1.5.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 mimeo_18 mimeo_18-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mimeo_18-1.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 mimeo_18 mimeo_18-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mimeo_18-1.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 mimeo_18 mimeo_18-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mimeo_18-1.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 mimeo_18 mimeo_18-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mimeo_18-1.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d13.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg13+1_all.deb
@ u22.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u24.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u26.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.x86_64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.aarch64 18 postgresql-18-mimeo postgresql-18-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-18-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ el8.x86_64 17 mimeo_17 mimeo_17-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mimeo_17-1.5.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 mimeo_17 mimeo_17-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mimeo_17-1.5.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 mimeo_17 mimeo_17-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mimeo_17-1.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 mimeo_17 mimeo_17-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mimeo_17-1.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 mimeo_17 mimeo_17-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mimeo_17-1.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 mimeo_17 mimeo_17-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mimeo_17-1.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d13.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg13+1_all.deb
@ u22.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u24.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u26.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.x86_64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.aarch64 17 postgresql-17-mimeo postgresql-17-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-17-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ el8.x86_64 16 mimeo_16 mimeo_16-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mimeo_16-1.5.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 mimeo_16 mimeo_16-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mimeo_16-1.5.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 16 mimeo_16 mimeo_16-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mimeo_16-1.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 mimeo_16 mimeo_16-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mimeo_16-1.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 mimeo_16 mimeo_16-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mimeo_16-1.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 mimeo_16 mimeo_16-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mimeo_16-1.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d13.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg13+1_all.deb
@ u22.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u24.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u26.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.x86_64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.aarch64 16 postgresql-16-mimeo postgresql-16-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-16-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ el8.x86_64 15 mimeo_15 mimeo_15-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/mimeo_15-1.5.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 mimeo_15 mimeo_15-1.5.1-1PGSTY.el8.noarch.rpm pigsty 1.5.1 139.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/mimeo_15-1.5.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 15 mimeo_15 mimeo_15-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/mimeo_15-1.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 mimeo_15 mimeo_15-1.5.1-1PGSTY.el9.noarch.rpm pigsty 1.5.1 113.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/mimeo_15-1.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 mimeo_15 mimeo_15-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/mimeo_15-1.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 mimeo_15 mimeo_15-1.5.1-1PGSTY.el10.noarch.rpm pigsty 1.5.1 114.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/mimeo_15-1.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg12+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg12+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg12+2_all.deb
@ d12.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg12+1_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg12+1_all.deb
@ d13.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg13+1_all.deb pgdg 1.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg13+2_all.deb pgdg 1.5.1 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg13+2_all.deb
@ d13.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg13+1_all.deb pgdg 1.5.1 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg13+1_all.deb
@ u22.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg22.04+1_all.deb pgdg 1.5.1 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg22.04+2_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg22.04+2_all.deb
@ u22.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg22.04+1_all.deb pgdg 1.5.1 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg22.04+1_all.deb
@ u24.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg24.04+1_all.deb pgdg 1.5.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg24.04+2_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg24.04+2_all.deb
@ u24.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg24.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg24.04+1_all.deb
@ u26.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.x86_64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-21.pgdg26.04+1_all.deb pgdg 1.5.1 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-21.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg26.04+2_all.deb pgdg 1.5.1 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg26.04+2_all.deb
@ u26.aarch64 15 postgresql-15-mimeo postgresql-15-mimeo_1.5.1-20.pgdg26.04+1_all.deb pgdg 1.5.1 107.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/m/mimeo/postgresql-15-mimeo_1.5.1-20.pgdg26.04+1_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `mimeo` 扩展的 RPM 包：

```bash
pig build pkg mimeo         # 构建 RPM 包
```


## 安装

您可以直接安装 `mimeo` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install mimeo
```

```bash {tab="pig" value="pig"}
pig ext install -y mimeo -v 19  # PG 19
pig ext install -y mimeo -v 18  # PG 18
pig ext install -y mimeo -v 17  # PG 17
pig ext install -y mimeo -v 16  # PG 16
pig ext install -y mimeo -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y mimeo_19       # PG 19
dnf install -y mimeo_18       # PG 18
dnf install -y mimeo_17       # PG 17
dnf install -y mimeo_16       # PG 16
dnf install -y mimeo_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-mimeo   # PG 19
apt install -y postgresql-18-mimeo   # PG 18
apt install -y postgresql-17-mimeo   # PG 17
apt install -y postgresql-16-mimeo   # PG 16
apt install -y postgresql-15-mimeo   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "mimeo" CASCADE;  -- 依赖: dblink
```




## 用法

> [mimeo: PostgreSQL 实例之间专用的按表复制扩展](https://github.com/omniti-labs/mimeo)

提供 PostgreSQL 实例之间的按表复制，支持快照（全量复制）、增量（基于时间戳/ID）和 DML（插入/更新/删除）模式。

### 启用

```sql
CREATE SCHEMA mimeo;
CREATE EXTENSION mimeo SCHEMA mimeo;
```

需要 `dblink` 扩展。可选安装 `pg_jobmon` 用于监控。

### 设置数据源

```sql
-- 创建到源数据库的 dblink 连接
SELECT mimeo.dblink_mapping_create(
    p_mapping_name := 'source_db',
    p_data_source := 'host=sourcehost dbname=sourcedb user=replicator password=secret',
    p_superuser := true
);
```

### 快照复制（全表复制）

每次运行时复制整个源表：

```sql
SELECT mimeo.snapshot_maker(
    p_src_table := 'public.my_table',
    p_dblink_id := 1  -- 来自 dblink_mapping
);

-- 刷新快照
SELECT mimeo.refresh_snap('public.my_table');
```

### 增量复制（基于时间戳）

基于递增时间戳列复制行：

```sql
SELECT mimeo.inserter_maker(
    p_src_table := 'public.events',
    p_control := 'created_at',  -- 时间戳列
    p_dblink_id := 1
);

-- 增量刷新
SELECT mimeo.refresh_inserter('public.events');
```

对于有更新的表（不仅仅是插入）：

```sql
SELECT mimeo.updater_maker(
    p_src_table := 'public.orders',
    p_control := 'updated_at',
    p_dblink_id := 1
);

SELECT mimeo.refresh_updater('public.orders');
```

### DML 复制（插入/更新/删除）

通过源表上的触发器实现完整 DML 追踪：

```sql
SELECT mimeo.dml_maker(
    p_src_table := 'public.accounts',
    p_dblink_id := 1
);

SELECT mimeo.refresh_dml('public.accounts');
```

### 调度刷新

使用 `pg_jobmon` 或 cron 调度定期调用相应的 `refresh_*` 函数。

### 关键特性

- 三种复制模式：快照、增量、DML
- 按表复制（无需复制整个数据库）
- 在不同 PostgreSQL 版本之间工作
- 基于 `dblink` 实现跨数据库通信
