---
title: "hypopg"
linkTitle: "hypopg"
description: "假设索引，用于创建一个虚拟索引检验执行计划"
weight: 2790
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/HypoPG/hypopg">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">HypoPG/hypopg</div>
    <div class="ext-card__desc">https://github.com/HypoPG/hypopg</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`hypopg`**](/ext/e/hypopg) | `1.4.6` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2790  | [**`hypopg`**](/ext/e/hypopg) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`online_advisor`](/ext/e/online_advisor) [`pg_qualstats`](/ext/e/pg_qualstats) [`index_advisor`](/ext/e/index_advisor) [`pg_hint_plan`](/ext/e/pg_hint_plan) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`plan_filter`](/ext/e/plan_filter) [`pg_track_optimizer`](/ext/e/pg_track_optimizer) [`pg_strom`](/ext/e/pg_strom) [`pg_orca`](/ext/e/pg_orca) [`pg_regresql`](/ext/e/pg_regresql) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`index_advisor`](/ext/e/index_advisor) |
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.6` | {{< pgvers "19,18,17,16,15" >}} | `hypopg` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.6` | {{< pgvers "19,18,17,16,15" >}} | `hypopg_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.6` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-hypopg` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 7 | AVAIL PGDG 1.4.6 8 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 7 | AVAIL PGDG 1.4.6 8 |
| el9.x86_64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 13 | AVAIL PGDG 1.4.6 14 |
| el9.aarch64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 13 | AVAIL PGDG 1.4.6 14 |
| el10.x86_64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 |
| el10.aarch64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 |
| d12.x86_64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| d12.aarch64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| d13.x86_64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| d13.aarch64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| u22.x86_64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| u22.aarch64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| u24.x86_64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| u24.aarch64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| u26.x86_64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
| u26.aarch64 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 | AVAIL PGDG 1.4.6 3 |
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg12+1_amd64.deb pgdg 1.4.6 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 63.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg12+1_arm64.deb pgdg 1.4.6 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg13+1_amd64.deb pgdg 1.4.6 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg13+1_arm64.deb pgdg 1.4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb pgdg 1.4.6 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb pgdg 1.4.6 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb pgdg 1.4.6 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb pgdg 1.4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb pgdg 1.4.6 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb pgdg 1.4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel8.x86_64.rpm pgdg 1.4.2 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel8.aarch64.rpm pgdg 1.4.2 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel9.x86_64.rpm pgdg 1.4.2 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel9.aarch64.rpm pgdg 1.4.2 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel10.x86_64.rpm pgdg 1.4.2 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel10.aarch64.rpm pgdg 1.4.2 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg12+1_amd64.deb pgdg 1.4.6 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg12+1_arm64.deb pgdg 1.4.6 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg13+1_amd64.deb pgdg 1.4.6 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg13+1_arm64.deb pgdg 1.4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb pgdg 1.4.6 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb pgdg 1.4.6 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb pgdg 1.4.6 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb pgdg 1.4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb pgdg 1.4.6 64.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb pgdg 1.4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel8.x86_64.rpm pgdg 1.4.1 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.1-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel8.aarch64.rpm pgdg 1.4.1 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.1-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel9.x86_64.rpm pgdg 1.4.1 29.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.1-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel9.aarch64.rpm pgdg 1.4.1 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.1-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.1-3PGDG.rhel10.x86_64.rpm pgdg 1.4.1 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.1-3PGDG.rhel10.aarch64.rpm pgdg 1.4.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg12+1_amd64.deb pgdg 1.4.6 65.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg12+1_arm64.deb pgdg 1.4.6 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg13+1_amd64.deb pgdg 1.4.6 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg13+1_arm64.deb pgdg 1.4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb pgdg 1.4.6 80.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 78.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 78.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb pgdg 1.4.6 80.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb pgdg 1.4.6 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb pgdg 1.4.6 65.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb pgdg 1.4.6 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb pgdg 1.4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel8.x86_64.rpm pgdg 1.4.0 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel8.aarch64.rpm pgdg 1.4.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 28.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel9.x86_64.rpm pgdg 1.4.0 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 31.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel9.aarch64.rpm pgdg 1.4.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.1-3PGDG.rhel10.x86_64.rpm pgdg 1.4.1 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.1-3PGDG.rhel10.aarch64.rpm pgdg 1.4.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg12+1_amd64.deb pgdg 1.4.6 65.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 64.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg12+1_arm64.deb pgdg 1.4.6 65.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg13+1_amd64.deb pgdg 1.4.6 65.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg13+1_arm64.deb pgdg 1.4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb pgdg 1.4.6 80.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 78.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 78.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb pgdg 1.4.6 79.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 78.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb pgdg 1.4.6 65.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb pgdg 1.4.6 65.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb pgdg 1.4.6 64.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb pgdg 1.4.6 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.0-1.rhel8.x86_64.rpm pgdg 1.4.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.3.1-1.rhel8.x86_64.rpm pgdg 1.3.1 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.3.1-1.rhel8.x86_64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.0-1.rhel8.aarch64.rpm pgdg 1.4.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.3.1-1.rhel8.aarch64.rpm pgdg 1.3.1 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.3.1-1.rhel8.aarch64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.0-1.rhel9.x86_64.rpm pgdg 1.4.0 29.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.3.1-1.rhel9.x86_64.rpm pgdg 1.3.1 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.3.1-1.rhel9.x86_64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.0-1.rhel9.aarch64.rpm pgdg 1.4.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.3.1-1.rhel9.aarch64.rpm pgdg 1.3.1 76.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.3.1-1.rhel9.aarch64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.1-3PGDG.rhel10.x86_64.rpm pgdg 1.4.1 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.1-3PGDG.rhel10.aarch64.rpm pgdg 1.4.1 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg12+1_amd64.deb pgdg 1.4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 64.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg12+1_arm64.deb pgdg 1.4.6 65.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg13+1_amd64.deb pgdg 1.4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 64.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg13+1_arm64.deb pgdg 1.4.6 66.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb pgdg 1.4.6 80.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 79.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 78.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb pgdg 1.4.6 80.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 78.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb pgdg 1.4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb pgdg 1.4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 64.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb pgdg 1.4.6 64.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 63.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 63.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb pgdg 1.4.6 65.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.6-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 63.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 63.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `hypopg` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install hypopg
```

