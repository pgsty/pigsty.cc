---
title: "count_distinct"
linkTitle: "count_distinct"
description: "COUNT(DISTINCT …) 聚合的替代方案"
weight: 4630
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/tvondra/count_distinct">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">tvondra/count_distinct</div>
    <div class="ext-card__desc">https://github.com/tvondra/count_distinct</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/count_distinct-3.0.2.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">count_distinct-3.0.2.tar.gz</div>
    <div class="ext-card__desc">count_distinct-3.0.2.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`count_distinct`**](/ext/e/count_distinct) | `3.0.2` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license bsd2clause" href="/ext/license#bsd2clause">BSD-2-Clause</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4630  | [**`count_distinct`**](/ext/e/count_distinct) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`ddsketch`](/ext/e/ddsketch) [`tdigest`](/ext/e/tdigest) [`topn`](/ext/e/topn) [`omnisketch`](/ext/e/omnisketch) [`datasketches`](/ext/e/datasketches) [`hll`](/ext/e/hll) [`intagg`](/ext/e/intagg) [`intarray`](/ext/e/intarray) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.0.2` | {{< pgvers "19,18,17,16,15" >}} | `count_distinct` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.0.2` | {{< pgvers "19,18,17,16,15" >}} | `count_distinct_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.0.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-count-distinct` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 3.0.2 4 | AVAIL PGDG 3.0.2 4 | AVAIL PGDG 3.0.2 4 | AVAIL PGDG 3.0.2 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 3.0.2 4 | AVAIL PGDG 3.0.2 4 | AVAIL PGDG 3.0.2 4 | AVAIL PGDG 3.0.2 4 |
