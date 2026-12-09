---
title: "pg_qualstats"
linkTitle: "pg_qualstats"
description: "收集有关 quals 的统计信息的扩展"
weight: 6250
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/powa-team/pg_qualstats">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">powa-team/pg_qualstats</div>
    <div class="ext-card__desc">https://github.com/powa-team/pg_qualstats</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_qualstats`**](/ext/e/pg_qualstats) | `2.1.4` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6250  | [**`pg_qualstats`**](/ext/e/pg_qualstats) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`online_advisor`](/ext/e/online_advisor) [`hypopg`](/ext/e/hypopg) [`index_advisor`](/ext/e/index_advisor) [`pg_hint_plan`](/ext/e/pg_hint_plan) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`plan_filter`](/ext/e/plan_filter) [`pg_relusage`](/ext/e/pg_relusage) [`pg_track_optimizer`](/ext/e/pg_track_optimizer) [`pg_regresql`](/ext/e/pg_regresql) [`pg_strom`](/ext/e/pg_strom) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_qualstats` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_qualstats_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.4` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-qualstats` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 5 | AVAIL PGDG 2.1.4 5 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 5 | AVAIL PGDG 2.1.4 5 |
| el9.x86_64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 9 | AVAIL PGDG 2.1.4 9 |
| el9.aarch64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 9 | AVAIL PGDG 2.1.4 9 |
| el10.x86_64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 |
| el10.aarch64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 | AVAIL PGDG 2.1.4 7 |
| d12.x86_64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| d12.aarch64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| d13.x86_64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| d13.aarch64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| u22.x86_64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| u22.aarch64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| u24.x86_64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| u24.aarch64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| u26.x86_64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
| u26.aarch64 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 | AVAIL PGDG 2.1.4 3 |
@ el9.x86_64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_qualstats_19-2.1.4-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_qualstats_19-2.1.4-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_qualstats_19-2.1.4-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_qualstats_19-2.1.4-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_qualstats_19-2.1.4-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_qualstats_19-2.1.4-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_qualstats_19-2.1.4-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_qualstats_19-2.1.4-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_qualstats_19-2.1.4-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_qualstats_19-2.1.4-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_qualstats_19-2.1.4-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_qualstats_19 pg_qualstats_19-2.1.4-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_qualstats_19-2.1.4-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb pgdg 2.1.4 55.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb pgdg 2.1.4 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb pgdg 2.1.4 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb pgdg 2.1.4 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb pgdg 2.1.4 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb pgdg 2.1.4 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb pgdg 2.1.4 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb pgdg 2.1.4 56.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb pgdg 2.1.4 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb pgdg 2.1.4 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb pgdg 2.1.4 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb pgdg 2.1.4 54.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb pgdg 2.1.4 54.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb pgdg 2.1.4 54.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb pgdg 2.1.4 54.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb pgdg 2.1.4 54.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb pgdg 2.1.4 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb pgdg 2.1.4 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb pgdg 2.1.4 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb pgdg 2.1.4 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb pgdg 2.1.4 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb pgdg 2.1.4 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb pgdg 2.1.4 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-qualstats postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb pgdg 2.1.4 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-19-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_qualstats_18-2.1.4-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 39.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_qualstats_18-2.1.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.2-1PGDG.rhel8.x86_64.rpm pgdg 2.1.2 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_qualstats_18-2.1.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_qualstats_18-2.1.4-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_qualstats_18-2.1.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.2-1PGDG.rhel8.aarch64.rpm pgdg 2.1.2 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_qualstats_18-2.1.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_qualstats_18-2.1.4-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_qualstats_18-2.1.4-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_qualstats_18-2.1.4-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_qualstats_18-2.1.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_qualstats_18-2.1.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.3 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_qualstats_18-2.1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.2-1PGDG.rhel9.x86_64.rpm pgdg 2.1.2 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_qualstats_18-2.1.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_qualstats_18-2.1.4-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_qualstats_18-2.1.4-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_qualstats_18-2.1.4-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_qualstats_18-2.1.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_qualstats_18-2.1.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.3 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_qualstats_18-2.1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.2-1PGDG.rhel9.aarch64.rpm pgdg 2.1.2 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_qualstats_18-2.1.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.4 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_qualstats_18-2.1.4-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_qualstats_18-2.1.4-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_qualstats_18-2.1.4-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_qualstats_18-2.1.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_qualstats_18-2.1.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.3 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_qualstats_18-2.1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_qualstats_18 pg_qualstats_18-2.1.2-1PGDG.rhel10.x86_64.rpm pgdg 2.1.2 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_qualstats_18-2.1.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_qualstats_18-2.1.4-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_qualstats_18-2.1.4-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_qualstats_18-2.1.4-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_qualstats_18-2.1.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.4-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_qualstats_18-2.1.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.3 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_qualstats_18-2.1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_qualstats_18 pg_qualstats_18-2.1.2-1PGDG.rhel10.aarch64.rpm pgdg 2.1.2 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_qualstats_18-2.1.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb pgdg 2.1.4 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb pgdg 2.1.4 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb pgdg 2.1.4 55.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb pgdg 2.1.4 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb pgdg 2.1.4 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb pgdg 2.1.4 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb pgdg 2.1.4 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb pgdg 2.1.4 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb pgdg 2.1.4 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb pgdg 2.1.4 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb pgdg 2.1.4 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb pgdg 2.1.4 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb pgdg 2.1.4 54.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb pgdg 2.1.4 54.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb pgdg 2.1.4 54.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb pgdg 2.1.4 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb pgdg 2.1.4 54.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb pgdg 2.1.4 54.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb pgdg 2.1.4 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb pgdg 2.1.4 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb pgdg 2.1.4 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb pgdg 2.1.4 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb pgdg 2.1.4 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb pgdg 2.1.4 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb pgdg 2.1.4 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-qualstats postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb pgdg 2.1.4 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-18-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_qualstats_17-2.1.4-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 39.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_qualstats_17-2.1.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1.1 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_qualstats_17-2.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_qualstats_17-2.1.4-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_qualstats_17-2.1.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1.1 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_qualstats_17-2.1.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_qualstats_17-2.1.4-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_qualstats_17-2.1.4-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_qualstats_17-2.1.4-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_qualstats_17-2.1.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_qualstats_17-2.1.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.3 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_qualstats_17-2.1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1.1 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_qualstats_17-2.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_qualstats_17-2.1.4-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_qualstats_17-2.1.4-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_qualstats_17-2.1.4-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_qualstats_17-2.1.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_qualstats_17-2.1.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.3 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_qualstats_17-2.1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1.1 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_qualstats_17-2.1.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_qualstats_17-2.1.4-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_qualstats_17-2.1.4-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_qualstats_17-2.1.4-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_qualstats_17-2.1.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_qualstats_17-2.1.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.3 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_qualstats_17-2.1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_qualstats_17 pg_qualstats_17-2.1.1-2PGDG.rhel10.x86_64.rpm pgdg 2.1.1 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_qualstats_17-2.1.1-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_qualstats_17-2.1.4-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_qualstats_17-2.1.4-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_qualstats_17-2.1.4-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_qualstats_17-2.1.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.4-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_qualstats_17-2.1.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.3 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_qualstats_17-2.1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_qualstats_17 pg_qualstats_17-2.1.1-2PGDG.rhel10.aarch64.rpm pgdg 2.1.1 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_qualstats_17-2.1.1-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb pgdg 2.1.4 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb pgdg 2.1.4 56.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb pgdg 2.1.4 55.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb pgdg 2.1.4 55.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb pgdg 2.1.4 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb pgdg 2.1.4 60.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb pgdg 2.1.4 60.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb pgdg 2.1.4 60.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb pgdg 2.1.4 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb pgdg 2.1.4 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb pgdg 2.1.4 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb pgdg 2.1.4 54.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb pgdg 2.1.4 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb pgdg 2.1.4 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb pgdg 2.1.4 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb pgdg 2.1.4 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb pgdg 2.1.4 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb pgdg 2.1.4 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-qualstats postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb pgdg 2.1.4 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-17-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_qualstats_16-2.1.4-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 39.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_qualstats_16-2.1.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1.1 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_qualstats_16-2.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.0-1PGDG.rhel8.x86_64.rpm pgdg 2.1.0 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_qualstats_16-2.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.0.4-3PGDG.rhel8.x86_64.rpm pgdg 2.0.4 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_qualstats_16-2.0.4-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_qualstats_16-2.1.4-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 38.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_qualstats_16-2.1.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1.1 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_qualstats_16-2.1.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.0-1PGDG.rhel8.aarch64.rpm pgdg 2.1.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_qualstats_16-2.1.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.0.4-3PGDG.rhel8.aarch64.rpm pgdg 2.0.4 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_qualstats_16-2.0.4-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.4-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.4-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.4-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.3 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1.1 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.0-1PGDG.rhel9.x86_64.rpm pgdg 2.1.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.0.4-3PGDG.rhel9.x86_64.rpm pgdg 2.0.4 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_qualstats_16-2.0.4-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.4-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.4-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.4-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.3 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1.1 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.0-1PGDG.rhel9.aarch64.rpm pgdg 2.1.0 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.1.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.0.4-3PGDG.rhel9.aarch64.rpm pgdg 2.0.4 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_qualstats_16-2.0.4-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.4 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_qualstats_16-2.1.4-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_qualstats_16-2.1.4-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_qualstats_16-2.1.4-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_qualstats_16-2.1.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_qualstats_16-2.1.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.3 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_qualstats_16-2.1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_qualstats_16 pg_qualstats_16-2.1.1-2PGDG.rhel10.x86_64.rpm pgdg 2.1.1 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_qualstats_16-2.1.1-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_qualstats_16-2.1.4-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_qualstats_16-2.1.4-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_qualstats_16-2.1.4-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_qualstats_16-2.1.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.4-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_qualstats_16-2.1.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.3 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_qualstats_16-2.1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_qualstats_16 pg_qualstats_16-2.1.1-2PGDG.rhel10.aarch64.rpm pgdg 2.1.1 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_qualstats_16-2.1.1-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb pgdg 2.1.4 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb pgdg 2.1.4 56.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb pgdg 2.1.4 56.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb pgdg 2.1.4 60.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb pgdg 2.1.4 60.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb pgdg 2.1.4 60.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb pgdg 2.1.4 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb pgdg 2.1.4 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb pgdg 2.1.4 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb pgdg 2.1.4 54.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb pgdg 2.1.4 54.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb pgdg 2.1.4 54.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb pgdg 2.1.4 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb pgdg 2.1.4 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb pgdg 2.1.4 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb pgdg 2.1.4 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-qualstats postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb pgdg 2.1.4 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-16-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_qualstats_15-2.1.4-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.4 39.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_qualstats_15-2.1.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.1-1PGDG.rhel8.x86_64.rpm pgdg 2.1.1 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_qualstats_15-2.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.0-1PGDG.rhel8.x86_64.rpm pgdg 2.1.0 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_qualstats_15-2.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.0.4-1.rhel8.x86_64.rpm pgdg 2.0.4 68.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_qualstats_15-2.0.4-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_qualstats_15-2.1.4-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.4 38.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_qualstats_15-2.1.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.1-1PGDG.rhel8.aarch64.rpm pgdg 2.1.1 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_qualstats_15-2.1.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.0-1PGDG.rhel8.aarch64.rpm pgdg 2.1.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_qualstats_15-2.1.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.0.4-1.rhel8.aarch64.rpm pgdg 2.0.4 66.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_qualstats_15-2.0.4-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.4-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.4-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.4-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.3 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.1-1PGDG.rhel9.x86_64.rpm pgdg 2.1.1 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.0-1PGDG.rhel9.x86_64.rpm pgdg 2.1.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.0.4-1.rhel9.x86_64.rpm pgdg 2.0.4 68.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_qualstats_15-2.0.4-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.4-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.4-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.4-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.3 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.1-1PGDG.rhel9.aarch64.rpm pgdg 2.1.1 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.0-1PGDG.rhel9.aarch64.rpm pgdg 2.1.0 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.1.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.0.4-1.rhel9.aarch64.rpm pgdg 2.0.4 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_qualstats_15-2.0.4-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.4 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_qualstats_15-2.1.4-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_qualstats_15-2.1.4-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_qualstats_15-2.1.4-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_qualstats_15-2.1.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_qualstats_15-2.1.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.3 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_qualstats_15-2.1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_qualstats_15 pg_qualstats_15-2.1.1-2PGDG.rhel10.x86_64.rpm pgdg 2.1.1 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_qualstats_15-2.1.1-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_qualstats_15-2.1.4-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_qualstats_15-2.1.4-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_qualstats_15-2.1.4-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_qualstats_15-2.1.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.4-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_qualstats_15-2.1.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.3 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_qualstats_15-2.1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_qualstats_15 pg_qualstats_15-2.1.1-2PGDG.rhel10.aarch64.rpm pgdg 2.1.1 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_qualstats_15-2.1.1-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb pgdg 2.1.4 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb pgdg 2.1.4 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb pgdg 2.1.4 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb pgdg 2.1.4 56.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb pgdg 2.1.4 55.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb pgdg 2.1.4 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb pgdg 2.1.4 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb pgdg 2.1.4 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb pgdg 2.1.4 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb pgdg 2.1.4 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb pgdg 2.1.4 60.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb pgdg 2.1.4 60.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb pgdg 2.1.4 60.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb pgdg 2.1.4 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb pgdg 2.1.4 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb pgdg 2.1.4 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb pgdg 2.1.4 54.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb pgdg 2.1.4 54.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb pgdg 2.1.4 54.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb pgdg 2.1.4 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb pgdg 2.1.4 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb pgdg 2.1.4 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb pgdg 2.1.4 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb pgdg 2.1.4 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb pgdg 2.1.4 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb pgdg 2.1.4 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb pgdg 2.1.4 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-qualstats postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb pgdg 2.1.4 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-qualstats/postgresql-15-pg-qualstats_2.1.4-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `pg_qualstats` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_qualstats
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_qualstats -v 19  # PG 19
pig ext install -y pg_qualstats -v 18  # PG 18
pig ext install -y pg_qualstats -v 17  # PG 17
pig ext install -y pg_qualstats -v 16  # PG 16
pig ext install -y pg_qualstats -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_qualstats_19       # PG 19
dnf install -y pg_qualstats_18       # PG 18
dnf install -y pg_qualstats_17       # PG 17
dnf install -y pg_qualstats_16       # PG 16
dnf install -y pg_qualstats_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-qualstats   # PG 19
apt install -y postgresql-18-pg-qualstats   # PG 18
apt install -y postgresql-17-pg-qualstats   # PG 17
apt install -y postgresql-16-pg-qualstats   # PG 16
apt install -y postgresql-15-pg-qualstats   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_qualstats'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_qualstats";
```




## 用法

> [pg_qualstats: PostgreSQL 谓词统计收集器](https://github.com/powa-team/pg_qualstats)

pg_qualstats 收集 `WHERE` 子句和 `JOIN` 条件中谓词的统计信息。它追踪哪些列被最频繁查询以及哪些列被一起查询，从而支持索引建议。

### 查看谓词统计

```sql
-- 当前数据库的原始谓词统计
SELECT * FROM pg_qualstats;

