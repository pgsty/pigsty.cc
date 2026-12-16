---
title: "vector"
linkTitle: "vector"
description: "向量数据类型和 ivfflat / hnsw 访问方法"
weight: 1800
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgvector/pgvector">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgvector/pgvector</div>
    <div class="ext-card__desc">https://github.com/pgvector/pgvector</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgvector-1.0.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgvector-1.0.0.tar.gz</div>
    <div class="ext-card__desc">pgvector-1.0.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgvector`**](/ext/e/vector) | `1.0.0` | <a class="ext-badge ext-badge--cate rag" href="/ext/cate/rag">RAG</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1800  | [**`vector`**](/ext/e/vector) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`vchord`](/ext/e/vchord) [`vectorscale`](/ext/e/vectorscale) [`pgcontext`](/ext/e/pgcontext) [`vectorize`](/ext/e/vectorize) [`pg_rrf`](/ext/e/pg_rrf) [`pg_search`](/ext/e/pg_search) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`pgml`](/ext/e/pgml) [`pg4ml`](/ext/e/pg4ml) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`documentdb`](/ext/e/documentdb) [`pg_lion_vector`](/ext/e/pg_lion_vector) [`pg_pinecone`](/ext/e/pg_pinecone) [`pgmnemo`](/ext/e/pgmnemo) [`vchord`](/ext/e/vchord) [`vectorize`](/ext/e/vectorize) [`vectorscale`](/ext/e/vectorscale) |
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#rag) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.0` | {{< pgvers "19,18,17,16,15" >}} | `pgvector` | - |
| [**RPM**](/ext/rpm#rag) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.0` | {{< pgvers "19,18,17,16,15" >}} | `pgvector_$v` | - |
| [**DEB**](/ext/deb#rag) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgvector` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.0.0 9 | AVAIL PGDG 1.0.0 11 | AVAIL PGDG 1.0.0 21 | AVAIL PGDG 1.0.0 23 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.0.0 9 | AVAIL PGDG 1.0.0 11 | AVAIL PGDG 1.0.0 21 | AVAIL PGDG 1.0.0 23 |
| el9.x86_64 | AVAIL PGDG 1.0.0 4 | AVAIL PGDG 1.0.0 18 | AVAIL PGDG 1.0.0 20 | AVAIL PGDG 1.0.0 30 | AVAIL PGDG 1.0.0 32 |
| el9.aarch64 | AVAIL PGDG 1.0.0 4 | AVAIL PGDG 1.0.0 18 | AVAIL PGDG 1.0.0 20 | AVAIL PGDG 1.0.0 30 | AVAIL PGDG 1.0.0 32 |
| el10.x86_64 | AVAIL PGDG 1.0.0 4 | AVAIL PGDG 1.0.0 18 | AVAIL PGDG 1.0.0 19 | AVAIL PGDG 1.0.0 19 | AVAIL PGDG 1.0.0 19 |
| el10.aarch64 | AVAIL PGDG 1.0.0 4 | AVAIL PGDG 1.0.0 18 | AVAIL PGDG 1.0.0 19 | AVAIL PGDG 1.0.0 19 | AVAIL PGDG 1.0.0 19 |
| d12.x86_64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| d12.aarch64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| d13.x86_64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| d13.aarch64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| u22.x86_64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| u22.aarch64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| u24.x86_64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| u24.aarch64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| u26.x86_64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
| u26.aarch64 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 | AVAIL PGDG 1.0.0 3 |
@ el9.x86_64 19 pgvector_19 pgvector_19-1.0.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgvector_19-1.0.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel9.9.x86_64.rpm pgdg 0.8.7 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgvector_19-0.8.7-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgvector_19-0.8.7-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgvector_19-0.8.7-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgvector_19 pgvector_19-1.0.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgvector_19-1.0.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel9.9.aarch64.rpm pgdg 0.8.7 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgvector_19-0.8.7-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgvector_19-0.8.7-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgvector_19-0.8.7-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgvector_19 pgvector_19-1.0.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 124.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgvector_19-1.0.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel10.3.x86_64.rpm pgdg 0.8.7 110.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgvector_19-0.8.7-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 110.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgvector_19-0.8.7-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 110.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgvector_19-0.8.7-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgvector_19 pgvector_19-1.0.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 111.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgvector_19-1.0.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel10.3.aarch64.rpm pgdg 0.8.7 102.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgvector_19-0.8.7-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 102.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgvector_19-0.8.7-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgvector_19 pgvector_19-0.8.7-2PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 102.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgvector_19-0.8.7-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg12+1_amd64.deb pgdg 1.0.0 292.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg12+1_amd64.deb pgdg 0.8.7 268.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg12+2_amd64.deb pgdg 0.8.7 268.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg12+1_arm64.deb pgdg 1.0.0 263.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg12+1_arm64.deb pgdg 0.8.7 237.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg12+2_arm64.deb pgdg 0.8.7 237.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg13+1_amd64.deb pgdg 1.0.0 294.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg13+1_amd64.deb pgdg 0.8.7 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg13+2_amd64.deb pgdg 0.8.7 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg13+1_arm64.deb pgdg 1.0.0 264.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg13+1_arm64.deb pgdg 0.8.7 239.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg13+2_arm64.deb pgdg 0.8.7 238.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb pgdg 1.0.0 295.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb pgdg 0.8.7 270.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb pgdg 0.8.7 270.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb pgdg 1.0.0 261.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb pgdg 0.8.7 238.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb pgdg 0.8.7 237.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb pgdg 1.0.0 289.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb pgdg 0.8.7 264.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb pgdg 0.8.7 264.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb pgdg 1.0.0 259.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb pgdg 0.8.7 234.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb pgdg 0.8.7 234.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb pgdg 1.0.0 288.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb pgdg 0.8.7 263.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb pgdg 0.8.7 263.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb pgdg 1.0.0 259.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb pgdg 0.8.7 232.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgvector postgresql-19-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb pgdg 0.8.7 232.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-19-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pgvector_18 pgvector_18-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 122.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.7-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.6 110.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.5 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.4 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.3 108.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.2 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgvector_18 pgvector_18-0.8.1-1PGDG.rhel8.x86_64.rpm pgdg 0.8.1 106.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgvector_18-0.8.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 110.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 103.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.7-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 103.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.6 99.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.5 99.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.4 98.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.3 97.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.2 97.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgvector_18 pgvector_18-0.8.1-1PGDG.rhel8.aarch64.rpm pgdg 0.8.1 96.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgvector_18-0.8.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-1.0.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-1.0.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel9.9.x86_64.rpm pgdg 0.8.7 114.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.7-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 114.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.7-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 114.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.7-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 114.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.7-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 114.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.7-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.6 111.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.6 111.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.5 109.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.5 109.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.4 109.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.4 109.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.3 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.3 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.2 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.2 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel9.6.x86_64.rpm pgdg 0.8.2 108.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pgvector_18 pgvector_18-0.8.1-1PGDG.rhel9.x86_64.rpm pgdg 0.8.1 108.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgvector_18-0.8.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-1.0.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 109.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-1.0.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel9.9.aarch64.rpm pgdg 0.8.7 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.7-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.7-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 100.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.7-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 100.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.7-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 100.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.7-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.6 97.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.6 97.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.5 95.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.5 95.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.4 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.4 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.3 94.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.3 94.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.2 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.2 94.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel9.6.aarch64.rpm pgdg 0.8.2 94.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pgvector_18 pgvector_18-0.8.1-1PGDG.rhel9.aarch64.rpm pgdg 0.8.1 94.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgvector_18-0.8.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-1.0.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 125.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-1.0.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel10.3.x86_64.rpm pgdg 0.8.7 111.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.7-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 111.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.7-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 111.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.7-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 110.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.7-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 110.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.7-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.6 107.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.6 107.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.5 106.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.5 106.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.4 105.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.4 106.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.3 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.3 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.2 105.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.2 105.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel10.0.x86_64.rpm pgdg 0.8.2 105.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pgvector_18 pgvector_18-0.8.1-1PGDG.rhel10.x86_64.rpm pgdg 0.8.1 104.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgvector_18-0.8.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-1.0.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 112.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-1.0.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel10.3.aarch64.rpm pgdg 0.8.7 102.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.7-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 102.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.7-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.7-2PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 102.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.7-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 102.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.7-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.7-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 102.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.7-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.6 99.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.6 99.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.5 98.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.5-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.5 98.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.4 97.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.4 97.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.3 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.3-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.3 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.2 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.2 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.2-1PGDG.rhel10.0.aarch64.rpm pgdg 0.8.2 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgvector_18 pgvector_18-0.8.1-1PGDG.rhel10.aarch64.rpm pgdg 0.8.1 96.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgvector_18-0.8.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg12+1_amd64.deb pgdg 1.0.0 294.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg12+1_amd64.deb pgdg 0.8.7 267.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg12+2_amd64.deb pgdg 0.8.7 267.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg12+1_arm64.deb pgdg 1.0.0 264.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg12+1_arm64.deb pgdg 0.8.7 238.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg12+2_arm64.deb pgdg 0.8.7 237.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg13+1_amd64.deb pgdg 1.0.0 294.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg13+1_amd64.deb pgdg 0.8.7 268.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg13+2_amd64.deb pgdg 0.8.7 268.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg13+1_arm64.deb pgdg 1.0.0 265.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg13+1_arm64.deb pgdg 0.8.7 239.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg13+2_arm64.deb pgdg 0.8.7 238.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb pgdg 1.0.0 297.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb pgdg 0.8.7 270.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb pgdg 0.8.7 271.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb pgdg 1.0.0 262.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb pgdg 0.8.7 238.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb pgdg 0.8.7 238.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb pgdg 1.0.0 290.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb pgdg 0.8.7 264.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb pgdg 0.8.7 264.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb pgdg 1.0.0 260.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb pgdg 0.8.7 234.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb pgdg 0.8.7 234.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb pgdg 1.0.0 289.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb pgdg 0.8.7 262.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb pgdg 0.8.7 262.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb pgdg 1.0.0 259.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb pgdg 0.8.7 232.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgvector postgresql-18-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb pgdg 0.8.7 232.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-18-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pgvector_17 pgvector_17-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.7-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.6 110.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.5 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.4 109.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.3 108.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.2 107.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.1-1PGDG.rhel8.x86_64.rpm pgdg 0.8.1 106.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.8.0-1PGDG.rhel8.x86_64.rpm pgdg 0.8.0 105.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgvector_17 pgvector_17-0.7.4-1PGDG.rhel8.x86_64.rpm pgdg 0.7.4 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgvector_17-0.7.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 110.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 103.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.7-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 103.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.6 99.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.5 98.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.4 98.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.3 97.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.2 97.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.1-1PGDG.rhel8.aarch64.rpm pgdg 0.8.1 96.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.8.0-1PGDG.rhel8.aarch64.rpm pgdg 0.8.0 95.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.8.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgvector_17 pgvector_17-0.7.4-1PGDG.rhel8.aarch64.rpm pgdg 0.7.4 91.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgvector_17-0.7.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-1.0.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 125.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-1.0.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel9.9.x86_64.rpm pgdg 0.8.7 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.7-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 114.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.7-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.7-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.7-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.7-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.6 111.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.6 111.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.5 109.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.5 109.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.4 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.4 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.3 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.3 108.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.2 108.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.2 108.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel9.6.x86_64.rpm pgdg 0.8.2 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.1-1PGDG.rhel9.x86_64.rpm pgdg 0.8.1 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.8.0-1PGDG.rhel9.x86_64.rpm pgdg 0.8.0 107.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgvector_17 pgvector_17-0.7.4-1PGDG.rhel9.x86_64.rpm pgdg 0.7.4 103.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgvector_17-0.7.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-1.0.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 109.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-1.0.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel9.9.aarch64.rpm pgdg 0.8.7 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.7-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.7-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 100.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.7-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.7-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.7-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.6 97.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.6 97.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.5 95.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.5 95.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.4 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.4 95.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.3 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.3 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.2 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.2 94.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel9.6.aarch64.rpm pgdg 0.8.2 94.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.1-1PGDG.rhel9.aarch64.rpm pgdg 0.8.1 94.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.8.0-1PGDG.rhel9.aarch64.rpm pgdg 0.8.0 93.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.8.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgvector_17 pgvector_17-0.7.4-1PGDG.rhel9.aarch64.rpm pgdg 0.7.4 89.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgvector_17-0.7.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-1.0.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 125.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-1.0.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel10.3.x86_64.rpm pgdg 0.8.7 111.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.7-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 111.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.7-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 111.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.7-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 110.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.7-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 110.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.7-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.6 107.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.6 107.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.5 106.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.5 106.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.4 106.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.4 106.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.3 105.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.3 105.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.2 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.2 104.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel10.0.x86_64.rpm pgdg 0.8.2 105.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.1-1PGDG.rhel10.x86_64.rpm pgdg 0.8.1 105.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgvector_17 pgvector_17-0.8.0-2PGDG.rhel10.x86_64.rpm pgdg 0.8.0 104.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgvector_17-0.8.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-1.0.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 112.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-1.0.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel10.3.aarch64.rpm pgdg 0.8.7 102.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.7-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 102.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.7-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.7-2PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 102.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.7-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 102.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.7-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.7-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 102.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.7-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.6 99.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.6 99.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.5 97.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.5-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.5 97.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.4 97.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.4 97.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.3 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.3-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.3 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.2 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.2 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.2-1PGDG.rhel10.0.aarch64.rpm pgdg 0.8.2 96.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.1-1PGDG.rhel10.aarch64.rpm pgdg 0.8.1 96.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgvector_17 pgvector_17-0.8.0-2PGDG.rhel10.aarch64.rpm pgdg 0.8.0 96.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgvector_17-0.8.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg12+1_amd64.deb pgdg 1.0.0 293.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg12+1_amd64.deb pgdg 0.8.7 267.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg12+2_amd64.deb pgdg 0.8.7 267.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg12+1_arm64.deb pgdg 1.0.0 263.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg12+1_arm64.deb pgdg 0.8.7 237.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg12+2_arm64.deb pgdg 0.8.7 237.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg13+1_amd64.deb pgdg 1.0.0 293.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg13+1_amd64.deb pgdg 0.8.7 268.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg13+2_amd64.deb pgdg 0.8.7 267.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg13+1_arm64.deb pgdg 1.0.0 264.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg13+1_arm64.deb pgdg 0.8.7 238.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg13+2_arm64.deb pgdg 0.8.7 238.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb pgdg 1.0.0 337.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb pgdg 0.8.7 310.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb pgdg 0.8.7 310.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb pgdg 1.0.0 304.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb pgdg 0.8.7 277.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb pgdg 0.8.7 277.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb pgdg 1.0.0 289.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb pgdg 0.8.7 263.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb pgdg 0.8.7 263.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb pgdg 1.0.0 260.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb pgdg 0.8.7 233.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb pgdg 0.8.7 234.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb pgdg 1.0.0 288.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb pgdg 0.8.7 261.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb pgdg 0.8.7 261.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb pgdg 1.0.0 259.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb pgdg 0.8.7 232.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgvector postgresql-17-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb pgdg 0.8.7 232.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-17-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pgvector_16 pgvector_16-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 121.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.7-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.6 110.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.5 109.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.4 109.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.3 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.2 107.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.1-1PGDG.rhel8.x86_64.rpm pgdg 0.8.1 106.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.8.0-1PGDG.rhel8.x86_64.rpm pgdg 0.8.0 105.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.7.4-1PGDG.rhel8.x86_64.rpm pgdg 0.7.4 101.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.7.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.7.3-1PGDG.rhel8.x86_64.rpm pgdg 0.7.3 101.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.7.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.7.2-1PGDG.rhel8.x86_64.rpm pgdg 0.7.2 100.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.7.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.7.1-1PGDG.rhel8.x86_64.rpm pgdg 0.7.1 100.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.7.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.7.0-2PGDG.rhel8.x86_64.rpm pgdg 0.7.0 99.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.7.0-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.6.2-2PGDG.rhel8.x86_64.rpm pgdg 0.6.2 75.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.6.2-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.6.2-1PGDG.rhel8.x86_64.rpm pgdg 0.6.2 76.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.6.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.6.1-1PGDG.rhel8.x86_64.rpm pgdg 0.6.1 75.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.6.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.6.0-1PGDG.rhel8.x86_64.rpm pgdg 0.6.0 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.5.1-1PGDG.rhel8.x86_64.rpm pgdg 0.5.1 62.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgvector_16 pgvector_16-0.5.0-1PGDG.rhel8.x86_64.rpm pgdg 0.5.0 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgvector_16-0.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 110.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 103.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.7-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 103.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.6 99.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.5 98.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.4 98.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.3 97.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.2 97.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.1-1PGDG.rhel8.aarch64.rpm pgdg 0.8.1 96.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.8.0-1PGDG.rhel8.aarch64.rpm pgdg 0.8.0 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.8.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.7.4-1PGDG.rhel8.aarch64.rpm pgdg 0.7.4 91.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.7.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.7.3-1PGDG.rhel8.aarch64.rpm pgdg 0.7.3 91.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.7.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.7.2-1PGDG.rhel8.aarch64.rpm pgdg 0.7.2 90.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.7.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.7.1-1PGDG.rhel8.aarch64.rpm pgdg 0.7.1 90.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.7.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.7.0-1PGDG.rhel8.aarch64.rpm pgdg 0.7.0 89.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.6.2-2PGDG.rhel8.aarch64.rpm pgdg 0.6.2 70.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.6.2-2PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.6.2-1PGDG.rhel8.aarch64.rpm pgdg 0.6.2 70.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.6.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.6.1-1PGDG.rhel8.aarch64.rpm pgdg 0.6.1 69.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.6.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.6.0-1PGDG.rhel8.aarch64.rpm pgdg 0.6.0 68.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.5.1-1PGDG.rhel8.aarch64.rpm pgdg 0.5.1 58.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.5.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgvector_16 pgvector_16-0.5.0-1PGDG.rhel8.aarch64.rpm pgdg 0.5.0 58.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgvector_16-0.5.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-1.0.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 124.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-1.0.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel9.9.x86_64.rpm pgdg 0.8.7 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.7-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.7-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 114.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.7-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 114.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.7-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 114.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.7-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.6 111.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.6 111.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.5 109.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.5 109.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.4 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.4 109.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.3 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.3 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.2 108.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.2 108.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel9.6.x86_64.rpm pgdg 0.8.2 108.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.1-1PGDG.rhel9.x86_64.rpm pgdg 0.8.1 108.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.8.0-1PGDG.rhel9.x86_64.rpm pgdg 0.8.0 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.7.4-1PGDG.rhel9.x86_64.rpm pgdg 0.7.4 103.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.7.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.7.3-1PGDG.rhel9.x86_64.rpm pgdg 0.7.3 103.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.7.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.7.2-1PGDG.rhel9.x86_64.rpm pgdg 0.7.2 102.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.7.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.7.1-1PGDG.rhel9.x86_64.rpm pgdg 0.7.1 102.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.7.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.7.0-1PGDG.rhel9.x86_64.rpm pgdg 0.7.0 101.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.6.2-2PGDG.rhel9.x86_64.rpm pgdg 0.6.2 72.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.6.2-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.6.2-1PGDG.rhel9.x86_64.rpm pgdg 0.6.2 73.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.6.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.6.1-1PGDG.rhel9.x86_64.rpm pgdg 0.6.1 72.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.6.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.6.0-1PGDG.rhel9.x86_64.rpm pgdg 0.6.0 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.5.1-1PGDG.rhel9.x86_64.rpm pgdg 0.5.1 64.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgvector_16 pgvector_16-0.5.0-1PGDG.rhel9.x86_64.rpm pgdg 0.5.0 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgvector_16-0.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-1.0.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 108.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-1.0.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel9.9.aarch64.rpm pgdg 0.8.7 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.7-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.7-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 100.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.7-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 100.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.7-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 100.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.7-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.6 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.6 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.5 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.5 95.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.4 95.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.4 95.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.3 94.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.3 94.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.2 94.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.2 94.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel9.6.aarch64.rpm pgdg 0.8.2 94.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.1-1PGDG.rhel9.aarch64.rpm pgdg 0.8.1 93.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.8.0-1PGDG.rhel9.aarch64.rpm pgdg 0.8.0 93.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.8.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.7.4-1PGDG.rhel9.aarch64.rpm pgdg 0.7.4 89.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.7.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.7.3-1PGDG.rhel9.aarch64.rpm pgdg 0.7.3 89.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.7.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.7.2-1PGDG.rhel9.aarch64.rpm pgdg 0.7.2 88.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.7.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.7.1-1PGDG.rhel9.aarch64.rpm pgdg 0.7.1 88.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.7.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.7.0-1PGDG.rhel9.aarch64.rpm pgdg 0.7.0 87.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.6.2-2PGDG.rhel9.aarch64.rpm pgdg 0.6.2 69.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.6.2-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.6.2-1PGDG.rhel9.aarch64.rpm pgdg 0.6.2 68.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.6.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.6.1-1PGDG.rhel9.aarch64.rpm pgdg 0.6.1 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.6.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.6.0-1PGDG.rhel9.aarch64.rpm pgdg 0.6.0 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.5.1-1PGDG.rhel9.aarch64.rpm pgdg 0.5.1 59.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.5.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgvector_16 pgvector_16-0.5.0-1PGDG.rhel9.aarch64.rpm pgdg 0.5.0 59.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgvector_16-0.5.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-1.0.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-1.0.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel10.3.x86_64.rpm pgdg 0.8.7 110.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.7-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 110.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.7-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 110.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.7-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 110.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.7-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 110.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.7-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.6 106.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.6 106.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.5 106.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.5 106.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.4 105.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.4 105.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.3 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.3 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.2 104.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.2 104.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel10.0.x86_64.rpm pgdg 0.8.2 105.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.1-1PGDG.rhel10.x86_64.rpm pgdg 0.8.1 104.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgvector_16 pgvector_16-0.8.0-2PGDG.rhel10.x86_64.rpm pgdg 0.8.0 104.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgvector_16-0.8.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-1.0.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 111.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-1.0.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel10.3.aarch64.rpm pgdg 0.8.7 102.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.7-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 102.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.7-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.7-2PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 102.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.7-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 102.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.7-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.7-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 102.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.7-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.6 98.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.6 98.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.5 97.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.5-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.5 97.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.4 97.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.4 97.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.3 96.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.3-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.3 96.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.2 96.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.2 96.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.2-1PGDG.rhel10.0.aarch64.rpm pgdg 0.8.2 96.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.1-1PGDG.rhel10.aarch64.rpm pgdg 0.8.1 96.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgvector_16 pgvector_16-0.8.0-2PGDG.rhel10.aarch64.rpm pgdg 0.8.0 95.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgvector_16-0.8.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg12+1_amd64.deb pgdg 1.0.0 292.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg12+1_amd64.deb pgdg 0.8.7 266.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg12+2_amd64.deb pgdg 0.8.7 266.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg12+1_arm64.deb pgdg 1.0.0 262.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg12+1_arm64.deb pgdg 0.8.7 236.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg12+2_arm64.deb pgdg 0.8.7 236.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg13+1_amd64.deb pgdg 1.0.0 293.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg13+1_amd64.deb pgdg 0.8.7 267.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg13+2_amd64.deb pgdg 0.8.7 268.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg13+1_arm64.deb pgdg 1.0.0 263.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg13+1_arm64.deb pgdg 0.8.7 238.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg13+2_arm64.deb pgdg 0.8.7 238.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb pgdg 1.0.0 327.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb pgdg 0.8.7 300.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb pgdg 0.8.7 300.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb pgdg 1.0.0 293.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb pgdg 0.8.7 267.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb pgdg 0.8.7 267.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb pgdg 1.0.0 289.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb pgdg 0.8.7 262.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb pgdg 0.8.7 263.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb pgdg 1.0.0 259.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb pgdg 0.8.7 233.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb pgdg 0.8.7 233.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb pgdg 1.0.0 287.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb pgdg 0.8.7 261.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb pgdg 0.8.7 261.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb pgdg 1.0.0 258.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb pgdg 0.8.7 232.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgvector postgresql-16-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb pgdg 0.8.7 232.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-16-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pgvector_15 pgvector_15-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.7-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.7 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.6 111.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.5 110.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.4 110.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.3 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel8.10.x86_64.rpm pgdg 0.8.2 108.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.1-1PGDG.rhel8.x86_64.rpm pgdg 0.8.1 107.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.8.0-1PGDG.rhel8.x86_64.rpm pgdg 0.8.0 106.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.8.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.7.4-1PGDG.rhel8.x86_64.rpm pgdg 0.7.4 102.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.7.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.7.3-1PGDG.rhel8.x86_64.rpm pgdg 0.7.3 102.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.7.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.7.2-1PGDG.rhel8.x86_64.rpm pgdg 0.7.2 101.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.7.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.7.1-1PGDG.rhel8.x86_64.rpm pgdg 0.7.1 101.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.7.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.7.0-2PGDG.rhel8.x86_64.rpm pgdg 0.7.0 100.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.7.0-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.6.2-2PGDG.rhel8.x86_64.rpm pgdg 0.6.2 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.6.2-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.6.2-1PGDG.rhel8.x86_64.rpm pgdg 0.6.2 76.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.6.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.6.1-1PGDG.rhel8.x86_64.rpm pgdg 0.6.1 75.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.6.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.6.0-1PGDG.rhel8.x86_64.rpm pgdg 0.6.0 75.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.5.1-1PGDG.rhel8.x86_64.rpm pgdg 0.5.1 64.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.5.0-1PGDG.rhel8.x86_64.rpm pgdg 0.5.0 63.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.4.4-1.rhel8.x86_64.rpm pgdg 0.4.4 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.4.4-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgvector_15 pgvector_15-0.4.1-1.rhel8.x86_64.rpm pgdg 0.4.1 41.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgvector_15-0.4.1-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 111.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 104.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.7-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.7 104.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.6 100.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.5 99.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.4 99.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.3 98.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel8.10.aarch64.rpm pgdg 0.8.2 97.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.1-1PGDG.rhel8.aarch64.rpm pgdg 0.8.1 97.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.8.0-1PGDG.rhel8.aarch64.rpm pgdg 0.8.0 96.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.8.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.7.4-1PGDG.rhel8.aarch64.rpm pgdg 0.7.4 92.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.7.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.7.3-1PGDG.rhel8.aarch64.rpm pgdg 0.7.3 91.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.7.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.7.2-1PGDG.rhel8.aarch64.rpm pgdg 0.7.2 91.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.7.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.7.1-1PGDG.rhel8.aarch64.rpm pgdg 0.7.1 91.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.7.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.7.0-1PGDG.rhel8.aarch64.rpm pgdg 0.7.0 90.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.6.2-2PGDG.rhel8.aarch64.rpm pgdg 0.6.2 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.6.2-2PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.6.2-1PGDG.rhel8.aarch64.rpm pgdg 0.6.2 71.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.6.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.6.1-1PGDG.rhel8.aarch64.rpm pgdg 0.6.1 69.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.6.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.6.0-1PGDG.rhel8.aarch64.rpm pgdg 0.6.0 69.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.5.1-1PGDG.rhel8.aarch64.rpm pgdg 0.5.1 59.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.5.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.5.0-1PGDG.rhel8.aarch64.rpm pgdg 0.5.0 59.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.4.4-1.rhel8.aarch64.rpm pgdg 0.4.4 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.4.4-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgvector_15 pgvector_15-0.4.1-1.rhel8.aarch64.rpm pgdg 0.4.1 39.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgvector_15-0.4.1-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-1.0.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-1.0.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel9.9.x86_64.rpm pgdg 0.8.7 119.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.7-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 119.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.7-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 119.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.7-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.7 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.7-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.7 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.7-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.6 115.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.6 115.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.5 114.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.5 114.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.4 113.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.4 113.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.3 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.3 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel9.8.x86_64.rpm pgdg 0.8.2 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel9.7.x86_64.rpm pgdg 0.8.2 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel9.6.x86_64.rpm pgdg 0.8.2 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.1-1PGDG.rhel9.x86_64.rpm pgdg 0.8.1 112.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.8.0-1PGDG.rhel9.x86_64.rpm pgdg 0.8.0 112.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.8.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.7.4-1PGDG.rhel9.x86_64.rpm pgdg 0.7.4 107.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.7.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.7.3-1PGDG.rhel9.x86_64.rpm pgdg 0.7.3 107.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.7.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.7.2-1PGDG.rhel9.x86_64.rpm pgdg 0.7.2 106.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.7.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.7.1-1PGDG.rhel9.x86_64.rpm pgdg 0.7.1 106.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.7.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.7.0-1PGDG.rhel9.x86_64.rpm pgdg 0.7.0 106.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.6.2-2PGDG.rhel9.x86_64.rpm pgdg 0.6.2 76.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.6.2-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.6.2-1PGDG.rhel9.x86_64.rpm pgdg 0.6.2 78.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.6.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.6.1-1PGDG.rhel9.x86_64.rpm pgdg 0.6.1 77.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.6.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.6.0-1PGDG.rhel9.x86_64.rpm pgdg 0.6.0 76.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.5.1-1PGDG.rhel9.x86_64.rpm pgdg 0.5.1 66.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.5.0-1PGDG.rhel9.x86_64.rpm pgdg 0.5.0 65.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.4.4-1.rhel9.x86_64.rpm pgdg 0.4.4 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.4.4-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgvector_15 pgvector_15-0.4.1-1.rhel9.x86_64.rpm pgdg 0.4.1 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgvector_15-0.4.1-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-1.0.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-1.0.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel9.9.aarch64.rpm pgdg 0.8.7 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.7-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.7-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 105.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.7-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.7 104.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.7-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.7 104.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.7-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.6 101.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.6 101.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.5 100.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.5 100.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.4 99.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.4 99.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.3 99.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.3 99.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel9.8.aarch64.rpm pgdg 0.8.2 99.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel9.7.aarch64.rpm pgdg 0.8.2 99.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel9.6.aarch64.rpm pgdg 0.8.2 99.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.2-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.1-1PGDG.rhel9.aarch64.rpm pgdg 0.8.1 98.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.8.0-1PGDG.rhel9.aarch64.rpm pgdg 0.8.0 98.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.8.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.7.4-1PGDG.rhel9.aarch64.rpm pgdg 0.7.4 94.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.7.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.7.3-1PGDG.rhel9.aarch64.rpm pgdg 0.7.3 93.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.7.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.7.2-1PGDG.rhel9.aarch64.rpm pgdg 0.7.2 93.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.7.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.7.1-1PGDG.rhel9.aarch64.rpm pgdg 0.7.1 93.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.7.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.7.0-1PGDG.rhel9.aarch64.rpm pgdg 0.7.0 92.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.6.2-2PGDG.rhel9.aarch64.rpm pgdg 0.6.2 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.6.2-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.6.2-1PGDG.rhel9.aarch64.rpm pgdg 0.6.2 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.6.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.6.1-1PGDG.rhel9.aarch64.rpm pgdg 0.6.1 72.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.6.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.6.0-1PGDG.rhel9.aarch64.rpm pgdg 0.6.0 71.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.5.1-1PGDG.rhel9.aarch64.rpm pgdg 0.5.1 61.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.5.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.5.0-1PGDG.rhel9.aarch64.rpm pgdg 0.5.0 60.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.4.4-1.rhel9.aarch64.rpm pgdg 0.4.4 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.4.4-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgvector_15 pgvector_15-0.4.1-1.rhel9.aarch64.rpm pgdg 0.4.1 40.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgvector_15-0.4.1-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-1.0.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 128.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-1.0.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel10.3.x86_64.rpm pgdg 0.8.7 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.7-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.7-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.7-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.7 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.7-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.7 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.7-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.6 111.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.6 111.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.5 110.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.5 110.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.4 109.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.4 109.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.3 109.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.3 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel10.2.x86_64.rpm pgdg 0.8.2 108.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel10.1.x86_64.rpm pgdg 0.8.2 108.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel10.0.x86_64.rpm pgdg 0.8.2 109.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.1-1PGDG.rhel10.x86_64.rpm pgdg 0.8.1 108.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgvector_15 pgvector_15-0.8.0-2PGDG.rhel10.x86_64.rpm pgdg 0.8.0 108.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgvector_15-0.8.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-1.0.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-1.0.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel10.3.aarch64.rpm pgdg 0.8.7 107.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.7-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 107.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.7-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.7-2PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 107.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.7-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.7 106.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.7-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.7-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.7 106.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.7-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.6 103.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.6 103.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.5 102.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.5-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.5 102.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.4 102.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.4 102.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.3 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.3-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.3 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel10.2.aarch64.rpm pgdg 0.8.2 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel10.1.aarch64.rpm pgdg 0.8.2 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.2-1PGDG.rhel10.0.aarch64.rpm pgdg 0.8.2 101.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.1-1PGDG.rhel10.aarch64.rpm pgdg 0.8.1 101.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgvector_15 pgvector_15-0.8.0-2PGDG.rhel10.aarch64.rpm pgdg 0.8.0 100.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgvector_15-0.8.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg12+1_amd64.deb pgdg 1.0.0 293.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg12+1_amd64.deb pgdg 0.8.7 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg12+2_amd64.deb pgdg 0.8.7 268.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg12+1_arm64.deb pgdg 1.0.0 264.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg12+1_arm64.deb pgdg 0.8.7 238.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg12+2_arm64.deb pgdg 0.8.7 238.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg13+1_amd64.deb pgdg 1.0.0 295.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg13+1_amd64.deb pgdg 0.8.7 269.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg13+2_amd64.deb pgdg 0.8.7 269.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg13+1_arm64.deb pgdg 1.0.0 266.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg13+1_arm64.deb pgdg 0.8.7 240.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg13+2_arm64.deb pgdg 0.8.7 239.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb pgdg 1.0.0 329.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb pgdg 0.8.7 304.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb pgdg 0.8.7 304.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb pgdg 1.0.0 296.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb pgdg 0.8.7 271.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb pgdg 0.8.7 271.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb pgdg 1.0.0 291.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb pgdg 0.8.7 266.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb pgdg 0.8.7 266.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb pgdg 1.0.0 262.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb pgdg 0.8.7 236.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb pgdg 0.8.7 236.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb pgdg 1.0.0 289.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb pgdg 0.8.7 265.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb pgdg 0.8.7 264.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb pgdg 1.0.0 261.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_1.0.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb pgdg 0.8.7 235.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgvector postgresql-15-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb pgdg 0.8.7 235.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgvector/postgresql-15-pgvector_0.8.7-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgvector` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgvector         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgvector` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgvector
```

```bash {tab="pig" value="pig"}
pig ext install -y pgvector -v 19  # PG 19
pig ext install -y pgvector -v 18  # PG 18
pig ext install -y pgvector -v 17  # PG 17
pig ext install -y pgvector -v 16  # PG 16
pig ext install -y pgvector -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgvector_19       # PG 19
dnf install -y pgvector_18       # PG 18
dnf install -y pgvector_17       # PG 17
dnf install -y pgvector_16       # PG 16
dnf install -y pgvector_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgvector   # PG 19
apt install -y postgresql-18-pgvector   # PG 18
apt install -y postgresql-17-pgvector   # PG 17
apt install -y postgresql-16-pgvector   # PG 16
apt install -y postgresql-15-pgvector   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "vector";
```

## 用法

来源：

- [README.md](https://api.pgxn.org/src/vector/vector-1.0.0/README.md)
- [CHANGELOG.md](https://api.pgxn.org/src/vector/vector-1.0.0/CHANGELOG.md)
- [vector.control](https://api.pgxn.org/src/vector/vector-1.0.0/vector.control)
- [vector--0.8.7--1.0.0.sql](https://api.pgxn.org/src/vector/vector-1.0.0/sql/vector--0.8.7--1.0.0.sql)
- [vector.control](https://github.com/pgvector/pgvector/blob/f37c13f68b57d2c3472b2214fbcff699d6d34876/vector.control)
- [pgvector v0.8.7 README](https://github.com/pgvector/pgvector/blob/f37c13f68b57d2c3472b2214fbcff699d6d34876/README.md)
- [pgvector v0.8.7 CHANGELOG](https://github.com/pgvector/pgvector/blob/f37c13f68b57d2c3472b2214fbcff699d6d34876/CHANGELOG.md)
- [从 v0.8.5 到 v0.8.7 的变更](https://github.com/pgvector/pgvector/compare/v0.8.5...v0.8.7)

`pgvector` 在 PostgreSQL 内提供向量相似性搜索。扩展名为 `vector`，Pigsty 将其打包为 `pgvector`。它支持精确搜索、使用 HNSW 与 IVFFlat 索引的近似最近邻搜索，以及用于稠密、半精度、二进制和稀疏嵌入的多种向量表示。

版本 `1.0.0` 支持 PostgreSQL 15 及更新版本。较旧的安装仍可参考 0.8.x 兼容说明。

### 创建与查询向量

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE items (
  id bigserial PRIMARY KEY,
  embedding vector(3)
);

INSERT INTO items (embedding)
VALUES ('[1,2,3]'), ('[4,5,6]');

SELECT *
FROM items
ORDER BY embedding <-> '[3,1,2]'
LIMIT 5;
```

常用距离操作符：

- `<->`：L2 距离
- `<#>`：负内积
- `<=>`：余弦距离
- `<+>`：L1 距离
- `<~>`：二进制向量的汉明距离
- `<%>`：二进制向量的杰卡德距离

由于 PostgreSQL 索引按升序扫描，`<#>` 返回负内积；显示实际内积时应乘以 `-1`。

### 向量类型

```sql
CREATE TABLE embeddings (
  id bigserial PRIMARY KEY,
  dense      vector(768),
  half_dense halfvec(768),
  binary_sig bit(1024),
  sparse     sparsevec(100000)
);
```

`vector` 是标准单精度类型。可使用 `halfvec` 降低存储和内存压力，使用 `bit` 表示二进制签名，并使用 `sparsevec` 表示高维稀疏向量。

`avg()` 和 `sum()` 等聚合函数可以用于向量列：

```sql
SELECT avg(embedding) FROM items;
```

### HNSW 索引

HNSW 在速度与召回率之间提供良好的权衡，且不需要训练步骤。

```sql
CREATE INDEX items_embedding_hnsw
ON items USING hnsw (embedding vector_l2_ops);

SET hnsw.ef_search = 100;

SELECT *
FROM items
ORDER BY embedding <-> '[3,1,2]'
LIMIT 10;
```

请选择与距离匹配的操作符类：

```sql
CREATE INDEX ON items USING hnsw (embedding vector_ip_ops);
CREATE INDEX ON items USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON items USING hnsw (embedding vector_l1_ops);
CREATE INDEX ON embeddings USING hnsw (half_dense halfvec_l2_ops);
CREATE INDEX ON embeddings USING hnsw (sparse sparsevec_l2_ops);
CREATE INDEX ON embeddings USING hnsw (binary_sig bit_hamming_ops);
```

常用调优设置包括 `hnsw.ef_search`、`hnsw.iterative_scan`、`hnsw.max_scan_tuples` 和 `hnsw.scan_mem_multiplier`。

### IVFFlat 索引

IVFFlat 在构建索引时需要训练聚类列表，因此创建索引之前必须已有具备代表性的数据。

```sql
CREATE INDEX items_embedding_ivfflat
ON items USING ivfflat (embedding vector_l2_ops)
WITH (lists = 100);

SET ivfflat.probes = 10;

SELECT *
FROM items
ORDER BY embedding <-> '[3,1,2]'
LIMIT 10;
```

表越大，应增加 `lists`；要提高召回率，则增加 `ivfflat.probes`。对于带过滤条件的查询，应测试精确的 btree 过滤器、部分向量索引或分区中哪一种能产生更好的执行计划。

### 过滤与混合搜索

普通 PostgreSQL 过滤条件可以与向量排序组合使用：

```sql
ALTER TABLE items ADD COLUMN tenant_id bigint;
CREATE INDEX ON items (tenant_id);

SELECT *
FROM items
WHERE tenant_id = 42
ORDER BY embedding <=> '[0.1,0.2,0.3]'
LIMIT 20;
```

进行混合搜索时，可以将 `pgvector` 与 PostgreSQL 全文搜索、三元组搜索或外部排序表达式组合使用：

```sql
CREATE TABLE docs (
  id bigint PRIMARY KEY,
  body text NOT NULL,
  text_tsv tsvector GENERATED ALWAYS AS
    (to_tsvector('english', body)) STORED,
  embedding vector(3)
);

SELECT id,
       ts_rank_cd(text_tsv, plainto_tsquery('database')) AS text_score,
       1 - (embedding <=> '[0.1,0.2,0.3]') AS vector_score
FROM docs
WHERE text_tsv @@ plainto_tsquery('database')
ORDER BY vector_score DESC
LIMIT 20;
```

### 维护

```sql
VACUUM items;
REINDEX INDEX CONCURRENTLY items_embedding_hnsw;
ANALYZE items;
```

HNSW 索引可能很大，构建成本也可能很高。构建时使用 `maintenance_work_mem`，监控构建通知，并在索引膨胀或召回率漂移成为问题时安排 `REINDEX`。

### 注意事项

- 版本 `0.8.6` 修复了 32 位系统上的 IVFFlat 构建溢出、将数组转换为 `sparsevec` 时未强制执行非零元素上限，以及嵌套循环中的 IVFFlat 扫描内存增长问题。它没有新增 SQL 功能界面。安装新的扩展文件后，如果数据库报告的是较旧 SQL 版本，请运行 `ALTER EXTENSION vector UPDATE`。
- 使用与查询操作符匹配的操作符类。余弦索引无法加速 L2 `ORDER BY`。
- 近似索引以精确召回率换取速度。请使用有代表性的数据和查询过滤条件验证召回率。
- 应在数据加载后构建 IVFFlat。如果数据分布发生显著变化，请重建索引。
- 在高强度写入和 vacuum 活动场景中使用 HNSW 时，请及时更新 pgvector；`0.8.x` 系列包含重要的 HNSW 维护修复。

### 0.8.7 版本变化

0.8.7 进一步修复 IVFFlat 构建缓冲区溢出及空集合求平均问题。安装新的库与 SQL 文件后执行 `ALTER EXTENSION vector UPDATE`。0.8.7 未声明索引格式迁移或强制重建索引要求。

### 升级至 1.0

HNSW 默认启用迭代扫描。测试带距离过滤的近邻查询，尤其是同时使用距离条件和 `LIMIT` 的查询。可将距离条件放到物化 CTE 外，或按需将 `hnsw.iterative_scan` 设置为 `off`。如果未设置 `ivfflat.probes`，IVFFlat 的默认探测数改为列表数的平方根。使用异步索引 I/O 时检查 `effective_io_concurrency`。
