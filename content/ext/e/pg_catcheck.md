---
title: "pg_catcheck"
linkTitle: "pg_catcheck"
description: "用于诊断系统目录是否损坏的工具"
weight: 5160
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/pg_catcheck">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">EnterpriseDB/pg_catcheck</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/pg_catcheck</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_catcheck`**](/ext/e/pg_catcheck) | `1.6.0` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5160  | [**`pg_catcheck`**](/ext/e/pg_catcheck) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`amcheck`](/ext/e/amcheck) [`pg_checksums`](/ext/e/pg_checksums) [`pg_surgery`](/ext/e/pg_surgery) [`pg_orphaned`](/ext/e/pg_orphaned) [`pg_pathcheck`](/ext/e/pg_pathcheck) [`pageinspect`](/ext/e/pageinspect) [`pg_isok`](/ext/e/pg_isok) [`pgdd`](/ext/e/pgdd) [`ddlx`](/ext/e/ddlx) [`meta`](/ext/e/meta) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> CLI; no CREATE EXTENSION.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.6.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_catcheck` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.6.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_catcheck_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.6.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-catcheck` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| el9.x86_64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 6 | AVAIL PGDG 1.6.0 6 | AVAIL PGDG 1.6.0 6 |
| el9.aarch64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 6 | AVAIL PGDG 1.6.0 6 | AVAIL PGDG 1.6.0 6 |
| el10.x86_64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 5 |
| el10.aarch64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 5 | AVAIL PGDG 1.6.0 5 |
| d12.x86_64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| d12.aarch64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| d13.x86_64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| d13.aarch64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| u22.x86_64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| u22.aarch64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| u24.x86_64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| u24.aarch64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| u26.x86_64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
| u26.aarch64 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 | AVAIL PGDG 1.6.0 3 |
@ el9.x86_64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_catcheck_19-1.6.0-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_catcheck_19-1.6.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_catcheck_19-1.6.0-8PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_catcheck_19-1.6.0-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_catcheck_19-1.6.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_catcheck_19-1.6.0-8PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_catcheck_19-1.6.0-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_catcheck_19-1.6.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_catcheck_19-1.6.0-8PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_catcheck_19-1.6.0-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_catcheck_19-1.6.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_catcheck_19 pg_catcheck_19-1.6.0-8PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_catcheck_19-1.6.0-8PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb pgdg 1.6.0 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb pgdg 1.6.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb pgdg 1.6.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb pgdg 1.6.0 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb pgdg 1.6.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb pgdg 1.6.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb pgdg 1.6.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-catcheck postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-19-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_catcheck_18-1.6.0-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-3PGDG.rhel8.x86_64.rpm pgdg 1.6.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_catcheck_18-1.6.0-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_catcheck_18-1.6.0-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-3PGDG.rhel8.aarch64.rpm pgdg 1.6.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_catcheck_18-1.6.0-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_catcheck_18-1.6.0-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_catcheck_18-1.6.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_catcheck_18-1.6.0-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_catcheck_18-1.6.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-3PGDG.rhel9.x86_64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_catcheck_18-1.6.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_catcheck_18-1.6.0-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_catcheck_18-1.6.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_catcheck_18-1.6.0-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_catcheck_18-1.6.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-3PGDG.rhel9.aarch64.rpm pgdg 1.6.0 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_catcheck_18-1.6.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_catcheck_18-1.6.0-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_catcheck_18-1.6.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_catcheck_18-1.6.0-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_catcheck_18-1.6.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-3PGDG.rhel10.x86_64.rpm pgdg 1.6.0 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_catcheck_18-1.6.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_catcheck_18-1.6.0-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_catcheck_18-1.6.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-8PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_catcheck_18-1.6.0-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_catcheck_18-1.6.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_catcheck_18 pg_catcheck_18-1.6.0-3PGDG.rhel10.aarch64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_catcheck_18-1.6.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb pgdg 1.6.0 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb pgdg 1.6.0 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb pgdg 1.6.0 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb pgdg 1.6.0 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb pgdg 1.6.0 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb pgdg 1.6.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb pgdg 1.6.0 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb pgdg 1.6.0 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb pgdg 1.6.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb pgdg 1.6.0 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb pgdg 1.6.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb pgdg 1.6.0 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb pgdg 1.6.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-catcheck postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb pgdg 1.6.0 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-18-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_catcheck_17-1.6.0-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_catcheck_17-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.5.0-1PGDG.rhel8.x86_64.rpm pgdg 1.5.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_catcheck_17-1.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 44.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_catcheck_17-1.6.0-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_catcheck_17-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.5.0-1PGDG.rhel8.aarch64.rpm pgdg 1.5.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_catcheck_17-1.5.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_catcheck_17-1.6.0-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_catcheck_17-1.6.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_catcheck_17-1.6.0-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_catcheck_17-1.6.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_catcheck_17-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.5.0-1PGDG.rhel9.x86_64.rpm pgdg 1.5.0 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_catcheck_17-1.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_catcheck_17-1.6.0-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_catcheck_17-1.6.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_catcheck_17-1.6.0-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_catcheck_17-1.6.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_catcheck_17-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.5.0-1PGDG.rhel9.aarch64.rpm pgdg 1.5.0 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_catcheck_17-1.5.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_catcheck_17-1.6.0-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_catcheck_17-1.6.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_catcheck_17-1.6.0-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_catcheck_17-1.6.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-3PGDG.rhel10.x86_64.rpm pgdg 1.6.0 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_catcheck_17-1.6.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_catcheck_17-1.6.0-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_catcheck_17-1.6.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-8PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_catcheck_17-1.6.0-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_catcheck_17-1.6.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_catcheck_17 pg_catcheck_17-1.6.0-3PGDG.rhel10.aarch64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_catcheck_17-1.6.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb pgdg 1.6.0 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb pgdg 1.6.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb pgdg 1.6.0 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb pgdg 1.6.0 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb pgdg 1.6.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb pgdg 1.6.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb pgdg 1.6.0 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb pgdg 1.6.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb pgdg 1.6.0 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb pgdg 1.6.0 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb pgdg 1.6.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-catcheck postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-17-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_catcheck_16-1.6.0-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_catcheck_16-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.4.0-1PGDG.rhel8.x86_64.rpm pgdg 1.4.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_catcheck_16-1.4.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_catcheck_16-1.6.0-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_catcheck_16-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.4.0-1PGDG.rhel8.aarch64.rpm pgdg 1.4.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_catcheck_16-1.4.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_catcheck_16-1.6.0-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_catcheck_16-1.6.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_catcheck_16-1.6.0-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_catcheck_16-1.6.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_catcheck_16-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.4.0-1PGDG.rhel9.x86_64.rpm pgdg 1.4.0 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_catcheck_16-1.4.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_catcheck_16-1.6.0-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_catcheck_16-1.6.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_catcheck_16-1.6.0-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_catcheck_16-1.6.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_catcheck_16-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.4.0-1PGDG.rhel9.aarch64.rpm pgdg 1.4.0 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_catcheck_16-1.4.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_catcheck_16-1.6.0-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_catcheck_16-1.6.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_catcheck_16-1.6.0-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_catcheck_16-1.6.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-3PGDG.rhel10.x86_64.rpm pgdg 1.6.0 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_catcheck_16-1.6.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_catcheck_16-1.6.0-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_catcheck_16-1.6.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-8PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_catcheck_16-1.6.0-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_catcheck_16-1.6.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_catcheck_16 pg_catcheck_16-1.6.0-3PGDG.rhel10.aarch64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_catcheck_16-1.6.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb pgdg 1.6.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb pgdg 1.6.0 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb pgdg 1.6.0 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb pgdg 1.6.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb pgdg 1.6.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb pgdg 1.6.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb pgdg 1.6.0 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb pgdg 1.6.0 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb pgdg 1.6.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb pgdg 1.6.0 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb pgdg 1.6.0 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb pgdg 1.6.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-catcheck postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-16-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_catcheck_15-1.6.0-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_catcheck_15-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.3.0-1.rhel8.x86_64.rpm pgdg 1.3.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_catcheck_15-1.3.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 44.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_catcheck_15-1.6.0-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_catcheck_15-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.3.0-1.rhel8.aarch64.rpm pgdg 1.3.0 41.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_catcheck_15-1.3.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_catcheck_15-1.6.0-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_catcheck_15-1.6.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_catcheck_15-1.6.0-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_catcheck_15-1.6.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_catcheck_15-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.3.0-1.rhel9.x86_64.rpm pgdg 1.3.0 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_catcheck_15-1.3.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_catcheck_15-1.6.0-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_catcheck_15-1.6.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 37.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_catcheck_15-1.6.0-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_catcheck_15-1.6.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_catcheck_15-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.3.0-1.rhel9.aarch64.rpm pgdg 1.3.0 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_catcheck_15-1.3.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_catcheck_15-1.6.0-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_catcheck_15-1.6.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_catcheck_15-1.6.0-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_catcheck_15-1.6.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-3PGDG.rhel10.x86_64.rpm pgdg 1.6.0 38.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_catcheck_15-1.6.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_catcheck_15-1.6.0-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_catcheck_15-1.6.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-8PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 38.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_catcheck_15-1.6.0-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_catcheck_15-1.6.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_catcheck_15 pg_catcheck_15-1.6.0-3PGDG.rhel10.aarch64.rpm pgdg 1.6.0 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_catcheck_15-1.6.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb pgdg 1.6.0 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb pgdg 1.6.0 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb pgdg 1.6.0 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb pgdg 1.6.0 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb pgdg 1.6.0 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb pgdg 1.6.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb pgdg 1.6.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb pgdg 1.6.0 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb pgdg 1.6.0 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb pgdg 1.6.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb pgdg 1.6.0 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb pgdg 1.6.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb pgdg 1.6.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb pgdg 1.6.0 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb pgdg 1.6.0 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb pgdg 1.6.0 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb pgdg 1.6.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb pgdg 1.6.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb pgdg 1.6.0 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb pgdg 1.6.0 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-catcheck postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb pgdg 1.6.0 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-catcheck/postgresql-15-pg-catcheck_1.6.0-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `pg_catcheck` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_catcheck
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_catcheck -v 19  # PG 19
pig ext install -y pg_catcheck -v 18  # PG 18
pig ext install -y pg_catcheck -v 17  # PG 17
pig ext install -y pg_catcheck -v 16  # PG 16
pig ext install -y pg_catcheck -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_catcheck_19       # PG 19
dnf install -y pg_catcheck_18       # PG 18
dnf install -y pg_catcheck_17       # PG 17
dnf install -y pg_catcheck_16       # PG 16
dnf install -y pg_catcheck_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-catcheck   # PG 19
apt install -y postgresql-18-pg-catcheck   # PG 18
apt install -y postgresql-17-pg-catcheck   # PG 17
apt install -y postgresql-16-pg-catcheck   # PG 16
apt install -y postgresql-15-pg-catcheck   # PG 15
```

