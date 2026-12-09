---
title: "uint"
linkTitle: "uint"
description: "无符号整型数据类型"
weight: 3750
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/petere/pguint">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">petere/pguint</div>
    <div class="ext-card__desc">https://github.com/petere/pguint</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pguint-1.20260630.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pguint-1.20260630.tar.gz</div>
    <div class="ext-card__desc">pguint-1.20260630.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pguint`**](/ext/e/uint) | `1.20260630` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3750  | [**`uint`**](/ext/e/uint) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`uint128`](/ext/e/uint128) [`pgmp`](/ext/e/pgmp) [`numeral`](/ext/e/numeral) [`unit`](/ext/e/unit) [`pg_rational`](/ext/e/pg_rational) [`seg`](/ext/e/seg) [`cube`](/ext/e/cube) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.20260630` | {{< pgvers "19,18,17,16,15" >}} | `pguint` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.20260630` | {{< pgvers "19,18,17,16,15" >}} | `pguint_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.20260630` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pguint` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.20260630 4 | AVAIL PGDG 1.20260630 5 | AVAIL PGDG 1.20260630 6 | AVAIL PGDG 1.20260630 5 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.20260630 4 | AVAIL PGDG 1.20260630 5 | AVAIL PGDG 1.20260630 6 | AVAIL PGDG 1.20260630 5 |
