---
title: "pgmeminfo"
linkTitle: "pgmeminfo"
description: "显示内存使用情况"
weight: 6520
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/okbob/pgmeminfo">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">okbob/pgmeminfo</div>
    <div class="ext-card__desc">https://github.com/okbob/pgmeminfo</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgmeminfo-VERSION_1_0_1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgmeminfo-VERSION_1_0_1.tar.gz</div>
    <div class="ext-card__desc">pgmeminfo-VERSION_1_0_1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgmeminfo`**](/ext/e/pgmeminfo) | `1.0.1` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6520  | [**`pgmeminfo`**](/ext/e/pgmeminfo) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgnodemx`](/ext/e/pgnodemx) [`system_stats`](/ext/e/system_stats) [`pg_stat_kcache`](/ext/e/pg_stat_kcache) [`pgmonitor`](/ext/e/pgmonitor) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pgsentinel`](/ext/e/pgsentinel) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 1.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgmeminfo` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgmeminfo_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgmeminfo` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 |
| el9.x86_64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| el9.aarch64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| el10.x86_64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| el10.aarch64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| d12.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| d12.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| d13.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| d13.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u22.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u22.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u24.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u24.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u26.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u26.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmeminfo_19-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmeminfo_19-1.0.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmeminfo_19-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmeminfo_19-1.0.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 15.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 14.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmeminfo_18-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmeminfo_18-1.0.0-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmeminfo_18-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel8.aarch64.rpm pgdg 1.0.0 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmeminfo_18-1.0.0-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmeminfo_18-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmeminfo_18-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel9.aarch64.rpm pgdg 1.0.0 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmeminfo_18-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmeminfo_18-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 15.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 14.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmeminfo_17-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmeminfo_17-1.0.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmeminfo_17-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel8.aarch64.rpm pgdg 1.0.0 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmeminfo_17-1.0.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmeminfo_17-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmeminfo_17-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel9.aarch64.rpm pgdg 1.0.0 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmeminfo_17-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmeminfo_17-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 17.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmeminfo_16-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmeminfo_16-1.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmeminfo_16-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel8.aarch64.rpm pgdg 1.0.0 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmeminfo_16-1.0.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmeminfo_16-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmeminfo_16-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel9.aarch64.rpm pgdg 1.0.0 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmeminfo_16-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmeminfo_16-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 16.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmeminfo_15-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmeminfo_15-1.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmeminfo_15-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel8.aarch64.rpm pgdg 1.0.0 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmeminfo_15-1.0.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmeminfo_15-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmeminfo_15-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel9.aarch64.rpm pgdg 1.0.0 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmeminfo_15-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmeminfo_15-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgmeminfo` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgmeminfo         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgmeminfo` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgmeminfo
```

```bash {tab="pig" value="pig"}
pig ext install -y pgmeminfo -v 19  # PG 19
pig ext install -y pgmeminfo -v 18  # PG 18
pig ext install -y pgmeminfo -v 17  # PG 17
pig ext install -y pgmeminfo -v 16  # PG 16
pig ext install -y pgmeminfo -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgmeminfo_19       # PG 19
dnf install -y pgmeminfo_18       # PG 18
dnf install -y pgmeminfo_17       # PG 17
dnf install -y pgmeminfo_16       # PG 16
dnf install -y pgmeminfo_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgmeminfo   # PG 19
apt install -y postgresql-18-pgmeminfo   # PG 18
apt install -y postgresql-17-pgmeminfo   # PG 17
apt install -y postgresql-16-pgmeminfo   # PG 16
apt install -y postgresql-15-pgmeminfo   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgmeminfo";
```

## 用法

来源：

- [1.0.1 README](https://github.com/okbob/pgmeminfo/blob/VERSION_1_0_1/README.md)
- [Installation SQL](https://github.com/okbob/pgmeminfo/blob/VERSION_1_0_1/pgmeminfo--1.0.sql)
- [Control file](https://github.com/okbob/pgmeminfo/blob/VERSION_1_0_1/pgmeminfo.control)

`pgmeminfo` 报告当前 PostgreSQL 后端的内存分配器统计及内存上下文层级，不汇总整个集群的内存。

### 检查内存

由超级用户安装扩展，然后检查当前连接：

```sql
CREATE EXTENSION pgmeminfo;
SELECT * FROM pgmeminfo();
SELECT * FROM pgmeminfo_contexts();
SELECT * FROM pgmeminfo_contexts(deep => 1);
SELECT * FROM pgmeminfo_contexts(deep => -1, accum_mode => 'off');
```

`pgmeminfo()` 返回 `arena`、`uordblks`、`fordblks`、`keepcost` 等分配器计数。这些指标与内存分配器相关，不是进程 RSS，也不能用于估算集群空闲内存。

`pgmeminfo_contexts(deep, accum_mode)` 返回上下文名称、父节点、层级和字节计数。默认累积模式为 `all`；`off` 不累加后代上下文，`deep => -1` 取消层级深度限制。

### 运行与版本

不需要预加载或重启。上游发布版本 1.0.1 保持 SQL 扩展版本 1.0；不要把安装包版本 1.0.1 用作 SQL 升级目标。后端执行查询时，上下文名称和统计值可能变化。如果不希望普通用户查看内部上下文名称，应检查函数访问权限。
