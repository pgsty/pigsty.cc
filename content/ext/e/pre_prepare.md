---
title: "pre_prepare"
linkTitle: "pre_prepare"
description: "在服务端预先准备好PreparedStatement备用"
weight: 5170
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/dimitri/preprepare">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">dimitri/preprepare</div>
    <div class="ext-card__desc">https://github.com/dimitri/preprepare</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/preprepare-0.10.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">preprepare-0.10.tar.gz</div>
    <div class="ext-card__desc">preprepare-0.10.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`preprepare`**](/ext/e/pre_prepare) | `0.10` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5170  | [**`pre_prepare`**](/ext/e/pre_prepare) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_hint_plan`](/ext/e/pg_hint_plan) [`plan_filter`](/ext/e/plan_filter) [`pg_query_rewrite`](/ext/e/pg_query_rewrite) [`hypopg`](/ext/e/hypopg) [`pg_qualstats`](/ext/e/pg_qualstats) [`index_advisor`](/ext/e/index_advisor) [`online_advisor`](/ext/e/online_advisor) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`pg_kpart`](/ext/e/pg_kpart) [`pg_fsql`](/ext/e/pg_fsql) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `0.10` | {{< pgvers "19,18,17,16,15" >}} | `preprepare` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.10` | {{< pgvers "19,18,17,16,15" >}} | `preprepare_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.10` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-preprepare` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 |
| el9.x86_64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| el9.aarch64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| el10.x86_64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| el10.aarch64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| d12.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| d12.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| d13.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| d13.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u22.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u22.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u24.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u24.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u26.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u26.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
@ el9.x86_64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/preprepare_19-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/preprepare_19-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/preprepare_19-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/preprepare_19-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 preprepare_18 preprepare_18-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/preprepare_18-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 preprepare_18 preprepare_18-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/preprepare_18-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/preprepare_18-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/preprepare_18-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/preprepare_18-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/preprepare_18-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 preprepare_17 preprepare_17-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/preprepare_17-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 preprepare_17 preprepare_17-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/preprepare_17-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/preprepare_17-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/preprepare_17-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/preprepare_17-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/preprepare_17-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 preprepare_16 preprepare_16-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/preprepare_16-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 preprepare_16 preprepare_16-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/preprepare_16-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/preprepare_16-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/preprepare_16-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/preprepare_16-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/preprepare_16-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 preprepare_15 preprepare_15-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/preprepare_15-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 preprepare_15 preprepare_15-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/preprepare_15-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/preprepare_15-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/preprepare_15-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/preprepare_15-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/preprepare_15-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `preprepare` 扩展的 RPM 包：

```bash
pig build pkg preprepare         # 构建 RPM 包
```


## 安装

您可以直接安装 `preprepare` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install preprepare
```

```bash {tab="pig" value="pig"}
pig ext install -y preprepare -v 19  # PG 19
pig ext install -y preprepare -v 18  # PG 18
pig ext install -y preprepare -v 17  # PG 17
pig ext install -y preprepare -v 16  # PG 16
pig ext install -y preprepare -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y preprepare_19       # PG 19
dnf install -y preprepare_18       # PG 18
dnf install -y preprepare_17       # PG 17
dnf install -y preprepare_16       # PG 16
dnf install -y preprepare_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-preprepare   # PG 19
apt install -y postgresql-18-preprepare   # PG 18
apt install -y postgresql-17-preprepare   # PG 17
apt install -y postgresql-16-preprepare   # PG 16
apt install -y postgresql-15-preprepare   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pre_prepare";
```

## 用法

来源：

- [README](https://github.com/dimitri/preprepare/blob/v0.10/README.asciidoc)
- [Control](https://github.com/dimitri/preprepare/blob/v0.10/pre_prepare.control)
- [SQL](https://github.com/dimitri/preprepare/blob/v0.10/pre_prepare.sql)
- [C source](https://github.com/dimitri/preprepare/blob/v0.10/pre_prepare.c)
- [Makefile](https://github.com/dimitri/preprepare/blob/v0.10/Makefile)
- [v0.10 release](https://github.com/dimitri/preprepare/releases/tag/v0.10)

`pre_prepare` 在服务端预先准备 SQL 语句，让客户端通过 `EXECUTE` 重用。上游发行版 0.10 保留 SQL 扩展版本 0.4，并移除了 PostgreSQL 9.2 之前版本的支持。预备语句属于各自的后端会话。

### 配置

由超级用户创建扩展。显式调用函数无需预加载或重启。创建语句表，并授予需要使用它的调用者读取权限；表中保存完整的 `PREPARE` 语句。

```sql
CREATE EXTENSION pre_prepare;
CREATE SCHEMA preprepare;
CREATE TABLE preprepare.statements (name text PRIMARY KEY, statement text);
INSERT INTO preprepare.statements VALUES ('test', 'prepare test as select 1');
SET preprepare.relation = 'preprepare.statements';
SELECT prepare_all();
EXECUTE test;
```

### 函数

**`prepare_all()`** -- 从配置的关系中准备所有语句：

```sql
SELECT prepare_all();
```

**`prepare_all('schema.table')`** -- 从指定表准备语句：

```sql
SELECT prepare_all('public.expensive_planning');
```

**`discard()`** -- 类似 `DISCARD ALL` 但不执行 `DEALLOCATE ALL`（保留已准备的语句）：

```sql
SELECT discard();
```

### 配合 PgBouncer 使用

设置 `connect_query` 在每次服务器连接时自动准备：

```ini
[databases]
foo = port=5432 connect_query='SELECT prepare_all();'
```

避免使用 `DISCARD ALL` 作为 `reset_query`（它会释放已准备的语句）。

### 可选的连接初始化

若要在后端连接时准备语句，在 `local_preload_libraries` 中加入 `pre_prepare`，设置 `preprepare.relation`，并开启 `preprepare.at_init`。保留原有库列表，重新加载配置后对新会话生效。显式调用 `prepare_all` 不需要这条初始化路径。

初始化时若存储的语句有误，连接可能以 FATAL 错误失败。关闭 `preprepare.at_init` 并重新加载配置后再重试。只允许可信维护者修改语句表：模块会直接读取其中的 SQL，并以连接角色的权限准备语句。`discard` 会保留预备语句，但仍重置其他会话状态；将其用作连接池重置命令前应验证实际行为。
