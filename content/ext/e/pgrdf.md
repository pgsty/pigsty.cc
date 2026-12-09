---
title: "pgrdf"
linkTitle: "pgrdf"
description: "PostgreSQL 内 RDF、SPARQL、SHACL 与 OWL 推理扩展"
weight: 2640
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/styk-tv/pgRDF">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">styk-tv/pgRDF</div>
    <div class="ext-card__desc">https://github.com/styk-tv/pgRDF</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgrdf-0.6.41.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgrdf-0.6.41.tar.gz</div>
    <div class="ext-card__desc">pgrdf-0.6.41.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgrdf`**](/ext/e/pgrdf) | `0.6.41` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2640  | [**`pgrdf`**](/ext/e/pgrdf) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pgrdf` |
{.ext-table .wide .expand}

| **相关扩展** | [`sparql`](/ext/e/sparql) [`rdf_fdw`](/ext/e/rdf_fdw) [`age`](/ext/e/age) [`pg_liquid`](/ext/e/pg_liquid) [`onesparse`](/ext/e/onesparse) [`graph`](/ext/e/graph) [`ltree`](/ext/e/ltree) [`xml2`](/ext/e/xml2) [`plxslt`](/ext/e/plxslt) [`omni_xml`](/ext/e/omni_xml) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload for hooks/cache.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.6.41` | {{< pgvers "19,18,17,16,15" >}} | `pgrdf` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.6.41` | {{< pgvers "19,18,17,16,15" >}} | `pgrdf_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.6.41` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgrdf` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.6.40 1 | AVAIL PIGSTY 0.6.40 1 | AVAIL PIGSTY 0.6.40 1 | AVAIL PIGSTY 0.6.40 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.6.40 1 | AVAIL PIGSTY 0.6.40 1 | AVAIL PIGSTY 0.6.40 1 | AVAIL PIGSTY 0.6.40 1 |
| el9.x86_64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| el9.aarch64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| el10.x86_64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| el10.aarch64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| d12.x86_64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| d12.aarch64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| d13.x86_64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| d13.aarch64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| u22.x86_64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| u22.aarch64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| u24.x86_64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| u24.aarch64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| u26.x86_64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
| u26.aarch64 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 | AVAIL PIGSTY 0.6.41 1 |
@ el9.x86_64 19 pgrdf_19 pgrdf_19-0.6.41-1PGSTY.el9.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgrdf_19-0.6.41-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgrdf_19 pgrdf_19-0.6.41-1PGSTY.el9.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgrdf_19-0.6.41-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgrdf_19 pgrdf_19-0.6.41-1PGSTY.el10.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgrdf_19-0.6.41-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgrdf_19 pgrdf_19-0.6.41-1PGSTY.el10.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgrdf_19-0.6.41-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~noble_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~noble_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgrdf postgresql-19-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-19-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgrdf_18 pgrdf_18-0.6.40-1PGSTY.el8.x86_64.rpm pigsty 0.6.40 7.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgrdf_18-0.6.40-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgrdf_18 pgrdf_18-0.6.40-1PGSTY.el8.aarch64.rpm pigsty 0.6.40 6.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgrdf_18-0.6.40-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgrdf_18 pgrdf_18-0.6.41-1PGSTY.el9.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgrdf_18-0.6.41-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgrdf_18 pgrdf_18-0.6.41-1PGSTY.el9.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgrdf_18-0.6.41-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgrdf_18 pgrdf_18-0.6.41-1PGSTY.el10.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgrdf_18-0.6.41-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgrdf_18 pgrdf_18-0.6.41-1PGSTY.el10.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgrdf_18-0.6.41-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~noble_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~noble_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgrdf postgresql-18-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-18-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgrdf_17 pgrdf_17-0.6.40-1PGSTY.el8.x86_64.rpm pigsty 0.6.40 7.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgrdf_17-0.6.40-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgrdf_17 pgrdf_17-0.6.40-1PGSTY.el8.aarch64.rpm pigsty 0.6.40 6.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgrdf_17-0.6.40-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgrdf_17 pgrdf_17-0.6.41-1PGSTY.el9.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgrdf_17-0.6.41-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgrdf_17 pgrdf_17-0.6.41-1PGSTY.el9.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgrdf_17-0.6.41-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgrdf_17 pgrdf_17-0.6.41-1PGSTY.el10.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgrdf_17-0.6.41-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgrdf_17 pgrdf_17-0.6.41-1PGSTY.el10.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgrdf_17-0.6.41-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~noble_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~noble_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgrdf postgresql-17-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-17-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgrdf_16 pgrdf_16-0.6.40-1PGSTY.el8.x86_64.rpm pigsty 0.6.40 7.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgrdf_16-0.6.40-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgrdf_16 pgrdf_16-0.6.40-1PGSTY.el8.aarch64.rpm pigsty 0.6.40 6.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgrdf_16-0.6.40-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgrdf_16 pgrdf_16-0.6.41-1PGSTY.el9.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgrdf_16-0.6.41-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgrdf_16 pgrdf_16-0.6.41-1PGSTY.el9.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgrdf_16-0.6.41-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgrdf_16 pgrdf_16-0.6.41-1PGSTY.el10.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgrdf_16-0.6.41-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgrdf_16 pgrdf_16-0.6.41-1PGSTY.el10.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgrdf_16-0.6.41-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~noble_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~noble_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgrdf postgresql-16-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-16-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgrdf_15 pgrdf_15-0.6.40-1PGSTY.el8.x86_64.rpm pigsty 0.6.40 7.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgrdf_15-0.6.40-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgrdf_15 pgrdf_15-0.6.40-1PGSTY.el8.aarch64.rpm pigsty 0.6.40 6.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgrdf_15-0.6.40-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgrdf_15 pgrdf_15-0.6.41-1PGSTY.el9.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgrdf_15-0.6.41-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgrdf_15 pgrdf_15-0.6.41-1PGSTY.el9.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgrdf_15-0.6.41-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgrdf_15 pgrdf_15-0.6.41-1PGSTY.el10.x86_64.rpm pigsty 0.6.41 7.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgrdf_15-0.6.41-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgrdf_15 pgrdf_15-0.6.41-1PGSTY.el10.aarch64.rpm pigsty 0.6.41 6.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgrdf_15-0.6.41-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb pigsty 0.6.41 5.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~noble_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~noble_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb pigsty 0.6.41 6.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgrdf postgresql-15-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb pigsty 0.6.41 6.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgrdf/postgresql-15-pgrdf_0.6.41-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgrdf` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgrdf         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgrdf` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgrdf
```

