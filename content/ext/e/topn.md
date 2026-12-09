---
title: "topn"
linkTitle: "topn"
description: "top-n JSONB 的类型"
weight: 4600
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/citusdata/postgresql-topn">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">citusdata/postgresql-topn</div>
    <div class="ext-card__desc">https://github.com/citusdata/postgresql-topn</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/postgresql-topn-2.7.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">postgresql-topn-2.7.1.tar.gz</div>
    <div class="ext-card__desc">postgresql-topn-2.7.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`topn`**](/ext/e/topn) | `2.7.1` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license agpl30" href="/ext/license#agpl30">AGPL-3.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4600  | [**`topn`**](/ext/e/topn) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`count_distinct`](/ext/e/count_distinct) [`hll`](/ext/e/hll) [`omnisketch`](/ext/e/omnisketch) [`datasketches`](/ext/e/datasketches) [`ddsketch`](/ext/e/ddsketch) [`tdigest`](/ext/e/tdigest) [`quantile`](/ext/e/quantile) [`lower_quantile`](/ext/e/lower_quantile) [`weighted_statistics`](/ext/e/weighted_statistics) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.7.1` | {{< pgvers "19,18,17,16,15" >}} | `topn` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.7.1` | {{< pgvers "19,18,17,16,15" >}} | `topn_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.7.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-topn` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.7.1 3 | AVAIL PGDG 2.7.1 3 | AVAIL PGDG 2.7.1 4 | AVAIL PGDG 2.7.1 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.7.1 4 | AVAIL PGDG 2.7.1 4 | AVAIL PGDG 2.7.1 5 | AVAIL PGDG 2.7.1 5 |
