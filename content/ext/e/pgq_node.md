---
title: "pgq_node"
linkTitle: "pgq_node"
description: "为级联 PgQ 队列注册节点并跟踪消费进度"
weight: 2655
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgq/pgq-node">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgq/pgq-node</div>
    <div class="ext-card__desc">https://github.com/pgq/pgq-node</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgq_node-3.5.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgq_node-3.5.1.tar.gz</div>
    <div class="ext-card__desc">pgq_node-3.5.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgq_node`**](/ext/e/pgq_node) | `3.5.1` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2655  | [**`pgq_node`**](/ext/e/pgq_node) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`pgq`](/ext/e/pgq) [`pgq`](/ext/e/pgq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Separate PgQ node release.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `3.5.1` | {{< pgvers "19,18,17,16,15" >}} | `pgq_node` | `pgq` |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.5.1` | {{< pgvers "19,18,17,16,15" >}} | `pgq_node_$v` | `pgq_$v` |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgq-node` | `postgresql-$v-pgq3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 |
| el9.x86_64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| el9.aarch64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| el10.x86_64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| el10.aarch64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| d12.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| d12.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| d13.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| d13.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u22.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u22.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u24.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u24.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u26.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u26.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
@ el9.x86_64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb
@ d13.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb
@ u22.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u24.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u26.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ el8.x86_64 18 pgq_node_18 pgq_node_18-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgq_node_18-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pgq_node_18 pgq_node_18-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgq_node_18-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ el8.x86_64 17 pgq_node_17 pgq_node_17-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgq_node_17-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pgq_node_17 pgq_node_17-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgq_node_17-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ el8.x86_64 16 pgq_node_16 pgq_node_16-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgq_node_16-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pgq_node_16 pgq_node_16-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgq_node_16-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ el8.x86_64 15 pgq_node_15 pgq_node_15-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgq_node_15-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pgq_node_15 pgq_node_15-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgq_node_15-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgq_node` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgq_node         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgq_node` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgq_node
```

```bash {tab="pig" value="pig"}
pig ext install -y pgq_node -v 19  # PG 19
pig ext install -y pgq_node -v 18  # PG 18
pig ext install -y pgq_node -v 17  # PG 17
pig ext install -y pgq_node -v 16  # PG 16
pig ext install -y pgq_node -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgq_node_19       # PG 19
dnf install -y pgq_node_18       # PG 18
dnf install -y pgq_node_17       # PG 17
dnf install -y pgq_node_16       # PG 16
dnf install -y pgq_node_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgq-node   # PG 19
apt install -y postgresql-18-pgq-node   # PG 18
apt install -y postgresql-17-pgq-node   # PG 17
apt install -y postgresql-16-pgq-node   # PG 16
apt install -y postgresql-15-pgq-node   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgq_node" CASCADE;  -- 依赖: pgq
```

## 用法

来源：

- [pgq_node 3.5.1](https://github.com/pgq/pgq-node/releases/tag/v3.5.1)
- [上游 README](https://github.com/pgq/pgq-node/blob/v3.5.1/README.rst)
- [扩展控制文件](https://github.com/pgq/pgq-node/blob/v3.5.1/pgq_node.control)
- [安装 SQL](https://github.com/pgq/pgq-node/blob/v3.5.1/structure/install.sql)
- [节点表](https://github.com/pgq/pgq-node/blob/v3.5.1/structure/tables.sql)
- [节点信息函数](https://github.com/pgq/pgq-node/blob/v3.5.1/functions/pgq_node.get_node_info.sql)

`pgq_node` 管理级联 PgQ 队列的拓扑。`pgq` 管理队列、事件和消费者，`pgq_node` 记录根节点、分支节点、叶节点及其上游，并用 tick 跟踪订阅者处理事件的进度。

### 安装与查询节点

两个软件包须对应同一 PostgreSQL 主版本。超级用户可以用 `CASCADE` 一次启用两个扩展。对于已经配置的队列（例如 `orders`），可以查询节点类型、上游节点和消费进度。

```sql
CREATE EXTENSION pgq_node CASCADE;

SELECT extname, extversion FROM pg_extension
WHERE extname IN ('pgq', 'pgq_node');

SELECT node_name, node_type, provider_node, global_watermark
FROM pgq_node.get_node_info('orders');
```

控制文件将安装模式固定为 `pg_catalog`，节点表和函数位于 `pgq_node` 模式。核心与节点扩展独立发布。节点包依赖 `pgq`，对核心发行版本号没有限制。

3.5.1 为 `SECURITY DEFINER` 函数设置了 `search_path`。截至 2026-12-16，PGSTY 在 EL9 和 EL10 上为 PostgreSQL 15–19 提供 3.5.1 版 RPM。EL8 上的 PostgreSQL 15–18 RPM 和 PGDG 的 PostgreSQL 15–19 DEB 仍为 3.5。请分别核对两个扩展的安装版本与发行方修订说明，确认是否包含修复。
