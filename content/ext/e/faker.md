---
title: "faker"
linkTitle: "faker"
description: "插入生成的测试伪造数据，Python库的包装"
weight: 3210
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://gitlab.com/dalibo/postgresql_faker">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">https://gitlab.com/dalibo/postgresql_faker</div>
    <div class="ext-card__desc">https://gitlab.com/dalibo/postgresql_faker</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/postgresql_faker-0.5.3.tar.bz2">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">postgresql_faker-0.5.3.tar.bz2</div>
    <div class="ext-card__desc">postgresql_faker-0.5.3.tar.bz2</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`faker`**](/ext/e/faker) | `0.5.3` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang python" href="/ext/language#python">Python</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3210  | [**`faker`**](/ext/e/faker) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`plpython3u`](/ext/e/plpython3u) [`dbt2`](/ext/e/dbt2) [`pg_mockable`](/ext/e/pg_mockable) [`pgtap`](/ext/e/pgtap) [`pgsqlmock`](/ext/e/pgsqlmock) [`omni_test`](/ext/e/omni_test) [`random`](/ext/e/random) [`tsm_system_time`](/ext/e/tsm_system_time) [`tsm_system_rows`](/ext/e/tsm_system_rows) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires PL/Python3 and Python Faker; the PIGSTY DEB carries a PG17+ parser compatibility patch.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `0.5.3` | {{< pgvers "19,18,17,16,15" >}} | `faker` | `plpython3u` |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.5.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql_faker_$v` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-faker` | `postgresql-plpython3-$v`, `python3-fake-factory` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.5.3 2 | AVAIL PGDG 0.5.3 2 | AVAIL PGDG 0.5.3 2 | AVAIL PGDG 0.5.3 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.5.3 2 | AVAIL PGDG 0.5.3 2 | AVAIL PGDG 0.5.3 2 | AVAIL PGDG 0.5.3 2 |
