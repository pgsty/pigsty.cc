---
title: "pgtt"
linkTitle: "pgtt"
description: "类似Oracle的全局临时表功能"
weight: 9110
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/darold/pgtt">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">darold/pgtt</div>
    <div class="ext-card__desc">https://github.com/darold/pgtt</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgtt-4.6.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgtt-4.6.tar.gz</div>
    <div class="ext-card__desc">pgtt-4.6.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgtt`**](/ext/e/pgtt) | `4.6` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9110  | [**`pgtt`**](/ext/e/pgtt) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgtt_schema` |
{.ext-table .wide .expand}

| **相关扩展** | [`orafce`](/ext/e/orafce) [`db2fce`](/ext/e/db2fce) [`session_variable`](/ext/e/session_variable) [`pg_statement_rollback`](/ext/e/pg_statement_rollback) [`ivorysql_ora`](/ext/e/ivorysql_ora) [`db_migrator`](/ext/e/db_migrator) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> pkg 4.6; SQL 4.6.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.6` | {{< pgvers "19,18,17,16,15" >}} | `pgtt` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.6` | {{< pgvers "19,18,17,16,15" >}} | `pgtt_$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.6` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgtt` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.6 4 | AVAIL PGDG 4.6 7 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.6 4 | AVAIL PGDG 4.6 7 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 |
| el9.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 12 | AVAIL PGDG 4.6 14 | AVAIL PGDG 4.6 16 |
| el9.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 12 | AVAIL PGDG 4.6 14 | AVAIL PGDG 4.6 16 |
| el10.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 |
| el10.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 |
| d12.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| d12.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| d13.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| d13.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u22.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u22.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u24.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u24.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u26.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u26.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
@ el9.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgtt_19-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgtt_19-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgtt_19-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgtt_19-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgtt_19-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgtt_19-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgtt_19-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgtt_19-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgtt_19-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgtt_19-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgtt_19-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgtt_19-4.6-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 65.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 65.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 66.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 65.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 65.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 59.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 59.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 59.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 59.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 59.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 59.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 57.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 39.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 39.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.4-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 65.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 60.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 60.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 60.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 58.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 58.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 58.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 58.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 58.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel8.x86_64.rpm pgdg 4.3 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel8.x86_64.rpm pgdg 4.0 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.0-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel8.x86_64.rpm pgdg 4.0 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel8.aarch64.rpm pgdg 4.3 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel8.aarch64.rpm pgdg 4.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.0-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel8.aarch64.rpm pgdg 4.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel9.x86_64.rpm pgdg 4.3 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel9.x86_64.rpm pgdg 4.0 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.0-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel9.x86_64.rpm pgdg 4.0 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 39.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 39.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel9.aarch64.rpm pgdg 4.3 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel9.aarch64.rpm pgdg 4.0 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.0-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel9.aarch64.rpm pgdg 4.0 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel10.x86_64.rpm pgdg 4.3 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.1-1PGDG.rhel10.x86_64.rpm pgdg 4.1 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel10.aarch64.rpm pgdg 4.3 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.1-1PGDG.rhel10.aarch64.rpm pgdg 4.1 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 65.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 65.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 65.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 66.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 66.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 65.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 64.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 58.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 58.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 56.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel8.x86_64.rpm pgdg 4.3 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel8.x86_64.rpm pgdg 4.0 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.0-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel8.x86_64.rpm pgdg 4.0 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel8.x86_64.rpm pgdg 3.0 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-3.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel8.aarch64.rpm pgdg 4.3 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel8.aarch64.rpm pgdg 4.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.0-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel8.aarch64.rpm pgdg 4.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel8.aarch64.rpm pgdg 3.0 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-3.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel9.x86_64.rpm pgdg 4.3 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel9.x86_64.rpm pgdg 4.0 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.0-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel9.x86_64.rpm pgdg 4.0 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel9.x86_64.rpm pgdg 3.0 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-3.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 39.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 39.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel9.aarch64.rpm pgdg 4.3 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel9.aarch64.rpm pgdg 4.0 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.0-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel9.aarch64.rpm pgdg 4.0 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel9.aarch64.rpm pgdg 3.0 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-3.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel10.x86_64.rpm pgdg 4.3 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.1-1PGDG.rhel10.x86_64.rpm pgdg 4.1 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel10.aarch64.rpm pgdg 4.3 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.1-1PGDG.rhel10.aarch64.rpm pgdg 4.1 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 65.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 66.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 65.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 58.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 58.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 58.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 56.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel8.x86_64.rpm pgdg 4.3 38.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel8.x86_64.rpm pgdg 4.0 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.0-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel8.x86_64.rpm pgdg 4.0 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel8.x86_64.rpm pgdg 3.0 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-2.10-1.rhel8.x86_64.rpm pgdg 2.10 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-2.10-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-2.9-1.rhel8.x86_64.rpm pgdg 2.9 69.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-2.9-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel8.aarch64.rpm pgdg 4.3 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel8.aarch64.rpm pgdg 4.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.0-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel8.aarch64.rpm pgdg 4.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel8.aarch64.rpm pgdg 3.0 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-2.10-1.rhel8.aarch64.rpm pgdg 2.10 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-2.10-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-2.9-1.rhel8.aarch64.rpm pgdg 2.9 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-2.9-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 38.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 38.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel9.x86_64.rpm pgdg 4.3 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel9.x86_64.rpm pgdg 4.0 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.0-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel9.x86_64.rpm pgdg 4.0 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel9.x86_64.rpm pgdg 3.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-2.10-1.rhel9.x86_64.rpm pgdg 2.10 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-2.10-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-2.9-1.rhel9.x86_64.rpm pgdg 2.9 70.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-2.9-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel9.aarch64.rpm pgdg 4.3 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel9.aarch64.rpm pgdg 4.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.0-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel9.aarch64.rpm pgdg 4.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 32.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel9.aarch64.rpm pgdg 3.0 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-2.10-1.rhel9.aarch64.rpm pgdg 2.10 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-2.10-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-2.9-1.rhel9.aarch64.rpm pgdg 2.9 69.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-2.9-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 38.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel10.x86_64.rpm pgdg 4.3 38.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.1-1PGDG.rhel10.x86_64.rpm pgdg 4.1 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel10.aarch64.rpm pgdg 4.3 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.1-1PGDG.rhel10.aarch64.rpm pgdg 4.1 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 66.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 66.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 68.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 67.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 65.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 65.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 59.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 59.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 59.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 57.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgtt` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgtt         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgtt` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgtt
```

