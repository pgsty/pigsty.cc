---
title: "aiven_extras"
linkTitle: "aiven_extras"
description: "Aiven 的 PostgreSQL 附加扩展，让非超级用户使用部分受限的数据库功能。"
weight: 7015
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/aiven/aiven-extras">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">aiven/aiven-extras</div>
    <div class="ext-card__desc">https://github.com/aiven/aiven-extras</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/aiven-extras-1.1.22.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">aiven-extras-1.1.22.tar.gz</div>
    <div class="ext-card__desc">aiven-extras-1.1.22.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`aiven_extras`**](/ext/e/aiven_extras) | `1.1.22` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7015  | [**`aiven_extras`**](/ext/e/aiven_extras) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `aiven_extras` |
{.ext-table .wide .expand}

| **相关扩展** | [`supautils`](/ext/e/supautils) [`set_user`](/ext/e/set_user) [`pg_permissions`](/ext/e/pg_permissions) [`auto_explain`](/ext/e/auto_explain) [`pglogical`](/ext/e/pglogical) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires dblink library.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.22` | {{< pgvers "18,17,16,15" >}} | `aiven_extras` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.22` | {{< pgvers "18,17,16,15" >}} | `aiven_extras_$v` | `postgresql$v-contrib` |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.22` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-aiven-extras` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| el9.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| el10.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| el10.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d12.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d12.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d13.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d13.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u22.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u22.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u24.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u24.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u26.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u26.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
@ el9.x86_64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/aiven_extras_18-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/aiven_extras_18-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/aiven_extras_18-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/aiven_extras_18-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/aiven_extras_17-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/aiven_extras_17-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/aiven_extras_17-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/aiven_extras_17-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 20.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 20.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/aiven_extras_16-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/aiven_extras_16-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/aiven_extras_16-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/aiven_extras_16-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
@ el9.x86_64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/aiven_extras_15-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/aiven_extras_15-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/aiven_extras_15-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/aiven_extras_15-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `aiven_extras` 扩展的 RPM / DEB 包：

```bash
pig build pkg aiven_extras         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `aiven_extras` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install aiven_extras
```

```bash {tab="pig" value="pig"}
pig ext install -y aiven_extras -v 18  # PG 18
pig ext install -y aiven_extras -v 17  # PG 17
pig ext install -y aiven_extras -v 16  # PG 16
pig ext install -y aiven_extras -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y aiven_extras_18       # PG 18
dnf install -y aiven_extras_17       # PG 17
dnf install -y aiven_extras_16       # PG 16
dnf install -y aiven_extras_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-aiven-extras   # PG 18
apt install -y postgresql-17-aiven-extras   # PG 17
apt install -y postgresql-16-aiven-extras   # PG 16
apt install -y postgresql-15-aiven-extras   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "aiven_extras";
```

## 用法

来源：

- [1.1.22 的 Aiven Extras README](https://github.com/aiven/aiven-extras/blob/1.1.22/README.md)
- [1.1.22 的 control 模板](https://github.com/aiven/aiven-extras/blob/1.1.22/aiven_extras.control.in)
- [1.1.22 的构建版本](https://github.com/aiven/aiven-extras/blob/1.1.22/Makefile)
- [安装脚本与默认授权](https://github.com/aiven/aiven-extras/blob/1.1.22/sql/aiven_extras.sql)

`aiven_extras` 是由 Aiven 维护的一组窄权限包装接口，用于执行通常需要 PostgreSQL 高权限的操作。特权操作员安装后，符合条件的非超级用户可以管理部分逻辑复制对象、配置会话级 `auto_explain`、调整部分 pgaudit 设置，以及执行受控的 dblink 操作。它安装在固定的 `aiven_extras` schema 中，不会授予通用超级用户权限。

### 逻辑复制工作流

安装时需要服务器端的 `dblink` 动态库。发布端的复制连接需要具备 `REPLICATION` 权限的角色。表名应带模式名，包装函数只授权给需要它们的角色。

```sql
CREATE EXTENSION aiven_extras;

SELECT aiven_extras.pg_create_publication(
  'pub1', 'INSERT,UPDATE', 'public.foo', 'public.bar'
);

SELECT * FROM aiven_extras.pg_list_all_subscriptions();
```

逻辑复制接口包括 `pg_create_publication`、`pg_create_publication_for_all_tables`、`pg_create_subscription`、`pg_drop_subscription`、`pg_alter_subscription_enable`、`pg_alter_subscription_disable`、`pg_alter_subscription_refresh_publication`、`pg_list_all_subscriptions` 和 `pg_stat_replication_list`。创建订阅仍会执行网络访问与复制槽操作；包装函数不会让这些操作变成事务性的。

### 会话诊断

`auto_explain_load` 为当前会话加载 `auto_explain`，随后可用 `set_auto_explain_*` 系列函数只修改该会话的设置。

```sql
SELECT aiven_extras.auto_explain_load();
SELECT aiven_extras.set_auto_explain_log_min_duration('2000');
SELECT aiven_extras.set_auto_explain_log_analyze('on');
```

其他公开辅助函数包括 `claim_public_schema_ownership`、`dblink_record_execute`、`dblink_slot_create_or_drop`、`explain_statement`、`session_replication_role`、`set_pgaudit_parameter` 和 `set_pgaudit_role_parameter`。

### 运维注意事项

- 在 PostgreSQL 15–18 上全新安装 `1.1.22` 后，`PUBLIC` 对该模式有 `USAGE` 权限，但不能执行任何 `SECURITY DEFINER` 函数，包括 `auto_explain_load` 和 `pg_list_all_subscriptions`。按需逐个授予执行权限。
- 在 PostgreSQL 15 上，创建、启用和停用订阅的三个包装函数也受此限制。PostgreSQL 16–18 默认允许调用这三个函数，但它们以 `SECURITY INVOKER` 运行，调用者仍需具备底层操作权限。优先使用原生 `CREATE SUBSCRIPTION`。
- 订阅连接字符串可能包含凭据。不要让它们进入日志、查询历史或错误报告管道，并优先采用服务商支持的密钥处理方式。
- 启用计划分析可能增加执行开销，并在日志中暴露查询文本或值。应选择性使用 `auto_explain`，尤其是在启用分析时。
