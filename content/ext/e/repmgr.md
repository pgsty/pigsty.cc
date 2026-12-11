---
title: "repmgr"
linkTitle: "repmgr"
description: "PostgreSQL复制管理组件"
weight: 9710
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/repmgr">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">EnterpriseDB/repmgr</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/repmgr</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/repmgr-5.5.2.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">repmgr-5.5.2.tar.gz</div>
    <div class="ext-card__desc">repmgr-5.5.2.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`repmgr`**](/ext/e/repmgr) | `5.5.2` | <a class="ext-badge ext-badge--cate etl" href="/ext/cate/etl">ETL</a> | <a class="ext-badge ext-badge--license gpl30" href="/ext/license#gpl30">GPL-3.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9710  | [**`repmgr`**](/ext/e/repmgr) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `repmgr` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_failover_slots`](/ext/e/pg_failover_slots) [`bgw_replstatus`](/ext/e/bgw_replstatus) [`pgautofailover`](/ext/e/pgautofailover) [`pgpool_adm`](/ext/e/pgpool_adm) [`pglogical`](/ext/e/pglogical) [`pgactive`](/ext/e/pgactive) [`pglogical_ticker`](/ext/e/pglogical_ticker) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.5.2` | {{< pgvers "19,18,17,16,15" >}} | `repmgr` | - |
