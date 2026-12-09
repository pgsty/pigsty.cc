---
title: "pg_cardano"
linkTitle: "pg_cardano"
description: "Cardano相关工具包：加密函数，地址编解码，区块链处理"
weight: 2920
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/cardano-community/pg_cardano">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">cardano-community/pg_cardano</div>
    <div class="ext-card__desc">https://github.com/cardano-community/pg_cardano</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_cardano-1.2.3.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_cardano-1.2.3.tar.gz</div>
    <div class="ext-card__desc">pg_cardano-1.2.3.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_cardano`**](/ext/e/pg_cardano) | `1.2.3` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2920  | [**`pg_cardano`**](/ext/e/pg_cardano) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgsodium`](/ext/e/pgsodium) [`pgcrypto`](/ext/e/pgcrypto) [`shacrypt`](/ext/e/shacrypt) [`cryptint`](/ext/e/cryptint) [`pguecc`](/ext/e/pguecc) [`pgcryptokey`](/ext/e/pgcryptokey) [`hashlib`](/ext/e/hashlib) [`md5hash`](/ext/e/md5hash) [`hashtypes`](/ext/e/hashtypes) [`xxhash`](/ext/e/xxhash) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_cardano` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_cardano_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-cardano` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el9.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el9.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el10.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el10.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d12.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d12.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d13.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d13.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u22.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u22.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u24.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u24.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u26.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u26.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
