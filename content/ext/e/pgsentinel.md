---
title: "pgsentinel"
linkTitle: "pgsentinel"
description: "活跃会话历史"
weight: 6410
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgsentinel/pgsentinel">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgsentinel/pgsentinel</div>
    <div class="ext-card__desc">https://github.com/pgsentinel/pgsentinel</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgsentinel-1.5.2.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgsentinel-1.5.2.tar.gz</div>
    <div class="ext-card__desc">pgsentinel-1.5.2.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgsentinel`**](/ext/e/pgsentinel) | `1.5.2` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6410  | [**`pgsentinel`**](/ext/e/pgsentinel) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pg_profile`](/ext/e/pg_profile) [`pg_stat_monitor`](/ext/e/pg_stat_monitor) [`pg_wait_sampling`](/ext/e/pg_wait_sampling) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pgmonitor`](/ext/e/pgmonitor) [`system_stats`](/ext/e/system_stats) [`pgnodemx`](/ext/e/pgnodemx) [`powa`](/ext/e/powa) [`pg_stat_statements`](/ext/e/pg_stat_statements) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload with pg_stat_statements.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pgsentinel` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pgsentinel_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgsentinel` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.5.2 5 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.5.2 5 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 |
| el9.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| el9.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| el10.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| el10.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| d12.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d12.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d13.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d13.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u22.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u22.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u24.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u24.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u26.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u26.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
@ el9.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 50.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 47.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel10.x86_64.rpm pgdg 1.2.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel10.aarch64.rpm pgdg 1.2.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.2.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 59.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 57.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel10.x86_64.rpm pgdg 1.2.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel10.aarch64.rpm pgdg 1.2.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.2.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 58.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 57.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel10.x86_64.rpm pgdg 1.2.0 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel10.aarch64.rpm pgdg 1.2.0 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.2.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 58.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgsentinel` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgsentinel         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgsentinel` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgsentinel
```

```bash {tab="pig" value="pig"}
pig ext install -y pgsentinel -v 19  # PG 19
pig ext install -y pgsentinel -v 18  # PG 18
pig ext install -y pgsentinel -v 17  # PG 17
pig ext install -y pgsentinel -v 16  # PG 16
pig ext install -y pgsentinel -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgsentinel_19       # PG 19
dnf install -y pgsentinel_18       # PG 18
dnf install -y pgsentinel_17       # PG 17
dnf install -y pgsentinel_16       # PG 16
dnf install -y pgsentinel_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgsentinel   # PG 19
apt install -y postgresql-18-pgsentinel   # PG 18
apt install -y postgresql-17-pgsentinel   # PG 17
apt install -y postgresql-16-pgsentinel   # PG 16
apt install -y postgresql-15-pgsentinel   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pgsentinel'
```


**创建扩展**：

```sql
CREATE EXTENSION "pgsentinel";
```

## 用法

来源：

- [v1.5.2 README](https://github.com/pgsentinel/pgsentinel/blob/v1.5.2/README.md)
- [v1.5.2 发布](https://github.com/pgsentinel/pgsentinel/releases/tag/v1.5.2)
- [1.5.1 至 1.5.2 SQL](https://github.com/pgsentinel/pgsentinel/blob/v1.5.2/src/pgsentinel--1.5.1--1.5.2.sql)
- [v1.5.2 控制文件](https://github.com/pgsentinel/pgsentinel/blob/v1.5.2/src/pgsentinel.control)

`pgsentinel` 1.5.2 通过在固定时间间隔内采样 `pg_stat_activity` 并将活动与 `pg_stat_statements` 查询统计信息关联来记录活跃会话历史。它最近的样本存储在由后台工作进程管理的共享内存环形缓冲区中。1.5.2 版固定了工作进程的搜索路径，为查询补充模式限定，并限制 `ProcEntryArray` 的大小。

```ini
shared_preload_libraries = 'pg_stat_statements,pgsentinel'
pg_stat_statements.track = all
pgsentinel.db_name = 'postgres'
```

重启 PostgreSQL，然后在用于工作的数据库中启用这两个扩展：

```sql
CREATE EXTENSION pg_stat_statements;
CREATE EXTENSION pgsentinel;
```

### 活跃会话历史

```sql
SELECT ash_time, datname, usename, pid, state,
       wait_event_type, wait_event, query, queryid
FROM pg_active_session_history
ORDER BY ash_time DESC;
```

除了 `pg_stat_activity` 之外的关键列：

| 列 | 描述 |
|--------|-------------|
| `ash_time` | 采样时间戳 |
| `top_level_query` | PL/pgSQL 的顶级语句（如果适用） |
| `query` | 包含实际参数值的语句 |
| `cmdtype` | 语句类型：SELECT, UPDATE, INSERT, DELETE, UTILITY, UNKNOWN, NOTHING |
| `queryid` | 与 `pg_stat_statements` 的链接 |
| `blockers` | 阻塞进程的数量 |
| `blockerpid` | 阻塞进程的 PID |
| `blocker_state` | 阻塞者的状态 |

### 查询统计历史

启用时，pgsentinel 还会并发地采样 `pg_stat_statements`：

```sql
SELECT ash_time, queryid, calls, total_exec_time, rows,
       shared_blks_hit, shared_blks_read
FROM pg_stat_statements_history
ORDER BY ash_time DESC;
```

### 示例：等待分析

```sql
-- Top wait events in the last hour
SELECT wait_event_type, wait_event, count(*)
FROM pg_active_session_history
WHERE ash_time > now() - interval '1 hour'
  AND wait_event IS NOT NULL
GROUP BY 1, 2
ORDER BY 3 DESC;

-- Blocking analysis
SELECT blockerpid, blocker_state, count(*)
FROM pg_active_session_history
WHERE blockers > 0
GROUP BY 1, 2
ORDER BY 3 DESC;
```

### 配置

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `pgsentinel_ash.sampling_period` | 1 | 每秒采样周期 |
| `pgsentinel_ash.max_entries` | 1000 | ASH 的环形缓冲区大小 |
| `pgsentinel.db_name` | `postgres` | 工作连接的数据库 |
| `pgsentinel_ash.track_idle_trans` | `false` | 跟踪 idle-in-transaction 会话 |
| `pgsentinel_pgssh.max_entries` | 1000 | pg_stat_statements 历史的环形缓冲区大小 |
| `pgsentinel_pgssh.enable` | `false` | 启用 pg_stat_statements 历史 |
{.wide .expand}

### 版本和权限变化

1.5.0 将 `queryid` 与 `nested_queryid` 分开：PostgreSQL 16 及以上的前者来自活动查询标识，后者来自内层解析语句；更早版本中二者一致。升级会重建历史视图，须先检查依赖视图及授权。

1.5.2 保留 1.5.1 的权限加固，并进一步收紧工作进程的搜索路径处理、查询模式限定和 `ProcEntryArray` 大小。安装新文件后必须应用 SQL 升级，并仅向确有需要的角色授权：

```sql
ALTER EXTENSION pgsentinel UPDATE TO '1.5.2';
```

历史记录位于有限的共享内存环形缓冲区中，需要长期保留时应另行导出。采样查询文本可能包含敏感值，还应检查历史视图的访问权限。上游 CI 覆盖 PostgreSQL 10–19。