| [**RPM**](/ext/rpm#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.5.2` | {{< pgvers "19,18,17,16,15" >}} | `repmgr_$v` | - |
| [**DEB**](/ext/deb#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.5.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-repmgr` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 5 | AVAIL PGDG 5.5.2 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 5 | AVAIL PGDG 5.5.2 7 |
| el9.x86_64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 13 |
| el9.aarch64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 12 |
| el10.x86_64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 |
| el10.aarch64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 |
| d12.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| d12.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| d13.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| d13.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u22.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u22.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u24.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u24.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u26.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u26.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 270.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/repmgr_19-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 270.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/repmgr_19-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 270.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/repmgr_19-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el9.x86_64.rpm pigsty 5.5.1 264.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/repmgr_19-5.5.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/repmgr_19-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/repmgr_19-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/repmgr_19-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el9.aarch64.rpm pigsty 5.5.1 255.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/repmgr_19-5.5.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/repmgr_19-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/repmgr_19-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/repmgr_19-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el10.x86_64.rpm pigsty 5.5.1 265.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/repmgr_19-5.5.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/repmgr_19-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/repmgr_19-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/repmgr_19-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el10.aarch64.rpm pigsty 5.5.1 256.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/repmgr_19-5.5.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 251.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 250.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 250.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_amd64.deb pigsty 5.5.1 259.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 226.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 226.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 226.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_arm64.deb pigsty 5.5.1 235.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 251.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 251.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 250.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~trixie_amd64.deb pigsty 5.5.1 259.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 226.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 226.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 225.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~trixie_arm64.deb pigsty 5.5.1 235.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 239.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 239.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 239.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~jammy_amd64.deb pigsty 5.5.1 262.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~jammy_arm64.deb pigsty 5.5.1 250.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 236.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 236.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 235.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~noble_amd64.deb pigsty 5.5.1 257.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 209.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 209.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 209.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~noble_arm64.deb pigsty 5.5.1 245.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 237.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 237.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 236.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~resolute_amd64.deb pigsty 5.5.1 258.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~resolute_arm64.deb pigsty 5.5.1 247.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 299.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.0 295.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 289.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.0 285.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.0-6PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 269.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 269.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 269.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 268.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 266.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.0 266.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.6.x86_64.rpm pgdg 5.5.0 267.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.0-6PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 261.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 261.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 260.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.0 260.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.6.aarch64.rpm pgdg 5.5.0 260.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.0-6PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 271.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 269.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.1.x86_64.rpm pgdg 5.5.0 269.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.0-6PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.0.x86_64.rpm pgdg 5.5.0 270.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.0-6PGDGrhel10.0.x86_64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 263.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 263.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 263.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.1.aarch64.rpm pgdg 5.5.0 261.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.0-6PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.0.aarch64.rpm pgdg 5.5.0 261.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.0-6PGDGrhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 248.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 248.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 247.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 226.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 226.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 226.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 248.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 248.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 247.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 225.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 225.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 225.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 235.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 209.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 299.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel8.x86_64.rpm pgdg 5.5.0 295.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 289.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel8.aarch64.rpm pgdg 5.5.0 285.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 269.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 269.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 269.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 266.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel9.x86_64.rpm pgdg 5.5.0 267.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 261.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 260.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel9.aarch64.rpm pgdg 5.5.0 261.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 271.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 270.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.0-3PGDG.rhel10.x86_64.rpm pgdg 5.5.0 270.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.0-3PGDG.rhel10.aarch64.rpm pgdg 5.5.0 261.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 248.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 248.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 247.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 226.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 226.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 226.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 248.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 248.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 248.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 226.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 226.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 225.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 237.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 237.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 213.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 213.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 211.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 296.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 295.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 295.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel8.x86_64.rpm pgdg 5.5.0 293.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel8.x86_64.rpm pgdg 5.4.1 291.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 286.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 285.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 285.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel8.aarch64.rpm pgdg 5.5.0 282.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel8.aarch64.rpm pgdg 5.4.1 280.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.4.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 269.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 269.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 269.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 266.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel9.x86_64.rpm pgdg 5.5.0 268.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel9.x86_64.rpm pgdg 5.4.1 266.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 261.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 260.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel9.aarch64.rpm pgdg 5.5.0 261.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel9.aarch64.rpm pgdg 5.4.1 261.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.4.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 271.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 269.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.0-3PGDG.rhel10.x86_64.rpm pgdg 5.5.0 270.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 263.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.0-3PGDG.rhel10.aarch64.rpm pgdg 5.5.0 261.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 246.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 246.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 245.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 225.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 224.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 224.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 246.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 246.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 245.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 223.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 223.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 223.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 235.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 235.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 234.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 211.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 210.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 231.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 231.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 230.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 206.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 207.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 206.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 209.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 209.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 295.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 294.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 294.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel8.x86_64.rpm pgdg 5.5.0 291.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel8.x86_64.rpm pgdg 5.4.1 290.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.4.0-1.rhel8.x86_64.rpm pgdg 5.4.0 289.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.4.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.3.3-1.rhel8.x86_64.rpm pgdg 5.3.3 286.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.3.3-1.rhel8.x86_64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 286.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 285.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 284.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel8.aarch64.rpm pgdg 5.5.0 282.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel8.aarch64.rpm pgdg 5.4.1 280.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.4.0-1.rhel8.aarch64.rpm pgdg 5.4.0 280.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.4.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.3.3-1.rhel8.aarch64.rpm pgdg 5.3.3 276.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.3.3-1.rhel8.aarch64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 271.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 270.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 270.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 270.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 270.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 270.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 268.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel9.x86_64.rpm pgdg 5.5.0 270.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel9.x86_64.rpm pgdg 5.4.1 268.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.4.0-1.rhel9.x86_64.rpm pgdg 5.4.0 268.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.4.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.3.3-1.rhel9.x86_64.rpm pgdg 5.3.3 266.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.3.3-1.rhel9.x86_64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 264.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 264.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 264.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 263.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 263.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 263.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 263.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 263.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 261.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel9.aarch64.rpm pgdg 5.5.0 263.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel9.aarch64.rpm pgdg 5.4.1 263.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.4.0-1.rhel9.aarch64.rpm pgdg 5.4.0 262.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.4.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 272.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 272.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 272.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 270.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.0-3PGDG.rhel10.x86_64.rpm pgdg 5.5.0 270.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 263.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 263.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 263.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 263.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 263.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.0-3PGDG.rhel10.aarch64.rpm pgdg 5.5.0 262.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 245.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 245.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 244.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 223.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 223.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 222.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 245.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 245.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 244.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 223.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 223.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 222.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 235.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 211.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 231.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 207.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 231.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `repmgr` 扩展的 RPM / DEB 包：

```bash
pig build pkg repmgr         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `repmgr` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install repmgr
```

```bash {tab="pig" value="pig"}
pig ext install -y repmgr -v 19  # PG 19
pig ext install -y repmgr -v 18  # PG 18
pig ext install -y repmgr -v 17  # PG 17
pig ext install -y repmgr -v 16  # PG 16
pig ext install -y repmgr -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y repmgr_19       # PG 19
dnf install -y repmgr_18       # PG 18
dnf install -y repmgr_17       # PG 17
dnf install -y repmgr_16       # PG 16
dnf install -y repmgr_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-repmgr   # PG 19
apt install -y postgresql-18-repmgr   # PG 18
apt install -y postgresql-17-repmgr   # PG 17
apt install -y postgresql-16-repmgr   # PG 16
apt install -y postgresql-15-repmgr   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'repmgr'
```


**创建扩展**：

```sql
CREATE EXTENSION "repmgr";
```

## 用法

来源：

- [README v5.5.2](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/README.md)
- [Control](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/repmgr.control)
- [SQL 5.5](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/repmgr--5.5.sql)
- [Quickstart](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/doc/quickstart.xml)
- [repmgrd configuration](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/doc/repmgrd-configuration.xml)
- [Upgrade guide](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/doc/upgrading-repmgr.xml)
- [5.5.2 release](https://github.com/EnterpriseDB/repmgr/releases/tag/v5.5.2)

`repmgr` 管理 PostgreSQL 物理复制、监控与故障切换。发行版 5.5.2 支持 PostgreSQL 13–19，SQL 扩展版本仍为 5.5；它进一步修复 SSH 命令及配置值转义问题，应将命令注入修复纳入升级评估。集群各节点应使用同一 repmgr 发布版本。

### 启用

使用独立的元数据数据库与管理角色，并配置复制连接及所需的 SSH 访问。上游快速入门使用超级用户角色；普通角色需要为高权限操作提供 `--superuser`。以下 SQL 应在元数据数据库内以足够权限执行：

```sql
CREATE EXTENSION repmgr;
```

### 配置

在每个节点上创建 `repmgr.conf`：

```ini
node_id=1
node_name='node1'
conninfo='host=node1 dbname=repmgr user=repmgr'
data_directory='/var/lib/postgresql/data'
```

### 注册主节点

```bash
repmgr -f /etc/repmgr.conf primary register
```

### 克隆并注册备节点

```bash
# Clone from primary
repmgr -h primary-host -U repmgr -d repmgr -f /etc/repmgr.conf standby clone

# Start the standby
pg_ctl -D /var/lib/postgresql/data start

# Register the standby
repmgr -f /etc/repmgr.conf standby register
```

### 监控

```bash
# Show cluster status
repmgr -f /etc/repmgr.conf cluster show

# Show replication status
repmgr -f /etc/repmgr.conf node status
```

### 手动切换

将备节点提升为主节点（计划性切换）：

```bash
repmgr -f /etc/repmgr.conf standby switchover
```

### 使用 repmgrd 自动故障转移

使用 `repmgrd` 前，在每个节点配置以下参数并重启 PostgreSQL：

```ini
shared_preload_libraries = 'repmgr'
```

在每个节点上启动 repmgr 守护进程：

```bash
repmgrd -f /etc/repmgr.conf
```

在 `repmgr.conf` 中配置故障转移：

```ini
failover='automatic'
promote_command='repmgr standby promote -f /etc/repmgr.conf'
follow_command='repmgr standby follow -f /etc/repmgr.conf --upstream-node-id=%n'
```

### 关键命令

- `repmgr primary register` - 注册主节点
- `repmgr standby clone` - 从主节点克隆备节点
- `repmgr standby register` - 注册备节点
- `repmgr standby promote` - 将备节点提升为主节点
- `repmgr standby follow` - 跟随新的主节点
- `repmgr standby switchover` - 计划性切换
- `repmgr cluster show` - 显示集群状态
- `repmgr cluster event` - 显示集群事件
- `repmgr node check` - 节点健康检查

### 5.5.2 升级

按升级指南暂停或停止自动故障转移，更新各节点的程序，再重启正在运行的 `repmgrd` 并检查集群状态。5.5.0 与 5.5.2 的 SQL 版本均为 `5.5`，不要尝试更新到不存在的 SQL 版本 5.5.2；从更早的 SQL 版本升级时，应遵循对应的扩展升级链。