| el9.x86_64 | AVAIL PGDG 1.20260630 4 | AVAIL PGDG 1.20260630 8 | AVAIL PGDG 1.20260630 9 | AVAIL PGDG 1.20260630 10 | AVAIL PGDG 1.20260630 9 |
| el9.aarch64 | AVAIL PGDG 1.20260630 4 | AVAIL PGDG 1.20260630 8 | AVAIL PGDG 1.20260630 9 | AVAIL PGDG 1.20260630 10 | AVAIL PGDG 1.20260630 9 |
| el10.x86_64 | AVAIL PGDG 1.20260630 4 | AVAIL PGDG 1.20260630 8 | AVAIL PGDG 1.20260630 8 | AVAIL PGDG 1.20260630 8 | AVAIL PGDG 1.20260630 8 |
| el10.aarch64 | AVAIL PGDG 1.20260630 4 | AVAIL PGDG 1.20260630 8 | AVAIL PGDG 1.20260630 9 | AVAIL PGDG 1.20260630 9 | AVAIL PGDG 1.20260630 9 |
| d12.x86_64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| d12.aarch64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| d13.x86_64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| d13.aarch64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| u22.x86_64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| u22.aarch64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| u24.x86_64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| u24.aarch64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| u26.x86_64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
| u26.aarch64 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 | AVAIL PIGSTY 1.20260630 1 |
@ el9.x86_64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pguint_19-1.20260630-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pguint_19-1.20260630-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pguint_19-1.20260630-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pguint_19 pguint_19-1.20260630-1PGSTY.el9.x86_64.rpm pigsty 1.20260630 192.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pguint_19-1.20260630-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20260630 71.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pguint_19-1.20260630-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pguint_19-1.20260630-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pguint_19-1.20260630-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pguint_19 pguint_19-1.20260630-1PGSTY.el9.aarch64.rpm pigsty 1.20260630 187.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pguint_19-1.20260630-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20260630 76.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pguint_19-1.20260630-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 76.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pguint_19-1.20260630-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20260630 77.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pguint_19-1.20260630-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pguint_19 pguint_19-1.20260630-1PGSTY.el10.x86_64.rpm pigsty 1.20260630 193.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pguint_19-1.20260630-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20260630 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pguint_19-1.20260630-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pguint_19-1.20260630-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pguint_19 pguint_19-1.20260630-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pguint_19-1.20260630-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pguint_19 pguint_19-1.20260630-1PGSTY.el10.aarch64.rpm pigsty 1.20260630 189.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pguint_19-1.20260630-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~bookworm_amd64.deb pigsty 1.20260630 159.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~bookworm_arm64.deb pigsty 1.20260630 156.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~trixie_amd64.deb pigsty 1.20260630 160.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~trixie_arm64.deb pigsty 1.20260630 156.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~jammy_amd64.deb pigsty 1.20260630 190.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~jammy_arm64.deb pigsty 1.20260630 185.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~noble_amd64.deb pigsty 1.20260630 178.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~noble_arm64.deb pigsty 1.20260630 175.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~resolute_amd64.deb pigsty 1.20260630 179.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pguint postgresql-19-pguint_1.20260630-1PGSTY~resolute_arm64.deb pigsty 1.20260630 178.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-19-pguint_1.20260630-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pguint_18-1.20260630-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pguint_18-1.20260630-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pguint_18 pguint_18-1.20260630-1PGSTY.el8.x86_64.rpm pigsty 1.20260630 184.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pguint_18-1.20260630-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pguint_18 pguint_18-1.20250815-1PGDG.rhel8.x86_64.rpm pgdg 1.20250815 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pguint_18-1.20250815-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pguint_18-1.20260630-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pguint_18-1.20260630-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pguint_18 pguint_18-1.20260630-1PGSTY.el8.aarch64.rpm pigsty 1.20260630 177.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pguint_18-1.20260630-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pguint_18 pguint_18-1.20250815-1PGDG.rhel8.aarch64.rpm pgdg 1.20250815 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pguint_18-1.20250815-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pguint_18-1.20260630-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pguint_18-1.20260630-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pguint_18-1.20260630-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pguint_18-1.20260630-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pguint_18-1.20260630-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20260630-1PGSTY.el9.x86_64.rpm pigsty 1.20260630 192.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pguint_18-1.20260630-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20250815-3PGDG.rhel9.8.x86_64.rpm pgdg 1.20250815 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pguint_18-1.20250815-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pguint_18 pguint_18-1.20250815-1PGDG.rhel9.x86_64.rpm pgdg 1.20250815 75.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pguint_18-1.20250815-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20260630 71.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pguint_18-1.20260630-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pguint_18-1.20260630-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pguint_18-1.20260630-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pguint_18-1.20260630-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pguint_18-1.20260630-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20260630-1PGSTY.el9.aarch64.rpm pigsty 1.20260630 187.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pguint_18-1.20260630-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20250815-3PGDG.rhel9.8.aarch64.rpm pgdg 1.20250815 70.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pguint_18-1.20250815-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pguint_18 pguint_18-1.20250815-1PGDG.rhel9.aarch64.rpm pgdg 1.20250815 70.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pguint_18-1.20250815-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20260630 76.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pguint_18-1.20260630-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pguint_18-1.20260630-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20260630 77.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pguint_18-1.20260630-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 76.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pguint_18-1.20260630-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel10.1.x86_64.rpm pgdg 1.20260630 76.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pguint_18-1.20260630-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20260630-1PGSTY.el10.x86_64.rpm pigsty 1.20260630 193.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pguint_18-1.20260630-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20250815-3PGDG.rhel10.2.x86_64.rpm pgdg 1.20250815 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pguint_18-1.20250815-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pguint_18 pguint_18-1.20250815-1PGDG.rhel10.x86_64.rpm pgdg 1.20250815 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pguint_18-1.20250815-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20260630 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pguint_18-1.20260630-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pguint_18-1.20260630-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20260630-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pguint_18-1.20260630-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 72.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pguint_18-1.20260630-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20260630-4PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 72.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pguint_18-1.20260630-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20260630-1PGSTY.el10.aarch64.rpm pigsty 1.20260630 189.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pguint_18-1.20260630-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20250815-3PGDG.rhel10.2.aarch64.rpm pgdg 1.20250815 71.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pguint_18-1.20250815-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pguint_18 pguint_18-1.20250815-1PGDG.rhel10.aarch64.rpm pgdg 1.20250815 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pguint_18-1.20250815-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~bookworm_amd64.deb pigsty 1.20260630 160.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~bookworm_arm64.deb pigsty 1.20260630 156.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~trixie_amd64.deb pigsty 1.20260630 159.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~trixie_arm64.deb pigsty 1.20260630 156.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~jammy_amd64.deb pigsty 1.20260630 190.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~jammy_arm64.deb pigsty 1.20260630 185.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~noble_amd64.deb pigsty 1.20260630 177.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~noble_arm64.deb pigsty 1.20260630 175.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~resolute_amd64.deb pigsty 1.20260630 179.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pguint postgresql-18-pguint_1.20260630-1PGSTY~resolute_arm64.deb pigsty 1.20260630 178.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-18-pguint_1.20260630-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pguint_17-1.20260630-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pguint_17-1.20260630-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pguint_17 pguint_17-1.20260630-1PGSTY.el8.x86_64.rpm pigsty 1.20260630 184.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pguint_17-1.20260630-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pguint_17 pguint_17-1.20250815-1PGDG.rhel8.x86_64.rpm pgdg 1.20250815 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pguint_17-1.20250815-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pguint_17 pguint_17-1.20231206-2PGDG.rhel8.x86_64.rpm pgdg 1.20231206 71.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pguint_17-1.20231206-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pguint_17-1.20260630-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pguint_17-1.20260630-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pguint_17 pguint_17-1.20260630-1PGSTY.el8.aarch64.rpm pigsty 1.20260630 177.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pguint_17-1.20260630-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pguint_17 pguint_17-1.20250815-1PGDG.rhel8.aarch64.rpm pgdg 1.20250815 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pguint_17-1.20250815-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pguint_17 pguint_17-1.20231206-2PGDG.rhel8.aarch64.rpm pgdg 1.20231206 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pguint_17-1.20231206-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20260630 76.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20260630-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20260630-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20260630-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20260630-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 75.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20260630-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20260630-1PGSTY.el9.x86_64.rpm pigsty 1.20260630 192.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pguint_17-1.20260630-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20250815-3PGDG.rhel9.8.x86_64.rpm pgdg 1.20250815 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20250815-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20250815-1PGDG.rhel9.x86_64.rpm pgdg 1.20250815 75.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20250815-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pguint_17 pguint_17-1.20231206-2PGDG.rhel9.x86_64.rpm pgdg 1.20231206 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pguint_17-1.20231206-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20260630 71.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20260630-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20260630-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20260630-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20260630-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20260630-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20260630-1PGSTY.el9.aarch64.rpm pigsty 1.20260630 187.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pguint_17-1.20260630-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20250815-3PGDG.rhel9.8.aarch64.rpm pgdg 1.20250815 70.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20250815-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20250815-1PGDG.rhel9.aarch64.rpm pgdg 1.20250815 70.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20250815-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pguint_17 pguint_17-1.20231206-2PGDG.rhel9.aarch64.rpm pgdg 1.20231206 69.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pguint_17-1.20231206-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20260630 77.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pguint_17-1.20260630-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pguint_17-1.20260630-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20260630 77.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pguint_17-1.20260630-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pguint_17-1.20260630-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20260630-1PGSTY.el10.x86_64.rpm pigsty 1.20260630 193.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pguint_17-1.20260630-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20250815-3PGDG.rhel10.2.x86_64.rpm pgdg 1.20250815 75.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pguint_17-1.20250815-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20250815-1PGDG.rhel10.x86_64.rpm pgdg 1.20250815 75.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pguint_17-1.20250815-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pguint_17 pguint_17-1.20231206-3PGDG.rhel10.x86_64.rpm pgdg 1.20231206 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pguint_17-1.20231206-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20260630 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20260630-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20260630-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20260630-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20260630-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20260630-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20260630-4PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20260630-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20260630-1PGSTY.el10.aarch64.rpm pigsty 1.20260630 189.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pguint_17-1.20260630-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20250815-3PGDG.rhel10.2.aarch64.rpm pgdg 1.20250815 71.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20250815-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20250815-1PGDG.rhel10.aarch64.rpm pgdg 1.20250815 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20250815-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pguint_17 pguint_17-1.20231206-3PGDG.rhel10.aarch64.rpm pgdg 1.20231206 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pguint_17-1.20231206-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~bookworm_amd64.deb pigsty 1.20260630 160.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~bookworm_arm64.deb pigsty 1.20260630 156.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~trixie_amd64.deb pigsty 1.20260630 162.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~trixie_arm64.deb pigsty 1.20260630 155.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~jammy_amd64.deb pigsty 1.20260630 193.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~jammy_arm64.deb pigsty 1.20260630 188.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~noble_amd64.deb pigsty 1.20260630 177.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~noble_arm64.deb pigsty 1.20260630 175.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~resolute_amd64.deb pigsty 1.20260630 179.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pguint postgresql-17-pguint_1.20260630-1PGSTY~resolute_arm64.deb pigsty 1.20260630 178.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-17-pguint_1.20260630-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pguint_16-1.20260630-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pguint_16-1.20260630-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pguint_16 pguint_16-1.20260630-1PGSTY.el8.x86_64.rpm pigsty 1.20260630 184.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pguint_16-1.20260630-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pguint_16 pguint_16-1.20250815-1PGDG.rhel8.x86_64.rpm pgdg 1.20250815 72.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pguint_16-1.20250815-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pguint_16 pguint_16-1.20231206-1PGDG.rhel8.x86_64.rpm pgdg 1.20231206 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pguint_16-1.20231206-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pguint_16 pguint_16-1.20220601-3.rhel8.1.x86_64.rpm pgdg 1.20220601 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pguint_16-1.20220601-3.rhel8.1.x86_64.rpm
@ el8.aarch64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pguint_16-1.20260630-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pguint_16-1.20260630-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pguint_16 pguint_16-1.20260630-1PGSTY.el8.aarch64.rpm pigsty 1.20260630 177.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pguint_16-1.20260630-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pguint_16 pguint_16-1.20250815-1PGDG.rhel8.aarch64.rpm pgdg 1.20250815 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pguint_16-1.20250815-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pguint_16 pguint_16-1.20231206-1PGDG.rhel8.aarch64.rpm pgdg 1.20231206 65.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pguint_16-1.20231206-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pguint_16 pguint_16-1.20220601-3.rhel8.1.aarch64.rpm pgdg 1.20220601 64.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pguint_16-1.20220601-3.rhel8.1.aarch64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20260630 76.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20260630-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20260630-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20260630-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20260630-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20260630-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20260630-1PGSTY.el9.x86_64.rpm pigsty 1.20260630 192.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pguint_16-1.20260630-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20250815-3PGDG.rhel9.8.x86_64.rpm pgdg 1.20250815 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20250815-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20250815-1PGDG.rhel9.x86_64.rpm pgdg 1.20250815 75.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20250815-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20231206-1PGDG.rhel9.x86_64.rpm pgdg 1.20231206 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20231206-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pguint_16 pguint_16-1.20220601-3.rhel9.1.x86_64.rpm pgdg 1.20220601 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pguint_16-1.20220601-3.rhel9.1.x86_64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20260630 71.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20260630-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20260630-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20260630-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20260630-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20260630-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20260630-1PGSTY.el9.aarch64.rpm pigsty 1.20260630 187.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pguint_16-1.20260630-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20250815-3PGDG.rhel9.8.aarch64.rpm pgdg 1.20250815 70.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20250815-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20250815-1PGDG.rhel9.aarch64.rpm pgdg 1.20250815 70.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20250815-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20231206-1PGDG.rhel9.aarch64.rpm pgdg 1.20231206 69.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20231206-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pguint_16 pguint_16-1.20220601-3.rhel9.1.aarch64.rpm pgdg 1.20220601 69.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pguint_16-1.20220601-3.rhel9.1.aarch64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20260630 76.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pguint_16-1.20260630-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 76.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pguint_16-1.20260630-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20260630 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pguint_16-1.20260630-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 76.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pguint_16-1.20260630-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20260630-1PGSTY.el10.x86_64.rpm pigsty 1.20260630 193.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pguint_16-1.20260630-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20250815-3PGDG.rhel10.2.x86_64.rpm pgdg 1.20250815 75.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pguint_16-1.20250815-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20250815-1PGDG.rhel10.x86_64.rpm pgdg 1.20250815 76.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pguint_16-1.20250815-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pguint_16 pguint_16-1.20231206-3PGDG.rhel10.x86_64.rpm pgdg 1.20231206 75.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pguint_16-1.20231206-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20260630 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20260630-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20260630-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20260630-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20260630-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20260630-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20260630-4PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20260630-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20260630-1PGSTY.el10.aarch64.rpm pigsty 1.20260630 189.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pguint_16-1.20260630-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20250815-3PGDG.rhel10.2.aarch64.rpm pgdg 1.20250815 72.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20250815-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20250815-1PGDG.rhel10.aarch64.rpm pgdg 1.20250815 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20250815-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pguint_16 pguint_16-1.20231206-3PGDG.rhel10.aarch64.rpm pgdg 1.20231206 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pguint_16-1.20231206-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~bookworm_amd64.deb pigsty 1.20260630 160.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~bookworm_arm64.deb pigsty 1.20260630 155.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~trixie_amd64.deb pigsty 1.20260630 162.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~trixie_arm64.deb pigsty 1.20260630 156.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~jammy_amd64.deb pigsty 1.20260630 193.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~jammy_arm64.deb pigsty 1.20260630 188.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~noble_amd64.deb pigsty 1.20260630 177.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~noble_arm64.deb pigsty 1.20260630 175.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~resolute_amd64.deb pigsty 1.20260630 179.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pguint postgresql-16-pguint_1.20260630-1PGSTY~resolute_arm64.deb pigsty 1.20260630 178.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-16-pguint_1.20260630-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pguint_15-1.20260630-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel8.10.x86_64.rpm pgdg 1.20260630 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pguint_15-1.20260630-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pguint_15 pguint_15-1.20260630-1PGSTY.el8.x86_64.rpm pigsty 1.20260630 183.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pguint_15-1.20260630-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pguint_15 pguint_15-1.20250815-1PGDG.rhel8.x86_64.rpm pgdg 1.20250815 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pguint_15-1.20250815-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pguint_15 pguint_15-1.20231206-1PGDG.rhel8.x86_64.rpm pgdg 1.20231206 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pguint_15-1.20231206-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pguint_15-1.20260630-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel8.10.aarch64.rpm pgdg 1.20260630 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pguint_15-1.20260630-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pguint_15 pguint_15-1.20260630-1PGSTY.el8.aarch64.rpm pigsty 1.20260630 177.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pguint_15-1.20260630-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pguint_15 pguint_15-1.20250815-1PGDG.rhel8.aarch64.rpm pgdg 1.20250815 66.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pguint_15-1.20250815-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pguint_15 pguint_15-1.20231206-1PGDG.rhel8.aarch64.rpm pgdg 1.20231206 65.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pguint_15-1.20231206-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20260630-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20260630-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20260630-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel9.8.x86_64.rpm pgdg 1.20260630 76.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20260630-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel9.7.x86_64.rpm pgdg 1.20260630 76.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20260630-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20260630-1PGSTY.el9.x86_64.rpm pigsty 1.20260630 192.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pguint_15-1.20260630-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20250815-3PGDG.rhel9.8.x86_64.rpm pgdg 1.20250815 75.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20250815-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20250815-1PGDG.rhel9.x86_64.rpm pgdg 1.20250815 75.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20250815-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pguint_15 pguint_15-1.20231206-1PGDG.rhel9.x86_64.rpm pgdg 1.20231206 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pguint_15-1.20231206-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20260630 71.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20260630-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20260630-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20260630-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel9.8.aarch64.rpm pgdg 1.20260630 71.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20260630-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel9.7.aarch64.rpm pgdg 1.20260630 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20260630-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20260630-1PGSTY.el9.aarch64.rpm pigsty 1.20260630 187.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pguint_15-1.20260630-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20250815-3PGDG.rhel9.8.aarch64.rpm pgdg 1.20250815 70.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20250815-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20250815-1PGDG.rhel9.aarch64.rpm pgdg 1.20250815 70.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20250815-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pguint_15 pguint_15-1.20231206-1PGDG.rhel9.aarch64.rpm pgdg 1.20231206 69.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pguint_15-1.20231206-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20260630 77.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pguint_15-1.20260630-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 76.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pguint_15-1.20260630-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20260630 76.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pguint_15-1.20260630-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel10.2.x86_64.rpm pgdg 1.20260630 76.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pguint_15-1.20260630-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20260630-1PGSTY.el10.x86_64.rpm pigsty 1.20260630 192.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pguint_15-1.20260630-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20250815-3PGDG.rhel10.2.x86_64.rpm pgdg 1.20250815 75.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pguint_15-1.20250815-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20250815-1PGDG.rhel10.x86_64.rpm pgdg 1.20250815 75.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pguint_15-1.20250815-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pguint_15 pguint_15-1.20231206-3PGDG.rhel10.x86_64.rpm pgdg 1.20231206 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pguint_15-1.20231206-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20260630 72.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20260630-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20260630-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20260630-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 72.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20260630-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel10.2.aarch64.rpm pgdg 1.20260630 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20260630-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20260630-4PGDG.rhel10.1.aarch64.rpm pgdg 1.20260630 72.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20260630-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20260630-1PGSTY.el10.aarch64.rpm pigsty 1.20260630 188.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pguint_15-1.20260630-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20250815-3PGDG.rhel10.2.aarch64.rpm pgdg 1.20250815 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20250815-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20250815-1PGDG.rhel10.aarch64.rpm pgdg 1.20250815 72.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20250815-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pguint_15 pguint_15-1.20231206-3PGDG.rhel10.aarch64.rpm pgdg 1.20231206 71.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pguint_15-1.20231206-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~bookworm_amd64.deb pigsty 1.20260630 161.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~bookworm_arm64.deb pigsty 1.20260630 156.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~trixie_amd64.deb pigsty 1.20260630 160.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~trixie_arm64.deb pigsty 1.20260630 156.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~jammy_amd64.deb pigsty 1.20260630 192.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~jammy_arm64.deb pigsty 1.20260630 187.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~noble_amd64.deb pigsty 1.20260630 178.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~noble_arm64.deb pigsty 1.20260630 176.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~resolute_amd64.deb pigsty 1.20260630 178.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pguint postgresql-15-pguint_1.20260630-1PGSTY~resolute_arm64.deb pigsty 1.20260630 177.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pguint/postgresql-15-pguint_1.20260630-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pguint` 扩展的 RPM / DEB 包：

```bash
pig build pkg pguint         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pguint` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pguint
```

