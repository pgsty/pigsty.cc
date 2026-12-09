---
title: "pg_hint_plan"
linkTitle: "pg_hint_plan"
description: "添加强制指定执行计划的能力"
weight: 2780
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/ossc-db/pg_hint_plan">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">ossc-db/pg_hint_plan</div>
    <div class="ext-card__desc">https://github.com/ossc-db/pg_hint_plan</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_hint_plan-REL18_1_8_0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_hint_plan-REL18_1_8_0.tar.gz</div>
    <div class="ext-card__desc">pg_hint_plan-REL18_1_8_0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_hint_plan`**](/ext/e/pg_hint_plan) | `1.9.0` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2780  | [**`pg_hint_plan`**](/ext/e/pg_hint_plan) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `hint_plan` |
{.ext-table .wide .expand}

| **相关扩展** | [`hypopg`](/ext/e/hypopg) [`online_advisor`](/ext/e/online_advisor) [`pg_qualstats`](/ext/e/pg_qualstats) [`index_advisor`](/ext/e/index_advisor) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`plan_filter`](/ext/e/plan_filter) [`pg_strom`](/ext/e/pg_strom) [`pg_orca`](/ext/e/pg_orca) [`pg_regresql`](/ext/e/pg_regresql) [`pg_track_optimizer`](/ext/e/pg_track_optimizer) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> 1.9 is PG19-only.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.9.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_hint_plan` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.9.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_hint_plan_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.9.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-hint-plan` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 4 | AVAIL PGDG 1.6.3 5 | AVAIL PGDG 1.5.4 5 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 4 | AVAIL PGDG 1.6.3 5 | AVAIL PGDG 1.5.4 5 |
| el9.x86_64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 7 | AVAIL PGDG 1.7.2 8 | AVAIL PGDG 1.6.3 9 | AVAIL PGDG 1.5.4 9 |
| el9.aarch64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 7 | AVAIL PGDG 1.7.2 8 | AVAIL PGDG 1.6.3 9 | AVAIL PGDG 1.5.4 9 |
| el10.x86_64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 7 | AVAIL PGDG 1.7.2 8 | AVAIL PGDG 1.6.3 8 | AVAIL PGDG 1.5.4 8 |
| el10.aarch64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 7 | AVAIL PGDG 1.7.2 8 | AVAIL PGDG 1.6.3 8 | AVAIL PGDG 1.5.4 8 |
| d12.x86_64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| d12.aarch64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| d13.x86_64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| d13.aarch64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| u22.x86_64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| u22.aarch64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| u24.x86_64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| u24.aarch64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| u26.x86_64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
| u26.aarch64 | AVAIL PGDG 1.9.0 3 | AVAIL PGDG 1.8.1 3 | AVAIL PGDG 1.7.2 3 | AVAIL PGDG 1.6.3 3 | AVAIL PGDG 1.5.4 3 |
@ el9.x86_64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel9.9.x86_64.rpm pgdg 1.9.0 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_hint_plan_19-1.9.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel9.8.x86_64.rpm pgdg 1.9.0 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_hint_plan_19-1.9.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel9.7.x86_64.rpm pgdg 1.9.0 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_hint_plan_19-1.9.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel9.9.aarch64.rpm pgdg 1.9.0 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_hint_plan_19-1.9.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel9.8.aarch64.rpm pgdg 1.9.0 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_hint_plan_19-1.9.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel9.7.aarch64.rpm pgdg 1.9.0 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_hint_plan_19-1.9.0-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel10.3.x86_64.rpm pgdg 1.9.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_hint_plan_19-1.9.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel10.2.x86_64.rpm pgdg 1.9.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_hint_plan_19-1.9.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel10.1.x86_64.rpm pgdg 1.9.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_hint_plan_19-1.9.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel10.3.aarch64.rpm pgdg 1.9.0 50.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_hint_plan_19-1.9.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel10.2.aarch64.rpm pgdg 1.9.0 50.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_hint_plan_19-1.9.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_hint_plan_19 pg_hint_plan_19-1.9.0-2PGDG.rhel10.1.aarch64.rpm pgdg 1.9.0 50.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_hint_plan_19-1.9.0-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg12+1_amd64.deb pgdg 1.9.0 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+2_amd64.deb pgdg 1.9.0 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+1_amd64.deb pgdg 1.9.0 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg12+1_arm64.deb pgdg 1.9.0 112.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+2_arm64.deb pgdg 1.9.0 112.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+1_arm64.deb pgdg 1.9.0 112.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg13+1_amd64.deb pgdg 1.9.0 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+2_amd64.deb pgdg 1.9.0 116.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+1_amd64.deb pgdg 1.9.0 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg13+1_arm64.deb pgdg 1.9.0 112.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+2_arm64.deb pgdg 1.9.0 112.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+1_arm64.deb pgdg 1.9.0 112.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg22.04+1_amd64.deb pgdg 1.9.0 116.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+2_amd64.deb pgdg 1.9.0 116.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+1_amd64.deb pgdg 1.9.0 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg22.04+1_arm64.deb pgdg 1.9.0 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+2_arm64.deb pgdg 1.9.0 112.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+1_arm64.deb pgdg 1.9.0 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg24.04+1_amd64.deb pgdg 1.9.0 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+2_amd64.deb pgdg 1.9.0 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+1_amd64.deb pgdg 1.9.0 114.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg24.04+1_arm64.deb pgdg 1.9.0 111.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+2_arm64.deb pgdg 1.9.0 111.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+1_arm64.deb pgdg 1.9.0 111.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg26.04+1_amd64.deb pgdg 1.9.0 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+2_amd64.deb pgdg 1.9.0 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+1_amd64.deb pgdg 1.9.0 112.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-2.pgdg26.04+1_arm64.deb pgdg 1.9.0 110.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+2_arm64.deb pgdg 1.9.0 110.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-hint-plan postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+1_arm64.deb pgdg 1.9.0 110.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-19/postgresql-19-pg-hint-plan_1.9.0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel8.10.x86_64.rpm pgdg 1.8.1 58.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_hint_plan_18-1.8.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.1 57.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_hint_plan_18-1.8.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-1PGDG.rhel8.x86_64.rpm pgdg 1.8.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_hint_plan_18-1.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel8.10.aarch64.rpm pgdg 1.8.1 54.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_hint_plan_18-1.8.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.1 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_hint_plan_18-1.8.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-1PGDG.rhel8.aarch64.rpm pgdg 1.8.0 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_hint_plan_18-1.8.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel9.9.x86_64.rpm pgdg 1.8.1 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_hint_plan_18-1.8.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel9.8.x86_64.rpm pgdg 1.8.1 56.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_hint_plan_18-1.8.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel9.7.x86_64.rpm pgdg 1.8.1 56.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_hint_plan_18-1.8.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.1 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_hint_plan_18-1.8.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.1 56.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_hint_plan_18-1.8.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 54.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_hint_plan_18-1.8.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-1PGDG.rhel9.x86_64.rpm pgdg 1.8.0 54.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_hint_plan_18-1.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel9.9.aarch64.rpm pgdg 1.8.1 54.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_hint_plan_18-1.8.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel9.8.aarch64.rpm pgdg 1.8.1 54.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_hint_plan_18-1.8.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel9.7.aarch64.rpm pgdg 1.8.1 54.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_hint_plan_18-1.8.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.1 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_hint_plan_18-1.8.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.1 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_hint_plan_18-1.8.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_hint_plan_18-1.8.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-1PGDG.rhel9.aarch64.rpm pgdg 1.8.0 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_hint_plan_18-1.8.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel10.3.x86_64.rpm pgdg 1.8.1 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_hint_plan_18-1.8.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel10.2.x86_64.rpm pgdg 1.8.1 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_hint_plan_18-1.8.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel10.1.x86_64.rpm pgdg 1.8.1 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_hint_plan_18-1.8.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.1 56.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_hint_plan_18-1.8.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.1 56.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_hint_plan_18-1.8.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_hint_plan_18-1.8.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-1PGDG.rhel10.x86_64.rpm pgdg 1.8.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_hint_plan_18-1.8.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel10.3.aarch64.rpm pgdg 1.8.1 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_hint_plan_18-1.8.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel10.2.aarch64.rpm pgdg 1.8.1 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_hint_plan_18-1.8.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-2PGDG.rhel10.1.aarch64.rpm pgdg 1.8.1 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_hint_plan_18-1.8.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.1 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_hint_plan_18-1.8.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.1 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_hint_plan_18-1.8.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_hint_plan_18-1.8.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_hint_plan_18 pg_hint_plan_18-1.8.0-1PGDG.rhel10.aarch64.rpm pgdg 1.8.0 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_hint_plan_18-1.8.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+2_amd64.deb pgdg 1.8.1 131.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+1_amd64.deb pgdg 1.8.1 131.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg12+1_amd64.deb pgdg 1.8.0 132.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+2_arm64.deb pgdg 1.8.1 127.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+1_arm64.deb pgdg 1.8.1 127.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg12+1_arm64.deb pgdg 1.8.0 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+2_amd64.deb pgdg 1.8.1 132.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+1_amd64.deb pgdg 1.8.1 132.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg13+1_amd64.deb pgdg 1.8.0 133.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+2_arm64.deb pgdg 1.8.1 127.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+1_arm64.deb pgdg 1.8.1 127.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg13+1_arm64.deb pgdg 1.8.0 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+2_amd64.deb pgdg 1.8.1 132.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+1_amd64.deb pgdg 1.8.1 132.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg22.04+1_amd64.deb pgdg 1.8.0 133.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+2_arm64.deb pgdg 1.8.1 128.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+1_arm64.deb pgdg 1.8.1 128.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg22.04+1_arm64.deb pgdg 1.8.0 129.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+2_amd64.deb pgdg 1.8.1 130.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+1_amd64.deb pgdg 1.8.1 130.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg24.04+1_amd64.deb pgdg 1.8.0 131.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+2_arm64.deb pgdg 1.8.1 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+1_arm64.deb pgdg 1.8.1 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg24.04+1_arm64.deb pgdg 1.8.0 128.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+2_amd64.deb pgdg 1.8.1 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+1_amd64.deb pgdg 1.8.1 128.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg26.04+1_amd64.deb pgdg 1.8.0 130.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+2_arm64.deb pgdg 1.8.1 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+1_arm64.deb pgdg 1.8.1 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-hint-plan postgresql-18-pg-hint-plan_1.8.0-3.pgdg26.04+1_arm64.deb pgdg 1.8.0 126.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-18/postgresql-18-pg-hint-plan_1.8.0-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.7.2 55.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_hint_plan_17-1.7.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.7.2 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_hint_plan_17-1.7.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-1PGDG.rhel8.x86_64.rpm pgdg 1.7.1 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_hint_plan_17-1.7.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_hint_plan_17-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.7.2 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_hint_plan_17-1.7.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.7.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_hint_plan_17-1.7.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-1PGDG.rhel8.aarch64.rpm pgdg 1.7.1 50.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_hint_plan_17-1.7.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_hint_plan_17-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.7.2 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.7.2 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.7.2 54.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.2 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.7.2 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.1 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-1PGDG.rhel9.x86_64.rpm pgdg 1.7.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_hint_plan_17-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.7.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.7.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.7.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.7.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.1 51.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-1PGDG.rhel9.aarch64.rpm pgdg 1.7.1 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_hint_plan_17-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.7.2 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.7.2 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.7.2 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.2 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.7.2 54.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.1 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-1PGDG.rhel10.x86_64.rpm pgdg 1.7.1 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.0-3PGDG.rhel10.x86_64.rpm pgdg 1.7.0 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_hint_plan_17-1.7.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.7.2 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.7.2 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.7.2 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.7.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.1 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.1-1PGDG.rhel10.aarch64.rpm pgdg 1.7.1 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pg_hint_plan_17 pg_hint_plan_17-1.7.0-3PGDG.rhel10.aarch64.rpm pgdg 1.7.0 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_hint_plan_17-1.7.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+2_amd64.deb pgdg 1.7.2 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+1_amd64.deb pgdg 1.7.2 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg12+1_amd64.deb pgdg 1.7.1 128.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+2_arm64.deb pgdg 1.7.2 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+1_arm64.deb pgdg 1.7.2 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg12+1_arm64.deb pgdg 1.7.1 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+2_amd64.deb pgdg 1.7.2 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+1_amd64.deb pgdg 1.7.2 126.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg13+1_amd64.deb pgdg 1.7.1 128.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+2_arm64.deb pgdg 1.7.2 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+1_arm64.deb pgdg 1.7.2 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg13+1_arm64.deb pgdg 1.7.1 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+2_amd64.deb pgdg 1.7.2 139.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+1_amd64.deb pgdg 1.7.2 139.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg22.04+1_amd64.deb pgdg 1.7.1 140.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+2_arm64.deb pgdg 1.7.2 135.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+1_arm64.deb pgdg 1.7.2 135.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg22.04+1_arm64.deb pgdg 1.7.1 137.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+2_amd64.deb pgdg 1.7.2 125.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+1_amd64.deb pgdg 1.7.2 125.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg24.04+1_amd64.deb pgdg 1.7.1 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+2_arm64.deb pgdg 1.7.2 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+1_arm64.deb pgdg 1.7.2 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg24.04+1_arm64.deb pgdg 1.7.1 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+2_amd64.deb pgdg 1.7.2 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+1_amd64.deb pgdg 1.7.2 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg26.04+1_amd64.deb pgdg 1.7.1 125.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+2_arm64.deb pgdg 1.7.2 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+1_arm64.deb pgdg 1.7.2 120.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-hint-plan postgresql-17-pg-hint-plan_1.7.1-1.pgdg26.04+1_arm64.deb pgdg 1.7.1 121.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-17/postgresql-17-pg-hint-plan_1.7.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel8.10.x86_64.rpm pgdg 1.6.3 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_hint_plan_16-1.6.3-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.3 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_hint_plan_16-1.6.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-1PGDG.rhel8.x86_64.rpm pgdg 1.6.2 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_hint_plan_16-1.6.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.1-1PGDG.rhel8.x86_64.rpm pgdg 1.6.1 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_hint_plan_16-1.6.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_hint_plan_16-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel8.10.aarch64.rpm pgdg 1.6.3 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_hint_plan_16-1.6.3-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.3 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_hint_plan_16-1.6.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-1PGDG.rhel8.aarch64.rpm pgdg 1.6.2 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_hint_plan_16-1.6.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.1-1PGDG.rhel8.aarch64.rpm pgdg 1.6.1 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_hint_plan_16-1.6.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 40.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_hint_plan_16-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel9.9.x86_64.rpm pgdg 1.6.3 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.3-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel9.8.x86_64.rpm pgdg 1.6.3 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.3-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel9.7.x86_64.rpm pgdg 1.6.3 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.3-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.6.3 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.3 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-5PGDG.rhel9.8.x86_64.rpm pgdg 1.6.2 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-1PGDG.rhel9.x86_64.rpm pgdg 1.6.2 46.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.1-1PGDG.rhel9.x86_64.rpm pgdg 1.6.1 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_hint_plan_16-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel9.9.aarch64.rpm pgdg 1.6.3 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.3-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel9.8.aarch64.rpm pgdg 1.6.3 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.3-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel9.7.aarch64.rpm pgdg 1.6.3 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.3-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.6.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-5PGDG.rhel9.8.aarch64.rpm pgdg 1.6.2 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-1PGDG.rhel9.aarch64.rpm pgdg 1.6.2 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.1-1PGDG.rhel9.aarch64.rpm pgdg 1.6.1 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_hint_plan_16-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel10.3.x86_64.rpm pgdg 1.6.3 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.3-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel10.2.x86_64.rpm pgdg 1.6.3 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.3-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel10.1.x86_64.rpm pgdg 1.6.3 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.3-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.6.3 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.3 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-5PGDG.rhel10.2.x86_64.rpm pgdg 1.6.2 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-1PGDG.rhel10.x86_64.rpm pgdg 1.6.2 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.2-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.1-3PGDG.rhel10.x86_64.rpm pgdg 1.6.1 46.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_hint_plan_16-1.6.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel10.3.aarch64.rpm pgdg 1.6.3 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.3-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel10.2.aarch64.rpm pgdg 1.6.3 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-2PGDG.rhel10.1.aarch64.rpm pgdg 1.6.3 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.3-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.6.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-5PGDG.rhel10.2.aarch64.rpm pgdg 1.6.2 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.2-1PGDG.rhel10.aarch64.rpm pgdg 1.6.2 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_hint_plan_16 pg_hint_plan_16-1.6.1-3PGDG.rhel10.aarch64.rpm pgdg 1.6.1 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_hint_plan_16-1.6.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+2_amd64.deb pgdg 1.6.3 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+1_amd64.deb pgdg 1.6.3 104.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg12+1_amd64.deb pgdg 1.6.2 104.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+2_arm64.deb pgdg 1.6.3 101.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+1_arm64.deb pgdg 1.6.3 101.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg12+1_arm64.deb pgdg 1.6.2 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+2_amd64.deb pgdg 1.6.3 105.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+1_amd64.deb pgdg 1.6.3 105.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg13+1_amd64.deb pgdg 1.6.2 104.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+2_arm64.deb pgdg 1.6.3 102.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+1_arm64.deb pgdg 1.6.3 102.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg13+1_arm64.deb pgdg 1.6.2 101.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+2_amd64.deb pgdg 1.6.3 117.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+1_amd64.deb pgdg 1.6.3 117.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg22.04+1_amd64.deb pgdg 1.6.2 117.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+2_arm64.deb pgdg 1.6.3 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+1_arm64.deb pgdg 1.6.3 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg22.04+1_arm64.deb pgdg 1.6.2 114.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+2_amd64.deb pgdg 1.6.3 104.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+1_amd64.deb pgdg 1.6.3 104.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg24.04+1_amd64.deb pgdg 1.6.2 104.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+2_arm64.deb pgdg 1.6.3 102.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+1_arm64.deb pgdg 1.6.3 102.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg24.04+1_arm64.deb pgdg 1.6.2 101.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+2_amd64.deb pgdg 1.6.3 103.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+1_amd64.deb pgdg 1.6.3 103.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg26.04+1_amd64.deb pgdg 1.6.2 103.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+2_arm64.deb pgdg 1.6.3 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+1_arm64.deb pgdg 1.6.3 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-hint-plan postgresql-16-pg-hint-plan_1.6.2-1.pgdg26.04+1_arm64.deb pgdg 1.6.2 100.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-16/postgresql-16-pg-hint-plan_1.6.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.4 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_hint_plan_15-1.5.4-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.4 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_hint_plan_15-1.5.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-1PGDG.rhel8.x86_64.rpm pgdg 1.5.3 45.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_hint_plan_15-1.5.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.2-1PGDG.rhel8.x86_64.rpm pgdg 1.5.2 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_hint_plan_15-1.5.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.1-1PGDG.rhel8.x86_64.rpm pgdg 1.5.1 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_hint_plan_15-1.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.4 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_hint_plan_15-1.5.4-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.4 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_hint_plan_15-1.5.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-1PGDG.rhel8.aarch64.rpm pgdg 1.5.3 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_hint_plan_15-1.5.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.2-1PGDG.rhel8.aarch64.rpm pgdg 1.5.2 41.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_hint_plan_15-1.5.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.1-1PGDG.rhel8.aarch64.rpm pgdg 1.5.1 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_hint_plan_15-1.5.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.4 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.4-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.4 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.4-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.4 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.4-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.4 47.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.4 47.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-5PGDG.rhel9.8.x86_64.rpm pgdg 1.5.3 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-1PGDG.rhel9.x86_64.rpm pgdg 1.5.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.2-1PGDG.rhel9.x86_64.rpm pgdg 1.5.2 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.1-1PGDG.rhel9.x86_64.rpm pgdg 1.5.1 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_hint_plan_15-1.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.4 46.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.4-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.4 46.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.4-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.4 46.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.4-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.4 46.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.4 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-5PGDG.rhel9.8.aarch64.rpm pgdg 1.5.3 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-1PGDG.rhel9.aarch64.rpm pgdg 1.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.2-1PGDG.rhel9.aarch64.rpm pgdg 1.5.2 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.1-1PGDG.rhel9.aarch64.rpm pgdg 1.5.1 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_hint_plan_15-1.5.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.4 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.4-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.4 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.4-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.4 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.4-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.4 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.4 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-5PGDG.rhel10.2.x86_64.rpm pgdg 1.5.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-1PGDG.rhel10.x86_64.rpm pgdg 1.5.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.2-3PGDG.rhel10.x86_64.rpm pgdg 1.5.2 46.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_hint_plan_15-1.5.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.4 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.4-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.4 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.4-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.4 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.4-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.4 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.4 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-5PGDG.rhel10.2.aarch64.rpm pgdg 1.5.3 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.3-1PGDG.rhel10.aarch64.rpm pgdg 1.5.3 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_hint_plan_15 pg_hint_plan_15-1.5.2-3PGDG.rhel10.aarch64.rpm pgdg 1.5.2 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_hint_plan_15-1.5.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+2_amd64.deb pgdg 1.5.4 104.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+1_amd64.deb pgdg 1.5.4 104.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg12+1_amd64.deb pgdg 1.5.3 104.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+2_arm64.deb pgdg 1.5.4 101.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+1_arm64.deb pgdg 1.5.4 101.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg12+1_arm64.deb pgdg 1.5.3 101.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+2_amd64.deb pgdg 1.5.4 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+1_amd64.deb pgdg 1.5.4 104.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg13+1_amd64.deb pgdg 1.5.3 104.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+2_arm64.deb pgdg 1.5.4 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+1_arm64.deb pgdg 1.5.4 101.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg13+1_arm64.deb pgdg 1.5.3 101.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+2_amd64.deb pgdg 1.5.4 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+1_amd64.deb pgdg 1.5.4 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg22.04+1_amd64.deb pgdg 1.5.3 117.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+2_arm64.deb pgdg 1.5.4 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+1_arm64.deb pgdg 1.5.4 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg22.04+1_arm64.deb pgdg 1.5.3 114.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+2_amd64.deb pgdg 1.5.4 104.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+1_amd64.deb pgdg 1.5.4 104.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg24.04+1_amd64.deb pgdg 1.5.3 104.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+2_arm64.deb pgdg 1.5.4 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+1_arm64.deb pgdg 1.5.4 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg24.04+1_arm64.deb pgdg 1.5.3 101.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+2_amd64.deb pgdg 1.5.4 103.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+1_amd64.deb pgdg 1.5.4 103.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg26.04+1_amd64.deb pgdg 1.5.3 103.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+2_arm64.deb pgdg 1.5.4 99.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+1_arm64.deb pgdg 1.5.4 99.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.4-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-hint-plan postgresql-15-pg-hint-plan_1.5.3-1.pgdg26.04+1_arm64.deb pgdg 1.5.3 99.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-hint-plan-15/postgresql-15-pg-hint-plan_1.5.3-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `pg_hint_plan` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_hint_plan
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_hint_plan -v 19  # PG 19
pig ext install -y pg_hint_plan -v 18  # PG 18
pig ext install -y pg_hint_plan -v 17  # PG 17
pig ext install -y pg_hint_plan -v 16  # PG 16
pig ext install -y pg_hint_plan -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_hint_plan_19       # PG 19
dnf install -y pg_hint_plan_18       # PG 18
dnf install -y pg_hint_plan_17       # PG 17
dnf install -y pg_hint_plan_16       # PG 16
dnf install -y pg_hint_plan_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-hint-plan   # PG 19
apt install -y postgresql-18-pg-hint-plan   # PG 18
apt install -y postgresql-17-pg-hint-plan   # PG 17
apt install -y postgresql-16-pg-hint-plan   # PG 16
apt install -y postgresql-15-pg-hint-plan   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_hint_plan'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_hint_plan";
```

