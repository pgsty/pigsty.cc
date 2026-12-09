---
title: "pg_statkit"
linkTitle: "pg_statkit"
description: "针对数组的描述统计与临床效应量计算函数"
weight: 4690
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/kirdmi/pg_statkit">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">kirdmi/pg_statkit</div>
    <div class="ext-card__desc">https://github.com/kirdmi/pg_statkit</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_statkit-1.1.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_statkit-1.1.0.tar.gz</div>
    <div class="ext-card__desc">pg_statkit-1.1.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_statkit`**](/ext/e/pg_statkit) | `1.1.0` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4690  | [**`pg_statkit`**](/ext/e/pg_statkit) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`weighted_statistics`](/ext/e/weighted_statistics) [`quantile`](/ext/e/quantile) [`pg_math`](/ext/e/pg_math) [`xicor`](/ext/e/xicor) [`plr`](/ext/e/plr) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PG18 and PG19 use the Pigsty compatibility patch.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_statkit` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_statkit_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-statkit` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el9.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el9.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el10.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el10.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d12.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d12.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d13.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d13.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u22.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u22.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u24.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u24.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u26.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u26.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
@ el9.x86_64 19 pg_statkit_19 pg_statkit_19-1.1.0-2PGSTY.el9.x86_64.rpm pigsty 1.1.0 263.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statkit_19-1.1.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_statkit_19 pg_statkit_19-1.1.0-2PGSTY.el9.aarch64.rpm pigsty 1.1.0 255.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statkit_19-1.1.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_statkit_19 pg_statkit_19-1.1.0-2PGSTY.el10.x86_64.rpm pigsty 1.1.0 263.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statkit_19-1.1.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_statkit_19 pg_statkit_19-1.1.0-2PGSTY.el10.aarch64.rpm pigsty 1.1.0 256.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statkit_19-1.1.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb pigsty 1.1.0 182.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb pigsty 1.1.0 161.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb pigsty 1.1.0 182.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb pigsty 1.1.0 161.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb pigsty 1.1.0 200.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb pigsty 1.1.0 187.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb pigsty 1.1.0 198.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb pigsty 1.1.0 187.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb pigsty 1.1.0 198.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-statkit postgresql-19-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb pigsty 1.1.0 187.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-19-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_statkit_18 pg_statkit_18-1.1.0-2PGSTY.el8.x86_64.rpm pigsty 1.1.0 218.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statkit_18-1.1.0-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_statkit_18 pg_statkit_18-1.1.0-2PGSTY.el8.aarch64.rpm pigsty 1.1.0 200.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statkit_18-1.1.0-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_statkit_18 pg_statkit_18-1.1.0-2PGSTY.el9.x86_64.rpm pigsty 1.1.0 258.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statkit_18-1.1.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_statkit_18 pg_statkit_18-1.1.0-2PGSTY.el9.aarch64.rpm pigsty 1.1.0 251.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statkit_18-1.1.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_statkit_18 pg_statkit_18-1.1.0-2PGSTY.el10.x86_64.rpm pigsty 1.1.0 258.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statkit_18-1.1.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_statkit_18 pg_statkit_18-1.1.0-2PGSTY.el10.aarch64.rpm pigsty 1.1.0 251.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statkit_18-1.1.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb pigsty 1.1.0 180.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb pigsty 1.1.0 159.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb pigsty 1.1.0 180.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb pigsty 1.1.0 160.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb pigsty 1.1.0 197.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb pigsty 1.1.0 185.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb pigsty 1.1.0 195.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb pigsty 1.1.0 185.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb pigsty 1.1.0 195.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-statkit postgresql-18-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb pigsty 1.1.0 184.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-18-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_statkit_17 pg_statkit_17-1.1.0-1PGSTY.el8.x86_64.rpm pigsty 1.1.0 196.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statkit_17-1.1.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_statkit_17 pg_statkit_17-1.1.0-1PGSTY.el8.aarch64.rpm pigsty 1.1.0 175.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statkit_17-1.1.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_statkit_17 pg_statkit_17-1.1.0-2PGSTY.el9.x86_64.rpm pigsty 1.1.0 254.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statkit_17-1.1.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_statkit_17 pg_statkit_17-1.1.0-2PGSTY.el9.aarch64.rpm pigsty 1.1.0 247.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statkit_17-1.1.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_statkit_17 pg_statkit_17-1.1.0-2PGSTY.el10.x86_64.rpm pigsty 1.1.0 254.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statkit_17-1.1.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_statkit_17 pg_statkit_17-1.1.0-2PGSTY.el10.aarch64.rpm pigsty 1.1.0 247.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statkit_17-1.1.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb pigsty 1.1.0 178.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb pigsty 1.1.0 157.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb pigsty 1.1.0 178.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb pigsty 1.1.0 157.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb pigsty 1.1.0 195.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb pigsty 1.1.0 183.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb pigsty 1.1.0 193.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb pigsty 1.1.0 182.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb pigsty 1.1.0 192.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-statkit postgresql-17-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb pigsty 1.1.0 182.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-17-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_statkit_16 pg_statkit_16-1.1.0-1PGSTY.el8.x86_64.rpm pigsty 1.1.0 196.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statkit_16-1.1.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_statkit_16 pg_statkit_16-1.1.0-1PGSTY.el8.aarch64.rpm pigsty 1.1.0 175.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statkit_16-1.1.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_statkit_16 pg_statkit_16-1.1.0-2PGSTY.el9.x86_64.rpm pigsty 1.1.0 252.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statkit_16-1.1.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_statkit_16 pg_statkit_16-1.1.0-2PGSTY.el9.aarch64.rpm pigsty 1.1.0 245.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statkit_16-1.1.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_statkit_16 pg_statkit_16-1.1.0-2PGSTY.el10.x86_64.rpm pigsty 1.1.0 251.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statkit_16-1.1.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_statkit_16 pg_statkit_16-1.1.0-2PGSTY.el10.aarch64.rpm pigsty 1.1.0 245.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statkit_16-1.1.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb pigsty 1.1.0 177.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb pigsty 1.1.0 157.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb pigsty 1.1.0 177.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb pigsty 1.1.0 156.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb pigsty 1.1.0 193.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb pigsty 1.1.0 182.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb pigsty 1.1.0 191.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb pigsty 1.1.0 181.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb pigsty 1.1.0 191.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-statkit postgresql-16-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb pigsty 1.1.0 180.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-16-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_statkit_15 pg_statkit_15-1.1.0-1PGSTY.el8.x86_64.rpm pigsty 1.1.0 196.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_statkit_15-1.1.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_statkit_15 pg_statkit_15-1.1.0-1PGSTY.el8.aarch64.rpm pigsty 1.1.0 175.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_statkit_15-1.1.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_statkit_15 pg_statkit_15-1.1.0-2PGSTY.el9.x86_64.rpm pigsty 1.1.0 246.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_statkit_15-1.1.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_statkit_15 pg_statkit_15-1.1.0-2PGSTY.el9.aarch64.rpm pigsty 1.1.0 239.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_statkit_15-1.1.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_statkit_15 pg_statkit_15-1.1.0-2PGSTY.el10.x86_64.rpm pigsty 1.1.0 246.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_statkit_15-1.1.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_statkit_15 pg_statkit_15-1.1.0-2PGSTY.el10.aarch64.rpm pigsty 1.1.0 240.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_statkit_15-1.1.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb pigsty 1.1.0 174.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb pigsty 1.1.0 154.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb pigsty 1.1.0 174.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb pigsty 1.1.0 153.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb pigsty 1.1.0 190.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb pigsty 1.1.0 179.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb pigsty 1.1.0 188.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb pigsty 1.1.0 178.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb pigsty 1.1.0 187.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-statkit postgresql-15-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb pigsty 1.1.0 177.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-statkit/postgresql-15-pg-statkit_1.1.0-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_statkit` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_statkit         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_statkit` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_statkit
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_statkit -v 19  # PG 19
pig ext install -y pg_statkit -v 18  # PG 18
pig ext install -y pg_statkit -v 17  # PG 17
pig ext install -y pg_statkit -v 16  # PG 16
pig ext install -y pg_statkit -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_statkit_19       # PG 19
dnf install -y pg_statkit_18       # PG 18
dnf install -y pg_statkit_17       # PG 17
dnf install -y pg_statkit_16       # PG 16
dnf install -y pg_statkit_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-statkit   # PG 19
apt install -y postgresql-18-pg-statkit   # PG 18
apt install -y postgresql-17-pg-statkit   # PG 17
apt install -y postgresql-16-pg-statkit   # PG 16
apt install -y postgresql-15-pg-statkit   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_statkit";
```