| el9.x86_64 | AVAIL PGDG 0.5.3 3 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 |
| el9.aarch64 | AVAIL PGDG 0.5.3 3 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 |
| el10.x86_64 | AVAIL PGDG 0.5.3 3 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 |
| el10.aarch64 | AVAIL PGDG 0.5.3 3 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 | AVAIL PGDG 0.5.3 5 |
| d12.x86_64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| d12.aarch64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| d13.x86_64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| d13.aarch64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| u22.x86_64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| u22.aarch64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| u24.x86_64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| u24.aarch64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| u26.x86_64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
| u26.aarch64 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 | AVAIL PIGSTY 0.5.3 1 |
@ el9.x86_64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel9.9.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql_faker_19-0.5.3-12PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql_faker_19-0.5.3-12PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel9.7.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql_faker_19-0.5.3-12PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel9.9.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql_faker_19-0.5.3-12PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql_faker_19-0.5.3-12PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel9.7.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql_faker_19-0.5.3-12PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel10.3.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql_faker_19-0.5.3-12PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql_faker_19-0.5.3-12PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel10.1.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql_faker_19-0.5.3-12PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel10.3.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql_faker_19-0.5.3-12PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql_faker_19-0.5.3-12PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 postgresql_faker_19 postgresql_faker_19-0.5.3-12PGDG.rhel10.1.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql_faker_19-0.5.3-12PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~bookworm_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~bookworm_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~trixie_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~trixie_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~jammy_amd64.deb pigsty 0.5.3 41.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~jammy_arm64.deb pigsty 0.5.3 41.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~noble_amd64.deb pigsty 0.5.3 41.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~noble_arm64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~resolute_amd64.deb pigsty 0.5.3 41.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-faker postgresql-19-faker_0.5.3-1PGSTY~resolute_arm64.deb pigsty 0.5.3 41.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-19-faker_0.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel8.10.x86_64.rpm pgdg 0.5.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/postgresql_faker_18-0.5.3-12PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-7PGDG.rhel8.x86_64.rpm pgdg 0.5.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/postgresql_faker_18-0.5.3-7PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel8.10.aarch64.rpm pgdg 0.5.3 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/postgresql_faker_18-0.5.3-12PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-7PGDG.rhel8.aarch64.rpm pgdg 0.5.3 46.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/postgresql_faker_18-0.5.3-7PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel9.9.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql_faker_18-0.5.3-12PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql_faker_18-0.5.3-12PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel9.7.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql_faker_18-0.5.3-12PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-9PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql_faker_18-0.5.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-7PGDG.rhel9.x86_64.rpm pgdg 0.5.3 44.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql_faker_18-0.5.3-7PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel9.9.aarch64.rpm pgdg 0.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql_faker_18-0.5.3-12PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql_faker_18-0.5.3-12PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel9.7.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql_faker_18-0.5.3-12PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-9PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql_faker_18-0.5.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-7PGDG.rhel9.aarch64.rpm pgdg 0.5.3 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql_faker_18-0.5.3-7PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel10.3.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql_faker_18-0.5.3-12PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql_faker_18-0.5.3-12PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel10.1.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql_faker_18-0.5.3-12PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-9PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql_faker_18-0.5.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-7PGDG.rhel10.x86_64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql_faker_18-0.5.3-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel10.3.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql_faker_18-0.5.3-12PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql_faker_18-0.5.3-12PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-12PGDG.rhel10.1.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql_faker_18-0.5.3-12PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-9PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql_faker_18-0.5.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresql_faker_18 postgresql_faker_18-0.5.3-7PGDG.rhel10.aarch64.rpm pgdg 0.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql_faker_18-0.5.3-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~bookworm_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~bookworm_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~trixie_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~trixie_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~jammy_amd64.deb pigsty 0.5.3 41.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~jammy_arm64.deb pigsty 0.5.3 41.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~noble_amd64.deb pigsty 0.5.3 41.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~noble_arm64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~resolute_amd64.deb pigsty 0.5.3 41.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-faker postgresql-18-faker_0.5.3-1PGSTY~resolute_arm64.deb pigsty 0.5.3 41.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-18-faker_0.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel8.10.x86_64.rpm pgdg 0.5.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql_faker_17-0.5.3-12PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-6PGDG.rhel8.x86_64.rpm pgdg 0.5.3 45.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql_faker_17-0.5.3-6PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel8.10.aarch64.rpm pgdg 0.5.3 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql_faker_17-0.5.3-12PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-6PGDG.rhel8.aarch64.rpm pgdg 0.5.3 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql_faker_17-0.5.3-6PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel9.9.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql_faker_17-0.5.3-12PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql_faker_17-0.5.3-12PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel9.7.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql_faker_17-0.5.3-12PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-9PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql_faker_17-0.5.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-6PGDG.rhel9.x86_64.rpm pgdg 0.5.3 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql_faker_17-0.5.3-6PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel9.9.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql_faker_17-0.5.3-12PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql_faker_17-0.5.3-12PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel9.7.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql_faker_17-0.5.3-12PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-9PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql_faker_17-0.5.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-6PGDG.rhel9.aarch64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql_faker_17-0.5.3-6PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel10.3.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql_faker_17-0.5.3-12PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql_faker_17-0.5.3-12PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel10.1.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql_faker_17-0.5.3-12PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-9PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql_faker_17-0.5.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-7PGDG.rhel10.x86_64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql_faker_17-0.5.3-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel10.3.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql_faker_17-0.5.3-12PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql_faker_17-0.5.3-12PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-12PGDG.rhel10.1.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql_faker_17-0.5.3-12PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-9PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql_faker_17-0.5.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresql_faker_17 postgresql_faker_17-0.5.3-7PGDG.rhel10.aarch64.rpm pgdg 0.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql_faker_17-0.5.3-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~bookworm_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~bookworm_arm64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~trixie_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~trixie_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~jammy_amd64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~jammy_arm64.deb pigsty 0.5.3 41.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~noble_amd64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~noble_arm64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~resolute_amd64.deb pigsty 0.5.3 41.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-faker postgresql-17-faker_0.5.3-1PGSTY~resolute_arm64.deb pigsty 0.5.3 41.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-17-faker_0.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel8.10.x86_64.rpm pgdg 0.5.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql_faker_16-0.5.3-12PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-3PGDG.rhel8.x86_64.rpm pgdg 0.5.3 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql_faker_16-0.5.3-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel8.10.aarch64.rpm pgdg 0.5.3 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql_faker_16-0.5.3-12PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-3PGDG.rhel8.aarch64.rpm pgdg 0.5.3 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql_faker_16-0.5.3-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel9.9.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql_faker_16-0.5.3-12PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql_faker_16-0.5.3-12PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel9.7.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql_faker_16-0.5.3-12PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-9PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql_faker_16-0.5.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-3PGDG.rhel9.x86_64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql_faker_16-0.5.3-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel9.9.aarch64.rpm pgdg 0.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql_faker_16-0.5.3-12PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql_faker_16-0.5.3-12PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel9.7.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql_faker_16-0.5.3-12PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-9PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql_faker_16-0.5.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-3PGDG.rhel9.aarch64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql_faker_16-0.5.3-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel10.3.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql_faker_16-0.5.3-12PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql_faker_16-0.5.3-12PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel10.1.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql_faker_16-0.5.3-12PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-9PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql_faker_16-0.5.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-7PGDG.rhel10.x86_64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql_faker_16-0.5.3-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel10.3.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql_faker_16-0.5.3-12PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql_faker_16-0.5.3-12PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-12PGDG.rhel10.1.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql_faker_16-0.5.3-12PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-9PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql_faker_16-0.5.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresql_faker_16 postgresql_faker_16-0.5.3-7PGDG.rhel10.aarch64.rpm pgdg 0.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql_faker_16-0.5.3-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~bookworm_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~bookworm_arm64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~trixie_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~trixie_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~jammy_amd64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~jammy_arm64.deb pigsty 0.5.3 41.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~noble_amd64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~noble_arm64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~resolute_amd64.deb pigsty 0.5.3 41.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-faker postgresql-16-faker_0.5.3-1PGSTY~resolute_arm64.deb pigsty 0.5.3 41.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-16-faker_0.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel8.10.x86_64.rpm pgdg 0.5.3 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql_faker_15-0.5.3-12PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-1.rhel8.x86_64.rpm pgdg 0.5.3 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql_faker_15-0.5.3-1.rhel8.x86_64.rpm
@ el8.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel8.10.aarch64.rpm pgdg 0.5.3 46.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql_faker_15-0.5.3-12PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-1.rhel8.aarch64.rpm pgdg 0.5.3 49.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql_faker_15-0.5.3-1.rhel8.aarch64.rpm
@ el9.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel9.9.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql_faker_15-0.5.3-12PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql_faker_15-0.5.3-12PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel9.7.x86_64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql_faker_15-0.5.3-12PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-9PGDG.rhel9.8.x86_64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql_faker_15-0.5.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-1.rhel9.x86_64.rpm pgdg 0.5.3 48.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql_faker_15-0.5.3-1.rhel9.x86_64.rpm
@ el9.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel9.9.aarch64.rpm pgdg 0.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql_faker_15-0.5.3-12PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql_faker_15-0.5.3-12PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel9.7.aarch64.rpm pgdg 0.5.3 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql_faker_15-0.5.3-12PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-9PGDG.rhel9.8.aarch64.rpm pgdg 0.5.3 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql_faker_15-0.5.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-1.rhel9.aarch64.rpm pgdg 0.5.3 48.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql_faker_15-0.5.3-1.rhel9.aarch64.rpm
@ el10.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel10.3.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql_faker_15-0.5.3-12PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql_faker_15-0.5.3-12PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel10.1.x86_64.rpm pgdg 0.5.3 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql_faker_15-0.5.3-12PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-9PGDG.rhel10.2.x86_64.rpm pgdg 0.5.3 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql_faker_15-0.5.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-7PGDG.rhel10.x86_64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql_faker_15-0.5.3-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel10.3.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql_faker_15-0.5.3-12PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql_faker_15-0.5.3-12PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-12PGDG.rhel10.1.aarch64.rpm pgdg 0.5.3 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql_faker_15-0.5.3-12PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-9PGDG.rhel10.2.aarch64.rpm pgdg 0.5.3 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql_faker_15-0.5.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresql_faker_15 postgresql_faker_15-0.5.3-7PGDG.rhel10.aarch64.rpm pgdg 0.5.3 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql_faker_15-0.5.3-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~bookworm_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~bookworm_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~trixie_amd64.deb pigsty 0.5.3 41.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~trixie_arm64.deb pigsty 0.5.3 42.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~jammy_amd64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~jammy_arm64.deb pigsty 0.5.3 41.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~noble_amd64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~noble_arm64.deb pigsty 0.5.3 41.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~resolute_amd64.deb pigsty 0.5.3 41.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-faker postgresql-15-faker_0.5.3-1PGSTY~resolute_arm64.deb pigsty 0.5.3 41.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-faker/postgresql-15-faker_0.5.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `faker` 扩展的 DEB 包：

