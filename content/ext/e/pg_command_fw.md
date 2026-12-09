---
title: "pg_command_fw"
linkTitle: "pg_command_fw"
description: "PostgreSQL 的 DDL 与 utility 命令防火墙"
weight: 7400
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/rustwizard/pg_command_fw">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">rustwizard/pg_command_fw</div>
    <div class="ext-card__desc">https://github.com/rustwizard/pg_command_fw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_command_fw-0.1.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_command_fw-0.1.0.tar.gz</div>
    <div class="ext-card__desc">pg_command_fw-0.1.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_command_fw`**](/ext/e/pg_command_fw) | `0.1.0` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7400  | [**`pg_command_fw`**](/ext/e/pg_command_fw) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgextwlist`](/ext/e/pgextwlist) [`supautils`](/ext/e/supautils) [`block_copy_command`](/ext/e/block_copy_command) [`pg_kpart`](/ext/e/pg_kpart) [`noset`](/ext/e/noset) [`sepgsql`](/ext/e/sepgsql) [`set_user`](/ext/e/set_user) [`pg_permissions`](/ext/e/pg_permissions) [`pg_readonly`](/ext/e/pg_readonly) [`pg_roast`](/ext/e/pg_roast) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires shared_preload_libraries = pg_command_fw to activate hooks for all sessions.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_command_fw` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_command_fw_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-command-fw` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| el9.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| el9.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| el10.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| el10.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| d12.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