## 用法

来源：

- [PG18 1.8.1 发布](https://github.com/ossc-db/pg_hint_plan/releases/tag/REL18_1_8_1)
- [PG17 1.7.2 发布](https://github.com/ossc-db/pg_hint_plan/releases/tag/REL17_1_7_2)
- [PG16 1.6.3 发布](https://github.com/ossc-db/pg_hint_plan/releases/tag/REL16_1_6_3)
- [PG15 1.5.4 发布](https://github.com/ossc-db/pg_hint_plan/releases/tag/REL15_1_5_4)
- [PG14 1.4.5 发布](https://github.com/ossc-db/pg_hint_plan/releases/tag/REL14_1_4_5)
- [提示列表](https://github.com/ossc-db/pg_hint_plan/blob/master/docs/hint_list.md)
- [安装与要求](https://github.com/ossc-db/pg_hint_plan/blob/master/docs/installation.md)


`pg_hint_plan` 通过 SQL 注释提示覆盖 PostgreSQL 查询规划器的决策，允许你强制指定扫描方法、连接策略和连接顺序。

### 提示语法

提示嵌入在以 `/*+` 开头、`*/` 结尾的 SQL 注释中：

```sql
/*+
  HashJoin(a b)
  SeqScan(a)
*/
SELECT *
FROM pgbench_branches b
JOIN pgbench_accounts a ON b.bid = a.bid
ORDER BY a.aid;
```

### 扫描方法提示

| 提示 | 描述 |
|------|------|
| `SeqScan(table)` | 强制顺序扫描 |
| `IndexScan(table [index...])` | 强制索引扫描（可选限定特定索引） |
| `IndexOnlyScan(table [index...])` | 强制仅索引扫描 |
| `BitmapScan(table [index...])` | 强制位图扫描 |
| `TidScan(table)` | 强制 TID 扫描 |
| `NoSeqScan(table)` | 禁止顺序扫描 |
| `NoIndexScan(table)` | 禁止索引扫描和仅索引扫描 |
| `NoIndexOnlyScan(table)` | 禁止仅索引扫描 |
| `NoBitmapScan(table)` | 禁止位图扫描 |
| `NoTidScan(table)` | 禁止 TID 扫描 |
| `IndexScanRegexp(table [regexp...])` | 使用正则表达式匹配索引名的强制索引扫描 |
| `DisableIndex(table index...)` | 在规划期间禁用特定索引 |
{.wide .expand}

### 连接方法提示

| 提示 | 描述 |
|------|------|
| `NestLoop(t1 t2 [t3...])` | 强制嵌套循环连接 |
| `HashJoin(t1 t2 [t3...])` | 强制哈希连接 |
| `MergeJoin(t1 t2 [t3...])` | 强制归并连接 |
| `NoNestLoop(t1 t2 [t3...])` | 禁止嵌套循环连接 |
| `NoHashJoin(t1 t2 [t3...])` | 禁止哈希连接 |
| `NoMergeJoin(t1 t2 [t3...])` | 禁止归并连接 |
| `Memoize(t1 t2 [t3...])` | 允许缓存内层结果 |
| `NoMemoize(t1 t2 [t3...])` | 禁止缓存 |

### 连接顺序提示

```sql
-- Simple left-deep join order
/*+ Leading(a b c) */

-- Explicit join tree with nesting
/*+ Leading((a (b c))) */
```

### 行数修正

```sql
/*+ Rows(a b #100) */    -- Set to absolute number
/*+ Rows(a b +100) */    -- Add to estimate
/*+ Rows(a b -100) */    -- Subtract from estimate
/*+ Rows(a b *2.0) */    -- Multiply estimate
```

### 并行查询控制

```sql
/*+ Parallel(table 4 hard) */   -- Force 4 parallel workers
/*+ Parallel(table 0 hard) */   -- Disable parallelism
```

### GUC 参数覆盖

```sql
/*+ Set(random_page_cost 1.0) Set(seq_page_cost 1.0) */
SELECT * FROM my_table WHERE id = 42;
```

### GUC 配置

| 参数 | 描述 | 默认值 |
|------|------|--------|
| `pg_hint_plan.enable_hint` | 全局启用或禁用提示 | on |
| `pg_hint_plan.enable_hint_table` | 启用基于查询的提示表 | off |
| `pg_hint_plan.debug_print` | 打印已应用提示的调试信息 | off |
| `pg_hint_plan.parse_messages` | 提示解析消息的日志级别 | INFO |
| `pg_hint_plan.message_level` | 调试消息的日志级别 | LOG |

### 加载与 PostgreSQL 版本分支

1.9.0 要求 PostgreSQL 19。PG18 使用 1.8.1，PG17 使用 1.7.2，PG16 使用 1.6.3，PG15 使用 1.5.4，PG14 使用 1.4.5；不能把 PG19 构建安装到旧版服务器。

`LOAD 'pg_hint_plan'` 可直接在当前会话启用提示，无需 CREATE EXTENSION。全局预加载需要重启。使用提示表时，还须执行 `CREATE EXTENSION pg_hint_plan` 并启用 `pg_hint_plan.enable_hint_table`。提示不能强制不可执行的计划，查询 ID 也忽略提示注释；应使用 EXPLAIN 核验实际计划。本轮发布修复解析循环、中断及规划器错误路径处理。
