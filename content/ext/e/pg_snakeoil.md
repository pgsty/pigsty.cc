---
title: "pg_snakeoil"
linkTitle: "pg_snakeoil"
description: "基于 ClamAV 的 PostgreSQL 反病毒扩展"
weight: 7380
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/credativ/pg_snakeoil">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">credativ/pg_snakeoil</div>
    <div class="ext-card__desc">https://github.com/credativ/pg_snakeoil</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_snakeoil-1.4.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_snakeoil-1.4.tar.gz</div>
    <div class="ext-card__desc">pg_snakeoil-1.4.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_snakeoil`**](/ext/e/pg_snakeoil) | `1.4` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7380  | [**`pg_snakeoil`**](/ext/e/pg_snakeoil) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_roast`](/ext/e/pg_roast) [`pg_permissions`](/ext/e/pg_permissions) [`pg_auditor`](/ext/e/pg_auditor) [`pgaudit`](/ext/e/pgaudit) [`set_user`](/ext/e/set_user) [`pgauditlogtofile`](/ext/e/pgauditlogtofile) [`pgmemento`](/ext/e/pgmemento) [`table_log`](/ext/e/table_log) [`pg_readonly`](/ext/e/pg_readonly) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires ClamAV.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_snakeoil` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_snakeoil_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-snakeoil` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 | AVAIL PGDG 1.4 2 |