```bash
pig build pkg faker         # 构建 DEB 包
```


## 安装

您可以直接安装 `faker` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install faker
```

```bash {tab="pig" value="pig"}
pig ext install -y faker -v 19  # PG 19
pig ext install -y faker -v 18  # PG 18
pig ext install -y faker -v 17  # PG 17
pig ext install -y faker -v 16  # PG 16
pig ext install -y faker -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postgresql_faker_19       # PG 19
dnf install -y postgresql_faker_18       # PG 18
dnf install -y postgresql_faker_17       # PG 17
dnf install -y postgresql_faker_16       # PG 16
dnf install -y postgresql_faker_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-faker   # PG 19
apt install -y postgresql-18-faker   # PG 18
apt install -y postgresql-17-faker   # PG 17
apt install -y postgresql-16-faker   # PG 16
apt install -y postgresql-15-faker   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "faker" CASCADE;  -- 依赖: plpython3u
```




## 用法

> [faker: Python Faker 库的包装器](https://github.com/anpandu/postgresql_faker)

`faker` 是一个 PostgreSQL 扩展，封装了 Python 的 Faker 库，提供在 SQL 查询中直接生成逼真假数据的函数。它需要 `plpython3u`。

```sql
CREATE EXTENSION faker;
```

### 生成假数据

```sql
SELECT faker.name();           -- 'John Smith'
SELECT faker.first_name();     -- 'Jane'
SELECT faker.last_name();      -- 'Doe'
SELECT faker.email();          -- 'jane.doe@example.com'
SELECT faker.address();        -- '123 Main St, Anytown, US 12345'
SELECT faker.company();        -- 'Smith LLC'
SELECT faker.phone_number();   -- '(555) 123-4567'
SELECT faker.text();           -- 随机文本段落
SELECT faker.city();           -- 'Portland'
SELECT faker.country();        -- 'United States'
```

注意：`faker.date()` 和 `faker.time()` **不可用**，因为 `date` 和 `time` 是 PostgreSQL 保留关键字。请改用 `faker.date_between()` 或 `faker.date_this_century()`。

### 用假数据填充表

```sql
INSERT INTO users (name, email, address, created_at)
SELECT
  faker.name(),
  faker.email(),
  faker.address(),
  faker.date_this_century()::timestamp
