---
title: "pgq"
linkTitle: "pgq"
description: "通用队列的PG实现"
weight: 2650
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgq/pgq">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgq/pgq</div>
    <div class="ext-card__desc">https://github.com/pgq/pgq</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgq-3.5.3.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgq-3.5.3.tar.gz</div>
    <div class="ext-card__desc">pgq-3.5.3.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgq`**](/ext/e/pgq) | `3.5.3` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2650  | [**`pgq`**](/ext/e/pgq) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`pgmq`](/ext/e/pgmq) [`pgmb`](/ext/e/pgmb) [`ulak`](/ext/e/ulak) [`pgmqtt`](/ext/e/pgmqtt) [`redis`](/ext/e/redis) [`kafka_fdw`](/ext/e/kafka_fdw) [`wal2json`](/ext/e/wal2json) [`decoderbufs`](/ext/e/decoderbufs) [`tcn`](/ext/e/tcn) [`pg_durable`](/ext/e/pg_durable) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`pgq_node`](/ext/e/pgq_node) |
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.5.3` | {{< pgvers "19,18,17,16,15" >}} | `pgq` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.5.3` | {{< pgvers "19,18,17,16,15" >}} | `pgq_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.5.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgq3` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 4 |
| el9.x86_64 | AVAIL PGDG 3.5.3 4 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 7 |
| el9.aarch64 | AVAIL PGDG 3.5.3 4 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 7 |
| el10.x86_64 | AVAIL PGDG 3.5.3 4 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 |
| el10.aarch64 | AVAIL PGDG 3.5.3 4 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 | AVAIL PGDG 3.5.3 6 |
| d12.x86_64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| d12.aarch64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| d13.x86_64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| d13.aarch64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| u22.x86_64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| u22.aarch64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| u24.x86_64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| u24.aarch64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| u26.x86_64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
| u26.aarch64 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 | AVAIL PGDG 3.5.3 3 |
@ el9.x86_64 19 pgq_19 pgq_19-3.5.3-1PGDG.rhel9.9.x86_64.rpm pgdg 3.5.3 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgq_19-3.5.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel9.9.x86_64.rpm pgdg 3.5.2 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgq_19-3.5.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel9.8.x86_64.rpm pgdg 3.5.2 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgq_19-3.5.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel9.7.x86_64.rpm pgdg 3.5.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgq_19-3.5.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgq_19 pgq_19-3.5.3-1PGDG.rhel9.9.aarch64.rpm pgdg 3.5.3 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgq_19-3.5.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel9.9.aarch64.rpm pgdg 3.5.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgq_19-3.5.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel9.8.aarch64.rpm pgdg 3.5.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgq_19-3.5.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel9.7.aarch64.rpm pgdg 3.5.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgq_19-3.5.2-4PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgq_19 pgq_19-3.5.3-1PGDG.rhel10.3.x86_64.rpm pgdg 3.5.3 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgq_19-3.5.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel10.3.x86_64.rpm pgdg 3.5.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgq_19-3.5.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel10.2.x86_64.rpm pgdg 3.5.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgq_19-3.5.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel10.1.x86_64.rpm pgdg 3.5.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgq_19-3.5.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgq_19 pgq_19-3.5.3-1PGDG.rhel10.3.aarch64.rpm pgdg 3.5.3 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgq_19-3.5.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel10.3.aarch64.rpm pgdg 3.5.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgq_19-3.5.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel10.2.aarch64.rpm pgdg 3.5.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgq_19-3.5.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgq_19 pgq_19-3.5.2-4PGDG.rhel10.1.aarch64.rpm pgdg 3.5.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgq_19-3.5.2-4PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg12+1_amd64.deb pgdg 3.5.3 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg12+1_amd64.deb pgdg 3.5.2 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~bookworm_amd64.deb pigsty 3.5.2 82.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg12+1_arm64.deb pgdg 3.5.3 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg12+1_arm64.deb pgdg 3.5.2 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~bookworm_arm64.deb pigsty 3.5.2 81.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg13+1_amd64.deb pgdg 3.5.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg13+1_amd64.deb pgdg 3.5.2 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~trixie_amd64.deb pigsty 3.5.2 82.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg13+1_arm64.deb pgdg 3.5.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg13+1_arm64.deb pgdg 3.5.2 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~trixie_arm64.deb pigsty 3.5.2 81.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb pgdg 3.5.3 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb pgdg 3.5.2 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~jammy_amd64.deb pigsty 3.5.2 87.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb pgdg 3.5.3 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb pgdg 3.5.2 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~jammy_arm64.deb pigsty 3.5.2 87.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb pgdg 3.5.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb pgdg 3.5.2 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~noble_amd64.deb pigsty 3.5.2 85.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb pgdg 3.5.3 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb pgdg 3.5.2 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~noble_arm64.deb pigsty 3.5.2 84.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb pgdg 3.5.3 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb pgdg 3.5.2 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~resolute_amd64.deb pigsty 3.5.2 84.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb pgdg 3.5.3 122.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb pgdg 3.5.2 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgq3 postgresql-19-pgq3_3.5.2-1PGSTY~resolute_arm64.deb pigsty 3.5.2 84.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgq/postgresql-19-pgq3_3.5.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgq_18 pgq_18-3.5.3-1PGDG.rhel8.10.x86_64.rpm pgdg 3.5.3 55.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgq_18-3.5.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel8.10.x86_64.rpm pgdg 3.5.2 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgq_18-3.5.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgq_18 pgq_18-3.5.1-4PGDG.rhel8.x86_64.rpm pgdg 3.5.1 54.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgq_18-3.5.1-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgq_18 pgq_18-3.5.3-1PGDG.rhel8.10.aarch64.rpm pgdg 3.5.3 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgq_18-3.5.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel8.10.aarch64.rpm pgdg 3.5.2 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgq_18-3.5.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgq_18 pgq_18-3.5.1-4PGDG.rhel8.aarch64.rpm pgdg 3.5.1 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgq_18-3.5.1-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgq_18 pgq_18-3.5.3-1PGDG.rhel9.9.x86_64.rpm pgdg 3.5.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgq_18-3.5.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel9.9.x86_64.rpm pgdg 3.5.2 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgq_18-3.5.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel9.8.x86_64.rpm pgdg 3.5.2 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgq_18-3.5.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel9.7.x86_64.rpm pgdg 3.5.2 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgq_18-3.5.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgq_18 pgq_18-3.5.1-6PGDG.rhel9.8.x86_64.rpm pgdg 3.5.1 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgq_18-3.5.1-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgq_18 pgq_18-3.5.1-4PGDG.rhel9.x86_64.rpm pgdg 3.5.1 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgq_18-3.5.1-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgq_18 pgq_18-3.5.3-1PGDG.rhel9.9.aarch64.rpm pgdg 3.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgq_18-3.5.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel9.9.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgq_18-3.5.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel9.8.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgq_18-3.5.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel9.7.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgq_18-3.5.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgq_18 pgq_18-3.5.1-6PGDG.rhel9.8.aarch64.rpm pgdg 3.5.1 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgq_18-3.5.1-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgq_18 pgq_18-3.5.1-4PGDG.rhel9.aarch64.rpm pgdg 3.5.1 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgq_18-3.5.1-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgq_18 pgq_18-3.5.3-1PGDG.rhel10.3.x86_64.rpm pgdg 3.5.3 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgq_18-3.5.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel10.3.x86_64.rpm pgdg 3.5.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgq_18-3.5.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel10.2.x86_64.rpm pgdg 3.5.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgq_18-3.5.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel10.1.x86_64.rpm pgdg 3.5.2 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgq_18-3.5.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgq_18 pgq_18-3.5.1-6PGDG.rhel10.2.x86_64.rpm pgdg 3.5.1 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgq_18-3.5.1-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgq_18 pgq_18-3.5.1-4PGDG.rhel10.x86_64.rpm pgdg 3.5.1 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgq_18-3.5.1-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgq_18 pgq_18-3.5.3-1PGDG.rhel10.3.aarch64.rpm pgdg 3.5.3 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgq_18-3.5.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel10.3.aarch64.rpm pgdg 3.5.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgq_18-3.5.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel10.2.aarch64.rpm pgdg 3.5.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgq_18-3.5.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgq_18 pgq_18-3.5.2-4PGDG.rhel10.1.aarch64.rpm pgdg 3.5.2 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgq_18-3.5.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgq_18 pgq_18-3.5.1-6PGDG.rhel10.2.aarch64.rpm pgdg 3.5.1 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgq_18-3.5.1-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgq_18 pgq_18-3.5.1-4PGDG.rhel10.aarch64.rpm pgdg 3.5.1 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgq_18-3.5.1-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg12+1_amd64.deb pgdg 3.5.3 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg12+1_amd64.deb pgdg 3.5.2 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg12+2_amd64.deb pgdg 3.5.1 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg12+1_arm64.deb pgdg 3.5.3 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg12+1_arm64.deb pgdg 3.5.2 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg12+2_arm64.deb pgdg 3.5.1 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg13+1_amd64.deb pgdg 3.5.3 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg13+1_amd64.deb pgdg 3.5.2 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg13+2_amd64.deb pgdg 3.5.1 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg13+1_arm64.deb pgdg 3.5.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg13+1_arm64.deb pgdg 3.5.2 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg13+2_arm64.deb pgdg 3.5.1 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb pgdg 3.5.3 126.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb pgdg 3.5.2 125.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb pgdg 3.5.1 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb pgdg 3.5.3 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb pgdg 3.5.2 124.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb pgdg 3.5.1 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb pgdg 3.5.3 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb pgdg 3.5.2 124.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb pgdg 3.5.1 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb pgdg 3.5.3 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb pgdg 3.5.2 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb pgdg 3.5.1 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb pgdg 3.5.3 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb pgdg 3.5.2 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb pgdg 3.5.1 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb pgdg 3.5.3 122.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb pgdg 3.5.2 122.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgq3 postgresql-18-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb pgdg 3.5.1 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-18-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pgq_17 pgq_17-3.5.3-1PGDG.rhel8.10.x86_64.rpm pgdg 3.5.3 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgq_17-3.5.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel8.10.x86_64.rpm pgdg 3.5.2 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgq_17-3.5.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgq_17 pgq_17-3.5.1-3PGDG.rhel8.x86_64.rpm pgdg 3.5.1 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgq_17-3.5.1-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgq_17 pgq_17-3.5.3-1PGDG.rhel8.10.aarch64.rpm pgdg 3.5.3 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgq_17-3.5.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel8.10.aarch64.rpm pgdg 3.5.2 54.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgq_17-3.5.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgq_17 pgq_17-3.5.1-3PGDG.rhel8.aarch64.rpm pgdg 3.5.1 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgq_17-3.5.1-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgq_17 pgq_17-3.5.3-1PGDG.rhel9.9.x86_64.rpm pgdg 3.5.3 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgq_17-3.5.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel9.9.x86_64.rpm pgdg 3.5.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgq_17-3.5.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel9.8.x86_64.rpm pgdg 3.5.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgq_17-3.5.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel9.7.x86_64.rpm pgdg 3.5.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgq_17-3.5.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgq_17 pgq_17-3.5.1-6PGDG.rhel9.8.x86_64.rpm pgdg 3.5.1 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgq_17-3.5.1-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgq_17 pgq_17-3.5.1-3PGDG.rhel9.x86_64.rpm pgdg 3.5.1 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgq_17-3.5.1-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgq_17 pgq_17-3.5.3-1PGDG.rhel9.9.aarch64.rpm pgdg 3.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgq_17-3.5.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel9.9.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgq_17-3.5.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel9.8.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgq_17-3.5.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel9.7.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgq_17-3.5.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgq_17 pgq_17-3.5.1-6PGDG.rhel9.8.aarch64.rpm pgdg 3.5.1 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgq_17-3.5.1-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgq_17 pgq_17-3.5.1-3PGDG.rhel9.aarch64.rpm pgdg 3.5.1 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgq_17-3.5.1-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgq_17 pgq_17-3.5.3-1PGDG.rhel10.3.x86_64.rpm pgdg 3.5.3 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgq_17-3.5.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel10.3.x86_64.rpm pgdg 3.5.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgq_17-3.5.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel10.2.x86_64.rpm pgdg 3.5.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgq_17-3.5.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel10.1.x86_64.rpm pgdg 3.5.2 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgq_17-3.5.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgq_17 pgq_17-3.5.1-6PGDG.rhel10.2.x86_64.rpm pgdg 3.5.1 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgq_17-3.5.1-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgq_17 pgq_17-3.5.1-4PGDG.rhel10.x86_64.rpm pgdg 3.5.1 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgq_17-3.5.1-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgq_17 pgq_17-3.5.3-1PGDG.rhel10.3.aarch64.rpm pgdg 3.5.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgq_17-3.5.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel10.3.aarch64.rpm pgdg 3.5.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgq_17-3.5.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel10.2.aarch64.rpm pgdg 3.5.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgq_17-3.5.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgq_17 pgq_17-3.5.2-4PGDG.rhel10.1.aarch64.rpm pgdg 3.5.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgq_17-3.5.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgq_17 pgq_17-3.5.1-6PGDG.rhel10.2.aarch64.rpm pgdg 3.5.1 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgq_17-3.5.1-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgq_17 pgq_17-3.5.1-4PGDG.rhel10.aarch64.rpm pgdg 3.5.1 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgq_17-3.5.1-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg12+1_amd64.deb pgdg 3.5.3 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg12+1_amd64.deb pgdg 3.5.2 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg12+2_amd64.deb pgdg 3.5.1 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg12+1_arm64.deb pgdg 3.5.3 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg12+1_arm64.deb pgdg 3.5.2 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg12+2_arm64.deb pgdg 3.5.1 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg13+1_amd64.deb pgdg 3.5.3 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg13+1_amd64.deb pgdg 3.5.2 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg13+2_amd64.deb pgdg 3.5.1 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg13+1_arm64.deb pgdg 3.5.3 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg13+1_arm64.deb pgdg 3.5.2 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg13+2_arm64.deb pgdg 3.5.1 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb pgdg 3.5.3 145.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb pgdg 3.5.2 145.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb pgdg 3.5.1 145.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb pgdg 3.5.3 144.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb pgdg 3.5.2 144.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb pgdg 3.5.1 143.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb pgdg 3.5.3 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb pgdg 3.5.2 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb pgdg 3.5.1 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb pgdg 3.5.3 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb pgdg 3.5.2 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb pgdg 3.5.1 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb pgdg 3.5.3 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb pgdg 3.5.2 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb pgdg 3.5.1 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb pgdg 3.5.3 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb pgdg 3.5.2 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgq3 postgresql-17-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb pgdg 3.5.1 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-17-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pgq_16 pgq_16-3.5.3-1PGDG.rhel8.10.x86_64.rpm pgdg 3.5.3 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgq_16-3.5.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel8.10.x86_64.rpm pgdg 3.5.2 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgq_16-3.5.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgq_16 pgq_16-3.5.1-1PGDG.rhel8.x86_64.rpm pgdg 3.5.1 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgq_16-3.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgq_16 pgq_16-3.5.3-1PGDG.rhel8.10.aarch64.rpm pgdg 3.5.3 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgq_16-3.5.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel8.10.aarch64.rpm pgdg 3.5.2 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgq_16-3.5.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgq_16 pgq_16-3.5.1-1PGDG.rhel8.aarch64.rpm pgdg 3.5.1 55.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgq_16-3.5.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgq_16 pgq_16-3.5.3-1PGDG.rhel9.9.x86_64.rpm pgdg 3.5.3 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgq_16-3.5.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel9.9.x86_64.rpm pgdg 3.5.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgq_16-3.5.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel9.8.x86_64.rpm pgdg 3.5.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgq_16-3.5.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel9.7.x86_64.rpm pgdg 3.5.2 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgq_16-3.5.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgq_16 pgq_16-3.5.1-6PGDG.rhel9.8.x86_64.rpm pgdg 3.5.1 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgq_16-3.5.1-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgq_16 pgq_16-3.5.1-1PGDG.rhel9.x86_64.rpm pgdg 3.5.1 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgq_16-3.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgq_16 pgq_16-3.5.3-1PGDG.rhel9.9.aarch64.rpm pgdg 3.5.3 52.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgq_16-3.5.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel9.9.aarch64.rpm pgdg 3.5.2 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgq_16-3.5.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel9.8.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgq_16-3.5.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel9.7.aarch64.rpm pgdg 3.5.2 52.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgq_16-3.5.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgq_16 pgq_16-3.5.1-6PGDG.rhel9.8.aarch64.rpm pgdg 3.5.1 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgq_16-3.5.1-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgq_16 pgq_16-3.5.1-1PGDG.rhel9.aarch64.rpm pgdg 3.5.1 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgq_16-3.5.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgq_16 pgq_16-3.5.3-1PGDG.rhel10.3.x86_64.rpm pgdg 3.5.3 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgq_16-3.5.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel10.3.x86_64.rpm pgdg 3.5.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgq_16-3.5.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel10.2.x86_64.rpm pgdg 3.5.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgq_16-3.5.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel10.1.x86_64.rpm pgdg 3.5.2 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgq_16-3.5.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgq_16 pgq_16-3.5.1-6PGDG.rhel10.2.x86_64.rpm pgdg 3.5.1 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgq_16-3.5.1-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgq_16 pgq_16-3.5.1-4PGDG.rhel10.x86_64.rpm pgdg 3.5.1 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgq_16-3.5.1-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgq_16 pgq_16-3.5.3-1PGDG.rhel10.3.aarch64.rpm pgdg 3.5.3 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgq_16-3.5.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel10.3.aarch64.rpm pgdg 3.5.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgq_16-3.5.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel10.2.aarch64.rpm pgdg 3.5.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgq_16-3.5.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgq_16 pgq_16-3.5.2-4PGDG.rhel10.1.aarch64.rpm pgdg 3.5.2 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgq_16-3.5.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgq_16 pgq_16-3.5.1-6PGDG.rhel10.2.aarch64.rpm pgdg 3.5.1 51.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgq_16-3.5.1-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgq_16 pgq_16-3.5.1-4PGDG.rhel10.aarch64.rpm pgdg 3.5.1 52.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgq_16-3.5.1-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg12+1_amd64.deb pgdg 3.5.3 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg12+1_amd64.deb pgdg 3.5.2 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg12+2_amd64.deb pgdg 3.5.1 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg12+1_arm64.deb pgdg 3.5.3 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg12+1_arm64.deb pgdg 3.5.2 122.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg12+2_arm64.deb pgdg 3.5.1 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg13+1_amd64.deb pgdg 3.5.3 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg13+1_amd64.deb pgdg 3.5.2 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg13+2_amd64.deb pgdg 3.5.1 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg13+1_arm64.deb pgdg 3.5.3 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg13+1_arm64.deb pgdg 3.5.2 122.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg13+2_arm64.deb pgdg 3.5.1 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb pgdg 3.5.3 144.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb pgdg 3.5.2 144.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb pgdg 3.5.1 143.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb pgdg 3.5.3 142.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb pgdg 3.5.2 142.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb pgdg 3.5.1 142.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb pgdg 3.5.3 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb pgdg 3.5.2 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb pgdg 3.5.1 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb pgdg 3.5.3 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb pgdg 3.5.2 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb pgdg 3.5.1 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb pgdg 3.5.3 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb pgdg 3.5.2 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb pgdg 3.5.1 122.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb pgdg 3.5.3 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb pgdg 3.5.2 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgq3 postgresql-16-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb pgdg 3.5.1 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-16-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pgq_15 pgq_15-3.5.3-1PGDG.rhel8.10.x86_64.rpm pgdg 3.5.3 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgq_15-3.5.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel8.10.x86_64.rpm pgdg 3.5.2 55.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgq_15-3.5.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgq_15 pgq_15-3.5.1-1PGDG.rhel8.x86_64.rpm pgdg 3.5.1 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgq_15-3.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgq_15 pgq_15-3.5-1.rhel8.x86_64.rpm pgdg 3.5 54.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgq_15-3.5-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgq_15 pgq_15-3.5.3-1PGDG.rhel8.10.aarch64.rpm pgdg 3.5.3 55.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgq_15-3.5.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel8.10.aarch64.rpm pgdg 3.5.2 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgq_15-3.5.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgq_15 pgq_15-3.5.1-1PGDG.rhel8.aarch64.rpm pgdg 3.5.1 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgq_15-3.5.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgq_15 pgq_15-3.5-1.rhel8.aarch64.rpm pgdg 3.5 55.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgq_15-3.5-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgq_15 pgq_15-3.5.3-1PGDG.rhel9.9.x86_64.rpm pgdg 3.5.3 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgq_15-3.5.3-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel9.9.x86_64.rpm pgdg 3.5.2 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgq_15-3.5.2-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel9.8.x86_64.rpm pgdg 3.5.2 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgq_15-3.5.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel9.7.x86_64.rpm pgdg 3.5.2 53.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgq_15-3.5.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgq_15 pgq_15-3.5.1-6PGDG.rhel9.8.x86_64.rpm pgdg 3.5.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgq_15-3.5.1-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgq_15 pgq_15-3.5.1-1PGDG.rhel9.x86_64.rpm pgdg 3.5.1 53.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgq_15-3.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgq_15 pgq_15-3.5-1.rhel9.x86_64.rpm pgdg 3.5 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgq_15-3.5-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgq_15 pgq_15-3.5.3-1PGDG.rhel9.9.aarch64.rpm pgdg 3.5.3 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgq_15-3.5.3-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel9.9.aarch64.rpm pgdg 3.5.2 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgq_15-3.5.2-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel9.8.aarch64.rpm pgdg 3.5.2 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgq_15-3.5.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel9.7.aarch64.rpm pgdg 3.5.2 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgq_15-3.5.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgq_15 pgq_15-3.5.1-6PGDG.rhel9.8.aarch64.rpm pgdg 3.5.1 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgq_15-3.5.1-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgq_15 pgq_15-3.5.1-1PGDG.rhel9.aarch64.rpm pgdg 3.5.1 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgq_15-3.5.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgq_15 pgq_15-3.5-1.rhel9.aarch64.rpm pgdg 3.5 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgq_15-3.5-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgq_15 pgq_15-3.5.3-1PGDG.rhel10.3.x86_64.rpm pgdg 3.5.3 54.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgq_15-3.5.3-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel10.3.x86_64.rpm pgdg 3.5.2 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgq_15-3.5.2-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel10.2.x86_64.rpm pgdg 3.5.2 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgq_15-3.5.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel10.1.x86_64.rpm pgdg 3.5.2 53.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgq_15-3.5.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgq_15 pgq_15-3.5.1-6PGDG.rhel10.2.x86_64.rpm pgdg 3.5.1 52.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgq_15-3.5.1-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgq_15 pgq_15-3.5.1-4PGDG.rhel10.x86_64.rpm pgdg 3.5.1 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgq_15-3.5.1-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgq_15 pgq_15-3.5.3-1PGDG.rhel10.3.aarch64.rpm pgdg 3.5.3 53.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgq_15-3.5.3-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel10.3.aarch64.rpm pgdg 3.5.2 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgq_15-3.5.2-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel10.2.aarch64.rpm pgdg 3.5.2 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgq_15-3.5.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgq_15 pgq_15-3.5.2-4PGDG.rhel10.1.aarch64.rpm pgdg 3.5.2 53.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgq_15-3.5.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgq_15 pgq_15-3.5.1-6PGDG.rhel10.2.aarch64.rpm pgdg 3.5.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgq_15-3.5.1-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgq_15 pgq_15-3.5.1-4PGDG.rhel10.aarch64.rpm pgdg 3.5.1 53.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgq_15-3.5.1-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg12+1_amd64.deb pgdg 3.5.3 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg12+1_amd64.deb pgdg 3.5.2 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg12+2_amd64.deb pgdg 3.5.1 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg12+1_arm64.deb pgdg 3.5.3 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg12+1_arm64.deb pgdg 3.5.2 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg12+2_arm64.deb pgdg 3.5.1 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg13+1_amd64.deb pgdg 3.5.3 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg13+1_amd64.deb pgdg 3.5.2 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg13+2_amd64.deb pgdg 3.5.1 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg13+1_arm64.deb pgdg 3.5.3 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg13+1_arm64.deb pgdg 3.5.2 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg13+2_arm64.deb pgdg 3.5.1 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb pgdg 3.5.3 144.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb pgdg 3.5.2 144.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb pgdg 3.5.1 144.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb pgdg 3.5.3 143.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb pgdg 3.5.2 143.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb pgdg 3.5.1 143.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb pgdg 3.5.3 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb pgdg 3.5.2 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb pgdg 3.5.1 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb pgdg 3.5.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb pgdg 3.5.2 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb pgdg 3.5.1 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb pgdg 3.5.3 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb pgdg 3.5.2 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb pgdg 3.5.1 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb pgdg 3.5.3 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb pgdg 3.5.2 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgq3 postgresql-15-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb pgdg 3.5.1 122.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq/postgresql-15-pgq3_3.5.1-2.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgq` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgq         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgq` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgq
```

