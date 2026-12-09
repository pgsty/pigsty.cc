---
title: "bgw_replstatus"
linkTitle: "bgw_replstatus"
description: "用于汇报本机主从状态的后台工作进程"
weight: 6510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/mhagander/bgw_replstatus">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">mhagander/bgw_replstatus</div>
    <div class="ext-card__desc">https://github.com/mhagander/bgw_replstatus</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`bgw_replstatus`**](/ext/e/bgw_replstatus) | `1.0.8` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6510  | [**`bgw_replstatus`**](/ext/e/bgw_replstatus) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`repmgr`](/ext/e/repmgr) [`pg_failover_slots`](/ext/e/pg_failover_slots) [`pgautofailover`](/ext/e/pgautofailover) [`pgpool_adm`](/ext/e/pgpool_adm) [`pglogical`](/ext/e/pglogical) [`pgactive`](/ext/e/pgactive) [`pglogical_ticker`](/ext/e/pglogical_ticker) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.8` | {{< pgvers "19,18,17,16,15" >}} | `bgw_replstatus` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.8` | {{< pgvers "19,18,17,16,15" >}} | `bgw_replstatus_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.8` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-bgw-replstatus` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.0.8 2 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.0.8 2 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| el9.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 6 | AVAIL PGDG 1.0.8 7 | AVAIL PGDG 1.0.8 6 |
| el9.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 6 | AVAIL PGDG 1.0.8 6 | AVAIL PGDG 1.0.8 6 |
| el10.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 |
| el10.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 |
| d12.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| d12.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| d13.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| d13.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u22.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u22.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u24.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u24.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u26.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u26.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
@ el9.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/bgw_replstatus_18-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/bgw_replstatus_18-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/bgw_replstatus_17-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel8.x86_64.rpm pgdg 1.0.6 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/bgw_replstatus_17-1.0.6-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/bgw_replstatus_17-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel8.aarch64.rpm pgdg 1.0.6 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/bgw_replstatus_17-1.0.6-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel9.x86_64.rpm pgdg 1.0.6 13.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.6-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel9.aarch64.rpm pgdg 1.0.6 13.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.6-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/bgw_replstatus_16-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel8.1.x86_64.rpm pgdg 1.0.6 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/bgw_replstatus_16-1.0.6-2.rhel8.1.x86_64.rpm
@ el8.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/bgw_replstatus_16-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel8.1.aarch64.rpm pgdg 1.0.6 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/bgw_replstatus_16-1.0.6-2.rhel8.1.aarch64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-3PGDG.rhel9.x86_64.rpm pgdg 1.0.6 13.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.6-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel9.1.x86_64.rpm pgdg 1.0.6 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.6-2.rhel9.1.x86_64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel9.1.aarch64.rpm pgdg 1.0.6 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.6-2.rhel9.1.aarch64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/bgw_replstatus_15-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel8.x86_64.rpm pgdg 1.0.6 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/bgw_replstatus_15-1.0.6-1.rhel8.x86_64.rpm
@ el8.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/bgw_replstatus_15-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel8.aarch64.rpm pgdg 1.0.6 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/bgw_replstatus_15-1.0.6-1.rhel8.aarch64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel9.x86_64.rpm pgdg 1.0.6 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.6-1.rhel9.x86_64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel9.aarch64.rpm pgdg 1.0.6 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.6-1.rhel9.aarch64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `bgw_replstatus` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install bgw_replstatus
```

```bash {tab="pig" value="pig"}
pig ext install -y bgw_replstatus -v 19  # PG 19
pig ext install -y bgw_replstatus -v 18  # PG 18
pig ext install -y bgw_replstatus -v 17  # PG 17
pig ext install -y bgw_replstatus -v 16  # PG 16
pig ext install -y bgw_replstatus -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y bgw_replstatus_19       # PG 19
dnf install -y bgw_replstatus_18       # PG 18
dnf install -y bgw_replstatus_17       # PG 17
dnf install -y bgw_replstatus_16       # PG 16
dnf install -y bgw_replstatus_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-bgw-replstatus   # PG 19
apt install -y postgresql-18-bgw-replstatus   # PG 18
apt install -y postgresql-17-bgw-replstatus   # PG 17
apt install -y postgresql-16-bgw-replstatus   # PG 16
apt install -y postgresql-15-bgw-replstatus   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'bgw_replstatus'
```





## 用法

> [bgw_replstatus: 用于负载均衡器的轻量级复制状态检查器](https://github.com/mhagander/bgw_replstatus)

bgw_replstatus 是一个后台工作进程，它监听 TCP 端口并立即报告节点是 `MASTER` 还是 `STANDBY`。专为负载均衡器健康检查设计，无需建立完整的 PostgreSQL 连接。

### 工作原理

任何到配置端口的 TCP 连接都会立即收到文本响应（`MASTER` 或 `STANDBY`），然后连接关闭。无需发送请求。

### 快速测试

```bash
nc localhost 5400
# 输出：MASTER（或 STANDBY）
```

### HAProxy 配置示例

```haproxy
frontend test
    bind 127.0.0.1:5999
    default_backend pgcluster

backend pgcluster
    mode tcp
    option tcp-check
    tcp-check expect string MASTER
    server s1 127.0.0.1:5500 check port 5400
    server s2 127.0.0.1:5501 check port 5401 backup
    server s3 127.0.0.1:5502 check port 5402 backup
```

### 配置

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `bgw_replstatus.port` | 5400 | 监听的 TCP 端口 |
| `bgw_replstatus.bind` | (通配符) | 绑定的 IP 地址 |

**安全提示**：没有源地址验证。请使用主机防火墙保护该端口。