| el9.x86_64 | AVAIL PGDG 2.7.1 3 | AVAIL PGDG 2.7.1 8 | AVAIL PGDG 2.7.1 8 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 |
| el9.aarch64 | AVAIL PGDG 2.7.1 3 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 10 | AVAIL PGDG 2.7.1 10 |
| el10.x86_64 | AVAIL PGDG 2.7.1 3 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 |
| el10.aarch64 | AVAIL PGDG 2.7.1 3 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 | AVAIL PGDG 2.7.1 9 |
| d12.x86_64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| d12.aarch64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| d13.x86_64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| d13.aarch64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| u22.x86_64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| u22.aarch64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| u24.x86_64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| u24.aarch64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| u26.x86_64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
| u26.aarch64 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 | AVAIL PIGSTY 2.7.1 1 |
@ el9.x86_64 19 topn_19 topn_19-2.7.1-5PGDG.rhel9.9.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/topn_19-2.7.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 topn_19 topn_19-2.7.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/topn_19-2.7.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 topn_19 topn_19-2.7.1-5PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/topn_19-2.7.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 topn_19 topn_19-2.7.1-5PGDG.rhel9.9.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/topn_19-2.7.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 topn_19 topn_19-2.7.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/topn_19-2.7.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 topn_19 topn_19-2.7.1-5PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/topn_19-2.7.1-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 topn_19 topn_19-2.7.1-5PGDG.rhel10.3.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/topn_19-2.7.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 topn_19 topn_19-2.7.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/topn_19-2.7.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 topn_19 topn_19-2.7.1-5PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/topn_19-2.7.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 topn_19 topn_19-2.7.1-5PGDG.rhel10.3.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/topn_19-2.7.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 topn_19 topn_19-2.7.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/topn_19-2.7.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 topn_19 topn_19-2.7.1-5PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/topn_19-2.7.1-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~bookworm_amd64.deb pigsty 2.7.1 30.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~bookworm_arm64.deb pigsty 2.7.1 30.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~trixie_amd64.deb pigsty 2.7.1 30.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~trixie_arm64.deb pigsty 2.7.1 30.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~jammy_amd64.deb pigsty 2.7.1 31.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~jammy_arm64.deb pigsty 2.7.1 31.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~noble_amd64.deb pigsty 2.7.1 31.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~noble_arm64.deb pigsty 2.7.1 30.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~resolute_amd64.deb pigsty 2.7.1 30.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-topn postgresql-19-topn_2.7.1-1PGSTY~resolute_arm64.deb pigsty 2.7.1 30.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-19-topn_2.7.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 topn_18 topn_18-2.7.1-5PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/topn_18-2.7.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 topn_18 topn_18-2.7.1-4PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/topn_18-2.7.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 topn_18 topn_18-2.7.0-2PGDG.rhel8.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/topn_18-2.7.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 topn_18 topn_18-2.7.1-5PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/topn_18-2.7.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 topn_18 topn_18-2.7.1-4PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/topn_18-2.7.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 topn_18 topn_18-2.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/topn_18-2.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 topn_18 topn_18-2.7.0-2PGDG.rhel8.aarch64.rpm pgdg 2.7.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/topn_18-2.7.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.1-5PGDG.rhel9.9.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.1-5PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.0 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 topn_18 topn_18-2.7.0-2PGDG.rhel9.x86_64.rpm pgdg 2.7.0 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/topn_18-2.7.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.1-5PGDG.rhel9.9.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.1-5PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.0 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 topn_18 topn_18-2.7.0-2PGDG.rhel9.aarch64.rpm pgdg 2.7.0 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/topn_18-2.7.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.1-5PGDG.rhel10.3.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.1-5PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 topn_18 topn_18-2.7.0-2PGDG.rhel10.x86_64.rpm pgdg 2.7.0 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/topn_18-2.7.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.1-5PGDG.rhel10.3.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.1-5PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.0 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 topn_18 topn_18-2.7.0-2PGDG.rhel10.aarch64.rpm pgdg 2.7.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/topn_18-2.7.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~bookworm_amd64.deb pigsty 2.7.1 30.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~bookworm_arm64.deb pigsty 2.7.1 30.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~trixie_amd64.deb pigsty 2.7.1 30.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~trixie_arm64.deb pigsty 2.7.1 30.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~jammy_amd64.deb pigsty 2.7.1 31.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~jammy_arm64.deb pigsty 2.7.1 31.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~noble_amd64.deb pigsty 2.7.1 30.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~noble_arm64.deb pigsty 2.7.1 30.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~resolute_amd64.deb pigsty 2.7.1 31.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-topn postgresql-18-topn_2.7.1-1PGSTY~resolute_arm64.deb pigsty 2.7.1 30.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-18-topn_2.7.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 topn_17 topn_17-2.7.1-5PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/topn_17-2.7.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 topn_17 topn_17-2.7.1-4PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/topn_17-2.7.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 topn_17 topn_17-2.7.0-1PGDG.rhel8.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/topn_17-2.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 topn_17 topn_17-2.7.1-5PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/topn_17-2.7.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 topn_17 topn_17-2.7.1-4PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/topn_17-2.7.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 topn_17 topn_17-2.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/topn_17-2.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 topn_17 topn_17-2.7.0-1PGDG.rhel8.aarch64.rpm pgdg 2.7.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/topn_17-2.7.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.1-5PGDG.rhel9.9.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.1-5PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.0 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 topn_17 topn_17-2.7.0-1PGDG.rhel9.x86_64.rpm pgdg 2.7.0 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/topn_17-2.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.1-5PGDG.rhel9.9.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.1-5PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.0 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 topn_17 topn_17-2.7.0-1PGDG.rhel9.aarch64.rpm pgdg 2.7.0 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/topn_17-2.7.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.1-5PGDG.rhel10.3.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.1-5PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 topn_17 topn_17-2.7.0-2PGDG.rhel10.x86_64.rpm pgdg 2.7.0 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/topn_17-2.7.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.1-5PGDG.rhel10.3.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.1-5PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.0 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 topn_17 topn_17-2.7.0-2PGDG.rhel10.aarch64.rpm pgdg 2.7.0 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/topn_17-2.7.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~bookworm_amd64.deb pigsty 2.7.1 30.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~bookworm_arm64.deb pigsty 2.7.1 30.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~trixie_amd64.deb pigsty 2.7.1 30.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~trixie_arm64.deb pigsty 2.7.1 30.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~jammy_amd64.deb pigsty 2.7.1 34.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~jammy_arm64.deb pigsty 2.7.1 34.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~noble_amd64.deb pigsty 2.7.1 31.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~noble_arm64.deb pigsty 2.7.1 30.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~resolute_amd64.deb pigsty 2.7.1 31.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-topn postgresql-17-topn_2.7.1-1PGSTY~resolute_arm64.deb pigsty 2.7.1 30.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-17-topn_2.7.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 topn_16 topn_16-2.7.1-5PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/topn_16-2.7.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 topn_16 topn_16-2.7.1-4PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/topn_16-2.7.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 topn_16 topn_16-2.7.0-1PGDG.rhel8.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/topn_16-2.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 topn_16 topn_16-2.6.0-1PGDG.rhel8.x86_64.rpm pgdg 2.6.0 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/topn_16-2.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 topn_16 topn_16-2.7.1-5PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/topn_16-2.7.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 topn_16 topn_16-2.7.1-4PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/topn_16-2.7.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 topn_16 topn_16-2.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/topn_16-2.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 topn_16 topn_16-2.7.0-1PGDG.rhel8.aarch64.rpm pgdg 2.7.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/topn_16-2.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 topn_16 topn_16-2.6.0-1PGDG.rhel8.aarch64.rpm pgdg 2.6.0 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/topn_16-2.6.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.1-5PGDG.rhel9.9.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.1-5PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.0 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.7.0-1PGDG.rhel9.x86_64.rpm pgdg 2.7.0 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 topn_16 topn_16-2.6.0-1PGDG.rhel9.x86_64.rpm pgdg 2.6.0 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/topn_16-2.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.1-5PGDG.rhel9.9.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.1-5PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.0 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.7.0-1PGDG.rhel9.aarch64.rpm pgdg 2.7.0 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 topn_16 topn_16-2.6.0-1PGDG.rhel9.aarch64.rpm pgdg 2.6.0 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/topn_16-2.6.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.1-5PGDG.rhel10.3.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.1-5PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 topn_16 topn_16-2.7.0-2PGDG.rhel10.x86_64.rpm pgdg 2.7.0 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/topn_16-2.7.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.1-5PGDG.rhel10.3.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.1-5PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.0 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 topn_16 topn_16-2.7.0-2PGDG.rhel10.aarch64.rpm pgdg 2.7.0 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/topn_16-2.7.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~bookworm_amd64.deb pigsty 2.7.1 30.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~bookworm_arm64.deb pigsty 2.7.1 30.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~trixie_amd64.deb pigsty 2.7.1 30.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~trixie_arm64.deb pigsty 2.7.1 30.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~jammy_amd64.deb pigsty 2.7.1 34.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~jammy_arm64.deb pigsty 2.7.1 34.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~noble_amd64.deb pigsty 2.7.1 31.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~noble_arm64.deb pigsty 2.7.1 30.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~resolute_amd64.deb pigsty 2.7.1 31.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-topn postgresql-16-topn_2.7.1-1PGSTY~resolute_arm64.deb pigsty 2.7.1 30.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-16-topn_2.7.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 topn_15 topn_15-2.7.1-5PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/topn_15-2.7.1-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 topn_15 topn_15-2.7.1-4PGDG.rhel8.10.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/topn_15-2.7.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 topn_15 topn_15-2.7.0-1PGDG.rhel8.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/topn_15-2.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 topn_15 topn_15-2.4.0-2.rhel8.x86_64.rpm pgdg 2.4.0 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/topn_15-2.4.0-2.rhel8.x86_64.rpm
@ el8.aarch64 15 topn_15 topn_15-2.7.1-5PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/topn_15-2.7.1-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 topn_15 topn_15-2.7.1-4PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/topn_15-2.7.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 topn_15 topn_15-2.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.7.1 25.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/topn_15-2.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 topn_15 topn_15-2.7.0-1PGDG.rhel8.aarch64.rpm pgdg 2.7.0 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/topn_15-2.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 topn_15 topn_15-2.4.0-2.rhel8.aarch64.rpm pgdg 2.4.0 23.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/topn_15-2.4.0-2.rhel8.aarch64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.1-5PGDG.rhel9.9.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.1-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.1-5PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.1-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.0-4PGDG.rhel9.8.x86_64.rpm pgdg 2.7.0 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.7.0-1PGDG.rhel9.x86_64.rpm pgdg 2.7.0 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 topn_15 topn_15-2.4.0-2.rhel9.x86_64.rpm pgdg 2.4.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/topn_15-2.4.0-2.rhel9.x86_64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.1-5PGDG.rhel9.9.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.1-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.1-5PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.1-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.7.1 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.0-4PGDG.rhel9.8.aarch64.rpm pgdg 2.7.0 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.7.0-1PGDG.rhel9.aarch64.rpm pgdg 2.7.0 23.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 topn_15 topn_15-2.4.0-2.rhel9.aarch64.rpm pgdg 2.4.0 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/topn_15-2.4.0-2.rhel9.aarch64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.1-5PGDG.rhel10.3.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.1-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.1-5PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.1-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.7.1 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.0-4PGDG.rhel10.2.x86_64.rpm pgdg 2.7.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 topn_15 topn_15-2.7.0-2PGDG.rhel10.x86_64.rpm pgdg 2.7.0 24.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/topn_15-2.7.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.1-5PGDG.rhel10.3.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.1-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.1-5PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.1-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 25.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.7.1 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.0-4PGDG.rhel10.2.aarch64.rpm pgdg 2.7.0 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 topn_15 topn_15-2.7.0-2PGDG.rhel10.aarch64.rpm pgdg 2.7.0 23.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/topn_15-2.7.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~bookworm_amd64.deb pigsty 2.7.1 30.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~bookworm_arm64.deb pigsty 2.7.1 30.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~trixie_amd64.deb pigsty 2.7.1 30.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~trixie_arm64.deb pigsty 2.7.1 30.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~jammy_amd64.deb pigsty 2.7.1 34.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~jammy_arm64.deb pigsty 2.7.1 34.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~noble_amd64.deb pigsty 2.7.1 30.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~noble_arm64.deb pigsty 2.7.1 30.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~resolute_amd64.deb pigsty 2.7.1 30.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-topn postgresql-15-topn_2.7.1-1PGSTY~resolute_arm64.deb pigsty 2.7.1 30.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/t/topn/postgresql-15-topn_2.7.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `topn` 扩展的 RPM / DEB 包：