FROM generate_series(1, 1000);
```

### 本地化假数据

语言环境按会话设置，而非按函数调用：

```sql
SELECT faker.faker('de_DE');   -- 为当前会话设置语言环境
SELECT faker.name();           -- 返回德语名字
SELECT faker.address();        -- 返回德语地址
```

### 唯一值

使用 `unique_` 前缀确保会话内值唯一：

```sql
SELECT faker.unique_name();
SELECT faker.unique_email();
```

### 查看所有函数

```sql
SELECT faker._functions();     -- 列出所有 500+ 个可用函数
```

所有 faker 函数返回 `text` 类型。如需其他类型请显式转换。

### 常用 Faker 提供器

| 函数 | 说明 |
|------|------|
| `faker.name()` | 全名 |
| `faker.first_name()` | 名 |
| `faker.last_name()` | 姓 |
| `faker.email()` | 电子邮件地址 |
| `faker.company_email()` | 公司邮箱 |
| `faker.phone_number()` | 电话号码 |
| `faker.address()` | 完整地址 |
| `faker.city()` | 城市名 |
| `faker.country()` | 国家名 |
| `faker.company()` | 公司名 |
| `faker.text()` | 随机文本 |
| `faker.date_this_century()` | 随机日期 |
| `faker.ssn()` | 社会安全号码 |
| `faker.ean()` | EAN 条形码 |
{.wide .expand}