```bash {tab="pig" value="pig"}
pig ext install -y pguint -v 19  # PG 19
pig ext install -y pguint -v 18  # PG 18
pig ext install -y pguint -v 17  # PG 17
pig ext install -y pguint -v 16  # PG 16
pig ext install -y pguint -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pguint_19       # PG 19
dnf install -y pguint_18       # PG 18
dnf install -y pguint_17       # PG 17
dnf install -y pguint_16       # PG 16
dnf install -y pguint_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pguint   # PG 19
apt install -y postgresql-18-pguint   # PG 18
apt install -y postgresql-17-pguint   # PG 17
apt install -y postgresql-16-pguint   # PG 16
apt install -y postgresql-15-pguint   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "uint";
```




## 用法

> [uint: PostgreSQL 无符号整数类型](https://github.com/petere/pguint)

`uint` 扩展为 PostgreSQL 添加了无符号整数和小整数类型。

```sql
CREATE EXTENSION uint;
```

### 数据类型

| 类型 | 说明 | 范围 |
|------|-------------|-------|
| `int1` | 有符号 8 位整数 | -128 到 127 |
| `uint1` | 无符号 8 位整数 | 0 到 255 |
| `uint2` | 无符号 16 位整数 | 0 到 65535 |
| `uint4` | 无符号 32 位整数 | 0 到 4294967295 |
| `uint8` | 无符号 64 位整数 | 0 到 18446744073709551615 |

### 用法

```sql
CREATE TABLE foo (
    a uint4,
    b text
);

SELECT * FROM foo WHERE a > 4;
SELECT avg(a) FROM foo;
```

### 运算符和函数

所有类型包含完整的算术运算符（`+`、`-`、`*`、`/`、`%`）、比较运算符（`=`、`<>`、`<`、`>`、`<=`、`>=`）以及各类型组合之间的运算符。同时提供标准聚合函数和索引支持（Btree、Hash）。