-- 人类可读的聚合形式
SELECT * FROM pg_qualstats_pretty;

-- 按属性聚合的统计
SELECT * FROM pg_qualstats_all;

-- 按查询聚合的谓词
SELECT * FROM pg_qualstats_by_query;
```

### 索引顾问

基于收集的谓词统计生成索引建议：

```sql
-- 建议索引（过滤行数 >1000 且选择率 >30% 的谓词）
SELECT v FROM json_array_elements(
    pg_qualstats_index_advisor(min_filter => 50)->'indexes') v;

-- 显示无法优化的谓词
SELECT v FROM json_array_elements(
    pg_qualstats_index_advisor(min_filter => 50)->'unoptimised') v;
```

### 实用函数

```sql
-- 获取 queryid 对应的存储查询文本
SELECT pg_qualstats_example_query(queryid);

-- 获取所有存储的查询文本
SELECT * FROM pg_qualstats_example_queries();

-- 重置所有统计信息
SELECT pg_qualstats_reset();
```

### 配置

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `pg_qualstats.enabled` | `true` | 启用/禁用收集 |
| `pg_qualstats.track_constants` | `true` | 追踪各个常量值 |
| `pg_qualstats.max` | 1000 | 最大追踪谓词数和查询文本数 |
| `pg_qualstats.resolve_oids` | `false` | 在查询时解析 OID（占用更多空间） |
| `pg_qualstats.track_pg_catalog` | `false` | 追踪 pg_catalog 对象上的谓词 |
| `pg_qualstats.sample_rate` | -1 | 查询采样比例（-1 = 自动：1/max_connections） |