| el9.x86_64 | AVAIL PIGSTY 1.4 1 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 |
| el9.aarch64 | AVAIL PIGSTY 1.4 1 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 |
| el10.x86_64 | AVAIL PIGSTY 1.4 1 | AVAIL PGDG 1.4 4 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 |
| el10.aarch64 | AVAIL PIGSTY 1.4 1 | AVAIL PGDG 1.4 4 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 | AVAIL PGDG 1.4 5 |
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
@ el9.x86_64 19 pg_snakeoil_19 pg_snakeoil_19-1.4-1PGSTY.el9.x86_64.rpm pigsty 1.4 24.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_snakeoil_19-1.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_snakeoil_19 pg_snakeoil_19-1.4-1PGSTY.el9.aarch64.rpm pigsty 1.4 24.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_snakeoil_19-1.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_snakeoil_19 pg_snakeoil_19-1.4-1PGSTY.el10.x86_64.rpm pigsty 1.4 24.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_snakeoil_19-1.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_snakeoil_19 pg_snakeoil_19-1.4-1PGSTY.el10.aarch64.rpm pigsty 1.4 24.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_snakeoil_19-1.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg12+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg12+2_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg12+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg12+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg12+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg12+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg13+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg13+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg13+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg13+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg13+2_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg13+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg22.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg22.04+2_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg22.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg22.04+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg22.04+2_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg22.04+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg24.04+2_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg24.04+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg26.04+1_amd64.deb pgdg 1.4 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg26.04+2_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg26.04+1_amd64.deb pgdg 1.4 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-5.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg26.04+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-snakeoil postgresql-19-snakeoil_1.4-4.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-19-snakeoil_1.4-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel8.10.x86_64.rpm pgdg 1.4 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_snakeoil_18-1.4-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-1PGDG.rhel8.x86_64.rpm pgdg 1.4 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_snakeoil_18-1.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel8.10.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_snakeoil_18-1.4-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-1PGDG.rhel8.aarch64.rpm pgdg 1.4 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_snakeoil_18-1.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel9.9.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_snakeoil_18-1.4-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel9.8.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_snakeoil_18-1.4-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel9.7.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_snakeoil_18-1.4-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_snakeoil_18-1.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-1PGDG.rhel9.x86_64.rpm pgdg 1.4 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_snakeoil_18-1.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel9.9.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_snakeoil_18-1.4-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel9.8.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_snakeoil_18-1.4-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel9.7.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_snakeoil_18-1.4-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_snakeoil_18-1.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-1PGDG.rhel9.aarch64.rpm pgdg 1.4 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_snakeoil_18-1.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel10.3.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_snakeoil_18-1.4-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel10.2.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_snakeoil_18-1.4-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel10.1.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_snakeoil_18-1.4-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_snakeoil_18-1.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel10.3.aarch64.rpm pgdg 1.4 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_snakeoil_18-1.4-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel10.2.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_snakeoil_18-1.4-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-6PGDG.rhel10.1.aarch64.rpm pgdg 1.4 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_snakeoil_18-1.4-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_snakeoil_18 pg_snakeoil_18-1.4-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_snakeoil_18-1.4-3PGDG.rhel10.2.aarch64.rpm
@ d12.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg12+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg12+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg12+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg12+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg12+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg12+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg13+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg13+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg13+1_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg13+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg13+2_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg13+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg22.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg22.04+2_amd64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg22.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg22.04+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg22.04+2_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg22.04+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg24.04+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg24.04+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg26.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg26.04+2_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg26.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-5.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg26.04+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-snakeoil postgresql-18-snakeoil_1.4-4.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-18-snakeoil_1.4-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel8.10.x86_64.rpm pgdg 1.4 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_snakeoil_17-1.4-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-1PGDG.rhel8.x86_64.rpm pgdg 1.4 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_snakeoil_17-1.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel8.10.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_snakeoil_17-1.4-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-1PGDG.rhel8.aarch64.rpm pgdg 1.4 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_snakeoil_17-1.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel9.9.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_snakeoil_17-1.4-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel9.8.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_snakeoil_17-1.4-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel9.7.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_snakeoil_17-1.4-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_snakeoil_17-1.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-1PGDG.rhel9.x86_64.rpm pgdg 1.4 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_snakeoil_17-1.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel9.9.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_snakeoil_17-1.4-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel9.8.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_snakeoil_17-1.4-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel9.7.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_snakeoil_17-1.4-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_snakeoil_17-1.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-1PGDG.rhel9.aarch64.rpm pgdg 1.4 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_snakeoil_17-1.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel10.3.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_snakeoil_17-1.4-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel10.2.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_snakeoil_17-1.4-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel10.1.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_snakeoil_17-1.4-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_snakeoil_17-1.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-1PGDG.rhel10.x86_64.rpm pgdg 1.4 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_snakeoil_17-1.4-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel10.3.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_snakeoil_17-1.4-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel10.2.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_snakeoil_17-1.4-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-6PGDG.rhel10.1.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_snakeoil_17-1.4-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_snakeoil_17-1.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_snakeoil_17 pg_snakeoil_17-1.4-1PGDG.rhel10.aarch64.rpm pgdg 1.4 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_snakeoil_17-1.4-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg12+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg12+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg12+1_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg12+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg12+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg12+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg13+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg13+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg13+1_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg13+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg13+2_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg13+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg22.04+1_amd64.deb pgdg 1.4 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg22.04+2_amd64.deb pgdg 1.4 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg22.04+1_amd64.deb pgdg 1.4 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg22.04+1_arm64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg22.04+2_arm64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg22.04+1_arm64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg24.04+2_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg24.04+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg26.04+1_amd64.deb pgdg 1.4 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg26.04+2_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg26.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-5.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg26.04+2_arm64.deb pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-snakeoil postgresql-17-snakeoil_1.4-4.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-17-snakeoil_1.4-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel8.10.x86_64.rpm pgdg 1.4 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_snakeoil_16-1.4-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-1PGDG.rhel8.x86_64.rpm pgdg 1.4 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_snakeoil_16-1.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel8.10.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_snakeoil_16-1.4-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-1PGDG.rhel8.aarch64.rpm pgdg 1.4 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_snakeoil_16-1.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel9.9.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_snakeoil_16-1.4-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel9.8.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_snakeoil_16-1.4-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel9.7.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_snakeoil_16-1.4-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_snakeoil_16-1.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-1PGDG.rhel9.x86_64.rpm pgdg 1.4 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_snakeoil_16-1.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel9.9.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_snakeoil_16-1.4-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel9.8.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_snakeoil_16-1.4-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel9.7.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_snakeoil_16-1.4-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_snakeoil_16-1.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-1PGDG.rhel9.aarch64.rpm pgdg 1.4 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_snakeoil_16-1.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel10.3.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_snakeoil_16-1.4-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel10.2.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_snakeoil_16-1.4-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel10.1.x86_64.rpm pgdg 1.4 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_snakeoil_16-1.4-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_snakeoil_16-1.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-1PGDG.rhel10.x86_64.rpm pgdg 1.4 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_snakeoil_16-1.4-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel10.3.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_snakeoil_16-1.4-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel10.2.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_snakeoil_16-1.4-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-6PGDG.rhel10.1.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_snakeoil_16-1.4-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_snakeoil_16-1.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_snakeoil_16 pg_snakeoil_16-1.4-1PGDG.rhel10.aarch64.rpm pgdg 1.4 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_snakeoil_16-1.4-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg12+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg12+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg12+1_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg12+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg12+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg12+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg13+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg13+2_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg13+1_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg13+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg13+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg13+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg22.04+1_amd64.deb pgdg 1.4 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg22.04+2_amd64.deb pgdg 1.4 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg22.04+1_amd64.deb pgdg 1.4 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg22.04+1_arm64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg22.04+2_arm64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg22.04+1_arm64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg24.04+2_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg24.04+1_amd64.deb pgdg 1.4 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg24.04+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg24.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg26.04+1_amd64.deb pgdg 1.4 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg26.04+2_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg26.04+1_amd64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-5.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg26.04+2_arm64.deb pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-snakeoil postgresql-16-snakeoil_1.4-4.pgdg26.04+1_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-16-snakeoil_1.4-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel8.10.x86_64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_snakeoil_15-1.4-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-1PGDG.rhel8.x86_64.rpm pgdg 1.4 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_snakeoil_15-1.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel8.10.aarch64.rpm pgdg 1.4 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_snakeoil_15-1.4-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-1PGDG.rhel8.aarch64.rpm pgdg 1.4 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_snakeoil_15-1.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel9.9.x86_64.rpm pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_snakeoil_15-1.4-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel9.8.x86_64.rpm pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_snakeoil_15-1.4-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel9.7.x86_64.rpm pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_snakeoil_15-1.4-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_snakeoil_15-1.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-1PGDG.rhel9.x86_64.rpm pgdg 1.4 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_snakeoil_15-1.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel9.9.aarch64.rpm pgdg 1.4 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_snakeoil_15-1.4-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel9.8.aarch64.rpm pgdg 1.4 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_snakeoil_15-1.4-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel9.7.aarch64.rpm pgdg 1.4 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_snakeoil_15-1.4-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_snakeoil_15-1.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-1PGDG.rhel9.aarch64.rpm pgdg 1.4 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_snakeoil_15-1.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel10.3.x86_64.rpm pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_snakeoil_15-1.4-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel10.2.x86_64.rpm pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_snakeoil_15-1.4-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel10.1.x86_64.rpm pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_snakeoil_15-1.4-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_snakeoil_15-1.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-1PGDG.rhel10.x86_64.rpm pgdg 1.4 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_snakeoil_15-1.4-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel10.3.aarch64.rpm pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_snakeoil_15-1.4-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel10.2.aarch64.rpm pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_snakeoil_15-1.4-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-6PGDG.rhel10.1.aarch64.rpm pgdg 1.4 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_snakeoil_15-1.4-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_snakeoil_15-1.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_snakeoil_15 pg_snakeoil_15-1.4-1PGDG.rhel10.aarch64.rpm pgdg 1.4 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_snakeoil_15-1.4-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg12+1_amd64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg12+2_amd64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg12+1_amd64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg12+1_arm64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg12+2_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg12+1_arm64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg13+1_amd64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg13+2_amd64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg13+1_amd64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg13+1_arm64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg13+2_arm64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg13+1_arm64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg22.04+1_amd64.deb pgdg 1.4 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg22.04+2_amd64.deb pgdg 1.4 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg22.04+1_amd64.deb pgdg 1.4 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg22.04+1_arm64.deb pgdg 1.4 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg22.04+2_arm64.deb pgdg 1.4 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg22.04+1_arm64.deb pgdg 1.4 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg24.04+1_amd64.deb pgdg 1.4 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg24.04+2_amd64.deb pgdg 1.4 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg24.04+1_amd64.deb pgdg 1.4 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg24.04+1_arm64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg24.04+2_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg24.04+1_arm64.deb pgdg 1.4 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg26.04+1_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg26.04+2_amd64.deb pgdg 1.4 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg26.04+1_amd64.deb pgdg 1.4 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-5.pgdg26.04+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg26.04+2_arm64.deb pgdg 1.4 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-snakeoil postgresql-15-snakeoil_1.4-4.pgdg26.04+1_arm64.deb pgdg 1.4 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-snakeoil/postgresql-15-snakeoil_1.4-4.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_snakeoil` 扩展的 RPM 包：

```bash
pig build pkg pg_snakeoil         # 构建 RPM 包
```


## 安装

您可以直接安装 `pg_snakeoil` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_snakeoil
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_snakeoil -v 19  # PG 19
pig ext install -y pg_snakeoil -v 18  # PG 18
pig ext install -y pg_snakeoil -v 17  # PG 17
pig ext install -y pg_snakeoil -v 16  # PG 16
pig ext install -y pg_snakeoil -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_snakeoil_19       # PG 19
dnf install -y pg_snakeoil_18       # PG 18
dnf install -y pg_snakeoil_17       # PG 17
dnf install -y pg_snakeoil_16       # PG 16
dnf install -y pg_snakeoil_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-snakeoil   # PG 19
apt install -y postgresql-18-snakeoil   # PG 18
apt install -y postgresql-17-snakeoil   # PG 17
apt install -y postgresql-16-snakeoil   # PG 16
apt install -y postgresql-15-snakeoil   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_snakeoil'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_snakeoil";
```