```bash
pig build pkg topn         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `topn` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install topn
```

```bash {tab="pig" value="pig"}
pig ext install -y topn -v 19  # PG 19
pig ext install -y topn -v 18  # PG 18
pig ext install -y topn -v 17  # PG 17
pig ext install -y topn -v 16  # PG 16
pig ext install -y topn -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y topn_19       # PG 19
dnf install -y topn_18       # PG 18
dnf install -y topn_17       # PG 17
dnf install -y topn_16       # PG 16
dnf install -y topn_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-topn   # PG 19
apt install -y postgresql-18-topn   # PG 18
apt install -y postgresql-17-topn   # PG 17
apt install -y postgresql-16-topn   # PG 16
apt install -y postgresql-15-topn   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "topn";
```




## 用法

> [topn: PostgreSQL 的 Top-N 值近似估计](https://github.com/citusdata/postgresql-topn)

提供近似的 Top-N 值跟踪，使用近似算法维护预定数量的高频项及其计数器。支持物化、增量更新以及跨时间区间的合并。

```sql
CREATE EXTENSION topn;
```

### 数据类型

使用 `JSONB` 存储高频项及其频率。

### 聚合函数

| 函数 | 描述 |
|---|---|
| `topn_add_agg(text)` | 从文本列创建 JSONB 计数器的聚合函数 |
| `topn_union_agg(jsonb)` | 合并多个 JSONB 计数器列表的聚合函数 |

### 函数

| 函数 | 描述 |
|---|---|
| `topn(jsonb, n)` | 返回 Top-N 元素及其频率的行集 |
| `topn_add(jsonb, text)` | 向 JSONB 计数器添加一个文本值 |
| `topn_union(jsonb, jsonb)` | 合并两个 JSONB 计数器列表 |

### 配置

- `topn.number_of_counters` -- 要跟踪的计数器数量（默认：1000）

### 示例

```sql
-- 按日期物化热门产品
CREATE TABLE popular_products (
  review_date date UNIQUE,
  agg_data jsonb
);

INSERT INTO popular_products
SELECT review_date, topn_add_agg(product_id)
FROM customer_reviews GROUP BY review_date;

-- 获取每天排名第一的产品
SELECT review_date, (topn(agg_data, 1)).*
FROM popular_products ORDER BY review_date;

-- 跨时间范围的 Top 10（合并每日摘要）
SELECT (topn(topn_union_agg(agg_data), 10)).*
FROM popular_products
WHERE review_date >= '2000-01-01' AND review_date < '2000-02-01'
ORDER BY 2 DESC;
```
