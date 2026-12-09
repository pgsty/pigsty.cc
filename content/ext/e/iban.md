---
title: "iban"
linkTitle: "iban"
description: "国际银行账号类型，支持格式与校验位验证"
weight: 3685
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/yorickdewid/PostgreSQL-IBAN">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">yorickdewid/PostgreSQL-IBAN</div>
    <div class="ext-card__desc">https://github.com/yorickdewid/PostgreSQL-IBAN</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/iban-1.2.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">iban-1.2.0.tar.gz</div>
    <div class="ext-card__desc">iban-1.2.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`iban`**](/ext/e/iban) | `1.2.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license gpl30orlater" href="/ext/license#gpl30orlater">GPL-3.0-or-later</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3685  | [**`iban`**](/ext/e/iban) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`currency`](/ext/e/currency) [`pg_money`](/ext/e/pg_money) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL version 1.2.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "18,17,16,15" >}} | `iban` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "18,17,16,15" >}} | `iban_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-iban` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el9.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el9.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el10.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el10.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d12.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d12.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d13.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d13.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u22.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u22.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u24.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u24.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u26.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u26.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
@ el8.x86_64 18 iban_18 iban_18-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/iban_18-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 iban_18 iban_18-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/iban_18-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 iban_18 iban_18-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 202.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/iban_18-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 iban_18 iban_18-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/iban_18-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 iban_18 iban_18-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 206.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/iban_18-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 iban_18 iban_18-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 203.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/iban_18-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 167.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 163.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 169.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 166.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 186.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 182.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 176.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 176.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 174.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 iban_17 iban_17-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/iban_17-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 iban_17 iban_17-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/iban_17-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 iban_17 iban_17-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 202.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/iban_17-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 iban_17 iban_17-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/iban_17-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 iban_17 iban_17-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 206.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/iban_17-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 iban_17 iban_17-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 203.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/iban_17-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 167.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 163.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 169.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 166.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 205.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 201.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 176.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 176.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 174.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 iban_16 iban_16-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/iban_16-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 iban_16 iban_16-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/iban_16-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 iban_16 iban_16-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 202.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/iban_16-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 iban_16 iban_16-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/iban_16-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 iban_16 iban_16-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 206.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/iban_16-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 iban_16 iban_16-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 203.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/iban_16-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 167.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 163.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 169.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 166.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 205.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 201.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 176.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 176.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 174.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 iban_15 iban_15-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/iban_15-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 iban_15 iban_15-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/iban_15-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 iban_15 iban_15-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 203.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/iban_15-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 iban_15 iban_15-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/iban_15-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 iban_15 iban_15-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 207.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/iban_15-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 iban_15 iban_15-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 204.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/iban_15-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 169.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 165.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 171.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 168.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 205.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 202.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 177.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 177.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 175.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `iban` 扩展的 RPM / DEB 包：

```bash
pig build pkg iban         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `iban` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install iban
```

```bash {tab="pig" value="pig"}
pig ext install -y iban -v 18  # PG 18
pig ext install -y iban -v 17  # PG 17
pig ext install -y iban -v 16  # PG 16
pig ext install -y iban -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y iban_18       # PG 18
dnf install -y iban_17       # PG 17
dnf install -y iban_16       # PG 16
dnf install -y iban_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-iban   # PG 18
apt install -y postgresql-17-iban   # PG 17
apt install -y postgresql-16-iban   # PG 16
apt install -y postgresql-15-iban   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "iban";
```

## 用法

来源：

- [官方 README](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/README.md)
- [SQL 1.2](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/iban--1.2.sql)
- [1.1 升级脚本](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/iban--1.1--1.2.sql)
- [类型与校验器实现](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/iban.cpp)

`iban` 的 SQL 版本为 1.2，上游分发版本为 1.2.0。它增加经过校验的国际银行账号类型及 `iban_validate(text)`，通过各国 BBAN 结构与 mod-97 校验和拒绝格式错误的值。校验成功不代表账号存在、属于指定主体或能够通过支付网络访问。上游支持 PostgreSQL 14–18。

### 存储与比较

```sql
CREATE EXTENSION iban;
CREATE TABLE beneficiaries (
    beneficiary_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_iban iban NOT NULL
);
INSERT INTO beneficiaries (account_iban)
VALUES ('gb82 west 1234 5698 7654 32');
SELECT account_iban, iban_validate(account_iban::text)
FROM beneficiaries ORDER BY account_iban;
CREATE INDEX beneficiaries_iban_idx ON beneficiaries (account_iban);
```

文本输入转换为大写并移除普通空格，因此示例保存为 GB82WEST12345698765432。制表符、换行和其他空白不会移除。超过 64 字节的输入被拒绝，错误消息最多回显输入的 40 字节。二进制输入现在也按相同规则校验和规范化。

### 主要对象

- `iban_validate(text)` 返回校验结果而不保存值。
- `iban` 支持到文本类型的转换与比较运算符，`iban_cmp(iban, iban)` 按字节顺序比较。
- 默认 btree 与 hash 运算符类支持排序、相等比较、连接、分组和键；`iban_hash(iban)` 与 `iban_hash_extended(iban, bigint)` 提供哈希支持。

### 升级与校验边界

安装匹配文件，替换仍加载旧库的会话，再升级 SQL，并规范化旧版本写入的行：

```sql
ALTER EXTENSION iban UPDATE TO '1.2';
UPDATE beneficiaries SET account_iban = account_iban::text::iban;
```

在重写生产数据或创建唯一索引前，应检查已有值及规范化后的唯一性冲突：旧行可能仍保存小写或非规范表示。国家规则编译在扩展中，可能落后于注册表变化，应按本次确切版本检查应用需要的国家覆盖范围。