| el9.x86_64 | AVAIL PGDG 3.0.2 3 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 |
| el9.aarch64 | AVAIL PGDG 3.0.2 3 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 |
| el10.x86_64 | AVAIL PGDG 3.0.2 3 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 |
| el10.aarch64 | AVAIL PGDG 3.0.2 3 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 | AVAIL PGDG 3.0.2 8 |
| d12.x86_64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| d12.aarch64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| d13.x86_64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| d13.aarch64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| u22.x86_64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| u22.aarch64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| u24.x86_64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| u24.aarch64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| u26.x86_64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
| u26.aarch64 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 | AVAIL PIGSTY 3.0.2 1 |
@ el9.x86_64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel9.9.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/count_distinct_19-3.0.2-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/count_distinct_19-3.0.2-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/count_distinct_19-3.0.2-8PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel9.9.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/count_distinct_19-3.0.2-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/count_distinct_19-3.0.2-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/count_distinct_19-3.0.2-8PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel10.3.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/count_distinct_19-3.0.2-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/count_distinct_19-3.0.2-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/count_distinct_19-3.0.2-8PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel10.3.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/count_distinct_19-3.0.2-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/count_distinct_19-3.0.2-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 count_distinct_19 count_distinct_19-3.0.2-8PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/count_distinct_19-3.0.2-8PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb pigsty 3.0.2 24.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb pigsty 3.0.2 24.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb pigsty 3.0.2 24.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb pigsty 3.0.2 24.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb pigsty 3.0.2 25.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb pigsty 3.0.2 25.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~noble_amd64.deb pigsty 3.0.2 25.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~noble_arm64.deb pigsty 3.0.2 25.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb pigsty 3.0.2 24.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-count-distinct postgresql-19-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb pigsty 3.0.2 25.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-19-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/count_distinct_18-3.0.2-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/count_distinct_18-3.0.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-1PIGSTY.el8.x86_64.rpm pigsty 3.0.2 16.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/count_distinct_18-3.0.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-1PGDG.rhel8.x86_64.rpm pgdg 3.0.2 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/count_distinct_18-3.0.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/count_distinct_18-3.0.2-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/count_distinct_18-3.0.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-1PIGSTY.el8.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/count_distinct_18-3.0.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-1PGDG.rhel8.aarch64.rpm pgdg 3.0.2 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/count_distinct_18-3.0.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel9.9.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/count_distinct_18-3.0.2-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/count_distinct_18-3.0.2-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/count_distinct_18-3.0.2-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/count_distinct_18-3.0.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/count_distinct_18-3.0.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/count_distinct_18-3.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-1PIGSTY.el9.x86_64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/count_distinct_18-3.0.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-1PGDG.rhel9.x86_64.rpm pgdg 3.0.2 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/count_distinct_18-3.0.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel9.9.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/count_distinct_18-3.0.2-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/count_distinct_18-3.0.2-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/count_distinct_18-3.0.2-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/count_distinct_18-3.0.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/count_distinct_18-3.0.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/count_distinct_18-3.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-1PIGSTY.el9.aarch64.rpm pigsty 3.0.2 16.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/count_distinct_18-3.0.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-1PGDG.rhel9.aarch64.rpm pgdg 3.0.2 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/count_distinct_18-3.0.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel10.3.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/count_distinct_18-3.0.2-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/count_distinct_18-3.0.2-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/count_distinct_18-3.0.2-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/count_distinct_18-3.0.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/count_distinct_18-3.0.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/count_distinct_18-3.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-1PIGSTY.el10.x86_64.rpm pigsty 3.0.2 16.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/count_distinct_18-3.0.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 18 count_distinct_18 count_distinct_18-3.0.2-1PGDG.rhel10.x86_64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/count_distinct_18-3.0.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel10.3.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/count_distinct_18-3.0.2-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/count_distinct_18-3.0.2-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-8PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/count_distinct_18-3.0.2-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/count_distinct_18-3.0.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-7PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/count_distinct_18-3.0.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/count_distinct_18-3.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-1PIGSTY.el10.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/count_distinct_18-3.0.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 18 count_distinct_18 count_distinct_18-3.0.2-1PGDG.rhel10.aarch64.rpm pgdg 3.0.2 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/count_distinct_18-3.0.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb pigsty 3.0.2 24.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb pigsty 3.0.2 24.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb pigsty 3.0.2 24.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb pigsty 3.0.2 24.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb pigsty 3.0.2 25.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb pigsty 3.0.2 25.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~noble_amd64.deb pigsty 3.0.2 25.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~noble_arm64.deb pigsty 3.0.2 25.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb pigsty 3.0.2 24.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-count-distinct postgresql-18-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb pigsty 3.0.2 25.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-18-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/count_distinct_17-3.0.2-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/count_distinct_17-3.0.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-1PIGSTY.el8.x86_64.rpm pigsty 3.0.2 16.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/count_distinct_17-3.0.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 17 count_distinct_17 count_distinct_17-3.0.1-6PGDG.rhel8.x86_64.rpm pgdg 3.0.1 20.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/count_distinct_17-3.0.1-6PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/count_distinct_17-3.0.2-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/count_distinct_17-3.0.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-1PIGSTY.el8.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/count_distinct_17-3.0.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 17 count_distinct_17 count_distinct_17-3.0.1-6PGDG.rhel8.aarch64.rpm pgdg 3.0.1 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/count_distinct_17-3.0.1-6PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel9.9.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/count_distinct_17-3.0.2-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/count_distinct_17-3.0.2-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/count_distinct_17-3.0.2-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/count_distinct_17-3.0.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/count_distinct_17-3.0.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/count_distinct_17-3.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-1PIGSTY.el9.x86_64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/count_distinct_17-3.0.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 17 count_distinct_17 count_distinct_17-3.0.1-6PGDG.rhel9.x86_64.rpm pgdg 3.0.1 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/count_distinct_17-3.0.1-6PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel9.9.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/count_distinct_17-3.0.2-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/count_distinct_17-3.0.2-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/count_distinct_17-3.0.2-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/count_distinct_17-3.0.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/count_distinct_17-3.0.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/count_distinct_17-3.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-1PIGSTY.el9.aarch64.rpm pigsty 3.0.2 16.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/count_distinct_17-3.0.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 17 count_distinct_17 count_distinct_17-3.0.1-6PGDG.rhel9.aarch64.rpm pgdg 3.0.1 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/count_distinct_17-3.0.1-6PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel10.3.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/count_distinct_17-3.0.2-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/count_distinct_17-3.0.2-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/count_distinct_17-3.0.2-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/count_distinct_17-3.0.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/count_distinct_17-3.0.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/count_distinct_17-3.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-1PIGSTY.el10.x86_64.rpm pigsty 3.0.2 16.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/count_distinct_17-3.0.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 17 count_distinct_17 count_distinct_17-3.0.2-1PGDG.rhel10.x86_64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/count_distinct_17-3.0.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel10.3.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/count_distinct_17-3.0.2-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/count_distinct_17-3.0.2-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-8PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/count_distinct_17-3.0.2-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/count_distinct_17-3.0.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-7PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/count_distinct_17-3.0.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/count_distinct_17-3.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-1PIGSTY.el10.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/count_distinct_17-3.0.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 17 count_distinct_17 count_distinct_17-3.0.2-1PGDG.rhel10.aarch64.rpm pgdg 3.0.2 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/count_distinct_17-3.0.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb pigsty 3.0.2 24.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb pigsty 3.0.2 24.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb pigsty 3.0.2 24.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb pigsty 3.0.2 24.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb pigsty 3.0.2 26.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb pigsty 3.0.2 26.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~noble_amd64.deb pigsty 3.0.2 25.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~noble_arm64.deb pigsty 3.0.2 25.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb pigsty 3.0.2 24.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-count-distinct postgresql-17-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb pigsty 3.0.2 25.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-17-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/count_distinct_16-3.0.2-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/count_distinct_16-3.0.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-1PIGSTY.el8.x86_64.rpm pigsty 3.0.2 16.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/count_distinct_16-3.0.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 16 count_distinct_16 count_distinct_16-3.0.1-5PGDG.rhel8.x86_64.rpm pgdg 3.0.1 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/count_distinct_16-3.0.1-5PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/count_distinct_16-3.0.2-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/count_distinct_16-3.0.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-1PIGSTY.el8.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/count_distinct_16-3.0.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 16 count_distinct_16 count_distinct_16-3.0.1-5PGDG.rhel8.aarch64.rpm pgdg 3.0.1 20.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/count_distinct_16-3.0.1-5PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel9.9.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/count_distinct_16-3.0.2-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/count_distinct_16-3.0.2-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/count_distinct_16-3.0.2-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/count_distinct_16-3.0.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/count_distinct_16-3.0.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/count_distinct_16-3.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-1PIGSTY.el9.x86_64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/count_distinct_16-3.0.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 16 count_distinct_16 count_distinct_16-3.0.1-5PGDG.rhel9.x86_64.rpm pgdg 3.0.1 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/count_distinct_16-3.0.1-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel9.9.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/count_distinct_16-3.0.2-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/count_distinct_16-3.0.2-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/count_distinct_16-3.0.2-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/count_distinct_16-3.0.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/count_distinct_16-3.0.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/count_distinct_16-3.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-1PIGSTY.el9.aarch64.rpm pigsty 3.0.2 16.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/count_distinct_16-3.0.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 16 count_distinct_16 count_distinct_16-3.0.1-5PGDG.rhel9.aarch64.rpm pgdg 3.0.1 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/count_distinct_16-3.0.1-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel10.3.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/count_distinct_16-3.0.2-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/count_distinct_16-3.0.2-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/count_distinct_16-3.0.2-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/count_distinct_16-3.0.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/count_distinct_16-3.0.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/count_distinct_16-3.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-1PIGSTY.el10.x86_64.rpm pigsty 3.0.2 16.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/count_distinct_16-3.0.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 16 count_distinct_16 count_distinct_16-3.0.2-1PGDG.rhel10.x86_64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/count_distinct_16-3.0.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel10.3.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/count_distinct_16-3.0.2-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/count_distinct_16-3.0.2-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-8PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/count_distinct_16-3.0.2-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/count_distinct_16-3.0.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-7PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/count_distinct_16-3.0.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/count_distinct_16-3.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-1PIGSTY.el10.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/count_distinct_16-3.0.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 16 count_distinct_16 count_distinct_16-3.0.2-1PGDG.rhel10.aarch64.rpm pgdg 3.0.2 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/count_distinct_16-3.0.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb pigsty 3.0.2 24.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb pigsty 3.0.2 24.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb pigsty 3.0.2 24.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb pigsty 3.0.2 24.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb pigsty 3.0.2 26.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb pigsty 3.0.2 26.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~noble_amd64.deb pigsty 3.0.2 25.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~noble_arm64.deb pigsty 3.0.2 25.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb pigsty 3.0.2 24.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-count-distinct postgresql-16-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb pigsty 3.0.2 25.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-16-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/count_distinct_15-3.0.2-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel8.10.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/count_distinct_15-3.0.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-1PIGSTY.el8.x86_64.rpm pigsty 3.0.2 16.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/count_distinct_15-3.0.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 15 count_distinct_15 count_distinct_15-3.0.1-3.rhel8.x86_64.rpm pgdg 3.0.1 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/count_distinct_15-3.0.1-3.rhel8.x86_64.rpm
@ el8.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/count_distinct_15-3.0.2-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel8.10.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/count_distinct_15-3.0.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-1PIGSTY.el8.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/count_distinct_15-3.0.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 15 count_distinct_15 count_distinct_15-3.0.1-3.rhel8.aarch64.rpm pgdg 3.0.1 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/count_distinct_15-3.0.1-3.rhel8.aarch64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel9.9.x86_64.rpm pgdg 3.0.2 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/count_distinct_15-3.0.2-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/count_distinct_15-3.0.2-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/count_distinct_15-3.0.2-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/count_distinct_15-3.0.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel9.7.x86_64.rpm pgdg 3.0.2 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/count_distinct_15-3.0.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.2 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/count_distinct_15-3.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-1PIGSTY.el9.x86_64.rpm pigsty 3.0.2 16.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/count_distinct_15-3.0.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 15 count_distinct_15 count_distinct_15-3.0.1-3.rhel9.x86_64.rpm pgdg 3.0.1 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/count_distinct_15-3.0.1-3.rhel9.x86_64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel9.9.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/count_distinct_15-3.0.2-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/count_distinct_15-3.0.2-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/count_distinct_15-3.0.2-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/count_distinct_15-3.0.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel9.7.aarch64.rpm pgdg 3.0.2 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/count_distinct_15-3.0.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.2 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/count_distinct_15-3.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-1PIGSTY.el9.aarch64.rpm pigsty 3.0.2 16.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/count_distinct_15-3.0.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 15 count_distinct_15 count_distinct_15-3.0.1-3.rhel9.aarch64.rpm pgdg 3.0.1 31.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/count_distinct_15-3.0.1-3.rhel9.aarch64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel10.3.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/count_distinct_15-3.0.2-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/count_distinct_15-3.0.2-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/count_distinct_15-3.0.2-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/count_distinct_15-3.0.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel10.1.x86_64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/count_distinct_15-3.0.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.2 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/count_distinct_15-3.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-1PIGSTY.el10.x86_64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/count_distinct_15-3.0.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 15 count_distinct_15 count_distinct_15-3.0.2-1PGDG.rhel10.x86_64.rpm pgdg 3.0.2 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/count_distinct_15-3.0.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel10.3.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/count_distinct_15-3.0.2-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/count_distinct_15-3.0.2-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-8PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/count_distinct_15-3.0.2-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/count_distinct_15-3.0.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-7PGDG.rhel10.1.aarch64.rpm pgdg 3.0.2 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/count_distinct_15-3.0.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.2 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/count_distinct_15-3.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-1PIGSTY.el10.aarch64.rpm pigsty 3.0.2 16.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/count_distinct_15-3.0.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 15 count_distinct_15 count_distinct_15-3.0.2-1PGDG.rhel10.aarch64.rpm pgdg 3.0.2 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/count_distinct_15-3.0.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb pigsty 3.0.2 24.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb pigsty 3.0.2 24.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb pigsty 3.0.2 24.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb pigsty 3.0.2 24.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb pigsty 3.0.2 25.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb pigsty 3.0.2 25.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~noble_amd64.deb pigsty 3.0.2 25.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~noble_arm64.deb pigsty 3.0.2 24.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb pigsty 3.0.2 24.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-count-distinct postgresql-15-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb pigsty 3.0.2 24.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/c/count-distinct/postgresql-15-count-distinct_3.0.2-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `count_distinct` 扩展的 RPM / DEB 包：

