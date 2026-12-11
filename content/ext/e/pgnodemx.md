---
title: "pgnodemx"
linkTitle: "pgnodemx"
description: "使用SQL查询获取操作系统指标"
weight: 6450
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgnodemx/pgnodemx">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgnodemx/pgnodemx</div>
    <div class="ext-card__desc">https://github.com/pgnodemx/pgnodemx</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgnodemx-2.0.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgnodemx-2.0.1.tar.gz</div>
    <div class="ext-card__desc">pgnodemx-2.0.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgnodemx`**](/ext/e/pgnodemx) | `2.0.1` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6450  | [**`pgnodemx`**](/ext/e/pgnodemx) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 6460  | [**`pg_proctab`**](/ext/e/pg_proctab) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`system_stats`](/ext/e/system_stats) [`pgmonitor`](/ext/e/pgmonitor) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pgsentinel`](/ext/e/pgsentinel) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pg_stat_kcache`](/ext/e/pg_stat_kcache) [`pgmeminfo`](/ext/e/pgmeminfo) [`pgbouncer_fdw`](/ext/e/pgbouncer_fdw) [`pgpool_adm`](/ext/e/pgpool_adm) [`pgexporter_ext`](/ext/e/pgexporter_ext) [`pg_statvfs`](/ext/e/pg_statvfs) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pg_proctab`](/ext/e/pg_proctab) |
{.ext-table .ext-table--rel}


