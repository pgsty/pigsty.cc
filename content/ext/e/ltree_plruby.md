---
title: "ltree_plruby"
linkTitle: "ltree_plruby"
description: "在 ltree 与 PL/Ruby 的 Ruby Array 之间转换"
weight: 3163
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/commandprompt/plruby">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">commandprompt/plruby</div>
    <div class="ext-card__desc">https://github.com/commandprompt/plruby</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/plruby-2.5.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">plruby-2.5.0.tar.gz</div>
    <div class="ext-card__desc">plruby-2.5.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`plruby`**](/ext/e/plruby) | `1.0` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3160  | [**`plruby`**](/ext/e/plruby) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
| 3161  | [**`jsonb_plruby`**](/ext/e/jsonb_plruby) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 3162  | [**`hstore_plruby`**](/ext/e/hstore_plruby) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 3163  | [**`ltree_plruby`**](/ext/e/ltree_plruby) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`ltree`](/ext/e/ltree) [`plruby`](/ext/e/plruby) [`ltree`](/ext/e/ltree) [`plruby`](/ext/e/plruby) [`hstore_plruby`](/ext/e/hstore_plruby) [`jsonb_plruby`](/ext/e/jsonb_plruby) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Extension control default_version is 1.0; shipped in the PL/Ruby 2.5.0 package.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0` | {{< pgvers "18,17,16,15" >}} | `plruby` | `ltree`, `plruby` |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.5.0` | {{< pgvers "18,17,16,15" >}} | `plruby_$v` | `ruby-libs` |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.5.0` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-plruby` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el9.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el9.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el10.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el10.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d12.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d12.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d13.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d13.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u22.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u22.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u24.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u24.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u26.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u26.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
@ el8.x86_64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/plruby_18-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 136.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/plruby_18-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/plruby_18-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 143.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/plruby_18-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/plruby_18-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 139.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/plruby_18-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 122.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 119.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 136.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 134.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 128.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 126.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 124.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/plruby_17-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 136.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/plruby_17-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/plruby_17-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 143.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/plruby_17-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/plruby_17-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 138.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/plruby_17-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 121.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 119.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 154.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 151.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 127.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 125.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 124.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/plruby_16-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 136.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/plruby_16-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/plruby_16-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 143.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/plruby_16-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/plruby_16-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 139.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/plruby_16-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 122.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 119.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 153.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 150.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 127.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 125.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 124.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/plruby_15-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 135.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/plruby_15-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/plruby_15-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 144.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/plruby_15-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/plruby_15-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 139.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/plruby_15-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 122.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 118.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 153.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 151.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 128.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 126.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 125.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `plruby` 扩展的 RPM / DEB 包：

```bash
pig build pkg plruby         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `plruby` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install plruby
```

```bash {tab="pig" value="pig"}
pig ext install -y plruby -v 18  # PG 18
pig ext install -y plruby -v 17  # PG 17
pig ext install -y plruby -v 16  # PG 16
pig ext install -y plruby -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y plruby_18       # PG 18
dnf install -y plruby_17       # PG 17
dnf install -y plruby_16       # PG 16
dnf install -y plruby_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-plruby   # PG 18
apt install -y postgresql-17-plruby   # PG 17
apt install -y postgresql-16-plruby   # PG 16
apt install -y postgresql-15-plruby   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "ltree_plruby" CASCADE;  -- 依赖: ltree, plruby
```

## 用法

来源：

- [PL/Ruby v2.5.0 README](https://github.com/commandprompt/plruby/blob/v2.5.0/README.md)
- [ltree_plruby v1.0 控制文件](https://github.com/commandprompt/plruby/blob/v2.5.0/ltree_plruby/ltree_plruby.control)
- [ltree_plruby v1.0 扩展 SQL](https://github.com/commandprompt/plruby/blob/v2.5.0/ltree_plruby/ltree_plruby--1.0.sql)

`ltree_plruby` 为 `plruby` 语言安装 PostgreSQL `ltree` 路径与 Ruby 数组之间的转换。`ltree` 参数会成为由标签字符串组成的数组；由有效标签组成的数组也可以直接作为 `ltree` 值返回。

### 安装并使用转换

```sql
CREATE EXTENSION ltree;
CREATE EXTENSION plruby;
CREATE EXTENSION ltree_plruby;

CREATE FUNCTION ruby_append_label(ltree, text)
RETURNS ltree
LANGUAGE plruby
TRANSFORM FOR TYPE ltree
AS $$
  path = args[0]
  path << args[1]
  path
$$;

SELECT ruby_append_label('Top.Science'::ltree, 'Astronomy');
```

只有声明了 `TRANSFORM FOR TYPE ltree` 的函数才会使用该转换。

### 对象与注意事项

- `ltree_to_plruby(internal)` 实现从 SQL 到 Ruby 的转换。
- `plruby_to_ltree(internal)` 实现从 Ruby 到 SQL 的转换。
- 扩展版本为 `1.0`，同时依赖 `ltree` 和 `plruby`，并且可重定位。
- 返回数组中的每个元素都必须是有效的 `ltree` 标签。PostgreSQL 会拒绝无效字符、空标签或超过 `ltree` 限制的路径。
- PL/Ruby 仍是不受信任的语言。安装此转换不会为 Ruby 代码提供沙箱，也不会降低创建 PL/Ruby 函数所需的权限。