```bash
pig build pkg count_distinct         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `count_distinct` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install count_distinct
```

```bash {tab="pig" value="pig"}
pig ext install -y count_distinct -v 19  # PG 19
pig ext install -y count_distinct -v 18  # PG 18
pig ext install -y count_distinct -v 17  # PG 17
pig ext install -y count_distinct -v 16  # PG 16
pig ext install -y count_distinct -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y count_distinct_19       # PG 19
dnf install -y count_distinct_18       # PG 18
dnf install -y count_distinct_17       # PG 17
dnf install -y count_distinct_16       # PG 16
dnf install -y count_distinct_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-count-distinct   # PG 19
apt install -y postgresql-18-count-distinct   # PG 18
apt install -y postgresql-17-count-distinct   # PG 17
apt install -y postgresql-16-count-distinct   # PG 16
apt install -y postgresql-15-count-distinct   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "count_distinct";
```

## 用法

来源：

- [v3.0.2 README](https://github.com/tvondra/count_distinct/blob/v3.0.2/README.md)
- [v3.0.2 aggregate definitions](https://github.com/tvondra/count_distinct/blob/v3.0.2/sql/count_distinct--3.0.2.sql)
- [Control file](https://github.com/tvondra/count_distinct/blob/v3.0.2/count_distinct.control)

提供 `COUNT(DISTINCT ...)` 的替代实现，避免排序并支持并行聚合。

```sql
CREATE EXTENSION count_distinct;
```

### 函数

| 函数 | 描述 |
|---|---|
| `count_distinct(value anyelement)` | 计算去重计数（`COUNT(DISTINCT ...)` 的替代方案） |
| `array_agg_distinct(value anyelement)` | 将去重值聚合为数组 |
| `count_distinct_elements(value anyarray)` | 计算输入数组中去重元素的数量 |
| `array_agg_distinct_elements(value anyarray)` | 将输入数组中的去重元素聚合为数组 |

### 示例

```sql
CREATE TABLE test_table (id INT, val INT);
INSERT INTO test_table
SELECT mod(i, 1000), (1000 * random())::int
FROM generate_series(1, 10000) s(i);

-- Instead of:  SELECT id, COUNT(DISTINCT val) FROM test_table GROUP BY 1;
-- Use:
SELECT id, count_distinct(val) FROM test_table GROUP BY 1;

-- Aggregate distinct values into an array
SELECT id, array_agg_distinct(val) FROM test_table GROUP BY 1;

-- Count distinct elements across arrays
SELECT count_distinct_elements(ARRAY[1, 2, 2, 3]);
```

### 类型、内存与版本

3.0.2 接受按值传递的定长类型，例如整数，以及这些类型的数组；它不能普遍替代文本值的去重聚合。先对大值做哈希可能发生碰撞，因此会把结果变成估计值。这些聚合将状态保留在内存中，无法可靠执行 `work_mem` 限制；高基数或大量并发分组可能耗尽内存。应使用实际负载与内置聚合比较正确性、执行计划和内存，而不是预设它一定更快。控制文件允许重定位且无需预加载；安装 C 扩展通常需要超级用户。
