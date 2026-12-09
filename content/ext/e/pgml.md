---
title: "pgml"
linkTitle: "pgml"
description: "PostgresML：用SQL运行机器学习算法并训练模型"
weight: 1940
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgresml/postgresml">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">postgresml/postgresml</div>
    <div class="ext-card__desc">https://github.com/postgresml/postgresml</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgml-2.10.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgml-2.10.0.tar.gz</div>
    <div class="ext-card__desc">pgml-2.10.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgml`**](/ext/e/pgml) | `2.10.0` | <a class="ext-badge ext-badge--cate rag" href="/ext/cate/rag">RAG</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1940  | [**`pgml`**](/ext/e/pgml) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | `pgml` |
{.ext-table .wide .expand}

| **相关扩展** | [`vectorize`](/ext/e/vectorize) [`pg4ml`](/ext/e/pg4ml) [`pgcontext`](/ext/e/pgcontext) [`pgmnemo`](/ext/e/pgmnemo) [`vector`](/ext/e/vector) [`pg_summarize`](/ext/e/pg_summarize) [`pg_ai_query`](/ext/e/pg_ai_query) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> pgrx=0.12.9


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.10.0` | {{< pgvers "17,16,15" >}} | `pgml` | - |
| [**RPM**](/ext/rpm#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.10.0` | {{< pgvers "17,16,15" >}} | `pgml_$v` | - |
| [**DEB**](/ext/deb#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.10.0` | {{< pgvers "17,16,15" >}} | `postgresql-$v-pgml` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el9.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el9.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el10.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el10.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d12.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d12.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d13.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d13.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u22.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u22.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u24.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u24.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u26.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u26.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
@ el8.x86_64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el8.x86_64.rpm pigsty 2.10.0 5.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgml_17-2.10.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el8.aarch64.rpm pigsty 2.10.0 4.8MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgml_17-2.10.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el9.x86_64.rpm pigsty 2.10.0 5.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgml_17-2.10.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el9.aarch64.rpm pigsty 2.10.0 5.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgml_17-2.10.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el10.x86_64.rpm pigsty 2.10.0 4.9MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgml_17-2.10.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el10.aarch64.rpm pigsty 2.10.0 4.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgml_17-2.10.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb pigsty 2.10.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~trixie_amd64.deb pigsty 2.10.0 4.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~trixie_arm64.deb pigsty 2.10.0 3.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~jammy_amd64.deb pigsty 2.10.0 5.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~jammy_arm64.deb pigsty 2.10.0 4.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~noble_amd64.deb pigsty 2.10.0 5.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~noble_arm64.deb pigsty 2.10.0 4.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~resolute_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~resolute_arm64.deb pigsty 2.10.0 4.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el8.x86_64.rpm pigsty 2.10.0 5.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgml_16-2.10.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el8.aarch64.rpm pigsty 2.10.0 4.8MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgml_16-2.10.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el9.x86_64.rpm pigsty 2.10.0 5.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgml_16-2.10.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el9.aarch64.rpm pigsty 2.10.0 5.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgml_16-2.10.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el10.x86_64.rpm pigsty 2.10.0 4.9MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgml_16-2.10.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el10.aarch64.rpm pigsty 2.10.0 4.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgml_16-2.10.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb pigsty 2.10.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~trixie_amd64.deb pigsty 2.10.0 4.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~trixie_arm64.deb pigsty 2.10.0 3.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~jammy_amd64.deb pigsty 2.10.0 5.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~jammy_arm64.deb pigsty 2.10.0 4.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~noble_amd64.deb pigsty 2.10.0 5.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~noble_arm64.deb pigsty 2.10.0 4.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~resolute_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~resolute_arm64.deb pigsty 2.10.0 4.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el8.x86_64.rpm pigsty 2.10.0 5.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgml_15-2.10.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el8.aarch64.rpm pigsty 2.10.0 4.8MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgml_15-2.10.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el9.x86_64.rpm pigsty 2.10.0 5.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgml_15-2.10.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el9.aarch64.rpm pigsty 2.10.0 5.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgml_15-2.10.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el10.x86_64.rpm pigsty 2.10.0 4.9MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgml_15-2.10.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el10.aarch64.rpm pigsty 2.10.0 4.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgml_15-2.10.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb pigsty 2.10.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~trixie_amd64.deb pigsty 2.10.0 4.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~trixie_arm64.deb pigsty 2.10.0 3.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~jammy_amd64.deb pigsty 2.10.0 5.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~jammy_arm64.deb pigsty 2.10.0 4.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~noble_amd64.deb pigsty 2.10.0 5.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~noble_arm64.deb pigsty 2.10.0 4.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~resolute_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~resolute_arm64.deb pigsty 2.10.0 4.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgml` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgml         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgml` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgml
```

```bash {tab="pig" value="pig"}
pig ext install -y pgml -v 17  # PG 17
pig ext install -y pgml -v 16  # PG 16
pig ext install -y pgml -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgml_17       # PG 17
dnf install -y pgml_16       # PG 16
dnf install -y pgml_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-17-pgml   # PG 17
apt install -y postgresql-16-pgml   # PG 16
apt install -y postgresql-15-pgml   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pgml'
```


**创建扩展**：

```sql
CREATE EXTENSION "pgml";
```

## 用法

来源：

- [安装](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-cms/docs/open-source/pgml/developers/installation.md)
- [模型训练](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-cms/docs/open-source/pgml/api/pgml.train.md)
- [SQL 函数](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-extension/src/api.rs)
- [扩展控制文件](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-extension/pgml.control)
- [Pigsty 集群配置（英文）](https://pigsty.io/docs/pgsql/admin/patroni/#edit-config)
- [Pigsty 集群配置（中文）](https://pigsty.cc/docs/pgsql/admin/patroni/#修改配置)

### 启用扩展

在每个可能承载查询的数据库节点上安装 `pgml` 及其 Python 依赖。在 Patroni 集群中，用 `patronictl` 将该库追加到 `shared_preload_libraries`，并将 `pgml.venv` 设为 Python 虚拟环境的绝对路径。保留集群已有的其他预加载库。

```yaml
shared_preload_libraries: 'pg_stat_statements,pgml'
pgml.venv: '/data/pgml'
```

重启 PostgreSQL 以加载动态库。在每个需要使用该扩展的数据库中启用扩展，并检查已加载的版本。

```sql
CREATE EXTENSION pgml;
SELECT pgml.version();
```

### 训练分类模型

PostgresML 2.10.0 自带手写数字数据集，包含训练样本和目标标签。首次调用 `pgml.train` 会创建项目，并为训练表建立快照。

```sql
SELECT * FROM pgml.load_dataset('digits');
SELECT * FROM pgml.train(
    project_name  => 'digit_classifier',
    task          => 'classification',
    relation_name => 'pgml.digits',
    y_column_name => 'target'
);
```
