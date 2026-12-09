---
title: "pg_checksums"
linkTitle: "pg_checksums"
description: "离线启用或禁用校验和，支持在线或离线校验"
weight: 5110
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/credativ/pg_checksums">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">credativ/pg_checksums</div>
    <div class="ext-card__desc">https://github.com/credativ/pg_checksums</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_checksums-1.4.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_checksums-1.4.tar.gz</div>
    <div class="ext-card__desc">pg_checksums-1.4.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_checksums`**](/ext/e/pg_checksums) | `1.4` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5110  | [**`pg_checksums`**](/ext/e/pg_checksums) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`amcheck`](/ext/e/amcheck) [`pg_catcheck`](/ext/e/pg_catcheck) [`pg_orphaned`](/ext/e/pg_orphaned) [`pg_pathcheck`](/ext/e/pg_pathcheck) [`pg_isok`](/ext/e/pg_isok) [`pg_surgery`](/ext/e/pg_surgery) [`pageinspect`](/ext/e/pageinspect) [`pg_repack`](/ext/e/pg_repack) [`adminpack`](/ext/e/adminpack) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_checksums` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_checksums_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-checksums` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 4 |
| el9.x86_64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 6 | AVAIL PGDG 1.4 7 |
| el9.aarch64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 6 | AVAIL PGDG 1.4 7 |
| el10.x86_64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 6 | AVAIL PGDG 1.4 6 |
| el10.aarch64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 6 | AVAIL PGDG 1.4 6 |
| d12.x86_64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| d12.aarch64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| d13.x86_64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| d13.aarch64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| u22.x86_64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| u22.aarch64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| u24.x86_64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| u24.aarch64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| u26.x86_64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
| u26.aarch64 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 | AVAIL PGDG 1.4 3 |
@ el9.x86_64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_checksums_19-1.4-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_checksums_19-1.4-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_checksums_19-1.4-4PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_checksums_19-1.4-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_checksums_19-1.4-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_checksums_19-1.4-4PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_checksums_19-1.4-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_checksums_19-1.4-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel10.1.x86_64.rpm pgdg 1.4 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_checksums_19-1.4-4PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_checksums_19-1.4-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_checksums_19-1.4-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_checksums_19 pg_checksums_19-1.4-4PGDG.rhel10.1.aarch64.rpm pgdg 1.4 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_checksums_19-1.4-4PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg12+1_amd64.deb pgdg 1.4 39.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg12+4_amd64.deb pgdg 1.4 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg12+4_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg12+3_amd64.deb pgdg 1.4 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg12+3_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg12+1_arm64.deb pgdg 1.4 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg12+4_arm64.deb pgdg 1.4 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg12+4_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg12+3_arm64.deb pgdg 1.4 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg12+3_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg13+1_amd64.deb pgdg 1.4 39.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg13+4_amd64.deb pgdg 1.4 39.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg13+4_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg13+3_amd64.deb pgdg 1.4 39.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg13+3_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg13+1_arm64.deb pgdg 1.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg13+4_arm64.deb pgdg 1.4 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg13+4_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg13+3_arm64.deb pgdg 1.4 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg13+3_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb pgdg 1.4 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb pgdg 1.4 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb pgdg 1.4 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb pgdg 1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb pgdg 1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb pgdg 1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb pgdg 1.4 39.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb pgdg 1.4 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb pgdg 1.4 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb pgdg 1.4 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb pgdg 1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb pgdg 1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb pgdg 1.4 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb pgdg 1.4 39.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb pgdg 1.4 39.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb pgdg 1.4 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb pgdg 1.4 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-checksums postgresql-19-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb pgdg 1.4 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-19-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb
@ el8.x86_64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_checksums_18-1.4-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel8.x86_64.rpm pgdg 1.3 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_checksums_18-1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_checksums_18-1.4-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel8.aarch64.rpm pgdg 1.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_checksums_18-1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_checksums_18-1.4-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_checksums_18-1.4-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_checksums_18-1.4-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_checksums_18-1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel9.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_checksums_18-1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_checksums_18-1.4-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4 40.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_checksums_18-1.4-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_checksums_18-1.4-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.3 39.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_checksums_18-1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel9.aarch64.rpm pgdg 1.3 39.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_checksums_18-1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_checksums_18-1.4-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_checksums_18-1.4-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel10.1.x86_64.rpm pgdg 1.4 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_checksums_18-1.4-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_checksums_18-1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel10.x86_64.rpm pgdg 1.3 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_checksums_18-1.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_checksums_18-1.4-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4 40.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_checksums_18-1.4-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_checksums_18 pg_checksums_18-1.4-4PGDG.rhel10.1.aarch64.rpm pgdg 1.4 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_checksums_18-1.4-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.3 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_checksums_18-1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_checksums_18 pg_checksums_18-1.3-1PGDG.rhel10.aarch64.rpm pgdg 1.3 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_checksums_18-1.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg12+1_amd64.deb pgdg 1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg12+4_amd64.deb pgdg 1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg12+4_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg12+3_amd64.deb pgdg 1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg12+3_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg12+1_arm64.deb pgdg 1.4 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg12+4_arm64.deb pgdg 1.4 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg12+4_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg12+3_arm64.deb pgdg 1.4 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg12+3_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg13+1_amd64.deb pgdg 1.4 37.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg13+4_amd64.deb pgdg 1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg13+4_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg13+3_amd64.deb pgdg 1.4 37.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg13+3_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg13+1_arm64.deb pgdg 1.4 36.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg13+4_arm64.deb pgdg 1.4 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg13+4_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg13+3_arm64.deb pgdg 1.4 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg13+3_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb pgdg 1.4 38.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb pgdg 1.4 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb pgdg 1.4 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb pgdg 1.4 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb pgdg 1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb pgdg 1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb pgdg 1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb pgdg 1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb pgdg 1.4 37.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb pgdg 1.4 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb pgdg 1.4 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb pgdg 1.4 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb pgdg 1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb pgdg 1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb pgdg 1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb pgdg 1.4 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb pgdg 1.4 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-checksums postgresql-18-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb pgdg 1.4 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-18-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb
@ el8.x86_64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_checksums_17-1.4-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel8.x86_64.rpm pgdg 1.3 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_checksums_17-1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_checksums_17-1.4-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel8.aarch64.rpm pgdg 1.3 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_checksums_17-1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_checksums_17-1.4-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_checksums_17-1.4-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_checksums_17-1.4-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_checksums_17-1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel9.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_checksums_17-1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_checksums_17-1.4-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_checksums_17-1.4-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_checksums_17-1.4-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.3 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_checksums_17-1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel9.aarch64.rpm pgdg 1.3 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_checksums_17-1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_checksums_17-1.4-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_checksums_17-1.4-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel10.1.x86_64.rpm pgdg 1.4 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_checksums_17-1.4-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.3 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_checksums_17-1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel10.x86_64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_checksums_17-1.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_checksums_17-1.4-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_checksums_17-1.4-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_checksums_17 pg_checksums_17-1.4-4PGDG.rhel10.1.aarch64.rpm pgdg 1.4 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_checksums_17-1.4-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.3 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_checksums_17-1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_checksums_17 pg_checksums_17-1.3-1PGDG.rhel10.aarch64.rpm pgdg 1.3 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_checksums_17-1.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg12+1_amd64.deb pgdg 1.4 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg12+4_amd64.deb pgdg 1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg12+4_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg12+3_amd64.deb pgdg 1.4 36.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg12+3_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg12+1_arm64.deb pgdg 1.4 36.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg12+4_arm64.deb pgdg 1.4 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg12+4_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg12+3_arm64.deb pgdg 1.4 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg12+3_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg13+1_amd64.deb pgdg 1.4 37.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg13+4_amd64.deb pgdg 1.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg13+4_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg13+3_amd64.deb pgdg 1.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg13+3_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg13+1_arm64.deb pgdg 1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg13+4_arm64.deb pgdg 1.4 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg13+4_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg13+3_arm64.deb pgdg 1.4 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg13+3_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb pgdg 1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb pgdg 1.4 38.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb pgdg 1.4 38.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb pgdg 1.4 37.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb pgdg 1.4 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb pgdg 1.4 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb pgdg 1.4 37.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb pgdg 1.4 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb pgdg 1.4 37.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb pgdg 1.4 36.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb pgdg 1.4 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb pgdg 1.4 36.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb pgdg 1.4 36.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb pgdg 1.4 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb pgdg 1.4 36.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb pgdg 1.4 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb pgdg 1.4 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-checksums postgresql-17-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb pgdg 1.4 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-17-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb
@ el8.x86_64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_checksums_16-1.4-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel8.x86_64.rpm pgdg 1.3 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_checksums_16-1.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_checksums_16 pg_checksums_16-1.1-3PGDG.rhel8.x86_64.rpm pgdg 1.1 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_checksums_16-1.1-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4 45.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_checksums_16-1.4-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel8.aarch64.rpm pgdg 1.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_checksums_16-1.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_checksums_16 pg_checksums_16-1.1-3PGDG.rhel8.aarch64.rpm pgdg 1.1 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_checksums_16-1.1-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_checksums_16-1.4-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_checksums_16-1.4-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_checksums_16-1.4-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.3 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_checksums_16-1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel9.x86_64.rpm pgdg 1.3 31.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_checksums_16-1.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_checksums_16 pg_checksums_16-1.1-3PGDG.rhel9.x86_64.rpm pgdg 1.1 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_checksums_16-1.1-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_checksums_16-1.4-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_checksums_16-1.4-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_checksums_16-1.4-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.3 39.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_checksums_16-1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel9.aarch64.rpm pgdg 1.3 39.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_checksums_16-1.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_checksums_16 pg_checksums_16-1.1-3PGDG.rhel9.aarch64.rpm pgdg 1.1 39.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_checksums_16-1.1-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_checksums_16-1.4-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_checksums_16-1.4-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel10.1.x86_64.rpm pgdg 1.4 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_checksums_16-1.4-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.3 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_checksums_16-1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel10.x86_64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_checksums_16-1.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_checksums_16 pg_checksums_16-1.2-1PGDG.rhel10.x86_64.rpm pgdg 1.2 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_checksums_16-1.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_checksums_16-1.4-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_checksums_16-1.4-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_checksums_16 pg_checksums_16-1.4-4PGDG.rhel10.1.aarch64.rpm pgdg 1.4 40.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_checksums_16-1.4-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.3 39.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_checksums_16-1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_checksums_16 pg_checksums_16-1.3-1PGDG.rhel10.aarch64.rpm pgdg 1.3 40.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_checksums_16-1.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_checksums_16 pg_checksums_16-1.2-1PGDG.rhel10.aarch64.rpm pgdg 1.2 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_checksums_16-1.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg12+1_amd64.deb pgdg 1.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg12+4_amd64.deb pgdg 1.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg12+4_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg12+3_amd64.deb pgdg 1.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg12+3_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg12+1_arm64.deb pgdg 1.4 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg12+4_arm64.deb pgdg 1.4 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg12+4_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg12+3_arm64.deb pgdg 1.4 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg12+3_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg13+1_amd64.deb pgdg 1.4 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg13+4_amd64.deb pgdg 1.4 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg13+4_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg13+3_amd64.deb pgdg 1.4 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg13+3_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg13+1_arm64.deb pgdg 1.4 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg13+4_arm64.deb pgdg 1.4 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg13+4_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg13+3_arm64.deb pgdg 1.4 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg13+3_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb pgdg 1.4 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb pgdg 1.4 36.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb pgdg 1.4 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb pgdg 1.4 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb pgdg 1.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb pgdg 1.4 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb pgdg 1.4 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb pgdg 1.4 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb pgdg 1.4 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb pgdg 1.4 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb pgdg 1.4 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb pgdg 1.4 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb pgdg 1.4 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb pgdg 1.4 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb pgdg 1.4 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb pgdg 1.4 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb pgdg 1.4 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-checksums postgresql-16-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb pgdg 1.4 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-16-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb
@ el8.x86_64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel8.10.x86_64.rpm pgdg 1.4 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_checksums_15-1.4-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel8.x86_64.rpm pgdg 1.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_checksums_15-1.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_checksums_15 pg_checksums_15-1.1-3PGDG.rhel8.x86_64.rpm pgdg 1.1 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_checksums_15-1.1-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_checksums_15 pg_checksums_15-1.1-1.rhel8.x86_64.rpm pgdg 1.1 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_checksums_15-1.1-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel8.10.aarch64.rpm pgdg 1.4 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_checksums_15-1.4-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel8.aarch64.rpm pgdg 1.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_checksums_15-1.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_checksums_15 pg_checksums_15-1.1-3PGDG.rhel8.aarch64.rpm pgdg 1.1 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_checksums_15-1.1-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_checksums_15 pg_checksums_15-1.1-1.rhel8.aarch64.rpm pgdg 1.1 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_checksums_15-1.1-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel9.9.x86_64.rpm pgdg 1.4 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_checksums_15-1.4-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_checksums_15-1.4-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel9.7.x86_64.rpm pgdg 1.4 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_checksums_15-1.4-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.3 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_checksums_15-1.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel9.x86_64.rpm pgdg 1.3 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_checksums_15-1.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_checksums_15 pg_checksums_15-1.1-3PGDG.rhel9.x86_64.rpm pgdg 1.1 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_checksums_15-1.1-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_checksums_15 pg_checksums_15-1.1-1.rhel9.x86_64.rpm pgdg 1.1 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_checksums_15-1.1-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel9.9.aarch64.rpm pgdg 1.4 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_checksums_15-1.4-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_checksums_15-1.4-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel9.7.aarch64.rpm pgdg 1.4 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_checksums_15-1.4-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.3 39.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_checksums_15-1.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel9.aarch64.rpm pgdg 1.3 39.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_checksums_15-1.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_checksums_15 pg_checksums_15-1.1-3PGDG.rhel9.aarch64.rpm pgdg 1.1 40.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_checksums_15-1.1-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_checksums_15 pg_checksums_15-1.1-1.rhel9.aarch64.rpm pgdg 1.1 40.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_checksums_15-1.1-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel10.3.x86_64.rpm pgdg 1.4 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_checksums_15-1.4-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_checksums_15-1.4-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel10.1.x86_64.rpm pgdg 1.4 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_checksums_15-1.4-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.3 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_checksums_15-1.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel10.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_checksums_15-1.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_checksums_15 pg_checksums_15-1.2-1PGDG.rhel10.x86_64.rpm pgdg 1.2 31.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_checksums_15-1.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel10.3.aarch64.rpm pgdg 1.4 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_checksums_15-1.4-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_checksums_15-1.4-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_checksums_15 pg_checksums_15-1.4-4PGDG.rhel10.1.aarch64.rpm pgdg 1.4 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_checksums_15-1.4-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.3 40.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_checksums_15-1.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_checksums_15 pg_checksums_15-1.3-1PGDG.rhel10.aarch64.rpm pgdg 1.3 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_checksums_15-1.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_checksums_15 pg_checksums_15-1.2-1PGDG.rhel10.aarch64.rpm pgdg 1.2 40.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_checksums_15-1.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg12+1_amd64.deb pgdg 1.4 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg12+4_amd64.deb pgdg 1.4 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg12+4_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg12+3_amd64.deb pgdg 1.4 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg12+3_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg12+1_arm64.deb pgdg 1.4 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg12+4_arm64.deb pgdg 1.4 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg12+4_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg12+3_arm64.deb pgdg 1.4 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg12+3_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg13+1_amd64.deb pgdg 1.4 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg13+4_amd64.deb pgdg 1.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg13+4_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg13+3_amd64.deb pgdg 1.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg13+3_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg13+1_arm64.deb pgdg 1.4 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg13+4_arm64.deb pgdg 1.4 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg13+4_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg13+3_arm64.deb pgdg 1.4 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg13+3_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb pgdg 1.4 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb pgdg 1.4 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg22.04+4_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb pgdg 1.4 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg22.04+3_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb pgdg 1.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb pgdg 1.4 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg22.04+4_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb pgdg 1.4 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg22.04+3_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb pgdg 1.4 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb pgdg 1.4 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg24.04+4_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb pgdg 1.4 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg24.04+3_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb pgdg 1.4 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb pgdg 1.4 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg24.04+4_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb pgdg 1.4 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg24.04+3_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb pgdg 1.4 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb pgdg 1.4 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg26.04+4_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb pgdg 1.4 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg26.04+3_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb pgdg 1.4 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb pgdg 1.4 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg26.04+4_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-checksums postgresql-15-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb pgdg 1.4 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-checksums/postgresql-15-pg-checksums_1.4-1.pgdg26.04+3_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_checksums` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_checksums         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_checksums` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_checksums
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_checksums -v 19  # PG 19
pig ext install -y pg_checksums -v 18  # PG 18
pig ext install -y pg_checksums -v 17  # PG 17
pig ext install -y pg_checksums -v 16  # PG 16
pig ext install -y pg_checksums -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_checksums_19       # PG 19
dnf install -y pg_checksums_18       # PG 18
dnf install -y pg_checksums_17       # PG 17
dnf install -y pg_checksums_16       # PG 16
dnf install -y pg_checksums_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-checksums   # PG 19
apt install -y postgresql-18-pg-checksums   # PG 18
apt install -y postgresql-17-pg-checksums   # PG 17
apt install -y postgresql-16-pg-checksums   # PG 16
apt install -y postgresql-15-pg-checksums   # PG 15
```

> 此扩展不需要执行 `CREATE EXTENSION` 语句




## 用法

> [pg_checksums: 在离线 Postgres 集群中激活/停用/验证校验和](https://github.com/credativ/pg_checksums)

`pg_checksums_ext` 是一个命令行工具（基于 PostgreSQL 内置的 `pg_checksums`），可以验证、激活或停用 PostgreSQL 集群的页级校验和。它扩展了内置工具，增加了在线验证、`SIGUSR1` 进度切换、精细进度报告和 I/O 速率限制功能。

### 验证校验和（可在线执行）

```bash
pg_checksums_ext -D /path/to/data --check
```

### 启用校验和（需要干净关闭）

```bash
pg_checksums_ext -D /path/to/data --enable
```

### 禁用校验和（需要干净关闭）

```bash
pg_checksums_ext -D /path/to/data --disable
```

### 其他选项

- `-D, --pgdata` -- 数据目录路径
- `--check` / `--enable` / `--disable` -- 操作模式
- `--progress` -- 显示进度报告
- `--filenode` -- 仅检查特定 filenode
- `--no-sync` -- 跳过 fsync
- `--verbose` -- 详细输出
- `--debug` -- 调试输出
- 发送 `SIGUSR1` 可在操作期间切换进度报告
