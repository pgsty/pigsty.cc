---
title: "pg_show_plans"
linkTitle: "pg_show_plans"
description: "打印所有当前正在运行查询的执行计划"
weight: 6210
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/cybertec-postgresql/pg_show_plans">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">cybertec-postgresql/pg_show_plans</div>
    <div class="ext-card__desc">https://github.com/cybertec-postgresql/pg_show_plans</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_show_plans-2.1.8.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_show_plans-2.1.8.tar.gz</div>
    <div class="ext-card__desc">pg_show_plans-2.1.8.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_show_plans`**](/ext/e/pg_show_plans) | `2.1.8` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6210  | [**`pg_show_plans`**](/ext/e/pg_show_plans) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_stat_plans`](/ext/e/pg_stat_plans) [`auto_explain`](/ext/e/auto_explain) [`explain_ui`](/ext/e/explain_ui) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pg_store_plans`](/ext/e/pg_store_plans) [`pg_overexplain`](/ext/e/pg_overexplain) [`pg_qualstats`](/ext/e/pg_qualstats) [`online_advisor`](/ext/e/online_advisor) [`pgrowlocks`](/ext/e/pgrowlocks) [`pg_wait_sampling`](/ext/e/pg_wait_sampling) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.8` | {{< pgvers "19,18,17,16,15" >}} | `pg_show_plans` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.8` | {{< pgvers "19,18,17,16,15" >}} | `pg_show_plans_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.8` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-show-plans` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 5 | AVAIL PGDG 2.1.8 6 | AVAIL PGDG 2.1.8 6 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 5 | AVAIL PGDG 2.1.8 6 | AVAIL PGDG 2.1.8 6 |