```bash {tab="pig" value="pig"}
pig ext install -y pgq -v 19  # PG 19
pig ext install -y pgq -v 18  # PG 18
pig ext install -y pgq -v 17  # PG 17
pig ext install -y pgq -v 16  # PG 16
pig ext install -y pgq -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgq_19       # PG 19
dnf install -y pgq_18       # PG 18
dnf install -y pgq_17       # PG 17
dnf install -y pgq_16       # PG 16
dnf install -y pgq_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgq3   # PG 19
apt install -y postgresql-18-pgq3   # PG 18
apt install -y postgresql-17-pgq3   # PG 17
apt install -y postgresql-16-pgq3   # PG 16
apt install -y postgresql-15-pgq3   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgq";
```

## 用法

来源：

- [PgQ 3.5.3 README](https://github.com/pgq/pgq/blob/v3.5.3/README.rst)
- [控制文件与安装权限](https://github.com/pgq/pgq/blob/v3.5.3/pgq.control)
- [批次获取 API](https://github.com/pgq/pgq/blob/v3.5.3/functions/pgq.next_batch.sql)
- [批次事件 API](https://github.com/pgq/pgq/blob/v3.5.3/functions/pgq.get_batch_events.sql)
- [重试 API](https://github.com/pgq/pgq/blob/v3.5.3/functions/pgq.event_retry.sql)
- [3.5.3 版发布说明](https://github.com/pgq/pgq/releases/tag/v3.5.3)

PgQ 是一个 PostgreSQL 扩展，提供通用的高性能无锁队列，带有简单的 SQL 函数 API。它使用生产者-消费者模型，基于批次进行事件处理。

```sql
CREATE EXTENSION pgq;
```

### 核心概念

- **队列（Queue）**：命名的事件流。生产者插入事件，消费者按批次消费。
- **消费者（Consumer）**：注册到队列上的命名订阅者。每个消费者跟踪自己的位置。
- **批次（Batch）**：一组一起获取的事件。消费者逐批处理事件。
- **心跳进程（Ticker）**：后台进程，定期创建批次边界（tick）。

### 队列管理

```sql
-- Create a queue
SELECT pgq.create_queue('myqueue');

-- Drop a queue
SELECT pgq.drop_queue('myqueue');

-- Get queue info
SELECT * FROM pgq.get_queue_info();
SELECT * FROM pgq.get_queue_info('myqueue');
```

### 消费者注册

```sql
-- Register a consumer on a queue
SELECT pgq.register_consumer('myqueue', 'myconsumer');

-- Unregister a consumer
SELECT pgq.unregister_consumer('myqueue', 'myconsumer');

-- Get consumer info
SELECT * FROM pgq.get_consumer_info('myqueue');
```

### 生产事件

```sql
-- Insert an event into a queue
SELECT pgq.insert_event('myqueue', 'event_type', 'event_data');

-- Insert with extra fields
SELECT pgq.insert_event('myqueue', 'event_type', 'event_data',
                         'extra1', 'extra2', 'extra3', 'extra4');
```

### 消费事件

```sql
-- Get the next batch of events (returns batch_id or NULL if no new batches)
SELECT pgq.next_batch('myqueue', 'myconsumer');

-- Get events from the batch
SELECT * FROM pgq.get_batch_events(:batch_id);

-- Retry a failed event (will reappear after the specified interval)
SELECT pgq.event_retry(:batch_id, :event_id, :retry_seconds);

-- Mark batch as done
SELECT pgq.finish_batch(:batch_id);
```

### 典型消费者循环

```sql
-- 1. Get next batch
SELECT pgq.next_batch('myqueue', 'myconsumer') AS batch_id;

-- 2. If batch_id is not NULL, get events
SELECT * FROM pgq.get_batch_events(:batch_id);

-- 3. Process events, retry failures
SELECT pgq.event_retry(:batch_id, :event_id, 60);

-- 4. Finish the batch
SELECT pgq.finish_batch(:batch_id);
```

### 维护

PgQ 需要在后台运行心跳守护进程（`pgqd`），用于创建批次边界并执行表轮转和重试事件处理等维护任务。

### 主要函数

| 函数 | 描述 |
|------|------|
| `pgq.create_queue(name)` | 创建新队列 |
| `pgq.drop_queue(name)` | 删除队列 |
| `pgq.register_consumer(queue, consumer)` | 注册消费者 |
| `pgq.unregister_consumer(queue, consumer)` | 注销消费者 |
| `pgq.insert_event(queue, type, data, ...)` | 插入事件 |
| `pgq.next_batch(queue, consumer)` | 获取下一批次 ID |
| `pgq.get_batch_events(batch_id)` | 从批次获取事件 |
| `pgq.event_retry(batch_id, event_id, seconds)` | 安排事件重试 |
| `pgq.finish_batch(batch_id)` | 标记批次已处理 |
| `pgq.get_queue_info([name])` | 获取队列统计信息 |
| `pgq.get_consumer_info(queue)` | 获取消费者统计信息 |
{.wide .expand}

### 版本与访问边界

上游 `3.5.3` 支持 PostgreSQL 10–19，为 `SECURITY DEFINER` 函数设置了 `search_path`。截至 2026-12-16，PGDG 为 PostgreSQL 15–19 提供的 RPM 和 DEB 均为 3.5.3。使用旧版包时，请查阅发行方修订说明，确认是否已回移这项修复。使用级联队列时，还需安装同一 PostgreSQL 主版本的独立扩展 `pgq_node`。控制文件要求由超级用户安装，且不允许迁移模式。API 使用 `pgq` 模式；应逐一检查应用角色的队列管理与消费权限。

只有 `pgq.finish_batch` 成功后，消费者位置才会前进。尽可能让事件处理与确认在同一事务内完成；外部副作用无法加入数据库事务时，应处理重复投递。
