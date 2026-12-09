---
title: "anon"
linkTitle: "anon"
description: "数据匿名化处理工具"
weight: 7070
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://gitlab.com/dalibo/postgresql_anonymizer/">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">https://gitlab.com/dalibo/postgresql_anonymizer/</div>
    <div class="ext-card__desc">https://gitlab.com/dalibo/postgresql_anonymizer/</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/postgresql_anonymizer-3.4.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">postgresql_anonymizer-3.4.0.tar.gz</div>
    <div class="ext-card__desc">postgresql_anonymizer-3.4.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_anon`**](/ext/e/anon) | `3.4.0` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7070  | [**`anon`**](/ext/e/anon) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `anon` |
{.ext-table .wide .expand}

| **相关扩展** | [`column_encrypt`](/ext/e/column_encrypt) [`pg_tde`](/ext/e/pg_tde) [`supabase_vault`](/ext/e/supabase_vault) [`pg_enigma`](/ext/e/pg_enigma) [`pgsodium`](/ext/e/pgsodium) [`pgcryptokey`](/ext/e/pgcryptokey) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Save masking rules before dropping and recreating the extension.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.4.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_anon` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.4.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_anon_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.4.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-anon` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| el9.x86_64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| el9.aarch64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| el10.x86_64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| el10.aarch64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| d12.x86_64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| d12.aarch64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| d13.x86_64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| d13.aarch64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| u22.x86_64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| u22.aarch64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| u24.x86_64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| u24.aarch64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| u26.x86_64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
| u26.aarch64 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 | AVAIL PIGSTY 3.4.0 1 |
@ el9.x86_64 19 pg_anon_19 pg_anon_19-3.4.0-1PGSTY.el9.x86_64.rpm pigsty 3.4.0 3.2MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_anon_19-3.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_anon_19 pg_anon_19-3.4.0-1PGSTY.el9.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_anon_19-3.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_anon_19 pg_anon_19-3.4.0-1PGSTY.el10.x86_64.rpm pigsty 3.4.0 3.2MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_anon_19-3.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_anon_19 pg_anon_19-3.4.0-1PGSTY.el10.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_anon_19-3.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~noble_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~noble_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-anon postgresql-19-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-19-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_anon_18 pg_anon_18-3.4.0-1PGSTY.el8.x86_64.rpm pigsty 3.4.0 3.4MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_anon_18-3.4.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_anon_18 pg_anon_18-3.4.0-1PGSTY.el8.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_anon_18-3.4.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_anon_18 pg_anon_18-3.4.0-1PGSTY.el9.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_anon_18-3.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_anon_18 pg_anon_18-3.4.0-1PGSTY.el9.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_anon_18-3.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_anon_18 pg_anon_18-3.4.0-1PGSTY.el10.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_anon_18-3.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_anon_18 pg_anon_18-3.4.0-1PGSTY.el10.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_anon_18-3.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~noble_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~noble_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-anon postgresql-18-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-18-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_anon_17 pg_anon_17-3.4.0-1PGSTY.el8.x86_64.rpm pigsty 3.4.0 3.4MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_anon_17-3.4.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_anon_17 pg_anon_17-3.4.0-1PGSTY.el8.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_anon_17-3.4.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_anon_17 pg_anon_17-3.4.0-1PGSTY.el9.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_anon_17-3.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_anon_17 pg_anon_17-3.4.0-1PGSTY.el9.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_anon_17-3.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_anon_17 pg_anon_17-3.4.0-1PGSTY.el10.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_anon_17-3.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_anon_17 pg_anon_17-3.4.0-1PGSTY.el10.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_anon_17-3.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~noble_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~noble_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-anon postgresql-17-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-17-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_anon_16 pg_anon_16-3.4.0-1PGSTY.el8.x86_64.rpm pigsty 3.4.0 3.4MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_anon_16-3.4.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_anon_16 pg_anon_16-3.4.0-1PGSTY.el8.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_anon_16-3.4.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_anon_16 pg_anon_16-3.4.0-1PGSTY.el9.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_anon_16-3.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_anon_16 pg_anon_16-3.4.0-1PGSTY.el9.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_anon_16-3.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_anon_16 pg_anon_16-3.4.0-1PGSTY.el10.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_anon_16-3.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_anon_16 pg_anon_16-3.4.0-1PGSTY.el10.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_anon_16-3.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~noble_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~noble_arm64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-anon postgresql-16-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-16-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_anon_15 pg_anon_15-3.4.0-1PGSTY.el8.x86_64.rpm pigsty 3.4.0 3.4MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_anon_15-3.4.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_anon_15 pg_anon_15-3.4.0-1PGSTY.el8.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_anon_15-3.4.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_anon_15 pg_anon_15-3.4.0-1PGSTY.el9.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_anon_15-3.4.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_anon_15 pg_anon_15-3.4.0-1PGSTY.el9.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_anon_15-3.4.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_anon_15 pg_anon_15-3.4.0-1PGSTY.el10.x86_64.rpm pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_anon_15-3.4.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_anon_15 pg_anon_15-3.4.0-1PGSTY.el10.aarch64.rpm pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_anon_15-3.4.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb pigsty 3.4.0 2.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb pigsty 3.4.0 3.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~noble_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~noble_arm64.deb pigsty 3.4.0 2.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb pigsty 3.4.0 3.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-anon postgresql-15-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb pigsty 3.4.0 2.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-anon/postgresql-15-pg-anon_3.4.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_anon` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_anon         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_anon` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_anon
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_anon -v 19  # PG 19
pig ext install -y pg_anon -v 18  # PG 18
pig ext install -y pg_anon -v 17  # PG 17
pig ext install -y pg_anon -v 16  # PG 16
pig ext install -y pg_anon -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_anon_19       # PG 19
dnf install -y pg_anon_18       # PG 18
dnf install -y pg_anon_17       # PG 17
dnf install -y pg_anon_16       # PG 16
dnf install -y pg_anon_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-anon   # PG 19
apt install -y postgresql-18-pg-anon   # PG 18
apt install -y postgresql-17-pg-anon   # PG 17
apt install -y postgresql-16-pg-anon   # PG 16
apt install -y postgresql-15-pg-anon   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'anon'
```