@ el9.x86_64 19 pg_command_fw_19 pg_command_fw_19-0.1.0-4PGSTY.el9.x86_64.rpm pigsty 0.1.0 890.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_command_fw_19-0.1.0-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_command_fw_19 pg_command_fw_19-0.1.0-4PGSTY.el9.aarch64.rpm pigsty 0.1.0 859.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_command_fw_19-0.1.0-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_command_fw_19 pg_command_fw_19-0.1.0-4PGSTY.el10.x86_64.rpm pigsty 0.1.0 890.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_command_fw_19-0.1.0-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_command_fw_19 pg_command_fw_19-0.1.0-4PGSTY.el10.aarch64.rpm pigsty 0.1.0 859.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_command_fw_19-0.1.0-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb pigsty 0.1.0 599.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb pigsty 0.1.0 522.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb pigsty 0.1.0 599.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb pigsty 0.1.0 523.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb pigsty 0.1.0 666.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb pigsty 0.1.0 618.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb pigsty 0.1.0 658.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb pigsty 0.1.0 611.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb pigsty 0.1.0 655.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-command-fw postgresql-19-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb pigsty 0.1.0 610.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-19-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_command_fw_18 pg_command_fw_18-0.1.0-3PIGSTY.el8.x86_64.rpm pigsty 0.1.0 864.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_command_fw_18-0.1.0-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_command_fw_18 pg_command_fw_18-0.1.0-3PIGSTY.el8.aarch64.rpm pigsty 0.1.0 775.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_command_fw_18-0.1.0-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_command_fw_18 pg_command_fw_18-0.1.0-4PGSTY.el9.x86_64.rpm pigsty 0.1.0 885.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_command_fw_18-0.1.0-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_command_fw_18 pg_command_fw_18-0.1.0-4PGSTY.el9.aarch64.rpm pigsty 0.1.0 853.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_command_fw_18-0.1.0-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_command_fw_18 pg_command_fw_18-0.1.0-4PGSTY.el10.x86_64.rpm pigsty 0.1.0 885.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_command_fw_18-0.1.0-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_command_fw_18 pg_command_fw_18-0.1.0-4PGSTY.el10.aarch64.rpm pigsty 0.1.0 856.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_command_fw_18-0.1.0-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb pigsty 0.1.0 597.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb pigsty 0.1.0 521.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb pigsty 0.1.0 596.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb pigsty 0.1.0 521.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb pigsty 0.1.0 664.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb pigsty 0.1.0 617.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb pigsty 0.1.0 655.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb pigsty 0.1.0 609.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb pigsty 0.1.0 653.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-command-fw postgresql-18-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb pigsty 0.1.0 607.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-18-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_command_fw_17 pg_command_fw_17-0.1.0-3PIGSTY.el8.x86_64.rpm pigsty 0.1.0 861.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_command_fw_17-0.1.0-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_command_fw_17 pg_command_fw_17-0.1.0-3PIGSTY.el8.aarch64.rpm pigsty 0.1.0 772.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_command_fw_17-0.1.0-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_command_fw_17 pg_command_fw_17-0.1.0-4PGSTY.el9.x86_64.rpm pigsty 0.1.0 880.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_command_fw_17-0.1.0-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_command_fw_17 pg_command_fw_17-0.1.0-4PGSTY.el9.aarch64.rpm pigsty 0.1.0 848.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_command_fw_17-0.1.0-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_command_fw_17 pg_command_fw_17-0.1.0-4PGSTY.el10.x86_64.rpm pigsty 0.1.0 881.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_command_fw_17-0.1.0-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_command_fw_17 pg_command_fw_17-0.1.0-4PGSTY.el10.aarch64.rpm pigsty 0.1.0 851.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_command_fw_17-0.1.0-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb pigsty 0.1.0 594.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb pigsty 0.1.0 520.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb pigsty 0.1.0 594.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb pigsty 0.1.0 520.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb pigsty 0.1.0 661.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb pigsty 0.1.0 614.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb pigsty 0.1.0 653.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb pigsty 0.1.0 606.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb pigsty 0.1.0 650.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-command-fw postgresql-17-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb pigsty 0.1.0 604.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-17-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_command_fw_16 pg_command_fw_16-0.1.0-3PIGSTY.el8.x86_64.rpm pigsty 0.1.0 861.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_command_fw_16-0.1.0-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_command_fw_16 pg_command_fw_16-0.1.0-3PIGSTY.el8.aarch64.rpm pigsty 0.1.0 770.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_command_fw_16-0.1.0-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_command_fw_16 pg_command_fw_16-0.1.0-4PGSTY.el9.x86_64.rpm pigsty 0.1.0 879.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_command_fw_16-0.1.0-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_command_fw_16 pg_command_fw_16-0.1.0-4PGSTY.el9.aarch64.rpm pigsty 0.1.0 846.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_command_fw_16-0.1.0-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_command_fw_16 pg_command_fw_16-0.1.0-4PGSTY.el10.x86_64.rpm pigsty 0.1.0 879.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_command_fw_16-0.1.0-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_command_fw_16 pg_command_fw_16-0.1.0-4PGSTY.el10.aarch64.rpm pigsty 0.1.0 847.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_command_fw_16-0.1.0-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb pigsty 0.1.0 593.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb pigsty 0.1.0 519.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb pigsty 0.1.0 593.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb pigsty 0.1.0 519.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb pigsty 0.1.0 661.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb pigsty 0.1.0 613.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb pigsty 0.1.0 655.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb pigsty 0.1.0 605.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb pigsty 0.1.0 649.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-command-fw postgresql-16-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb pigsty 0.1.0 603.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-16-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_command_fw_15 pg_command_fw_15-0.1.0-3PIGSTY.el8.x86_64.rpm pigsty 0.1.0 849.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_command_fw_15-0.1.0-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_command_fw_15 pg_command_fw_15-0.1.0-3PIGSTY.el8.aarch64.rpm pigsty 0.1.0 760.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_command_fw_15-0.1.0-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_command_fw_15 pg_command_fw_15-0.1.0-4PGSTY.el9.x86_64.rpm pigsty 0.1.0 871.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_command_fw_15-0.1.0-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_command_fw_15 pg_command_fw_15-0.1.0-4PGSTY.el9.aarch64.rpm pigsty 0.1.0 840.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_command_fw_15-0.1.0-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_command_fw_15 pg_command_fw_15-0.1.0-4PGSTY.el10.x86_64.rpm pigsty 0.1.0 871.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_command_fw_15-0.1.0-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_command_fw_15 pg_command_fw_15-0.1.0-4PGSTY.el10.aarch64.rpm pigsty 0.1.0 840.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_command_fw_15-0.1.0-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb pigsty 0.1.0 590.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb pigsty 0.1.0 516.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb pigsty 0.1.0 590.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb pigsty 0.1.0 516.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb pigsty 0.1.0 657.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb pigsty 0.1.0 610.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb pigsty 0.1.0 647.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb pigsty 0.1.0 602.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb pigsty 0.1.0 645.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-command-fw postgresql-15-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb pigsty 0.1.0 600.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-command-fw/postgresql-15-pg-command-fw_0.1.0-4PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_command_fw` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_command_fw         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_command_fw` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_command_fw
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_command_fw -v 19  # PG 19
pig ext install -y pg_command_fw -v 18  # PG 18
pig ext install -y pg_command_fw -v 17  # PG 17
pig ext install -y pg_command_fw -v 16  # PG 16
pig ext install -y pg_command_fw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_command_fw_19       # PG 19
dnf install -y pg_command_fw_18       # PG 18
dnf install -y pg_command_fw_17       # PG 17
dnf install -y pg_command_fw_16       # PG 16
dnf install -y pg_command_fw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-command-fw   # PG 19
apt install -y postgresql-18-pg-command-fw   # PG 18
apt install -y postgresql-17-pg-command-fw   # PG 17
apt install -y postgresql-16-pg-command-fw   # PG 16
apt install -y postgresql-15-pg-command-fw   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_command_fw'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_command_fw";
```




## 用法

- 来源：[README](https://github.com/rustwizard/pg_command_fw/blob/master/README.md)

`pg_command_fw` 是 PostgreSQL 命令防火墙。它通过 `ProcessUtility` 钩子拦截 DDL 和工具命令，并通过解析后分析钩子阻断部分内置文件读取函数。每个命令类别都有自己的 GUC 控制。

### 启用扩展

该扩展必须预加载：

```ini
shared_preload_libraries = 'pg_command_fw'
```

然后在数据库中启用：

```sql
CREATE EXTENSION pg_command_fw;
```

Pigsty 包元数据记录版本 `0.1.0`，覆盖 PostgreSQL 15-18，并说明需要预加载才能在所有会话中激活钩子。上游 README 也记录 PostgreSQL 15-18 支持。

### 命令类别

上游 README 记录了这些防火墙类别：

- `TRUNCATE`：`pg_command_fw.block_truncate`，默认 `on`，阻断非超级用户。
- `DROP TABLE`：`pg_command_fw.block_drop_table`，默认 `off`，启用后阻断非超级用户。
- `ALTER SYSTEM`：`pg_command_fw.block_alter_system`，默认 `on`，阻断所有人。
- `LOAD`：`pg_command_fw.block_load`，默认 `on`，阻断所有人。
- `COPY ... PROGRAM`：`pg_command_fw.block_copy_program`，默认 `on`，阻断所有人。
- 普通 `COPY`：`pg_command_fw.block_copy`，默认 `off`，启用后阻断非超级用户。
- `pg_read_file()`、`pg_read_binary_file()` 和 `pg_stat_file()`：`pg_command_fw.block_read_file`，默认 `on`，阻断所有人。

部分类别只阻断非超级用户，另一些类别阻断包括超级用户在内的所有人。除非显式列入 `pg_command_fw.blocked_roles`，超级用户只会豁免非超级用户类别。

### 重要 GUC

- `pg_command_fw.enabled`：启用或禁用所有检查
- `pg_command_fw.block_truncate`
- `pg_command_fw.block_drop_table`
- `pg_command_fw.production_schemas`
- `pg_command_fw.block_alter_system`
- `pg_command_fw.block_load`
- `pg_command_fw.block_copy_program`
- `pg_command_fw.block_copy`
- `pg_command_fw.block_read_file`
- `pg_command_fw.blocked_roles`
- `pg_command_fw.hint`
- `pg_command_fw.audit_log_enabled`

设置 `production_schemas` 时，`DROP TABLE` 检查仅限这些模式中显式带模式名的表名；README 说明未限定名称不会通过 `search_path` 解析。

### 审计日志

扩展会在 `command_fw.audit_log` 中记录被拦截的命令。README 记录的列包括：

- timestamp 时间戳
- session 和 current user 名称
- 原始查询文本
- 命令类型
- 目标模式或对象
- 客户端地址
- 命令是否被阻断
- 内部阻断原因

被阻断的审计插入只会尽力完成，因为该行会随被阻断事务回滚；请使用 PostgreSQL 服务器日志作为被阻断事件的权威记录。

### 示例

在生产模式中阻断 `TRUNCATE` 和 `DROP TABLE`：

```sql
ALTER SYSTEM SET pg_command_fw.block_truncate = on;
ALTER SYSTEM SET pg_command_fw.block_drop_table = on;
ALTER SYSTEM SET pg_command_fw.production_schemas = 'public,payments';
ALTER SYSTEM SET pg_command_fw.hint = 'Contact your DBA to request access';
SELECT pg_reload_conf();
```

阻断某个角色执行任何受管命令：

```sql
ALTER SYSTEM SET pg_command_fw.blocked_roles = 'app_deploy';
SELECT pg_reload_conf();
```

在维护会话中临时禁用防火墙：

```sql
SET pg_command_fw.enabled = off;
TRUNCATE big_table;
SET pg_command_fw.enabled = on;
```