## 用法

来源：

- [官方 README](https://github.com/kirdmi/pg_statkit/blob/v1.1.0/README.md)
- [扩展控制文件](https://github.com/kirdmi/pg_statkit/blob/v1.1.0/pg_statkit.control)
- [pgrx 清单](https://github.com/kirdmi/pg_statkit/blob/v1.1.0/Cargo.toml)

`pg_statkit` 在 PostgreSQL 数组上提供描述统计与临床效应量函数，无需把源数据导出到独立分析进程。

### 启用

1.1.0 版本通过 pgrx 0.18.1 构建并测试 PostgreSQL 13–17。安装匹配的原生构件后，以超级用户创建不可迁移、非 trusted 的扩展：

```sql
CREATE EXTENSION pg_statkit;
```

它不要求预加载或重启。

### 描述统计

函数接收 `double precision[]`；应显式转换数组字面量，因为小数字面量默认会形成 `numeric[]`。

```sql
SELECT statkit_mean('{1,2,3,4,5}'::float8[]);
SELECT statkit_median('{1,2,3,4,5}'::float8[]);
SELECT statkit_iqr('{1,2,3,4,5}'::float8[]);
SELECT statkit_percentile('{1,2,3,4,5}'::float8[], 40);

SELECT patient_id,
       statkit_median(array_agg(value::float8)) AS median_value
FROM measurements
GROUP BY patient_id;
```

函数面还包括 variance、population/sample standard deviation、MAD、coefficient of variation 与 standard error。

### 效应量与解释

`statkit_risk_difference`、`statkit_risk_ratio` 与 `statkit_odds_ratio` 用四个 `bigint` count 表示 2×2 表。`statkit_cohens_d`、`statkit_hedges_g` 与 `statkit_glass_delta` 接收两组 sample。

```sql
SELECT statkit_odds_ratio(a => 8, b => 2, c => 2, d => 8);

SELECT statkit_cohens_d(
  array_agg(value::float8) FILTER (WHERE arm = 'treatment'),
  array_agg(value::float8) FILTER (WHERE arm = 'control')
)
FROM trial;
```

若任一单元格为零，odds-ratio function 会应用 0.5 修正。未定义输入返回 `NULL`。1.1.0 不提供 confidence interval、hypothesis test 或 assumption check；研究结论需要这些能力时，应使用完整统计软件包。
