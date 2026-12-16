---
title: "pg_pinecone"
linkTitle: "pg_pinecone"
description: "在 PostgreSQL 内提供 Pinecone 兼容的向量、全文与远程搜索引擎"
weight: 1995
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pinecone-io/pg_pinecone">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pinecone-io/pg_pinecone</div>
    <div class="ext-card__desc">https://github.com/pinecone-io/pg_pinecone</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_pinecone-0.15.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_pinecone-0.15.0.tar.gz</div>
    <div class="ext-card__desc">pg_pinecone-0.15.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_pinecone`**](/ext/e/pg_pinecone) | `0.15.0` | <a class="ext-badge ext-badge--cate rag" href="/ext/cate/rag">RAG</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1995  | [**`pg_pinecone`**](/ext/e/pg_pinecone) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pinecone` |
{.ext-table .wide .expand}

| **相关扩展** | [`vector`](/ext/e/vector) [`vector`](/ext/e/vector) [`vchord`](/ext/e/vchord) [`vectorscale`](/ext/e/vectorscale) [`pg_vectorsearch`](/ext/e/pg_vectorsearch) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Remote worker needs preload.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.15.0` | {{< pgvers "19,18,17" >}} | `pg_pinecone` | `vector` |
| [**RPM**](/ext/rpm#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.15.0` | {{< pgvers "19,18,17" >}} | `pg_pinecone_$v` | `pgvector_$v` |
| [**DEB**](/ext/deb#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.15.0` | {{< pgvers "19,18,17" >}} | `postgresql-$v-pg-pinecone` | `postgresql-$v-pgvector` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el9.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_pinecone_19-0.15.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el9.aarch64.rpm pigsty 0.15.0 5.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_pinecone_19-0.15.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el10.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_pinecone_19-0.15.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el10.aarch64.rpm pigsty 0.15.0 5.4MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_pinecone_19-0.15.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb pigsty 0.15.0 4.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el9.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_pinecone_18-0.15.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el9.aarch64.rpm pigsty 0.15.0 5.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_pinecone_18-0.15.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el10.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_pinecone_18-0.15.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el10.aarch64.rpm pigsty 0.15.0 5.4MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_pinecone_18-0.15.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb pigsty 0.15.0 4.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el9.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_pinecone_17-0.15.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el9.aarch64.rpm pigsty 0.15.0 5.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_pinecone_17-0.15.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el10.x86_64.rpm pigsty 0.15.0 5.7MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_pinecone_17-0.15.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el10.aarch64.rpm pigsty 0.15.0 5.3MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_pinecone_17-0.15.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb pigsty 0.15.0 4.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_pinecone` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_pinecone         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_pinecone` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_pinecone
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_pinecone -v 19  # PG 19
pig ext install -y pg_pinecone -v 18  # PG 18
pig ext install -y pg_pinecone -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_pinecone_19       # PG 19
dnf install -y pg_pinecone_18       # PG 18
dnf install -y pg_pinecone_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-pinecone   # PG 19
apt install -y postgresql-18-pg-pinecone   # PG 18
apt install -y postgresql-17-pg-pinecone   # PG 17
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_pinecone" CASCADE;  -- 依赖: vector
```

## 用法

来源：

- [PGSTY PG18 DEB（Debian 12）](https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb)
- [PGSTY PG18 RPM（EL9）](https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_pinecone_18-0.15.0-1PGSTY.el9.x86_64.rpm)
- [使用说明](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/README.md)
- [扩展控制文件](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/pg_pinecone/pg_pinecone.control)
- [构建配置](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/pg_pinecone/Cargo.toml)
- [版本变更](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/CHANGELOG.md)
- [SQL 参考](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/docs/reference.md)
- [升级指南](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/docs/runbook.md)
- [托管嵌入教程](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/docs/tutorial-gemini-document-search.md)

`pg_pinecone` 0.15.0 支持向量、全文和混合检索。默认的 `native` 引擎在 PostgreSQL 内建索引和查询，无需 API 密钥。也可以选用本地 `pgvector` 引擎，或把索引同步到 Pinecone 的 `remote` 引擎。请以超级用户身份安装扩展，先启用 `vector` 以注册向量运算符类。

### 创建 Native 索引

```sql
CREATE EXTENSION vector;
CREATE EXTENSION pg_pinecone;
CREATE TABLE items (id bigint PRIMARY KEY, embedding vector(3));
INSERT INTO items VALUES (1, '[1,2,3]'), (2, '[4,5,6]');
SELECT pinecone.create_index('items', 'embedding');
SELECT id FROM items ORDER BY embedding <=> '[1,2,4]' LIMIT 2;
```

`pinecone.create_index` 默认采用余弦距离，对应排序运算符 `<=>`。若要在搜索时按租户过滤，可在建索引时指定 `filter_column`，并在查询中对该列使用等值条件。用 `EXPLAIN` 检查执行计划。对于小表，优化器可能选择顺序扫描。

### 安装与升级

上游 0.15.0 支持 PostgreSQL 17、18，使用 cargo-pgrx 0.19.2。PGSTY 的 RPM 和 DEB 配方共用同一组补丁，将 pgrx 升至 0.20.1，并适配 PostgreSQL 19。

PGSTY 为 EL9/10、Debian 12/13 和 Ubuntu 22.04/24.04/26.04 的 x86_64 和 ARM64 提供 PostgreSQL 17–19 软件包。以 PostgreSQL 18 为例，EL 安装 `pg_pinecone_18`，Debian 和 Ubuntu 安装 `postgresql-18-pg-pinecone`，同时安装对应主版本的 pgvector。

从 0.10.0 或更高版本原地升级时，先安装新版本文件，重启 PostgreSQL 以加载新库，再在每个数据库运行 `ALTER EXTENSION pg_pinecone UPDATE`。用 `pinecone.worker_version()` 检查编译版本与已安装版本是否一致。对 0.11.0 之前创建的原生内积索引，还需单独执行 `REINDEX`。旧的 `pinegres` 扩展不支持原地升级。

### 预加载与安全

原生引擎和 `pgvector` 引擎无需预加载。要运行远程同步后台进程，请在 `shared_preload_libraries` 中保留已有库，追加 `pg_pinecone` 并重启 PostgreSQL。远程模式会向 Pinecone 发送向量和元数据，请妥善保管 `pinecone.api_key` 并确认哪些数据允许外发。扩展安装后不能更改所属模式。

### 0.12 的托管文档嵌入

用 `embed` 模型选项跟踪文本列。Pinecone 会在写入和查询时在服务端生成嵌入，无需 pgvector 列或本地 `pinecone.embed` 调用。这会将配置的文本发送到 Pinecone，需要 remote worker 以及通过 `pinecone.set_api_key` 保存的 API 密钥。本地引擎会拒绝 `mode => 'embed'`，因为 PostgreSQL 全文搜索无法运行托管模型。`gemini-embedding-2` 要求 Builder 或更高 Pinecone 套餐，不支持独立 `pinecone.embed` API。

```sql
CREATE TABLE docs (id bigint PRIMARY KEY, body text);
INSERT INTO docs VALUES (1, 'PostgreSQL stores relational data.');
SELECT pinecone.track_docs(
    'docs',
    text_columns => '{"body": {"embed": {"model": "gemini-embedding-2"}}}'
);
SELECT pinecone.flush_docs('docs');
SELECT pinecone.search_docs('docs', 'query text', mode => 'embed');
```

`pinecone.flush_docs` 等待数据投递完成，但远程索引为最终一致，因此立即搜索可能看不到新行。每个索引最多一个文本列可使用 `embed`，且不能同时提供向量列。

### 0.13 的健康检查与端点安全

```sql
SELECT * FROM pinecone.doctor(remote => false);
```

`pinecone.doctor()` 为每项检查返回一行，包含 `check_name`、`status`、`detail` 和 `hint`。检查范围包括库与目录版本、预加载、依赖、凭据选择（不显示密钥）、worker/outbox 状态及失败分区。默认远程检查会向 Pinecone 发送一次带认证的请求；`remote => false` 可避免该请求。

控制平面与数据平面 URL 必须使用 HTTPS，仅回环地址允许 HTTP，且客户端不再跟随重定向。采用非回环 HTTP URL 保存的密钥在加载新库后立即失效，不必等到 SQL 升级；远程调用失败，outbox 暂停。应通过 `pinecone.set_api_key` 改用 HTTPS 端点，再用 `pinecone.outbox_retry` 重试受影响的表。

### 0.15.0 的变化

应用程序应根据具体的 SQLSTATE 处理错误。许多错误原先统一返回 `XX000`，现在会区分参数错误、对象不存在等情况，修复建议放在 `HINT` 中。可以用 `\df+ pinecone.*` 查看函数说明和示例。对大型表建原生索引时，扩展会根据内存预算抽样训练，设置 `client_min_messages = debug1` 可查看各阶段的耗时。
