---
title: "pg_kpart"
linkTitle: "pg_kpart"
description: "防止全分区扫描并限制创建分区的时间窗口"
weight: 7460
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/hexacluster/pg_kpart">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">hexacluster/pg_kpart</div>
    <div class="ext-card__desc">https://github.com/hexacluster/pg_kpart</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_kpart-2.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_kpart-2.0.tar.gz</div>
    <div class="ext-card__desc">pg_kpart-2.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_kpart`**](/ext/e/pg_kpart) | `2.0` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7460  | [**`pg_kpart`**](/ext/e/pg_kpart) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`plan_filter`](/ext/e/plan_filter) [`pg_partman`](/ext/e/pg_partman) [`safeupdate`](/ext/e/safeupdate) [`block_copy_command`](/ext/e/block_copy_command) [`pg_strict`](/ext/e/pg_strict) [`prioritize`](/ext/e/prioritize) [`qos`](/ext/e/qos) [`pg_readonly`](/ext/e/pg_readonly) [`pgextwlist`](/ext/e/pgextwlist) [`timescaledb`](/ext/e/timescaledb) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload; CREATE EXTENSION optional.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_kpart` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_kpart_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-kpart` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 |
| el9.x86_64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| el9.aarch64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| el10.x86_64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| el10.aarch64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| d12.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_kpart_19-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_kpart_19-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_kpart_19-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el9.x86_64.rpm pigsty 1.0 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kpart_19-1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_kpart_19-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_kpart_19-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_kpart_19-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el9.aarch64.rpm pigsty 1.0 27.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kpart_19-1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_kpart_19-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_kpart_19-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_kpart_19-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el10.x86_64.rpm pigsty 1.0 27.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kpart_19-1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_kpart_19-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_kpart_19-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_kpart_19-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el10.aarch64.rpm pigsty 1.0 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kpart_19-1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 29.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 29.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_kpart_18-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_kpart_18-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_kpart_18-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_kpart_18-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_kpart_18-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_kpart_18-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_kpart_18-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_kpart_18-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kpart_18-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kpart_18-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kpart_18-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kpart_18-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 29.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 29.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_kpart_17-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_kpart_17-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_kpart_17-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_kpart_17-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_kpart_17-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_kpart_17-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_kpart_17-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_kpart_17-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kpart_17-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kpart_17-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kpart_17-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kpart_17-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 33.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 33.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_kpart_16-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_kpart_16-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_kpart_16-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_kpart_16-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_kpart_16-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_kpart_16-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_kpart_16-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_kpart_16-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kpart_16-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kpart_16-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kpart_16-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kpart_16-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 32.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 32.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_kpart_15-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_kpart_15-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_kpart_15-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_kpart_15-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_kpart_15-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_kpart_15-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_kpart_15-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_kpart_15-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kpart_15-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kpart_15-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kpart_15-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kpart_15-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 33.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 32.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 29.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 29.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 29.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_kpart` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_kpart         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_kpart` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_kpart
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_kpart -v 19  # PG 19
pig ext install -y pg_kpart -v 18  # PG 18
pig ext install -y pg_kpart -v 17  # PG 17
pig ext install -y pg_kpart -v 16  # PG 16
pig ext install -y pg_kpart -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_kpart_19       # PG 19
dnf install -y pg_kpart_18       # PG 18
dnf install -y pg_kpart_17       # PG 17
dnf install -y pg_kpart_16       # PG 16
dnf install -y pg_kpart_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-kpart   # PG 19
apt install -y postgresql-18-pg-kpart   # PG 18
apt install -y postgresql-17-pg-kpart   # PG 17
apt install -y postgresql-16-pg-kpart   # PG 16
apt install -y postgresql-15-pg-kpart   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_kpart'
```


## 用法

来源：

- [官方v2.0 README](https://github.com/HexaCluster/pg_kpart/blob/v2.0/README.md)
- [v2.0控制文件](https://github.com/HexaCluster/pg_kpart/blob/v2.0/pg_kpart.control)

`pg_kpart` 防止了对分表表进行全表扫描的意外查询，而这些查询没有有效的分区剪裁。其规划器钩子可以在执行前发出警告、告警或记录日志。功能单元是预加载的库；无需创建任何SQL对象，并且上游仅将 `CREATE EXTENSION` 描述为可选的系统目录注册。

### 启用与部署

为了集群范围内的强制执行，可以预加载库并重启PostgreSQL：

```ini
shared_preload_libraries = 'pg_kpart'
```

也可以在无需服务器重启的情况下，选择性地加载会话或数据库：

```ini
session_preload_libraries = 'pg_kpart'
```

在强制错误之前，以审计模式开始：

```sql
ALTER SYSTEM SET pg_kpart.message_level = 'warning';
SELECT pg_reload_conf();
```

一旦观察到的查询被理解，可以设置 `pg_kpart.message_level = 'error'`。

### 范围与行为

```sql
-- Check only these tables and their sub-partitions.
ALTER SYSTEM SET pg_kpart.blacklisted =
    'public.measurement, public.orders';

-- Or check all partitioned tables except selected hierarchies.
ALTER SYSTEM SET pg_kpart.whitelisted = 'public.audit_log';
SELECT pg_reload_conf();
```

```sql
-- Partition key is logdate.
SELECT * FROM measurement WHERE city_id = 5;              -- violation
SELECT * FROM measurement WHERE logdate = DATE '2026-07-01'; -- pruned, allowed
SELECT * FROM measurement WHERE logdate = $1;             -- runtime pruning, allowed
```

违反规则将使用SQLSTATE `FS001`，应用程序可以在 `message_level` 为 `error` 的情况下捕获这些错误。

### 配置索引与注意事项

- `pg_kpart.enabled`: 主控开关，默认值为 `on`。
- `pg_kpart.message_level`: 可以设置为 `error`, `warning`, `notice`, `log` 等其他PostgreSQL消息级别。
- `pg_kpart.min_partitions`: 检查的最小叶分区数量，默认值为 `2`。
- `pg_kpart.check_superuser`: 默认情况下，超级用户绕过检查。
- `pg_kpart.blacklisted`: 当非空时，仅检查命名层次结构，并忽略 `whitelisted`。
- `pg_kpart.whitelisted`: 在未设置黑名单的情况下，免于检查的层次结构。
- 如果谓词的范围仍然包括所有分区，则即使提到分区键也会被视为全表扫描并被拒绝。
- 规划器钩子也适用于 `UPDATE`, `DELETE` 和不带 `EXPLAIN` 的 `ANALYZE`。它依赖于PostgreSQL计划剪裁的结果，而不是对 `WHERE` 子句的文本检查。
- 上游v2.0在PostgreSQL 14及更高版本上进行了测试。

### 2.0 版本控制项

```sql
ALTER SYSTEM SET pg_kpart.nouser_change = on;
ALTER SYSTEM SET pg_kpart.deny_partition_creation = '08:00-12:00,14:00-18:30';
SELECT pg_reload_conf();
```

`pg_kpart.nouser_change` 阻止非超级用户修改扩展设置；未开启时，会话可通过 USERSET 参数绕过检查。已缓存的计划只在重新规划时检查，因此本功能仍是防止意外扫描的措施，不能代替完整的授权策略。

`pg_kpart.deny_partition_creation` 使用 log_timezone 中的服务器时间。窗口包含开始、不包含结束，可跨越午夜。窗口内以 SQLSTATE FS002 拒绝创建分区或 ATTACH PARTITION，包括超级用户及 pg_partman、pg_restore 发起的操作；DETACH PARTITION 和创建分区父表不受影响，二进制升级模式除外。