**创建扩展**：

```sql
CREATE EXTENSION "anon";
```

## 用法

来源：

- [动态脱敏与权限](https://gitlab.com/dalibo/postgresql_anonymizer/-/blob/3.4.0/docs/dynamic_masking.md)
- [PostgreSQL Anonymizer 3.4.0 README](https://gitlab.com/dalibo/postgresql_anonymizer/-/blob/3.4.0/README.md)
- [Masking functions](https://gitlab.com/dalibo/postgresql_anonymizer/-/blob/3.4.0/docs/masking_functions.md)
- [3.4.0 changelog](https://gitlab.com/dalibo/postgresql_anonymizer/-/blob/3.4.0/CHANGELOG.md)
- [Official documentation](https://postgresql-anonymizer.readthedocs.io/en/stable/)
- [3.4.0 upgrade guide](https://gitlab.com/dalibo/postgresql_anonymizer/-/blob/3.4.0/docs/UPGRADE.md)
- [3.4 series release announcement](https://gitlab.com/dalibo/postgresql_anonymizer/-/blob/3.4.0/NEWS.md)

`anon` 是 PostgreSQL Anonymizer，它应用声明式的遮掩规则以实现受保护查询的访问，并生成匿名化数据集。同时提供伪名化和随机响应辅助功能。在必须保持现实数据有用性而不暴露原始敏感值时使用它；将遮掩策略、角色授权以及未遮掩数据库的访问视为安全边界的一部分。

### 核心工作流程

在目标数据库会话中加载 `anon`，安装扩展并启用透明动态遮掩。新连接会自动获取数据库级别的设置。

```sql
ALTER DATABASE app SET session_preload_libraries = 'anon';

\connect app
CREATE EXTENSION anon;
ALTER DATABASE app SET anon.transparent_dynamic_masking = true;
```

将登录标记为被遮掩，并将遮掩规则附加到敏感列上：

```sql
CREATE ROLE reporting LOGIN;
SECURITY LABEL FOR anon ON ROLE reporting IS 'MASKED';
GRANT USAGE ON SCHEMA public TO reporting;
GRANT SELECT ON TABLE public.customer TO reporting;

SECURITY LABEL FOR anon ON COLUMN customer.last_name
  IS 'MASKED WITH FUNCTION anon.dummy_last_name()';
SECURITY LABEL FOR anon ON COLUMN customer.phone
  IS 'MASKED WITH FUNCTION anon.partial(phone, 2, $$******$$, 2)';
```

以 `reporting` 身份执行的查询会看到变换后的值。特权用户仍然可以看到原始值，因此不要授予被遮掩的角色绕过策略的路径。

### 遮掩策略

- **动态遮掩** 对标记为 `MASKED` 的角色转换结果而无需重写表。
- **静态遮掩** 永久性地重写选定的数据，并适用于一次性开发或测试副本。
- **匿名导出和复制体** 生成经过净化的导出或下游副本。
- **遮掩视图和数据包装器** 展示一个故意减少或转换后的投影。
- **伪名化** 在必须保持一致性的连接或重复值时使用确定性变换。

### 关键对象

- `anon.dummy_*`、`anon.random_*` 和 `anon.partial(...)` 生成或部分遮掩值。
- `anon.hash(text)` 和 `anon.digest(text, text, text)` 提供确定性转换。在 3.1.2 版本中，它们被标记为 `RESTRICTED` 以限制暴力破解暴露。
- `anon.ldp_grrm(value, epsilon, max_v)` 和 `anon.ldp_grrm_pttt(value, truth_probability, max_v)` 实现了局部差分隐私的通用随机响应。
- `anon.ldp_truth_probability(...)` 和 `anon.ldp_lie_probability(...)` 用于检查随机响应概率。
- 角色和列上的安全标签定义谁被遮掩以及每个值如何转换。

### 运营注意事项

`anon` 是超级用户安装且不可重定位的。使用与预期消费者相同的授权和连接路径测试每项策略。随机化不是自动确定性的；当需要稳定相等时，请使用确认的伪名化函数。静态匿名化是破坏性的，因此在副本上运行它并在之后验证约束条件和应用程序行为。

### 从旧版本升级到 3.4.0

先保存角色、列、表上的脱敏规则和授权。安装 3.4.0 的库以后，在每个使用扩展的数据库按上游指南删除并重建 `anon`，重新应用规则和授权，再以实际脱敏角色核对结果。上游不提供 `ALTER EXTENSION ... UPDATE` 路径。

透明动态脱敏对 `CREATE TABLE AS` 和 `SELECT INTO` 的结果同样生效。脱敏角色无法创建或刷新物化视图。只为角色授予所需表的整表读取权限，并限制模式上的 `CREATE` 权限。

`anon.seeded_*` 和 `anon.pseudo_*` 的种子参数只接受 `TEXT` 或 `BIGINT`。例如，用 UUID 作为种子的规则可显式转换其类型。

```sql
SECURITY LABEL FOR anon ON COLUMN customer.email
  IS 'MASKED WITH FUNCTION anon.seeded_email(user_uuid::TEXT)';
```

对日期和时间先选定与会话设置无关的表示。例如日期可用 `to_char(birth_date, 'YYYY-MM-DD')`，时间点可用 `extract(epoch FROM created_at)::BIGINT`。上游计划于 4.0 移除旧的伪名化函数。

### 3.3.2 版本

3.3.2 是 3.3 安全系列的后续发布，补回了缺失的 ARM 构建。3.3 系列禁止遮掩规则中的子查询，关闭透明动态遮掩的内联，并拒绝让被遮掩角色执行 SQL 标准函数体函数，同时修改 `anon.salt`。该系列没有就地升级路径：应按上游说明保存并迁移遮掩规则，然后在各数据库删除并重新创建扩展。

3.2.0 引入可本地化的确定性 `anon.seeded_*` 函数，旧的 `anon.pseudo_*` 系列已弃用。该版修复了上游报告的三项安全漏洞，并默认拒绝由超级用户执行脱敏操作；应改用专用的非超级用户脱敏角色。将 `anon.nosuperuser` 设为 false 会撤销这一屏障，不是推荐的升级路径。脱敏规则 JSON 格式已改变，升级后应重新导出规则。

3.2.3 是针对 CVE-2026-97469 的安全更新：动态脱敏现在会检查子查询中的 `RESTRICTED` 函数。升级已安装的库，然后在各数据库按上游流程删除并重新创建扩展；不支持 `ALTER EXTENSION ... UPDATE`。重新创建前应保存并迁移脱敏规则；应检查此前通过子查询访问受限函数的脱敏角色查询。