> Preload; Pigsty fixes unavailable cgroups.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgnodemx` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgnodemx_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgnodemx` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| el9.x86_64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| el9.aarch64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| el10.x86_64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| el10.aarch64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| d12.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| d12.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| d13.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| d13.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u22.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u22.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u24.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u24.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u26.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u26.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
@ el9.x86_64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el9.x86_64.rpm pigsty 2.0.1 106.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgnodemx_19-2.0.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el9.aarch64.rpm pigsty 2.0.1 106.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgnodemx_19-2.0.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el10.x86_64.rpm pigsty 2.0.1 106.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgnodemx_19-2.0.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el10.aarch64.rpm pigsty 2.0.1 106.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgnodemx_19-2.0.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_amd64.deb pigsty 2.0.1 97.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_arm64.deb pigsty 2.0.1 96.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_amd64.deb pigsty 2.0.1 97.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_arm64.deb pigsty 2.0.1 96.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_amd64.deb pigsty 2.0.1 103.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_arm64.deb pigsty 2.0.1 103.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_amd64.deb pigsty 2.0.1 101.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_arm64.deb pigsty 2.0.1 101.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_amd64.deb pigsty 2.0.1 100.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_arm64.deb pigsty 2.0.1 101.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 105.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgnodemx_18-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgnodemx_18-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 104.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgnodemx_18-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgnodemx_18-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 105.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgnodemx_18-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgnodemx_18-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 41.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 41.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 47.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 105.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgnodemx_18-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgnodemx_18-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 94.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 94.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 83.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 94.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 94.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 83.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 95.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 94.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 89.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 94.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 94.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 93.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 88.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 94.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 87.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 93.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 87.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 94.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 93.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 87.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 93.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 87.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 105.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgnodemx_17-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgnodemx_17-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 104.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgnodemx_17-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 41.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgnodemx_17-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgnodemx_17-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgnodemx_17-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 41.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 105.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgnodemx_17-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgnodemx_17-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 84.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 94.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 83.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 84.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 95.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 83.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 103.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 96.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 102.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 101.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 101.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 95.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 94.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 87.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 94.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 87.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 87.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 93.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 87.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 47.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 105.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgnodemx_16-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgnodemx_16-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 104.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgnodemx_16-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 45.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgnodemx_16-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgnodemx_16-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgnodemx_16-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 41.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 47.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 105.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgnodemx_16-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgnodemx_16-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 83.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 94.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 83.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 103.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 96.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 101.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 101.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 101.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 95.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 94.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 87.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 93.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 87.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 87.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 93.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 87.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 106.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgnodemx_15-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgnodemx_15-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgnodemx_15-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 47.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgnodemx_15-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 108.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgnodemx_15-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 108.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgnodemx_15-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 108.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgnodemx_15-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 44.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 108.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgnodemx_15-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 97.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 85.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 95.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 95.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 84.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 97.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 85.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 96.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 95.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 95.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 84.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 104.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 98.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 104.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 104.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 103.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 97.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 96.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 96.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 89.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 95.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 89.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 96.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 96.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 95.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 89.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 95.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 95.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 89.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgnodemx` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgnodemx         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgnodemx` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgnodemx
```

```bash {tab="pig" value="pig"}
pig ext install -y pgnodemx -v 19  # PG 19
pig ext install -y pgnodemx -v 18  # PG 18
pig ext install -y pgnodemx -v 17  # PG 17
pig ext install -y pgnodemx -v 16  # PG 16
pig ext install -y pgnodemx -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgnodemx_19       # PG 19
dnf install -y pgnodemx_18       # PG 18
dnf install -y pgnodemx_17       # PG 17
dnf install -y pgnodemx_16       # PG 16
dnf install -y pgnodemx_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgnodemx   # PG 19
apt install -y postgresql-18-pgnodemx   # PG 18
apt install -y postgresql-17-pgnodemx   # PG 17
apt install -y postgresql-16-pgnodemx   # PG 16
apt install -y postgresql-15-pgnodemx   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pgnodemx'
```


**创建扩展**：

```sql
CREATE EXTENSION "pgnodemx";
```

## 用法

来源：

- [2.0.1 用法与配置](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/README.md)
- [SQL 控制文件](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/pgnodemx.control)
- [SQL 函数与权限](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/pgnodemx--2.0.sql)
- [启动参数实现](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/pgnodemx.c)

`pgnodemx` 让 PostgreSQL 10 及以上版本通过 SQL 读取操作系统指标。2.0.1 软件包安装的 SQL 扩展版本为 2.0。Linux 指标的范围取决于 PostgreSQL 服务进程能看到的文件和命名空间。

### 启用并读取指标

在已有的 `shared_preload_libraries` 列表中加入 `pgnodemx`，重启 PostgreSQL，再由超级用户在需要查询指标的数据库中创建扩展。仅将允许读取主机指标的监控角色加入 `pg_monitor`。

```ini
shared_preload_libraries = 'pgnodemx'
```

```sql
CREATE EXTENSION pgnodemx;
SELECT cgroup_mode(), current_setting('pgnodemx.cgroup_enabled');
SELECT * FROM proc_loadavg();
SELECT * FROM proc_meminfo();
```

### cgroup 与其他数据来源

在 cgroup v2 环境中，下面的查询分别显示控制器路径、当前内存用量和各项内存统计。选择指标文件前请先检查运行模式。未委派控制器时，扩展可能停用 cgroup 指标，其他数据来源仍可使用。

```sql
SELECT controller, path FROM cgroup_path();
SELECT cgroup_scalar_bigint('memory.current');
SELECT * FROM cgroup_setof_kv('memory.stat');
```

- `proc_diskstats`、`proc_network_stats` 和 `proc_pid_stat` 从 `/proc` 读取操作系统及 PostgreSQL 进程的计数器。
- `fsinfo` 返回文件系统统计，`envvar_text` 读取服务进程的环境变量。
- `pgnodemx.containerized` 默认自动判断是否运行在容器内。`pgnodemx.cgrouproot` 默认为 `/sys/fs/cgroup`。Kubernetes Downward API 通过 `pgnodemx.kdapi_path` 读取数据（默认 `/etc/podinfo`）。目录不可访问时，扩展会停用该数据来源。
- 可选的 cgroup v2 子树管理仍处于测试阶段。使用它需要委派控制器，并在启动时启用 `pgnodemx.subtree_enabled`。`set_subtree` 可以移动当前后端所属的子树，普通角色需要单独授予函数执行权限。