> 此扩展不需要执行 `CREATE EXTENSION` 语句




## 用法

> [pg_catcheck: 诊断系统目录损坏](https://github.com/EnterpriseDB/pg_catcheck)

`pg_catcheck` 是一个命令行工具，通过验证目录表之间的交叉引用来检查 PostgreSQL 系统目录是否损坏。它接受与其他 PostgreSQL 工具相同的连接参数（`-h`、`-p`、`-U`、`-d`）。

### 基本用法

```bash
pg_catcheck -h localhost -p 5432 -d mydb
```

未发现问题时的正常输出：

```text
progress: done (0 inconsistencies, 0 warnings, 0 errors)
```

### 存在损坏时的示例输出

```text
notice: pg_class row has invalid relnamespace "24580": no matching entry in pg_namespace
row identity: oid="24581" relname="foo" relkind="r"
notice: pg_type row has invalid typnamespace "24580": no matching entry in pg_namespace
row identity: oid="24583"
progress: done (4 inconsistencies, 0 warnings, 0 errors)
```

### 结果分类

- **不一致**：目录交叉引用中的逻辑问题（例如悬空的 OID 引用）
- **警告**：更严重的问题
- **错误**：无法读取目录

### 选项

```bash
pg_catcheck --help                      # 完整选项列表
pg_catcheck --select-from-relations     # 同时检查缺失/不可访问的关系文件
```

### 连接

支持与 `psql` 相同的选项：`-h` 主机、`-p` 端口、`-U` 用户、`-d` 数据库，或连接字符串/URL。