@ el9.x86_64 19 pg_cardano_19 pg_cardano_19-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_cardano_19-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_cardano_19 pg_cardano_19-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 1014.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_cardano_19-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_cardano_19 pg_cardano_19-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_cardano_19-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_cardano_19 pg_cardano_19-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 1016.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_cardano_19-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 891.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 756.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 892.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 759.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 989.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 894.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 982.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 885.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 973.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 882.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_cardano_18 pg_cardano_18-1.2.3-1PGSTY.el8.x86_64.rpm pigsty 1.2.3 1.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_cardano_18-1.2.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_cardano_18 pg_cardano_18-1.2.3-1PGSTY.el8.aarch64.rpm pigsty 1.2.3 944.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_cardano_18-1.2.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_cardano_18 pg_cardano_18-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_cardano_18-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_cardano_18 pg_cardano_18-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 1010.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_cardano_18-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_cardano_18 pg_cardano_18-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_cardano_18-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_cardano_18 pg_cardano_18-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 1013.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_cardano_18-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 889.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 754.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 889.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 756.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 987.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 891.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 974.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 882.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 969.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 879.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_cardano_17 pg_cardano_17-1.2.3-1PGSTY.el8.x86_64.rpm pigsty 1.2.3 1.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_cardano_17-1.2.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_cardano_17 pg_cardano_17-1.2.3-1PGSTY.el8.aarch64.rpm pigsty 1.2.3 941.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_cardano_17-1.2.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_cardano_17 pg_cardano_17-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_cardano_17-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_cardano_17 pg_cardano_17-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 1007.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_cardano_17-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_cardano_17 pg_cardano_17-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_cardano_17-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_cardano_17 pg_cardano_17-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 1008.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_cardano_17-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 886.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 752.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 887.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 754.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 982.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 888.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 972.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 879.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 967.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 876.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_cardano_16 pg_cardano_16-1.2.3-1PGSTY.el8.x86_64.rpm pigsty 1.2.3 1.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_cardano_16-1.2.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_cardano_16 pg_cardano_16-1.2.3-1PGSTY.el8.aarch64.rpm pigsty 1.2.3 941.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_cardano_16-1.2.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_cardano_16 pg_cardano_16-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_cardano_16-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_cardano_16 pg_cardano_16-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 1005.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_cardano_16-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_cardano_16 pg_cardano_16-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_cardano_16-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_cardano_16 pg_cardano_16-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 1007.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_cardano_16-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 884.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 752.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 885.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 754.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 981.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 888.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 971.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 878.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 966.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 874.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_cardano_15 pg_cardano_15-1.2.3-1PGSTY.el8.x86_64.rpm pigsty 1.2.3 1.0MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_cardano_15-1.2.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_cardano_15 pg_cardano_15-1.2.3-1PGSTY.el8.aarch64.rpm pigsty 1.2.3 934.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_cardano_15-1.2.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_cardano_15 pg_cardano_15-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_cardano_15-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_cardano_15 pg_cardano_15-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 999.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_cardano_15-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_cardano_15 pg_cardano_15-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_cardano_15-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_cardano_15 pg_cardano_15-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 1001.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_cardano_15-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 883.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 749.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 883.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 751.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 978.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 884.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 972.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 875.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 962.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 872.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.2.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_cardano` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_cardano         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_cardano` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_cardano
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_cardano -v 19  # PG 19
pig ext install -y pg_cardano -v 18  # PG 18
pig ext install -y pg_cardano -v 17  # PG 17
pig ext install -y pg_cardano -v 16  # PG 16
pig ext install -y pg_cardano -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_cardano_19       # PG 19
dnf install -y pg_cardano_18       # PG 18
dnf install -y pg_cardano_17       # PG 17
dnf install -y pg_cardano_16       # PG 16
dnf install -y pg_cardano_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-cardano   # PG 19
apt install -y postgresql-18-pg-cardano   # PG 18
apt install -y postgresql-17-pg-cardano   # PG 17
apt install -y postgresql-16-pg-cardano   # PG 16
apt install -y postgresql-15-pg-cardano   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_cardano";
```

## 用法

来源：

- [1.2.3 Release](https://github.com/cardano-community/pg_cardano/releases/tag/v1.2.3)
- [Control](https://github.com/cardano-community/pg_cardano/blob/v1.2.3/pg_cardano.control)
- [Upgrade SQL](https://github.com/cardano-community/pg_cardano/blob/v1.2.3/sql/pg_cardano--1.2.2--1.2.3.sql)
- [1.2.2 release](https://github.com/cardano-community/pg_cardano/releases/tag/V1.2.2)
- [README.md](https://github.com/cardano-community/pg_cardano/blob/8cec35778d439baaf6cc285d782db9b70dbf030d/README.md)
- [Cargo.toml](https://github.com/cardano-community/pg_cardano/blob/8cec35778d439baaf6cc285d782db9b70dbf030d/Cargo.toml)
- [pg_cardano.control](https://github.com/cardano-community/pg_cardano/blob/8cec35778d439baaf6cc285d782db9b70dbf030d/pg_cardano.control)
- [LICENSE](https://github.com/cardano-community/pg_cardano/blob/8cec35778d439baaf6cc285d782db9b70dbf030d/LICENSE)
- [pg_cardano--1.2.1--1.2.2.sql](https://github.com/cardano-community/pg_cardano/blob/8cec35778d439baaf6cc285d782db9b70dbf030d/sql/pg_cardano--1.2.1--1.2.2.sql)

`pg_cardano` 1.2.3 来自 cardano-community 仓库，提供面向 Cardano 的二进制与密码学函数。本次发布记录了 PostgreSQL 15–19 与 pgrx 0.20.1 支持。

### 核心用法

安装需要超级用户，扩展不可迁移，无需预加载。函数位于 `cardano` 模式。

```sql
CREATE EXTENSION pg_cardano;
SELECT cardano.base58_encode('Cardano'::bytea);
SELECT cardano.base58_decode('3Z6ioYHE3x');
SELECT cardano.bech32_encode('ada', 'is amazing'::bytea);
SELECT cardano.blake2b_hash('Cardano is amazing!'::bytea, 32);
SELECT cardano.cbor_decode_jsonb('\xa1616101'::bytea);
SELECT cardano.cbor_encode_jsonb('{"a": 1}'::jsonb);
```

### 函数与边界

API 涵盖 Base58 与 Bech32 编解码、CBOR 与 JSONB 转换、Blake2b 哈希、Ed25519 签名与验证、CIP-105/CIP-129 dRep 辅助函数、Shelley 地址构建与解析、资产名转换及 CIP-88 验证。

简单 CBOR 转换对部分结构有意采用有损表示。需要保留结构时，应按文档的带类型 JSON 表示使用 `cardano.cbor_decode_jsonb_ext` 和 `cardano.cbor_encode_jsonb_ext`。密码学函数不提供密钥存储或访问控制，应另行限制敏感输入与应用权限。

二进制必须匹配 PostgreSQL 主版本与 CPU 架构。更新已有数据库前须检查实际安装的 SQL 升级路径，两个分支的源码版本相同，并不证明其安装文件可以互换。


### 1.2.2 验证修复

本版收紧 CIP-88 池密钥授权、池标识符、nonce、COSE 见证及签名载荷检查，并在此路径直接处理 CBOR。对过去可能被接受的畸形注册，应重新核对应用预期。安装匹配的二进制；提供的 1.2.1 到 1.2.2 SQL 迁移不改变对象定义。

```sql
ALTER EXTENSION pg_cardano UPDATE TO '1.2.2';
```

### 1.2.3 注册验证

CIP-88 池注册和签名载荷的映射现在要求整数键，仍接受未知的整数键。安装匹配的文件后，从 1.2.2 执行 `ALTER EXTENSION pg_cardano UPDATE TO '1.2.3'`。