```bash {tab="pig" value="pig"}
pig ext install -y hypopg -v 19  # PG 19
pig ext install -y hypopg -v 18  # PG 18
pig ext install -y hypopg -v 17  # PG 17
pig ext install -y hypopg -v 16  # PG 16
pig ext install -y hypopg -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y hypopg_19       # PG 19
dnf install -y hypopg_18       # PG 18
dnf install -y hypopg_17       # PG 17
dnf install -y hypopg_16       # PG 16
dnf install -y hypopg_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-hypopg   # PG 19
apt install -y postgresql-18-hypopg   # PG 18
apt install -y postgresql-17-hypopg   # PG 17
apt install -y postgresql-16-hypopg   # PG 16
apt install -y postgresql-15-hypopg   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "hypopg";
```

## 用法

来源：

- [hypopg--1.4.5--1.4.6.sql](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/hypopg--1.4.5--1.4.6.sql)
- [HypoPG SQL](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/hypopg--1.4.6.sql)
- [README.md](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/README.md)
- [hypopg.control](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/hypopg.control)
- [CHANGELOG.md](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/CHANGELOG.md)


HypoPG 允许创建仅存在于当前会话中的假想（虚拟）索引，这些索引可被 `EXPLAIN`（不带 `ANALYZE`）在查询规划时考虑。这使得无需实际创建索引即可测试索引对查询的影响。

### 函数

| 函数 | 描述 |
|------|------|
| `hypopg_create_index(query text)` | 使用 CREATE INDEX 语法创建假想索引 |
| `hypopg_list_indexes` | 列出当前会话中的所有假想索引 |
| `hypopg_drop_index(oid)` | 通过 OID 删除特定假想索引 |
| `hypopg_reset()` | 删除所有假想索引 |
| `hypopg()` | 以类似 pg_index 的格式返回假想索引 |

### 工作流程

创建测试表并查看基线执行计划：

```sql
CREATE EXTENSION hypopg;
CREATE TABLE hypo AS SELECT id, 'line ' || id AS val FROM generate_series(1, 10000) id;
ANALYZE hypo;
EXPLAIN SELECT * FROM hypo WHERE id = 1;
-- Seq Scan on hypo (cost=0.00..170.00 rows=1 width=15)
```

创建假想索引：

```sql
SELECT * FROM hypopg_create_index('CREATE INDEX ON hypo (id)');
--  indexrelid |      indexname
-- ------------+----------------------
--       13543 | <13543>btree_hypo_id
```

查看使用假想索引后的执行计划：

```sql
EXPLAIN SELECT * FROM hypo WHERE id = 1;
-- Index Scan using <13543>btree_hypo_id on hypo (cost=0.04..8.06 rows=1 width=15)
```

列出和管理假想索引：

```sql
SELECT * FROM hypopg_list_indexes;
SELECT * FROM hypopg_drop_index(13543);
SELECT * FROM hypopg_reset();
```

### 限制

- 只有不带 `ANALYZE` 的 `EXPLAIN` 才会考虑假想索引
- 假想索引仅存在于当前后端会话中
- 其他并发连接不受影响
- 索引名称和部分 CREATE INDEX 选项会被忽略


### 1.4.4 与升级边界

上游 1.4.4 修复大 OID 下的假想索引名称、依赖对象失效、INCLUDE 列数量限制和 EXPLAIN 失败后的状态，并补充 PostgreSQL 19 兼容性修复。假想索引仍仅存在于单个后端，只影响不带 ANALYZE 的 EXPLAIN。请根据已安装版本使用对应的 SQL 升级路径。重连或重置后端可清除假想状态；上游发布不代表对应软件包已经提供。

### 1.4.5 修复

HypoPG 1.4.5 修复假想索引估算和涉及关系标识符的崩溃。发行包提供从 1.4.4 升级的 SQL 路径。假想状态与 EXPLAIN 测试应留在同一后端，不使用 ANALYZE。

### 升级到 1.4.6

使用 1.4.6 时，`DISCARD ALL` 也会清除当前会话的假想索引。本版修正了大小估算和访问检查。安装匹配的库与 SQL，重新连接仍使用旧库的会话，再从 1.4.5 执行 `ALTER EXTENSION hypopg UPDATE TO '1.4.6'`。使用该路径前应核对软件包版本。