## 用法

> [pg_snakeoil: PostgreSQL 数据的 ClamAV 防病毒扫描](https://github.com/credativ/pg_snakeoil)

`pg_snakeoil` 提供对 PostgreSQL 中存储数据的 ClamAV 病毒扫描功能，不干扰正常的数据库操作。

```sql
CREATE EXTENSION pg_snakeoil;
```

### 函数

| 函数 | 返回类型 | 描述 |
|----------|---------|-------------|
| `so_is_infected(text)` | `bool` | 检查文本数据是否匹配病毒特征 |
| `so_is_infected(bytea)` | `bool` | 检查 bytea 数据是否匹配病毒特征 |
| `so_virus_name(text)` | `text` | 如果感染则返回病毒名称，否则返回空字符串 |
| `so_virus_name(bytea)` | `text` | 如果感染则返回病毒名称，否则返回 NULL |
| `so_update_signatures()` | `bool` | 重新加载病毒特征库，如有变化返回 true |

### 即时扫描

```sql
SELECT so_is_infected('Not a virus!');
-- f

SELECT so_is_infected('X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*');
-- t

SELECT so_virus_name('X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*');
-- Eicar-Test-Signature
```

### 使用域进行实时防护

```sql
CREATE DOMAIN safe_text AS text CHECK (NOT so_is_infected(value));
CREATE TABLE t1 (safe safe_text);

INSERT INTO t1 VALUES ('This text is safe!');
-- INSERT

INSERT INTO t1 VALUES('X5O!P%@AP...');
-- NOTICE: Virus found: Eicar-Test-Signature
-- ERROR: value for domain safe_text violates check constraint "safe_text_check"
```

### 使用触发器进行实时防护

```sql
CREATE OR REPLACE FUNCTION check_virus() RETURNS trigger AS $$
BEGIN
    IF so_is_infected(NEW.content) THEN
        RAISE EXCEPTION 'Virus detected: %', so_virus_name(NEW.content);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER virus_check BEFORE INSERT OR UPDATE ON uploads
    FOR EACH ROW EXECUTE FUNCTION check_virus();
```
