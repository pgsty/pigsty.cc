---
title: "pgmq"
linkTitle: "pgmq"
description: "基于Postgres实现类似AWS SQS/RSMQ的消息队列"
weight: 2660
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgmq/pgmq">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgmq/pgmq</div>
    <div class="ext-card__desc">https://github.com/pgmq/pgmq</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgmq-1.13.2.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgmq-1.13.2.tar.gz</div>
    <div class="ext-card__desc">pgmq-1.13.2.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgmq`**](/ext/e/pgmq) | `1.13.2` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2660  | [**`pgmq`**](/ext/e/pgmq) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgmq` |
{.ext-table .wide .expand}

| **相关扩展** | [`redis`](/ext/e/redis) [`pgmb`](/ext/e/pgmb) [`ulak`](/ext/e/ulak) [`redis_fdw`](/ext/e/redis_fdw) [`pg_durable`](/ext/e/pg_durable) [`pgq`](/ext/e/pgq) [`tcn`](/ext/e/tcn) [`pgmqtt`](/ext/e/pgmqtt) [`pgmemcache`](/ext/e/pgmemcache) [`fsm_core`](/ext/e/fsm_core) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`fsm_core`](/ext/e/fsm_core) [`pg_later`](/ext/e/pg_later) [`vectorize`](/ext/e/vectorize) |
{.ext-table .ext-table--rel}


