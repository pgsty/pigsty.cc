---
title: "xxhash"
linkTitle: "xxhash"
description: "xxhash哈希函数包"
weight: 4430
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/hatarist/pg_xxhash">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">hatarist/pg_xxhash</div>
    <div class="ext-card__desc">https://github.com/hatarist/pg_xxhash</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_xxhash-0.0.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_xxhash-0.0.1.tar.gz</div>
    <div class="ext-card__desc">pg_xxhash-0.0.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_xxhash`**](/ext/e/xxhash) | `0.0.1` | <a class="ext-badge ext-badge--cate util" href="/ext/cate/util">UTIL</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4430  | [**`xxhash`**](/ext/e/xxhash) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgcrypto`](/ext/e/pgcrypto) [`hashlib`](/ext/e/hashlib) [`md5hash`](/ext/e/md5hash) [`hashtypes`](/ext/e/hashtypes) [`pgsodium`](/ext/e/pgsodium) [`shacrypt`](/ext/e/shacrypt) [`cryptint`](/ext/e/cryptint) [`pguecc`](/ext/e/pguecc) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_xxhash` | - |
| [**RPM**](/ext/rpm#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_xxhash_$v` | - |
| [**DEB**](/ext/deb#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-xxhash` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el9.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el10.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el10.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d12.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
@ el9.x86_64 19 pg_xxhash_19 pg_xxhash_19-0.0.1-1PGSTY.el9.x86_64.rpm pigsty 0.0.1 72.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_xxhash_19-0.0.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_xxhash_19 pg_xxhash_19-0.0.1-1PGSTY.el9.aarch64.rpm pigsty 0.0.1 77.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_xxhash_19-0.0.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_xxhash_19 pg_xxhash_19-0.0.1-1PGSTY.el10.x86_64.rpm pigsty 0.0.1 72.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_xxhash_19-0.0.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_xxhash_19 pg_xxhash_19-0.0.1-1PGSTY.el10.aarch64.rpm pigsty 0.0.1 78.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_xxhash_19-0.0.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb pigsty 0.0.1 69.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb pigsty 0.0.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb pigsty 0.0.1 69.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb pigsty 0.0.1 73.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb pigsty 0.0.1 75.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb pigsty 0.0.1 76.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb pigsty 0.0.1 62.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb pigsty 0.0.1 67.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb pigsty 0.0.1 63.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-xxhash postgresql-19-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb pigsty 0.0.1 68.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-19-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_xxhash_18 pg_xxhash_18-0.0.1-1PGSTY.el8.x86_64.rpm pigsty 0.0.1 82.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_xxhash_18-0.0.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_xxhash_18 pg_xxhash_18-0.0.1-1PGSTY.el8.aarch64.rpm pigsty 0.0.1 87.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_xxhash_18-0.0.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_xxhash_18 pg_xxhash_18-0.0.1-1PGSTY.el9.x86_64.rpm pigsty 0.0.1 72.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_xxhash_18-0.0.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_xxhash_18 pg_xxhash_18-0.0.1-1PGSTY.el9.aarch64.rpm pigsty 0.0.1 77.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_xxhash_18-0.0.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_xxhash_18 pg_xxhash_18-0.0.1-1PGSTY.el10.x86_64.rpm pigsty 0.0.1 72.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_xxhash_18-0.0.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_xxhash_18 pg_xxhash_18-0.0.1-1PGSTY.el10.aarch64.rpm pigsty 0.0.1 77.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_xxhash_18-0.0.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb pigsty 0.0.1 69.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb pigsty 0.0.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb pigsty 0.0.1 69.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb pigsty 0.0.1 73.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb pigsty 0.0.1 75.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb pigsty 0.0.1 76.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb pigsty 0.0.1 62.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb pigsty 0.0.1 67.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb pigsty 0.0.1 63.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-xxhash postgresql-18-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb pigsty 0.0.1 68.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-18-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_xxhash_17 pg_xxhash_17-0.0.1-1PGSTY.el8.x86_64.rpm pigsty 0.0.1 82.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_xxhash_17-0.0.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_xxhash_17 pg_xxhash_17-0.0.1-1PGSTY.el8.aarch64.rpm pigsty 0.0.1 86.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_xxhash_17-0.0.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_xxhash_17 pg_xxhash_17-0.0.1-1PGSTY.el9.x86_64.rpm pigsty 0.0.1 72.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_xxhash_17-0.0.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_xxhash_17 pg_xxhash_17-0.0.1-1PGSTY.el9.aarch64.rpm pigsty 0.0.1 77.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_xxhash_17-0.0.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_xxhash_17 pg_xxhash_17-0.0.1-1PGSTY.el10.x86_64.rpm pigsty 0.0.1 72.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_xxhash_17-0.0.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_xxhash_17 pg_xxhash_17-0.0.1-1PGSTY.el10.aarch64.rpm pigsty 0.0.1 77.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_xxhash_17-0.0.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb pigsty 0.0.1 69.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb pigsty 0.0.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb pigsty 0.0.1 69.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb pigsty 0.0.1 73.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb pigsty 0.0.1 77.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb pigsty 0.0.1 78.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb pigsty 0.0.1 62.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb pigsty 0.0.1 67.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb pigsty 0.0.1 63.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-xxhash postgresql-17-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb pigsty 0.0.1 68.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-17-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_xxhash_16 pg_xxhash_16-0.0.1-1PGSTY.el8.x86_64.rpm pigsty 0.0.1 82.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_xxhash_16-0.0.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_xxhash_16 pg_xxhash_16-0.0.1-1PGSTY.el8.aarch64.rpm pigsty 0.0.1 86.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_xxhash_16-0.0.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_xxhash_16 pg_xxhash_16-0.0.1-1PGSTY.el9.x86_64.rpm pigsty 0.0.1 72.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_xxhash_16-0.0.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_xxhash_16 pg_xxhash_16-0.0.1-1PGSTY.el9.aarch64.rpm pigsty 0.0.1 77.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_xxhash_16-0.0.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_xxhash_16 pg_xxhash_16-0.0.1-1PGSTY.el10.x86_64.rpm pigsty 0.0.1 72.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_xxhash_16-0.0.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_xxhash_16 pg_xxhash_16-0.0.1-1PGSTY.el10.aarch64.rpm pigsty 0.0.1 77.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_xxhash_16-0.0.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb pigsty 0.0.1 69.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb pigsty 0.0.1 73.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb pigsty 0.0.1 69.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb pigsty 0.0.1 73.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb pigsty 0.0.1 77.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb pigsty 0.0.1 78.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb pigsty 0.0.1 62.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb pigsty 0.0.1 67.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb pigsty 0.0.1 63.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-xxhash postgresql-16-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb pigsty 0.0.1 68.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-16-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_xxhash_15 pg_xxhash_15-0.0.1-1PGSTY.el8.x86_64.rpm pigsty 0.0.1 83.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_xxhash_15-0.0.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_xxhash_15 pg_xxhash_15-0.0.1-1PGSTY.el8.aarch64.rpm pigsty 0.0.1 87.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_xxhash_15-0.0.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_xxhash_15 pg_xxhash_15-0.0.1-1PGSTY.el9.x86_64.rpm pigsty 0.0.1 82.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_xxhash_15-0.0.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_xxhash_15 pg_xxhash_15-0.0.1-1PGSTY.el9.aarch64.rpm pigsty 0.0.1 89.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_xxhash_15-0.0.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_xxhash_15 pg_xxhash_15-0.0.1-1PGSTY.el10.x86_64.rpm pigsty 0.0.1 84.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_xxhash_15-0.0.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_xxhash_15 pg_xxhash_15-0.0.1-1PGSTY.el10.aarch64.rpm pigsty 0.0.1 89.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_xxhash_15-0.0.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb pigsty 0.0.1 70.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb pigsty 0.0.1 73.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb pigsty 0.0.1 70.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb pigsty 0.0.1 74.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb pigsty 0.0.1 87.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb pigsty 0.0.1 89.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb pigsty 0.0.1 73.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb pigsty 0.0.1 78.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb pigsty 0.0.1 74.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-xxhash postgresql-15-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb pigsty 0.0.1 79.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-xxhash/postgresql-15-pg-xxhash_0.0.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_xxhash` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_xxhash         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_xxhash` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_xxhash
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_xxhash -v 19  # PG 19
pig ext install -y pg_xxhash -v 18  # PG 18
pig ext install -y pg_xxhash -v 17  # PG 17
pig ext install -y pg_xxhash -v 16  # PG 16
pig ext install -y pg_xxhash -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_xxhash_19       # PG 19
dnf install -y pg_xxhash_18       # PG 18
dnf install -y pg_xxhash_17       # PG 17
dnf install -y pg_xxhash_16       # PG 16
dnf install -y pg_xxhash_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-xxhash   # PG 19
apt install -y postgresql-18-pg-xxhash   # PG 18
apt install -y postgresql-17-pg-xxhash   # PG 17
apt install -y postgresql-16-pg-xxhash   # PG 16
apt install -y postgresql-15-pg-xxhash   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "xxhash";
```

## 用法

来源：


- [README.md](https://github.com/hatarist/pg_xxhash/blob/9bd7b1fb095c5af7f9748e49a937de4deb3763e4/README.md)
- [xxhash.control](https://github.com/hatarist/pg_xxhash/blob/9bd7b1fb095c5af7f9748e49a937de4deb3763e4/xxhash.control)
- [xxhash--0.1.0.sql](https://github.com/hatarist/pg_xxhash/blob/9bd7b1fb095c5af7f9748e49a937de4deb3763e4/xxhash--0.1.0.sql)
- [xxhash--0.0.1--0.0.2.sql](https://github.com/hatarist/pg_xxhash/blob/9bd7b1fb095c5af7f9748e49a937de4deb3763e4/xxhash--0.0.1--0.0.2.sql)
- [xxhash--0.0.2--0.1.0.sql](https://github.com/hatarist/pg_xxhash/blob/9bd7b1fb095c5af7f9748e49a937de4deb3763e4/xxhash--0.0.2--0.1.0.sql)
- [CHANGELOG.md](https://github.com/hatarist/pg_xxhash/blob/9bd7b1fb095c5af7f9748e49a937de4deb3763e4/CHANGELOG.md)
- [LICENSE](https://github.com/hatarist/pg_xxhash/blob/9bd7b1fb095c5af7f9748e49a937de4deb3763e4/LICENSE)

本文对应上游源码版本 0.1.0；本次复核未找到已发布的 0.1.0 发行版，目录中的现有包仍为 0.0.1。扩展支持 PostgreSQL 14–19，可重定位，需要超级用户启用，无需预加载或重启。

```sql
CREATE EXTENSION xxhash;
SELECT xxh32('https://example.com'::text);
SELECT xxh3_64('foo'::text, 42);
SELECT encode(xxh3_64b(decode('00ff10', 'hex')), 'hex');
SELECT xxh3_128_secret('foo'::text, repeat('s', 136)::bytea);
```

### 函数与表示

四种变体为 `xxh32`、`xxh64`、`xxh3_64` 和 `xxh3_128`，`xxh128` 是最后一种的别名。每种函数均接受文本或 `bytea`，并可附带 bigint 种子。文本按服务器编码的字节进行哈希；`bytea` 保留任意二进制输入，包括 NUL 字节。不传种子时使用 0。

不带 `b` 后缀的名称分别返回 8、16、16 或 32 个字符的小写十六进制文本。`xxh32b`、`xxh64b`、`xxh3_64b`、`xxh3_128b` 及别名 `xxh128b` 返回规范大端表示的 `bytea`。所有函数均具有不可变、严格和并行安全属性。

XXH32 种子范围为 0–4294967295。其他变体接受任意 bigint，负值按 64 位补码种子解释。`xxh3_64_secret`、`xxh3_64b_secret`、`xxh3_128_secret` 和 `xxh3_128b_secret` 接受调用者提供的至少 136 字节的秘密数据，与基于种子的哈希方式独立。过短的秘密数据或越界的 XXH32 种子会报错。

### 升级与限制

安装 0.1.0 共享库与 SQL 文件后，附带的升级链可从 0.0.1 经 0.0.2 升至 0.1.0。本源码版本修复了每次调用产生的内存泄漏，以及大端系统上非规范的 128 位二进制输出。从受影响版本升级时，应检查已存储的哈希值及依赖索引。它还移除了捆绑的 GPL 辅助头文件；扩展代码仍为 MIT，捆绑的 xxHash 库为 BSD-2-Clause。

```sql
ALTER EXTENSION xxhash UPDATE TO '0.1.0';
```

xxHash 是非加密哈希。种子和秘密数据并不能使其适用于密码存储、签名或需要抵抗攻击的完整性校验。
