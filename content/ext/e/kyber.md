---
title: "kyber"
linkTitle: "kyber"
description: "实时订阅 SELECT 查询结果的变化"
weight: 2845
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/reylosql/kyber">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">reylosql/kyber</div>
    <div class="ext-card__desc">https://github.com/reylosql/kyber</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/kyber-0.3.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">kyber-0.3.0.tar.gz</div>
    <div class="ext-card__desc">kyber-0.3.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`kyber`**](/ext/e/kyber) | `0.3.0` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2845  | [**`kyber`**](/ext/e/kyber) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_ivm`](/ext/e/pg_ivm) [`pg_trickle`](/ext/e/pg_trickle) [`pg_incremental`](/ext/e/pg_incremental) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PG14–18 require wal_level=logical.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.0` | {{< pgvers "19,18,17,16,15" >}} | `kyber` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.0` | {{< pgvers "19,18,17,16,15" >}} | `kyber_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-kyber` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el9.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el10.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el10.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d12.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
@ el9.x86_64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/kyber_19-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/kyber_19-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/kyber_19-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/kyber_19-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/kyber_18-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/kyber_18-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/kyber_18-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/kyber_18-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/kyber_17-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/kyber_17-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/kyber_17-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/kyber_17-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/kyber_16-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/kyber_16-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/kyber_16-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/kyber_16-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/kyber_15-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/kyber_15-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/kyber_15-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/kyber_15-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `kyber` 扩展的 RPM / DEB 包：

```bash
pig build pkg kyber         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `kyber` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install kyber
```

```bash {tab="pig" value="pig"}
pig ext install -y kyber -v 19  # PG 19
pig ext install -y kyber -v 18  # PG 18
pig ext install -y kyber -v 17  # PG 17
pig ext install -y kyber -v 16  # PG 16
pig ext install -y kyber -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y kyber_19       # PG 19
dnf install -y kyber_18       # PG 18
dnf install -y kyber_17       # PG 17
dnf install -y kyber_16       # PG 16
dnf install -y kyber_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-kyber   # PG 19
apt install -y postgresql-18-kyber   # PG 18
apt install -y postgresql-17-kyber   # PG 17
apt install -y postgresql-16-kyber   # PG 16
apt install -y postgresql-15-kyber   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "kyber";
```

## 用法

来源：

- [README.md](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/README.md)
- [kyber.control](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/kyber.control)
- [kyber--0.2.0--0.3.0.sql](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/sql/kyber--0.2.0--0.3.0.sql)
- [kyber--0.3.0.sql](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/sql/kyber--0.3.0.sql)

`kyber` 可以订阅 `SELECT` 查询结果。后台进程解码已提交的 WAL 变更，以订阅者的角色重新执行受影响的查询，再将结果变化发送给客户端。客户端据此更新本地数据，无需反复拉取完整的结果集。

### 配置服务器

在每个目标数据库中以超级用户身份安装扩展。安装脚本会创建 `kyber` 模式，如果同名模式已存在，安装就会失败。PostgreSQL 14–18 需要 `wal_level = logical`，修改后须重启。PostgreSQL 19 在默认的 `wal_level = replica` 下会在首次订阅时自动启用逻辑解码。实时查询无需预加载。如需预加载，将 `kyber` 加入 `shared_preload_libraries` 并重启。

每个有活跃订阅的数据库需要一个后台进程和一个临时逻辑复制槽。请在 `max_worker_processes` 和 `max_replication_slots` 中留出相应余量，并设置 `max_slot_wal_keep_size`，限制后台进程落后时保留的 WAL 量。

### 订阅一行数据

在新数据库中用 `psql` 的自动提交模式执行以下示例，单独使用通道 `821`。后台进程要等更新提交后才能报告变化。

```sql
CREATE EXTENSION kyber;
CREATE TABLE public.todos (id int PRIMARY KEY, title text);
INSERT INTO public.todos VALUES (1, 'before');

SELECT id, epoch
FROM kyber.subscribe(821, 'SELECT id, title FROM public.todos ORDER BY id')
\gset watch_

SELECT seq, body FROM kyber.next(821, 0, 10000, :watch_epoch)
WHERE sub = :watch_id
\gset first_
\echo :first_body

UPDATE public.todos SET title = 'after' WHERE id = 1;
SELECT seq, body FROM kyber.next(821, :first_seq, 10000, :watch_epoch)
WHERE sub = :watch_id;

SELECT kyber.unsubscribe(:watch_id);
```

首条消息的 `rows` 中包含标题 `before`，第二条消息的 `edits` 将标题改为 `after`。把已处理的最后一个 `seq` 传给 `kyber.next` 确认收取，并沿用 `kyber.subscribe` 返回的 `epoch`。示例中每次读取最多等待 10 秒。若客户端积压的消息已丢失，重新订阅即可获取新快照。

### 订阅期限与升级

使用 `kyber.server()` 查看工作进程。订阅前设置 `kyber.expires_at`，由服务器时钟控制订阅期限。可传带时区的时间戳或 Unix 秒数，毫秒值会被拒绝。留空则不设期限。

从 0.2.0 升级前，检查引用 `kyber.connections` 或 `kyber.proxies` 的外键。引用列必须是 `uuid` 或其上的域类型。确认表所有者具有新建外键所需的 `REFERENCES (id)` 权限。安装新文件并重启 PostgreSQL，然后在每个数据库中执行 `ALTER EXTENSION kyber UPDATE TO '0.3.0'`。
