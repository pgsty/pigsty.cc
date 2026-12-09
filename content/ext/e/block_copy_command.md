---
title: "block_copy_command"
linkTitle: "block_copy_command"
description: "通过可配置的 ProcessUtility hook 阻止 COPY 命令"
weight: 7440
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/rustwizard/block_copy_command">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">rustwizard/block_copy_command</div>
    <div class="ext-card__desc">https://github.com/rustwizard/block_copy_command</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/block_copy_command-0.1.5.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">block_copy_command-0.1.5.tar.gz</div>
    <div class="ext-card__desc">block_copy_command-0.1.5.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`block_copy_command`**](/ext/e/block_copy_command) | `0.1.5` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7440  | [**`block_copy_command`**](/ext/e/block_copy_command) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_command_fw`](/ext/e/pg_command_fw) [`noset`](/ext/e/noset) [`safeupdate`](/ext/e/safeupdate) [`pg_kpart`](/ext/e/pg_kpart) [`pgextwlist`](/ext/e/pgextwlist) [`supautils`](/ext/e/supautils) [`pg_strict`](/ext/e/pg_strict) [`plan_filter`](/ext/e/plan_filter) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires shared_preload_libraries = block_copy_command.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.5` | {{< pgvers "19,18,17,16,15" >}} | `block_copy_command` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.5` | {{< pgvers "19,18,17,16,15" >}} | `block_copy_command_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-block-copy-command` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el9.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el9.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el10.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el10.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d12.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d12.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d13.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d13.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u22.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u22.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u24.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u24.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u26.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u26.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
@ el9.x86_64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 885.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/block_copy_command_19-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 857.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/block_copy_command_19-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 886.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/block_copy_command_19-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 856.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/block_copy_command_19-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 595.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 520.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 595.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 520.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 663.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 615.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 653.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 607.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 651.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 606.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 block_copy_command_18 block_copy_command_18-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 857.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/block_copy_command_18-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 block_copy_command_18 block_copy_command_18-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 771.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/block_copy_command_18-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 880.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/block_copy_command_18-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 850.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/block_copy_command_18-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 881.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/block_copy_command_18-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 850.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/block_copy_command_18-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 592.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 517.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 593.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 518.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 660.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 613.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 652.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 606.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 648.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 603.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 block_copy_command_17 block_copy_command_17-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 854.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/block_copy_command_17-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 block_copy_command_17 block_copy_command_17-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 767.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/block_copy_command_17-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 876.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/block_copy_command_17-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 846.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/block_copy_command_17-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 876.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/block_copy_command_17-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 848.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/block_copy_command_17-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 589.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 517.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 589.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 516.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 656.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 611.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 649.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 604.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 645.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 601.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 block_copy_command_16 block_copy_command_16-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 854.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/block_copy_command_16-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 block_copy_command_16 block_copy_command_16-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 766.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/block_copy_command_16-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 874.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/block_copy_command_16-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 844.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/block_copy_command_16-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 873.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/block_copy_command_16-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 844.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/block_copy_command_16-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 589.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 515.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 589.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 515.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 657.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 609.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 647.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 602.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 644.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 599.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 block_copy_command_15 block_copy_command_15-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 843.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/block_copy_command_15-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 block_copy_command_15 block_copy_command_15-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 757.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/block_copy_command_15-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 866.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/block_copy_command_15-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 836.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/block_copy_command_15-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 867.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/block_copy_command_15-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 836.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/block_copy_command_15-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 586.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 512.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 586.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 512.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 654.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 607.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 644.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 598.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 640.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 596.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `block_copy_command` 扩展的 RPM / DEB 包：

```bash
pig build pkg block_copy_command         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `block_copy_command` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install block_copy_command
```

```bash {tab="pig" value="pig"}
pig ext install -y block_copy_command -v 19  # PG 19
pig ext install -y block_copy_command -v 18  # PG 18
pig ext install -y block_copy_command -v 17  # PG 17
pig ext install -y block_copy_command -v 16  # PG 16
pig ext install -y block_copy_command -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y block_copy_command_19       # PG 19
dnf install -y block_copy_command_18       # PG 18
dnf install -y block_copy_command_17       # PG 17
dnf install -y block_copy_command_16       # PG 16
dnf install -y block_copy_command_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-block-copy-command   # PG 19
apt install -y postgresql-18-block-copy-command   # PG 18
apt install -y postgresql-17-block-copy-command   # PG 17
apt install -y postgresql-16-block-copy-command   # PG 16
apt install -y postgresql-15-block-copy-command   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'block_copy_command'
```


**创建扩展**：

```sql
CREATE EXTENSION "block_copy_command";
```




## 用法

- 来源：[README](https://github.com/rustwizard/block_copy_command/blob/master/README.md)

`block_copy_command` 安装一个会拦截 `COPY` 语句的 `ProcessUtility` hook。库加载后，该 hook 在集群范围内生效；`CREATE EXTENSION` 只是在某个数据库中登记元数据。

### 启用扩展

```conf
shared_preload_libraries = 'block_copy_command'
```

```sql
CREATE EXTENSION block_copy_command;
```

### 阻断规则

默认情况下，非超级用户不能执行 `COPY TO` 或 `COPY FROM`：

```sql
COPY my_table TO STDOUT;
COPY my_table FROM STDIN;
COPY (SELECT * FROM my_table) TO '/tmp/out.csv';
```

文档中的优先级如下：

- `block_copy_command.blocked_roles`：始终阻断，即使是超级用户。
- `block_copy_command.block_program = on`：对所有用户阻断 `COPY ... PROGRAM`。
- `block_copy_command.enabled = off`：允许不在 `blocked_roles` 中的角色执行 `COPY`。
- 其他情况下，超级用户会绕过方向阻断。
- `block_copy_command.block_to` 和 `block_copy_command.block_from` 控制对非超级用户的导出/导入阻断。

### 主要配置

- `block_copy_command.enabled`：非超级用户阻断的总开关。
- `block_copy_command.block_to`：阻断 `COPY TO`。
- `block_copy_command.block_from`：阻断 `COPY FROM`。
- `block_copy_command.block_program`：对所有用户阻断 `COPY TO/FROM PROGRAM`。
- `block_copy_command.hint`：给被阻断命令的错误追加自定义 `HINT`。
- `block_copy_command.blocked_roles`：逗号分隔的始终阻断角色列表。
- `block_copy_command.audit_log_enabled`：将拦截事件写入审计表。

### 审计与注意事项

允许和被阻断的尝试都会被拦截；扩展定义了 `block_copy_command.audit_log`，并会把被阻断事件写入服务器日志。README 提到一个重要限制：被阻断的审计行是在抛出错误前插入的，因此会随事务一起回滚。实际使用中，PostgreSQL 服务器日志才是被阻断 `COPY` 尝试的权威记录。
