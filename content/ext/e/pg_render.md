---
title: "pg_render"
linkTitle: "pg_render"
description: "使用SQL渲染HTML页面"
weight: 4290
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/mkaski/pg_render">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">mkaski/pg_render</div>
    <div class="ext-card__desc">https://github.com/mkaski/pg_render</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_render-0.1.4.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_render-0.1.4.tar.gz</div>
    <div class="ext-card__desc">pg_render-0.1.4.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_render`**](/ext/e/pg_render) | `0.1.4` | <a class="ext-badge ext-badge--cate util" href="/ext/cate/util">UTIL</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4290  | [**`pg_render`**](/ext/e/pg_render) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_readme`](/ext/e/pg_readme) [`ddlx`](/ext/e/ddlx) [`schedoc`](/ext/e/schedoc) [`pgpdf`](/ext/e/pgpdf) [`pgdd`](/ext/e/pgdd) [`meta`](/ext/e/meta) [`pg_get_functiondef`](/ext/e/pg_get_functiondef) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`pg_catcheck`](/ext/e/pg_catcheck) [`pg_query_rewrite`](/ext/e/pg_query_rewrite) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_render` | - |
| [**RPM**](/ext/rpm#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.4` | {{< pgvers "19,18,17,16,15" >}} | `pg_render_$v` | - |
| [**DEB**](/ext/deb#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.4` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-render` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.3 1 | AVAIL PIGSTY 0.1.3 1 | AVAIL PIGSTY 0.1.3 1 | AVAIL PIGSTY 0.1.3 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.3 1 | AVAIL PIGSTY 0.1.3 1 | AVAIL PIGSTY 0.1.3 1 | AVAIL PIGSTY 0.1.3 1 |
| el9.x86_64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| el9.aarch64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| el10.x86_64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| el10.aarch64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| d12.x86_64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| d12.aarch64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| d13.x86_64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| d13.aarch64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| u22.x86_64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| u22.aarch64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| u24.x86_64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| u24.aarch64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| u26.x86_64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
| u26.aarch64 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 | AVAIL PIGSTY 0.1.4 1 |
@ el9.x86_64 19 pg_render_19 pg_render_19-0.1.4-1PGSTY.el9.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_render_19-0.1.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_render_19 pg_render_19-0.1.4-1PGSTY.el9.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_render_19-0.1.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_render_19 pg_render_19-0.1.4-1PGSTY.el10.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_render_19-0.1.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_render_19 pg_render_19-0.1.4-1PGSTY.el10.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_render_19-0.1.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~trixie_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~trixie_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~jammy_amd64.deb pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~jammy_arm64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~noble_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~noble_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~resolute_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-render postgresql-19-pg-render_0.1.4-1PGSTY~resolute_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-19-pg-render_0.1.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_render_18 pg_render_18-0.1.3-3PIGSTY.el8.x86_64.rpm pigsty 0.1.3 1.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_render_18-0.1.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_render_18 pg_render_18-0.1.3-3PIGSTY.el8.aarch64.rpm pigsty 0.1.3 1.6MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_render_18-0.1.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_render_18 pg_render_18-0.1.4-1PGSTY.el9.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_render_18-0.1.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_render_18 pg_render_18-0.1.4-1PGSTY.el9.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_render_18-0.1.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_render_18 pg_render_18-0.1.4-1PGSTY.el10.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_render_18-0.1.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_render_18 pg_render_18-0.1.4-1PGSTY.el10.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_render_18-0.1.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~trixie_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~trixie_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~jammy_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~jammy_arm64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~noble_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~noble_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~resolute_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-render postgresql-18-pg-render_0.1.4-1PGSTY~resolute_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-18-pg-render_0.1.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_render_17 pg_render_17-0.1.3-3PIGSTY.el8.x86_64.rpm pigsty 0.1.3 1.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_render_17-0.1.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_render_17 pg_render_17-0.1.3-3PIGSTY.el8.aarch64.rpm pigsty 0.1.3 1.6MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_render_17-0.1.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_render_17 pg_render_17-0.1.4-1PGSTY.el9.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_render_17-0.1.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_render_17 pg_render_17-0.1.4-1PGSTY.el9.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_render_17-0.1.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_render_17 pg_render_17-0.1.4-1PGSTY.el10.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_render_17-0.1.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_render_17 pg_render_17-0.1.4-1PGSTY.el10.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_render_17-0.1.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~trixie_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~trixie_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~jammy_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~jammy_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~noble_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~noble_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~resolute_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-render postgresql-17-pg-render_0.1.4-1PGSTY~resolute_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-17-pg-render_0.1.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_render_16 pg_render_16-0.1.3-3PIGSTY.el8.x86_64.rpm pigsty 0.1.3 1.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_render_16-0.1.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_render_16 pg_render_16-0.1.3-3PIGSTY.el8.aarch64.rpm pigsty 0.1.3 1.6MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_render_16-0.1.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_render_16 pg_render_16-0.1.4-1PGSTY.el9.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_render_16-0.1.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_render_16 pg_render_16-0.1.4-1PGSTY.el9.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_render_16-0.1.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_render_16 pg_render_16-0.1.4-1PGSTY.el10.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_render_16-0.1.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_render_16 pg_render_16-0.1.4-1PGSTY.el10.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_render_16-0.1.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~trixie_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~trixie_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~jammy_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~jammy_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~noble_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~noble_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~resolute_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-render postgresql-16-pg-render_0.1.4-1PGSTY~resolute_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-16-pg-render_0.1.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_render_15 pg_render_15-0.1.3-3PIGSTY.el8.x86_64.rpm pigsty 0.1.3 1.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_render_15-0.1.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_render_15 pg_render_15-0.1.3-3PIGSTY.el8.aarch64.rpm pigsty 0.1.3 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_render_15-0.1.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_render_15 pg_render_15-0.1.4-1PGSTY.el9.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_render_15-0.1.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_render_15 pg_render_15-0.1.4-1PGSTY.el9.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_render_15-0.1.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_render_15 pg_render_15-0.1.4-1PGSTY.el10.x86_64.rpm pigsty 0.1.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_render_15-0.1.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_render_15 pg_render_15-0.1.4-1PGSTY.el10.aarch64.rpm pigsty 0.1.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_render_15-0.1.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~trixie_amd64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~trixie_arm64.deb pigsty 0.1.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~jammy_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~jammy_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~noble_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~noble_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~resolute_amd64.deb pigsty 0.1.4 1.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-render postgresql-15-pg-render_0.1.4-1PGSTY~resolute_arm64.deb pigsty 0.1.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-render/postgresql-15-pg-render_0.1.4-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_render` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_render         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_render` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_render
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_render -v 19  # PG 19
pig ext install -y pg_render -v 18  # PG 18
pig ext install -y pg_render -v 17  # PG 17
pig ext install -y pg_render -v 16  # PG 16
pig ext install -y pg_render -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_render_19       # PG 19
dnf install -y pg_render_18       # PG 18
dnf install -y pg_render_17       # PG 17
dnf install -y pg_render_16       # PG 16
dnf install -y pg_render_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-render   # PG 19
apt install -y postgresql-18-pg-render   # PG 18
apt install -y postgresql-17-pg-render   # PG 17
apt install -y postgresql-16-pg-render   # PG 16
apt install -y postgresql-15-pg-render   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_render";
```

## 用法

来源：

- [README](https://github.com/mkaski/pg_render/blob/v0.1.4/README.md)
- [Control](https://github.com/mkaski/pg_render/blob/v0.1.4/pg_render.control)
- [Cargo](https://github.com/mkaski/pg_render/blob/v0.1.4/Cargo.toml)
- [Release](https://github.com/mkaski/pg_render/releases/tag/v0.1.4)

`pg_render` 0.1.4 使用 SQL 值、JSON 和查询结果渲染 Liquid 模板。该版本支持 PostgreSQL 15–19，较早版本还支持 PostgreSQL 14。创建扩展需要超级用户，无需共享预加载或重启。

```sql
CREATE EXTENSION pg_render;
```

### `render(template text, input json|array|value)`

使用 [Liquid](https://shopify.github.io/liquid/) 语法，用查询结果渲染模板：

```sql
-- Single value
SELECT render('Total: {{ value }}', (SELECT count(*) FROM posts));

-- Multiple columns from one row
SELECT render(
    '<h1>{{ title }}</h1><p>{{ text }}</p>',
    (SELECT to_json(r) FROM (SELECT title, text FROM posts WHERE id = 1) r)
);

-- Loop over an array
SELECT render(
    '{% for v in values %} {{ v }} {% endfor %}',
    (SELECT array(SELECT title FROM posts))
);

-- Loop over multiple rows with multiple columns
SELECT render(
    '{% for row in rows %} {{ row.title }} - {{ row.author }} {% endfor %}',
    json_agg(to_json(posts.*))
) FROM posts;
```

### `render_agg(template text, input record|json|value)`

聚合渲染函数 -- 为每一行渲染模板：

```sql
-- Render each row from a derived table
SELECT render_agg('{{ title }} {{ text }}', props)
FROM (SELECT title, text FROM posts) AS props;

-- Render using json_build_object
SELECT render_agg(
    '<article><h1>{{ title }}</h1></article>',
    json_build_object('title', title)
) FROM posts;
```

### 使用存储的模板

```sql
SELECT render(
    (SELECT template FROM templates WHERE id = 'my_tpl'),
    (SELECT to_json(r) FROM (SELECT title, text FROM posts WHERE id = 1) r)
);
```

### PostgREST 集成

```sql
CREATE FUNCTION api.index() RETURNS "text/html" AS $$
SELECT render(
    '<html><body><h1>{{ title }}</h1></body></html>',
    (SELECT to_json(r) FROM (SELECT title FROM posts WHERE id = 1) r)
 ) $$ LANGUAGE sql;
```