```bash {tab="pig" value="pig"}
pig ext install -y pgrdf -v 19  # PG 19
pig ext install -y pgrdf -v 18  # PG 18
pig ext install -y pgrdf -v 17  # PG 17
pig ext install -y pgrdf -v 16  # PG 16
pig ext install -y pgrdf -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgrdf_19       # PG 19
dnf install -y pgrdf_18       # PG 18
dnf install -y pgrdf_17       # PG 17
dnf install -y pgrdf_16       # PG 16
dnf install -y pgrdf_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgrdf   # PG 19
apt install -y postgresql-18-pgrdf   # PG 18
apt install -y postgresql-17-pgrdf   # PG 17
apt install -y postgresql-16-pgrdf   # PG 16
apt install -y postgresql-15-pgrdf   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pgrdf'
```


**创建扩展**：

```sql
CREATE EXTENSION "pgrdf";
```

## 用法

来源：

- [CHANGELOG.md](https://github.com/styk-tv/pgRDF/blob/v0.6.44/CHANGELOG.md)
- [Cargo.toml](https://github.com/styk-tv/pgRDF/blob/v0.6.44/Cargo.toml)
- [pgrdf.control](https://github.com/styk-tv/pgRDF/blob/v0.6.44/pgrdf.control)
- [README.md](https://github.com/styk-tv/pgRDF/blob/v0.6.44/README.md)
- [guide/01-install.md](https://github.com/styk-tv/pgRDF/blob/v0.6.44/guide/01-install.md)
- [guide/05-graphs.md](https://github.com/styk-tv/pgRDF/blob/v0.6.44/guide/05-graphs.md)
- [sql/pgrdf--0.6.41--0.6.42.sql](https://github.com/styk-tv/pgRDF/blob/v0.6.44/sql/pgrdf--0.6.41--0.6.42.sql)
- [Official source](https://github.com/styk-tv/pgRDF/releases/tag/v0.6.41)
- [Official source](https://github.com/styk-tv/pgRDF/blob/v0.6.41/pgrdf.control)

- [0.6.40 release](https://github.com/styk-tv/pgRDF/releases/tag/v0.6.40)
- [pgrdf.control](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/pgrdf.control)
- [README.md](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/README.md)
- [Cargo.toml](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/Cargo.toml)
- [guide/01-install.md](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/guide/01-install.md)
- [guide/tour.md](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/guide/tour.md)
- [guide/05-graphs.md](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/guide/05-graphs.md)
- [guide/06-validation-recipes.md](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/guide/06-validation-recipes.md)
- [0.6.39 to 0.6.40 upgrade](https://github.com/styk-tv/pgRDF/blob/eefe44a459407c0d391b44baebe8905baaf7f9de/sql/pgrdf--0.6.39--0.6.40.sql)
- [pgrdf--0.6.42--0.6.43.sql](https://github.com/styk-tv/pgRDF/blob/v0.6.44/sql/pgrdf--0.6.42--0.6.43.sql)
- [pgrdf--0.6.43--0.6.44.sql](https://github.com/styk-tv/pgRDF/blob/v0.6.44/sql/pgrdf--0.6.43--0.6.44.sql)

`pgrdf` 0.6.44 在 PostgreSQL 内保存 RDF 图，支持 Turtle/TriG/N-Quads 导入、SPARQL 查询与更新、SHACL 校验和 RDFS/OWL 推理。由超级用户创建扩展。预加载 `pgrdf` 并重启可启用分阶段加载、活动跟踪与共享词项缓存；普通加载、查询、推理和校验在不预加载时也能使用。

### 核心用法

```ini
shared_preload_libraries = 'pgrdf'
```

```sql
CREATE EXTENSION pgrdf;
SELECT pgrdf.add_graph('http://example.org/people');
SELECT pgrdf.parse_turtle(
  '@prefix ex: <http://example.org/> . ex:alice ex:name "Alice" .',
  pgrdf.graph_id('http://example.org/people'));
SELECT * FROM pgrdf.sparql('SELECT ?s ?p ?o WHERE { ?s ?p ?o } LIMIT 10');
SELECT * FROM pgrdf.surface();
```

### 运行边界

固定的 `pgrdf` 模式提供 `add_graph`、`graph_id`、`parse_turtle`、`load_turtle`、`sparql`、`materialize`、`validate`、`stats` 和 `surface`。文件加载器读取服务端路径，应谨慎授权。不要向存储表授予 TRIGGER 或笼统的 ALL 权限：用户安装的触发器可能以存储所有者权限运行。`can_clear_graphs()` 报告清空图所需权限；非所有者写图仍需文档规定的底层表权限，并遵循图锁。`shacl_capability()` 显示支持的校验范围，路径深度／截断设置限制遍历。当前构建支持 PostgreSQL 15–19，PG14 用户应保留 0.6.42；各二进制仍须匹配目标大版本。0.6.39 使用不复用的序列分配图 ID，图身份由 IRI 确定，编号间隙属于正常情况。安装匹配的库后，在各数据库执行 `ALTER EXTENSION pgrdf UPDATE`；新库遇到旧 SQL 会以 SQLSTATE 55000 拒绝操作。不要使用无法正常构建的 0.6.35–0.6.38 PGXN 源码归档。备份须共同保留并验证图与字典数据。

### 0.6.40 的所有者修复

如果存储表曾转交给其他角色，0.6.39 的升级可能让 `_pgrdf_graph_id_seq` 仍归升级执行者所有，从而无法创建新图。0.6.40 将该序列所有者对齐到 `_pgrdf_quads` 的所有者；只授予序列使用权限并不足够。`pgrdf.ownership_drift()` 报告存储对象所有者的差异及建议修复命令，更改角色前应逐项检查。安装匹配二进制后，在各数据库执行 SQL 升级；0.6.34–0.6.38 可直接升级到 0.6.40。

### 版本 0.6.41：图集合与备份

新图分区对主语、谓词、宾语三元组实施唯一性约束，重复导入不会新增重复项，显式断言优先于推导结果。原地升级不会重写已有重复三元组的图，只会发出警告。修改现有数据前，应检查 `pgrdf.duplicate_report()` 并审查 `pgrdf.dedup_graph()` 操作。

本版本修复逻辑转储遗漏图注册信息、默认图三元组及字典分配器的问题。升级后应重新备份并验证恢复。已存储的 U+0000 字面量现在读取时会报错，可用 `pgrdf.nul_term_report()` 定位后修复。图所有者、所有者约束及图操作记录增加了管理控制；应检查权限，不要假定此前向 PUBLIC 开放的维护函数仍可调用。

安装匹配二进制，重启以加载预加载动态库，再执行 `ALTER EXTENSION pgrdf UPDATE;`。PostgreSQL 18 至少需要 18.7。旧 SQL 与动态库不匹配保护及既有序列所有权检查仍然适用。

### 版本 0.6.42：计数、列表与轮询

0.6.42 已于 2026 年 11 月 29 日正式发布。最终标签在此前同版本源码的基础上增加字典计数，并补充恢复要求。应使用匹配的正式发行库和 SQL 文件。

`graph_inventory()` 和 `count_quads()` 使用存储的计数。图列表新增 `change_seq`、`counts_verified`、`counts_scanned_at` 和 `last_act_id`。直接 SQL 写入会将受影响的计数标记为未验证；在 `recount_graph()` 修复存储计数前，这些图通过扫描取得计数。因此计数仍然精确，只是失去快速路径。禁用触发器以及附加、分离或删除分区可能绕过检测，需要重新计数。

```sql
SELECT * FROM pgrdf.graph_inventory();
SELECT * FROM pgrdf.graph_totals();
SELECT * FROM pgrdf.recount_graph();
```

图列表现在按角色过滤：超级用户、持有存储所有者权限的角色或 `pg_read_all_data` 可见全部图，其他角色只能看到自己的图。没有记录所有者的图，在分配所有权前仅管理员可见。可比较 `graphs_listed` 与 `graphs_total`，区分未显示的图与不存在的图。这只是列表控制，不是租户隔离：有权读取三元组的角色仍可查询它们，操作记录也仍可读取。

可靠轮询应使用 `graph_act_feed(after, only_graph, page, max_acts)`。持续使用 `next_page` 翻页直到其为 NULL，将 `complete_below` 保存为下次调用的 `after` 游标，并对已经收到的操作 ID 去重。仅按时间戳轮询可能遗漏较晚提交的事务。长事务可能阻碍游标推进，并增加读取存储计数时的处理量。

安装匹配的预加载动态库并重启后，逐库升级。SQL 升级会一次扫描全部图计数，在提交前阻塞写入，但允许读取。由于返回类型改变，升级会删除并重建 `graph_inventory()`：依赖它的视图可能阻止升级，函数专属授权也须检查并重新应用。迁移前应保存这些定义。逻辑恢复后计数处于未验证状态，应由适当的所有者角色执行 `recount_graph()`。此前的备份、唯一性和所有者修复要求仍适用。

### 最终 0.6.42 标签：字典计数与升级锁

`graph_totals()` 只向管理员报告字典的 `terms` 和 `terms_verified`。直接通过 SQL 改动词项或执行转储恢复后，计数会变为未验证，此时总数返回 NULL，而不会隐式执行昂贵扫描。`pgrdf.count_terms()` 显式返回精确计数，必要时扫描；`pgrdf.recount_terms()` 保存重新计算的计数，要求具备存储所有者权限。

最终升级会扫描字典和四元组表。应先暂停写入，因为不同写入路径的锁顺序可能导致 SQLSTATE `40P01`；升级是原子的，解决竞争后可以重试。逻辑恢复后，由适当所有者同时执行 `pgrdf.recount_graph()` 和 `pgrdf.recount_terms()`。`pg_upgrade` 无需这些重新计数。手工登记或位于默认分区、没有专用存储的图 ID 仍通过扫描计数。

持久化的图计数缓存仅在 `counts_verified` 为真时使用 `(graph_id, counts_scanned_at, change_seq)` 作为键，并在自身写事务之外读取键值。重新计数、清空、存储替换和恢复可能重置计数时期，主库与备库的缓存键不能互换。

### 0.6.43–0.6.44：兼容性与校验修复

0.6.43 更新 pgrx 并支持 PostgreSQL 19；0.6.44 修复 SHACL-SPARQL 与 SPARQL 求值。上游在三种模式中门控全部 98 个 W3C SHACL Core 测试；23 个 SHACL-SPARQL 测试中有 10 个门控、13 个待完成，不能据此宣称完全符合规范。

这两个补丁的 SQL 升级只更新版本，不重写图数据，但库与 SQL 仍须匹配。批量载入字典后，过时统计可能引发极差查询计划；完成加载后执行 `ANALYZE pgrdf._pgrdf_dictionary`，并继续遵循已有计数、所有权及备份恢复要求。