| el9.x86_64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 8 | AVAIL PGDG 2.1.8 10 | AVAIL PGDG 2.1.8 11 | AVAIL PGDG 2.1.8 11 |
| el9.aarch64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 8 | AVAIL PGDG 2.1.8 10 | AVAIL PGDG 2.1.8 11 | AVAIL PGDG 2.1.8 11 |
| el10.x86_64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 8 | AVAIL PGDG 2.1.8 9 | AVAIL PGDG 2.1.8 9 | AVAIL PGDG 2.1.8 9 |
| el10.aarch64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 8 | AVAIL PGDG 2.1.8 9 | AVAIL PGDG 2.1.8 9 | AVAIL PGDG 2.1.8 9 |
| d12.x86_64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| d12.aarch64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| d13.x86_64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| d13.aarch64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| u22.x86_64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| u22.aarch64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| u24.x86_64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| u24.aarch64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| u26.x86_64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
| u26.aarch64 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 | AVAIL PGDG 2.1.8 3 |
@ el9.x86_64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_show_plans_19-2.1.8-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_show_plans_19-2.1.8-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_show_plans_19-2.1.8-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_show_plans_19-2.1.8-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_show_plans_19-2.1.8-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_show_plans_19-2.1.8-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_show_plans_19-2.1.8-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_show_plans_19-2.1.8-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_show_plans_19-2.1.8-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_show_plans_19-2.1.8-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_show_plans_19-2.1.8-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_show_plans_19 pg_show_plans_19-2.1.8-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_show_plans_19-2.1.8-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg12+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg12+2_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg12+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg12+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg12+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg12+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg13+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg13+2_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg13+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg13+1_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg13+2_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg13+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb pgdg 2.1.8 24.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb pgdg 2.1.8 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb pgdg 2.1.8 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb pgdg 2.1.8 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb pgdg 2.1.8 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-show-plans postgresql-19-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-19-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 20.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_show_plans_18-2.1.8-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_show_plans_18-2.1.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-1PGDG.rhel8.x86_64.rpm pgdg 2.1.6 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_show_plans_18-2.1.6-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_show_plans_18-2.1.8-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_show_plans_18-2.1.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-1PGDG.rhel8.aarch64.rpm pgdg 2.1.6 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_show_plans_18-2.1.6-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.8-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.8-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.8-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.8-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-3PGDG.rhel9.8.x86_64.rpm pgdg 2.1.6 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.6-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-1PGDG.rhel9.x86_64.rpm pgdg 2.1.6 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_show_plans_18-2.1.6-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.8-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.8-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.8-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.8-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-3PGDG.rhel9.8.aarch64.rpm pgdg 2.1.6 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.6-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-1PGDG.rhel9.aarch64.rpm pgdg 2.1.6 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_show_plans_18-2.1.6-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.8-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.8-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.8-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.8 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.8-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-3PGDG.rhel10.2.x86_64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.6-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-1PGDG.rhel10.x86_64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_show_plans_18-2.1.6-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.8-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.8-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.8-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.8-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.8-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-3PGDG.rhel10.2.aarch64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.6-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_show_plans_18 pg_show_plans_18-2.1.6-1PGDG.rhel10.aarch64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_show_plans_18-2.1.6-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg12+1_amd64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg12+2_amd64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg12+1_amd64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg12+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg12+2_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg12+1_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg13+1_amd64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg13+2_amd64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg13+1_amd64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg13+1_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg13+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg13+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb pgdg 2.1.8 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb pgdg 2.1.8 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb pgdg 2.1.8 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-show-plans postgresql-18-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-18-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 20.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_show_plans_17-2.1.8-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_show_plans_17-2.1.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-1PGDG.rhel8.x86_64.rpm pgdg 2.1.6 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_show_plans_17-2.1.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.3-1PGDG.rhel8.x86_64.rpm pgdg 2.1.3 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_show_plans_17-2.1.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.2-1PGDG.rhel8.x86_64.rpm pgdg 2.1.2 18.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_show_plans_17-2.1.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_show_plans_17-2.1.8-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_show_plans_17-2.1.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-1PGDG.rhel8.aarch64.rpm pgdg 2.1.6 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_show_plans_17-2.1.6-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.3-1PGDG.rhel8.aarch64.rpm pgdg 2.1.3 18.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_show_plans_17-2.1.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.2-1PGDG.rhel8.aarch64.rpm pgdg 2.1.2 18.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_show_plans_17-2.1.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.8-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.8-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.8-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.8-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-3PGDG.rhel9.8.x86_64.rpm pgdg 2.1.6 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.6-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-1PGDG.rhel9.x86_64.rpm pgdg 2.1.6 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.3-1PGDG.rhel9.x86_64.rpm pgdg 2.1.3 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.2-1PGDG.rhel9.x86_64.rpm pgdg 2.1.2 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_show_plans_17-2.1.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.8-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.8-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.8-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.8-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-3PGDG.rhel9.8.aarch64.rpm pgdg 2.1.6 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.6-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-1PGDG.rhel9.aarch64.rpm pgdg 2.1.6 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.6-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.3-1PGDG.rhel9.aarch64.rpm pgdg 2.1.3 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.2-1PGDG.rhel9.aarch64.rpm pgdg 2.1.2 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_show_plans_17-2.1.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.8-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.8-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.8-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.8 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.8-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-3PGDG.rhel10.2.x86_64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.6-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-1PGDG.rhel10.x86_64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.6-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_show_plans_17 pg_show_plans_17-2.1.3-1PGDG.rhel10.x86_64.rpm pgdg 2.1.3 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_show_plans_17-2.1.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.8 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.8-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.8-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.8-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.8-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.8-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-3PGDG.rhel10.2.aarch64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.6-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.6-1PGDG.rhel10.aarch64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.6-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pg_show_plans_17 pg_show_plans_17-2.1.3-1PGDG.rhel10.aarch64.rpm pgdg 2.1.3 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_show_plans_17-2.1.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg12+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg12+2_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg12+1_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg12+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg12+2_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg12+1_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg13+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg13+2_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg13+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg13+1_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg13+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg13+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb pgdg 2.1.8 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb pgdg 2.1.8 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb pgdg 2.1.8 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb pgdg 2.1.8 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb pgdg 2.1.8 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb pgdg 2.1.8 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-show-plans postgresql-17-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-17-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 20.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_show_plans_16-2.1.8-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_show_plans_16-2.1.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-1PGDG.rhel8.x86_64.rpm pgdg 2.1.6 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_show_plans_16-2.1.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.3-1PGDG.rhel8.x86_64.rpm pgdg 2.1.3 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_show_plans_16-2.1.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.2-1PGDG.rhel8.x86_64.rpm pgdg 2.1.2 18.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_show_plans_16-2.1.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.0-1PGDG.rhel8.x86_64.rpm pgdg 2.1.0 18.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_show_plans_16-2.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_show_plans_16-2.1.8-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_show_plans_16-2.1.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-1PGDG.rhel8.aarch64.rpm pgdg 2.1.6 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_show_plans_16-2.1.6-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.3-1PGDG.rhel8.aarch64.rpm pgdg 2.1.3 18.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_show_plans_16-2.1.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.2-1PGDG.rhel8.aarch64.rpm pgdg 2.1.2 18.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_show_plans_16-2.1.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.0-1PGDG.rhel8.aarch64.rpm pgdg 2.1.0 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_show_plans_16-2.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.8-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.8-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.8-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.8-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-3PGDG.rhel9.8.x86_64.rpm pgdg 2.1.6 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.6-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-1PGDG.rhel9.x86_64.rpm pgdg 2.1.6 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.3-1PGDG.rhel9.x86_64.rpm pgdg 2.1.3 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.2-1PGDG.rhel9.x86_64.rpm pgdg 2.1.2 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.0-1PGDG.rhel9.x86_64.rpm pgdg 2.1.0 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_show_plans_16-2.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.8-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.8-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.8-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.8-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-3PGDG.rhel9.8.aarch64.rpm pgdg 2.1.6 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.6-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-1PGDG.rhel9.aarch64.rpm pgdg 2.1.6 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.6-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.3-1PGDG.rhel9.aarch64.rpm pgdg 2.1.3 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.2-1PGDG.rhel9.aarch64.rpm pgdg 2.1.2 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.0-1PGDG.rhel9.aarch64.rpm pgdg 2.1.0 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_show_plans_16-2.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.8-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.8-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.8-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.8 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.8-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-3PGDG.rhel10.2.x86_64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.6-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-1PGDG.rhel10.x86_64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.6-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_show_plans_16 pg_show_plans_16-2.1.3-1PGDG.rhel10.x86_64.rpm pgdg 2.1.3 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_show_plans_16-2.1.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.8 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.8-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.8-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.8-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.8-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.8-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-3PGDG.rhel10.2.aarch64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.6-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.6-1PGDG.rhel10.aarch64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.6-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_show_plans_16 pg_show_plans_16-2.1.3-1PGDG.rhel10.aarch64.rpm pgdg 2.1.3 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_show_plans_16-2.1.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg12+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg12+2_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg12+1_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg12+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg12+2_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg12+1_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg13+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg13+2_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg13+1_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg13+1_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg13+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg13+1_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb pgdg 2.1.8 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb pgdg 2.1.8 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb pgdg 2.1.8 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb pgdg 2.1.8 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb pgdg 2.1.8 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb pgdg 2.1.8 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-show-plans postgresql-16-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-16-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 20.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_show_plans_15-2.1.8-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.8 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_show_plans_15-2.1.8-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-1PGDG.rhel8.x86_64.rpm pgdg 2.1.6 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_show_plans_15-2.1.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.3-1PGDG.rhel8.x86_64.rpm pgdg 2.1.3 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_show_plans_15-2.1.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.2-1PGDG.rhel8.x86_64.rpm pgdg 2.1.2 18.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_show_plans_15-2.1.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.0-1PGDG.rhel8.x86_64.rpm pgdg 2.1.0 18.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_show_plans_15-2.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_show_plans_15-2.1.8-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.8 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_show_plans_15-2.1.8-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-1PGDG.rhel8.aarch64.rpm pgdg 2.1.6 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_show_plans_15-2.1.6-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.3-1PGDG.rhel8.aarch64.rpm pgdg 2.1.3 18.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_show_plans_15-2.1.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.2-1PGDG.rhel8.aarch64.rpm pgdg 2.1.2 18.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_show_plans_15-2.1.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.0-1PGDG.rhel8.aarch64.rpm pgdg 2.1.0 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_show_plans_15-2.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel9.9.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.8-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.8-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.8-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.8-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.8-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.8-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-3PGDG.rhel9.8.x86_64.rpm pgdg 2.1.6 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.6-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-1PGDG.rhel9.x86_64.rpm pgdg 2.1.6 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.3-1PGDG.rhel9.x86_64.rpm pgdg 2.1.3 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.2-1PGDG.rhel9.x86_64.rpm pgdg 2.1.2 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.0-1PGDG.rhel9.x86_64.rpm pgdg 2.1.0 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_show_plans_15-2.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel9.9.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.8-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.8-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.8-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.8-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.8 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.8-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.8 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.8-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-3PGDG.rhel9.8.aarch64.rpm pgdg 2.1.6 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.6-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-1PGDG.rhel9.aarch64.rpm pgdg 2.1.6 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.6-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.3-1PGDG.rhel9.aarch64.rpm pgdg 2.1.3 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.2-1PGDG.rhel9.aarch64.rpm pgdg 2.1.2 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.0-1PGDG.rhel9.aarch64.rpm pgdg 2.1.0 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_show_plans_15-2.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel10.3.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.8-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.8-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.8-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.8-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.8 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.8-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.8 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.8-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-3PGDG.rhel10.2.x86_64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.6-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-1PGDG.rhel10.x86_64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.6-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_show_plans_15 pg_show_plans_15-2.1.3-1PGDG.rhel10.x86_64.rpm pgdg 2.1.3 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_show_plans_15-2.1.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel10.3.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.8-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.8-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-5PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.8-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.8-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.8-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.8-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.8 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.8-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-3PGDG.rhel10.2.aarch64.rpm pgdg 2.1.6 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.6-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.6-1PGDG.rhel10.aarch64.rpm pgdg 2.1.6 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.6-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_show_plans_15 pg_show_plans_15-2.1.3-1PGDG.rhel10.aarch64.rpm pgdg 2.1.3 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_show_plans_15-2.1.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg12+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg12+2_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg12+1_amd64.deb pgdg 2.1.8 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg12+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg12+2_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg12+1_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg13+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg13+2_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg13+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg13+1_arm64.deb pgdg 2.1.8 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg13+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg13+1_arm64.deb pgdg 2.1.8 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb pgdg 2.1.8 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb pgdg 2.1.8 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb pgdg 2.1.8 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb pgdg 2.1.8 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb pgdg 2.1.8 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb pgdg 2.1.8 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb pgdg 2.1.8 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb pgdg 2.1.8 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb pgdg 2.1.8 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-show-plans postgresql-15-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb pgdg 2.1.8 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-show-plans/postgresql-15-show-plans_2.1.8-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `pg_show_plans` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_show_plans
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_show_plans -v 19  # PG 19
pig ext install -y pg_show_plans -v 18  # PG 18
pig ext install -y pg_show_plans -v 17  # PG 17
pig ext install -y pg_show_plans -v 16  # PG 16
pig ext install -y pg_show_plans -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_show_plans_19       # PG 19
dnf install -y pg_show_plans_18       # PG 18
dnf install -y pg_show_plans_17       # PG 17
dnf install -y pg_show_plans_16       # PG 16
dnf install -y pg_show_plans_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-show-plans   # PG 19
apt install -y postgresql-18-show-plans   # PG 18
apt install -y postgresql-17-show-plans   # PG 17
apt install -y postgresql-16-show-plans   # PG 16
apt install -y postgresql-15-show-plans   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_show_plans'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_show_plans";
```




## 用法

> [pg_show_plans: 显示正在运行的 SQL 语句的查询计划](https://github.com/cybertec-postgresql/pg_show_plans)

pg_show_plans 实时显示所有正在运行的 SQL 语句的执行计划。计划存储在共享内存哈希表中。

### 查看运行中的计划

```sql
-- 查看所有正在运行的查询的计划
SELECT * FROM pg_show_plans;