```bash {tab="pig" value="pig"}
pig ext install -y pgtt -v 19  # PG 19
pig ext install -y pgtt -v 18  # PG 18
pig ext install -y pgtt -v 17  # PG 17
pig ext install -y pgtt -v 16  # PG 16
pig ext install -y pgtt -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgtt_19       # PG 19
dnf install -y pgtt_18       # PG 18
dnf install -y pgtt_17       # PG 17
dnf install -y pgtt_16       # PG 16
dnf install -y pgtt_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgtt   # PG 19
apt install -y postgresql-18-pgtt   # PG 18
apt install -y postgresql-17-pgtt   # PG 17
apt install -y postgresql-16-pgtt   # PG 16
apt install -y postgresql-15-pgtt   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pgtt'
```


**创建扩展**：

```sql
CREATE EXTENSION "pgtt";
```




## 用法

> [pgtt: 为 PostgreSQL 添加全局临时表功能的扩展](https://github.com/darold/pgtt)

### 创建全局临时表

```sql
CREATE EXTENSION pgtt;

-- ON COMMIT PRESERVE ROWS：数据在会话内跨事务保持
CREATE GLOBAL TEMPORARY TABLE test_gtt (
    id integer,
    lbl text
) ON COMMIT PRESERVE ROWS;

-- ON COMMIT DELETE ROWS：数据在事务提交时删除
CREATE GLOBAL TEMPORARY TABLE session_data (
    id integer,
    value text
) ON COMMIT DELETE ROWS;
```

`GLOBAL` 关键字也可以作为注释使用以避免警告：

```sql
CREATE /*GLOBAL*/ TEMPORARY TABLE test_gtt (
    LIKE other_table INCLUDING DEFAULTS INCLUDING CONSTRAINTS INCLUDING INDEXES
) ON COMMIT PRESERVE ROWS;
```

### CREATE AS 形式

```sql
CREATE /*GLOBAL*/ TEMPORARY TABLE gtt_copy
AS SELECT * FROM source_table WITH DATA;
```

### 使用全局临时表

```sql
INSERT INTO test_gtt VALUES (1, 'one'), (2, 'two');
SELECT * FROM test_gtt;  -- 仅在当前会话中可见
```

### 创建索引

```sql
CREATE INDEX ON test_gtt (id);
```

### 约束

支持除外键以外的所有约束：

```sql
CREATE GLOBAL TEMPORARY TABLE t2 (
    c1 serial PRIMARY KEY,
    c2 VARCHAR(50) UNIQUE NOT NULL,
    c3 boolean DEFAULT false
);
```

### 删除

```sql
DROP TABLE test_gtt;  -- 即使其他会话正在使用也可以删除
```

### 配置

```sql
SET pgtt.enabled TO off;   -- 禁用 GTT 重路由
SET pgtt.enabled TO on;    -- 重新启用 GTT 重路由
```

### 关键行为

- GTT 内容是会话局部的；其他会话无法看到您的数据
- 表结构是持久的（对所有用户可见），但数据是按会话的
- 需要通过 `session_preload_libraries = 'pgtt'` 加载
- 不支持对 GTT 进行分区
