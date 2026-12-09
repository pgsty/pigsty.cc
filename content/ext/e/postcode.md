---
title: "postcode"
linkTitle: "postcode"
description: "英国及国际邮编类型，支持格式校验和前缀索引查询"
weight: 3815
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/John-Cameron-Burns/pg-postcode">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">John-Cameron-Burns/pg-postcode</div>
    <div class="ext-card__desc">https://github.com/John-Cameron-Burns/pg-postcode</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/postcode-2.1.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">postcode-2.1.1.tar.gz</div>
    <div class="ext-card__desc">postcode-2.1.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`postcode`**](/ext/e/postcode) | `2.1.1` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license bsd2clause" href="/ext/license#bsd2clause">BSD-2-Clause</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3815  | [**`postcode`**](/ext/e/postcode) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`country`](/ext/e/country) [`address_standardizer`](/ext/e/address_standardizer) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL version 2.1.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postcode` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postcode_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-postcode` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el9.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el9.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el10.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el10.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d12.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d12.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d13.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d13.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u22.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u22.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u24.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u24.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u26.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u26.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
@ el9.x86_64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 225.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postcode_19-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 223.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postcode_19-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 227.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postcode_19-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 224.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postcode_19-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 216.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 213.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 217.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 215.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 227.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 225.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 221.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 220.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 219.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 218.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 222.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postcode_18-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 218.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postcode_18-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 224.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postcode_18-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 222.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postcode_18-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 225.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postcode_18-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 223.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postcode_18-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 215.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 211.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 216.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 225.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 224.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 219.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 219.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 218.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 217.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 222.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postcode_17-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 218.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postcode_17-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 224.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postcode_17-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 221.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postcode_17-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 225.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postcode_17-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 222.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postcode_17-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 214.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 211.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 215.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 236.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 235.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 219.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 218.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 218.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 216.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 222.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postcode_16-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 218.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postcode_16-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 224.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postcode_16-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 221.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postcode_16-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 225.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postcode_16-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 222.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postcode_16-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 214.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 211.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 215.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 236.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 234.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 219.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 218.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 218.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 216.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 223.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postcode_15-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 219.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postcode_15-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 226.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postcode_15-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 224.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postcode_15-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 227.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postcode_15-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 225.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postcode_15-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 215.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 212.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 216.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 238.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 236.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 221.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 220.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 220.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 219.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `postcode` 扩展的 RPM / DEB 包：

```bash
pig build pkg postcode         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `postcode` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install postcode
```

```bash {tab="pig" value="pig"}
pig ext install -y postcode -v 19  # PG 19
pig ext install -y postcode -v 18  # PG 18
pig ext install -y postcode -v 17  # PG 17
pig ext install -y postcode -v 16  # PG 16
pig ext install -y postcode -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postcode_19       # PG 19
dnf install -y postcode_18       # PG 18
dnf install -y postcode_17       # PG 17
dnf install -y postcode_16       # PG 16
dnf install -y postcode_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-postcode   # PG 19
apt install -y postgresql-18-postcode   # PG 18
apt install -y postgresql-17-postcode   # PG 17
apt install -y postgresql-16-postcode   # PG 16
apt install -y postgresql-15-postcode   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "postcode";
```

## 用法

来源：

- [README.md](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/README.md)
- [postcode.control](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/postcode.control)
- [postcode--2.1.0.sql](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/postcode--2.1.0.sql)
- [META.json](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/META.json)
- [.github/workflows/test.yml](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/.github/workflows/test.yml)
- [CHANGELOG.md](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/CHANGELOG.md)

`postcode` 发行版本为 2.1.1，SQL 扩展版本为 2.1.0。它是原 patchsoft 项目在 PGXN 上由维护分叉延续的版本。它保留紧凑的英国 `postcode` 及投递点后缀 `dps` 类型，并新增 64 位国际 `postal_code` 类型。带国家代码的文本形式可以区分含义不同的各国邮编。

### 核心用法

```sql
CREATE EXTENSION postcode;
SELECT 'SW1A 1AA'::postcode;
SELECT 'US-90210-1234'::postal_code, 'CA-K1A 0B1'::postal_code;
CREATE TABLE addresses (code postcode);
INSERT INTO addresses VALUES ('SW1A 1AA'), ('LS2 4AA');
SELECT * FROM addresses
WHERE code >= range_lower('SW1A') AND code < range_upper('SW1A');
```

### 运行边界

`postcode` 支持格式化、校验及 B-tree 索引。`%` 前缀过滤在常量片段上可使用规划器支持；`range_lower` 与 `range_upper` 可明确表达索引范围。早期 1.3.0 错误地将前缀匹配注册为 B-tree 相等关系，维护版本修复了这个问题及一个堆溢出缺陷。替换库后应执行 `ALTER EXTENSION postcode UPDATE`；仅替换二进制不会修复 SQL 运算符元数据。

国际 `postal_code` 值必须包含国家代码，形式见上方示例。`country` 提取国家代码，`postal_prefix`、`lower_bound` 与 `upper_bound` 支持前缀操作。`is_valid_postal_code` 和 `to_postal_code` 用于导入不洁净输入，也可用国家类型修饰符约束列。格式合法不代表该邮编实际分配或地址真实存在。

上游 CI 测试 PostgreSQL 14–18。Pigsty 软件包应用构建兼容补丁后，也在 PostgreSQL 19 上通过了上游回归。安装需要超级用户，扩展可迁移模式，不要求预加载。2.0 以追加方式升级，保留原有英国类型与已存储值。

2.1.0 为两种邮编类型增加 `part`、`parts` 和 `prefix_of`。字符串字面量须显式转换类型，避免重载歧义；`postal_code_parts` 列出可用名称。`to_char(postcode, text)` 已弃用，但会保留到 2.x 系列结束。该版本还修复了编译大型自定义模式时的释放后使用缺陷，内置模式不受影响。安装新版库后执行 `ALTER EXTENSION postcode UPDATE`；2.1 升级保留既有存储值。