> UPDATE extension; review revoked grants.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.13.2` | {{< pgvers "19,18,17,16,15" >}} | `pgmq` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.13.2` | {{< pgvers "19,18,17,16,15" >}} | `pgmq_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.13.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgmq` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.13.2 8 | AVAIL PGDG 1.13.2 8 | AVAIL PGDG 1.13.2 8 | AVAIL PGDG 1.13.2 8 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.13.2 8 | AVAIL PGDG 1.13.2 8 | AVAIL PGDG 1.13.2 8 | AVAIL PGDG 1.13.2 8 |
| el9.x86_64 | AVAIL PGDG 1.13.2 6 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 |
| el9.aarch64 | AVAIL PGDG 1.13.2 6 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 |
| el10.x86_64 | AVAIL PGDG 1.13.2 6 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 |
| el10.aarch64 | AVAIL PGDG 1.13.2 6 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 | AVAIL PGDG 1.13.2 18 |
| d12.x86_64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| d12.aarch64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| d13.x86_64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| d13.aarch64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| u22.x86_64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| u22.aarch64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| u24.x86_64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| u24.aarch64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| u26.x86_64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
| u26.aarch64 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 | AVAIL PIGSTY 1.13.2 1 |
@ el9.x86_64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmq_19-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmq_19-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmq_19-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmq_19-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmq_19-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmq_19-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmq_19-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmq_19-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmq_19-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmq_19-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmq_19-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmq_19-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmq_19-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmq_19-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmq_19-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmq_19-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmq_19-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmq_19-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmq_19-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmq_19-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pgmq_19 pgmq_19-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmq_19-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmq_19-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmq_19-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pgmq_19 pgmq_19-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmq_19-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pgmq postgresql-19-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-19-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmq_18-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmq_18-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmq_18-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmq_18-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmq_18-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmq_18-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmq_18-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmq_18-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmq_18-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmq_18-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmq_18-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmq_18-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmq_18-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmq_18-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmq_18-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmq_18-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmq_18-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmq_18-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmq_18-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmq_18-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmq_18-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmq_18-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmq_18-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgmq_18 pgmq_18-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmq_18-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pgmq postgresql-18-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-18-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmq_17-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmq_17-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmq_17-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmq_17-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmq_17-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmq_17-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmq_17-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmq_17-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmq_17-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmq_17-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmq_17-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmq_17-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmq_17-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmq_17-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmq_17-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmq_17-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmq_17-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmq_17-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmq_17-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmq_17-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmq_17-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmq_17-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmq_17-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgmq_17 pgmq_17-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmq_17-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pgmq postgresql-17-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-17-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmq_16-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmq_16-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmq_16-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmq_16-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmq_16-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmq_16-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmq_16-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmq_16-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmq_16-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmq_16-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmq_16-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmq_16-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmq_16-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmq_16-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmq_16-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmq_16-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmq_16-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmq_16-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmq_16-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmq_16-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmq_16-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmq_16-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmq_16-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgmq_16 pgmq_16-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmq_16-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pgmq postgresql-16-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-16-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmq_15-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmq_15-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgmq_15-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmq_15-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmq_15-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmq_15-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 54.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmq_15-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmq_15-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.2 65.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmq_15-1.13.2-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmq_15-1.13.1-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGSTY.el8.noarch.rpm pigsty 1.13.1 51.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmq_15-1.13.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.1 64.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmq_15-1.13.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.13.0 58.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmq_15-1.13.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.12.0 55.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmq_15-1.12.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel8.10.noarch.rpm pgdg 1.11.0 53.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmq_15-1.11.0-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel8.10.noarch.rpm pgdg 1.10.1 44.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmq_15-1.10.1-1PGDG.rhel8.10.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgmq_15-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmq_15-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel9.9.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.2-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.2-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.2 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.2-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel9.9.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.1-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.1-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.1-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGSTY.el9.noarch.rpm pigsty 1.13.1 48.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgmq_15-1.13.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.1 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.13.0 55.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.13.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel9.8.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.12.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.12.0 53.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.12.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.11.1-1PGDG.rhel9.8.noarch.rpm pgdg 1.11.1 52.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.11.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel9.7.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.11.0-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel9.6.noarch.rpm pgdg 1.11.0 51.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.11.0-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel9.7.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.10.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel9.6.noarch.rpm pgdg 1.10.1 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmq_15-1.10.1-1PGDG.rhel9.6.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgmq_15-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmq_15-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel10.3.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.2-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.2-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.2-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.2 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.2-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel10.3.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.1-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.1-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.1-2PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.1-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGSTY.el10.noarch.rpm pigsty 1.13.1 48.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgmq_15-1.13.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.1 61.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.13.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.13.0 55.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.13.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel10.2.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.12.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.12.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.12.0 53.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.12.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.11.1-1PGDG.rhel10.2.noarch.rpm pgdg 1.11.1 52.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.11.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel10.1.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.11.0-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.11.0-1PGDG.rhel10.0.noarch.rpm pgdg 1.11.0 51.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.11.0-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel10.1.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.10.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgmq_15 pgmq_15-1.10.1-1PGDG.rhel10.0.noarch.rpm pgdg 1.10.1 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmq_15-1.10.1-1PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~bookworm_all.deb pigsty 1.13.2 33.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~trixie_all.deb pigsty 1.13.2 33.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~jammy_all.deb pigsty 1.13.2 33.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~noble_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pgmq postgresql-15-pgmq_1.13.2-1PGSTY~resolute_all.deb pigsty 1.13.2 33.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgmq/postgresql-15-pgmq_1.13.2-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgmq` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgmq         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgmq` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgmq
```

```bash {tab="pig" value="pig"}
pig ext install -y pgmq -v 19  # PG 19
pig ext install -y pgmq -v 18  # PG 18
pig ext install -y pgmq -v 17  # PG 17
pig ext install -y pgmq -v 16  # PG 16
pig ext install -y pgmq -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgmq_19       # PG 19
dnf install -y pgmq_18       # PG 18
dnf install -y pgmq_17       # PG 17
dnf install -y pgmq_16       # PG 16
dnf install -y pgmq_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgmq   # PG 19
apt install -y postgresql-18-pgmq   # PG 18
apt install -y postgresql-17-pgmq   # PG 17
apt install -y postgresql-16-pgmq   # PG 16
apt install -y postgresql-15-pgmq   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgmq";
```

## 用法

来源：

- [当前版本资料](https://github.com/pgmq/pgmq/releases/tag/v1.13.2)
- [当前版本资料](https://api.pgxn.org/src/pgmq/pgmq-1.13.2/pgmq.control)
- [当前版本资料](https://api.pgxn.org/src/pgmq/pgmq-1.13.2/sql/pgmq--1.13.1--1.13.2.sql)

- [官方资料](https://github.com/pgmq/pgmq/blob/8eab18272e50077ab9f72d9787296655f2849dcc/README.md)
- [官方资料](https://github.com/pgmq/pgmq/blob/8eab18272e50077ab9f72d9787296655f2849dcc/pgmq-extension/pgmq.control)
- [官方资料](https://github.com/pgmq/pgmq/blob/8eab18272e50077ab9f72d9787296655f2849dcc/pgmq-extension/sql/pgmq--1.13.0--1.13.1.sql)
- [官方资料](https://github.com/pgmq/pgmq/releases/tag/v1.13.1)

pgmq 实现了持久化消息队列，作为 PostgreSQL 表和 SQL 函数。它支持延迟投递、可见性超时、FIFO 组、消息头、轮询、主题和归档功能。当需要将队列事务与同一数据库中的关系变化协调起来时，请使用此扩展。

### 创建队列并发送消息

    CREATE EXTENSION pgmq;
    SELECT pgmq.create('jobs');

    SELECT *
    FROM pgmq.send(
      queue_name => 'jobs',
      msg        => '{"task":"refresh"}'::jsonb,
      delay      => 0
    );

send 返回消息标识符。send_batch 可插入多个 JSONB 消息。头部可以携带路由或跟踪元数据，这些元数据与主体分开存储，并且在某些重载中支持它们。

### 使用可见性超时读取消息

    SELECT *
    FROM pgmq.read(
      queue_name => 'jobs',
      vt         => 30,
      qty        => 10
    );

读取操作会隐藏每条消息 vt 秒。成功后，可以删除或归档它：

    SELECT pgmq.delete('jobs', 42);
    SELECT pgmq.archive('jobs', 43);

如果处理失败或者消费者消失，则未确认的消息将再次可见。因此，消费者必须是幂等的；pgmq 不会保证任意应用程序副作用在全局范围内恰好执行一次。

pop 读取消息并立即删除，仅当允许在调用后丢失消息时才适用。

### FIFO 组头轮询

1.12.0 版本增加了对多个 FIFO 组头部的消息轮询：

    SELECT *
    FROM pgmq.read_grouped_head_with_poll(
      queue_name          => 'jobs',
      vt                  => 30,
      qty                 => 10,
      max_poll_seconds    => 5,
      poll_interval_ms    => 100
    );

此操作会选择组头部消息并进行轮询，直到达到最大轮询时间。这保留了每个组内的顺序，并允许不同组并发处理。

### 队列管理索引

- pgmq.create(queue_name): 创建队列和归档结构。
- pgmq.send 和 pgmq.send_batch: 入队 JSONB 消息，可选延迟。
- pgmq.read: 为可见性超时声明消息。
- pgmq.read_grouped_head_with_poll: 轮询 FIFO 组头部。
- pgmq.pop: 读取消息并立即删除。
- pgmq.delete: 通过移除消息来确认。
- pgmq.archive: 将消息移动到队列归档表中。
- pgmq.drop_queue: 移除队列对象。
- pgmq.metrics 和相关辅助函数: 检查可用时的队列深度和年龄。

对于队列作业，归档行存储在 pgmq.a_<queue_name> 中。将这些表视为由扩展管理的对象。

### 运营注意事项

- 将 vt 设定为比正常处理时间更长，并设计好超时后的重新投递。
- 队列和归档表消耗普通 PostgreSQL 的 WAL、存储、真空和备份容量。
- 归档或删除已完成的消息并强制执行归档保留策略。
- 长期轮询会占用数据库连接。根据消费者数量调整连接池大小和轮询间隔。
- 保持队列名称符合 pgmq 的标识符规则；调用 API 而不是从不可信输入构造表名。

### 1.13.1 升级与安全修复

安装匹配的扩展文件后，在每个使用库执行：

```sql
ALTER EXTENSION pgmq UPDATE TO '1.13.1';
```

1.13.1 固定函数的 `search_path` 并限定内部对象的模式名，防止同名对象影响函数执行。`pg_monitor` 不再拥有消息表全部列的读取权限，监控权限缩小到元数据、可见时间、入队时间和消息标识序列。升级脚本也会清理已有及默认权限；撤销失败时可能仅发出警告，应检查升级日志并核对实际授权。该版本还修复混合大小写队列名称的插入通知。

扩展本身为 SQL 实现，无需预加载；队列创建与管理仍受 PostgreSQL 权限控制。上游版本更新不代表 Pigsty 软件包已经更新。


### 1.13.2 队列创建

`pgmq.create()` 对已存在队列的检查不再等待正在使用该队列的事务。发行构建已移除 PostgreSQL 13/14，部署时应选用受支持主版本的构建。安装匹配文件后运行 `ALTER EXTENSION pgmq UPDATE TO '1.13.2'`；上述 1.13.1 权限清理及升级日志检查仍适用。