-- 查看计划及其查询文本
SELECT * FROM pg_show_plans_q;
```

视图返回以下列：

| 列名 | 类型 | 描述 |
|--------|------|-------------|
| `pid` | integer | 服务器进程 ID |
| `level` | integer | 查询嵌套层级（0 = 顶层） |
| `userid` | oid | 用户 OID |
| `dbid` | oid | 数据库 OID |
| `plan` | text | 查询计划文本 |
| `query` | text | 查询字符串（仅在 `pg_show_plans_q` 中） |

### 嵌套查询

当函数调用 SQL 语句时，它们会出现在更深的嵌套层级中：

```sql
SELECT * FROM pg_show_plans;
  pid  | level | userid | dbid  |                       plan
-------+-------+--------+-------+-----------------------------------------------
 11504 |     0 |     10 | 16384 | Function Scan on print_item  (cost=...)
 11504 |     1 |     10 | 16384 | Result  (cost=0.00..0.01 rows=1 width=4)
```

### GUC 参数

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `pg_show_plans.plan_format` | `text` | 输出格式：`text`、`json`、`yaml`、`xml` |
| `pg_show_plans.max_plan_length` | 16384 | 最大计划长度（字节，影响共享内存） |
| `pg_show_plans.is_enabled` | `true` | 在运行时启用或禁用扩展 |
