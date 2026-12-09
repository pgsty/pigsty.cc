---
title: "login_hook"
linkTitle: "login_hook"
description: "在用户登陆时执行login_hook.login()函数"
weight: 7360
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/splendiddata/login_hook">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">splendiddata/login_hook</div>
    <div class="ext-card__desc">https://github.com/splendiddata/login_hook</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/login_hook-1.9.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">login_hook-1.9.tar.gz</div>
    <div class="ext-card__desc">login_hook-1.9.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`login_hook`**](/ext/e/login_hook) | `1.9` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license gpl30" href="/ext/license#gpl30">GPL-3.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7360  | [**`login_hook`**](/ext/e/login_hook) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `login_hook` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_session_jwt`](/ext/e/pg_session_jwt) [`pg_oidc_validator`](/ext/e/pg_oidc_validator) [`pgjwt`](/ext/e/pgjwt) [`oidc_validator`](/ext/e/oidc_validator) [`pg_auth_mon`](/ext/e/pg_auth_mon) [`auth_delay`](/ext/e/auth_delay) [`set_user`](/ext/e/set_user) [`pgsodium`](/ext/e/pgsodium) [`sslinfo`](/ext/e/sslinfo) [`sslutils`](/ext/e/sslutils) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.9` | {{< pgvers "19,18,17,16,15" >}} | `login_hook` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.9` | {{< pgvers "19,18,17,16,15" >}} | `login_hook_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.9` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-login-hook` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.9 1 | AVAIL PGDG 1.9 6 | AVAIL PGDG 1.9 7 | AVAIL PGDG 1.9 7 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.9 1 | AVAIL PGDG 1.9 6 | AVAIL PGDG 1.9 7 | AVAIL PGDG 1.9 7 |
| el9.x86_64 | AVAIL PGDG 1.9 4 | AVAIL PIGSTY 1.9 1 | AVAIL PGDG 1.9 11 | AVAIL PGDG 1.9 12 | AVAIL PGDG 1.9 12 |
| el9.aarch64 | AVAIL PGDG 1.9 4 | AVAIL PIGSTY 1.9 1 | AVAIL PGDG 1.9 11 | AVAIL PGDG 1.9 12 | AVAIL PGDG 1.9 12 |
| el10.x86_64 | AVAIL PGDG 1.9 4 | AVAIL PIGSTY 1.9 1 | AVAIL PGDG 1.9 10 | AVAIL PGDG 1.9 10 | AVAIL PGDG 1.9 10 |
| el10.aarch64 | AVAIL PGDG 1.9 4 | AVAIL PIGSTY 1.9 1 | AVAIL PGDG 1.9 10 | AVAIL PGDG 1.9 10 | AVAIL PGDG 1.9 10 |
| d12.x86_64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| d12.aarch64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| d13.x86_64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| d13.aarch64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| u22.x86_64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| u22.aarch64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| u24.x86_64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| u24.aarch64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| u26.x86_64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
| u26.aarch64 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 | AVAIL PIGSTY 1.9 1 |
@ el9.x86_64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel9.9.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/login_hook_19-1.9-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel9.8.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/login_hook_19-1.9-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel9.7.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/login_hook_19-1.9-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 login_hook_19 login_hook_19-1.9-1PGSTY.el9.x86_64.rpm pigsty 1.9 27.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/login_hook_19-1.9-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel9.9.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/login_hook_19-1.9-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel9.8.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/login_hook_19-1.9-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel9.7.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/login_hook_19-1.9-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 login_hook_19 login_hook_19-1.9-1PGSTY.el9.aarch64.rpm pigsty 1.9 26.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/login_hook_19-1.9-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel10.3.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/login_hook_19-1.9-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel10.2.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/login_hook_19-1.9-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel10.1.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/login_hook_19-1.9-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 login_hook_19 login_hook_19-1.9-1PGSTY.el10.x86_64.rpm pigsty 1.9 26.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/login_hook_19-1.9-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel10.3.aarch64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/login_hook_19-1.9-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel10.2.aarch64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/login_hook_19-1.9-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 login_hook_19 login_hook_19-1.9-2PGDG.rhel10.1.aarch64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/login_hook_19-1.9-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 login_hook_19 login_hook_19-1.9-1PGSTY.el10.aarch64.rpm pigsty 1.9 26.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/login_hook_19-1.9-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~bookworm_amd64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~bookworm_arm64.deb pigsty 1.9 26.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~trixie_amd64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~trixie_arm64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~jammy_amd64.deb pigsty 1.9 28.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~jammy_arm64.deb pigsty 1.9 28.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~noble_amd64.deb pigsty 1.9 28.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~noble_arm64.deb pigsty 1.9 27.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~resolute_amd64.deb pigsty 1.9 28.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-login-hook postgresql-19-login-hook_1.9-1PGSTY~resolute_arm64.deb pigsty 1.9 27.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-19-login-hook_1.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 login_hook_18 login_hook_18-1.9-1PGSTY.el8.x86_64.rpm pigsty 1.9 26.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/login_hook_18-1.9-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 login_hook_18 login_hook_18-1.9-1PGSTY.el8.aarch64.rpm pigsty 1.9 26.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/login_hook_18-1.9-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 login_hook_18 login_hook_18-1.9-1PGSTY.el9.x86_64.rpm pigsty 1.9 27.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/login_hook_18-1.9-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 login_hook_18 login_hook_18-1.9-1PGSTY.el9.aarch64.rpm pigsty 1.9 26.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/login_hook_18-1.9-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 login_hook_18 login_hook_18-1.9-1PGSTY.el10.x86_64.rpm pigsty 1.9 26.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/login_hook_18-1.9-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 login_hook_18 login_hook_18-1.9-1PGSTY.el10.aarch64.rpm pigsty 1.9 26.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/login_hook_18-1.9-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~bookworm_amd64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~bookworm_arm64.deb pigsty 1.9 26.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~trixie_amd64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~trixie_arm64.deb pigsty 1.9 26.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~jammy_amd64.deb pigsty 1.9 28.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~jammy_arm64.deb pigsty 1.9 28.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~noble_amd64.deb pigsty 1.9 28.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~noble_arm64.deb pigsty 1.9 27.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~resolute_amd64.deb pigsty 1.9 28.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-login-hook postgresql-18-login-hook_1.9-1PGSTY~resolute_arm64.deb pigsty 1.9 27.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-18-login-hook_1.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel8.10.x86_64.rpm pgdg 1.9 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/login_hook_17-1.9-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 login_hook_17 login_hook_17-1.9-1PGSTY.el8.x86_64.rpm pigsty 1.9 26.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/login_hook_17-1.9-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel8.10.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/login_hook_17-1.9-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel8.10.x86_64.rpm pgdg 1.8 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/login_hook_17-1.8-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 login_hook_17 login_hook_17-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/login_hook_17-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 login_hook_17 login_hook_17-1.6-1PGDG.rhel8.x86_64.rpm pgdg 1.6 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/login_hook_17-1.6-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel8.10.aarch64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/login_hook_17-1.9-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 login_hook_17 login_hook_17-1.9-1PGSTY.el8.aarch64.rpm pigsty 1.9 26.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/login_hook_17-1.9-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel8.10.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/login_hook_17-1.9-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel8.10.aarch64.rpm pgdg 1.8 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/login_hook_17-1.8-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 login_hook_17 login_hook_17-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/login_hook_17-1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 login_hook_17 login_hook_17-1.6-1PGDG.rhel8.aarch64.rpm pgdg 1.6 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/login_hook_17-1.6-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel9.9.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.9-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel9.8.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.9-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel9.7.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.9-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.9-1PGSTY.el9.x86_64.rpm pigsty 1.9 27.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/login_hook_17-1.9-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel9.8.x86_64.rpm pgdg 1.9 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.9-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel9.7.x86_64.rpm pgdg 1.9 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.9-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.8 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel9.7.x86_64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.8-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 login_hook_17 login_hook_17-1.6-1PGDG.rhel9.x86_64.rpm pgdg 1.6 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/login_hook_17-1.6-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel9.9.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.9-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel9.8.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.9-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel9.7.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.9-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.9-1PGSTY.el9.aarch64.rpm pigsty 1.9 26.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/login_hook_17-1.9-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel9.8.aarch64.rpm pgdg 1.9 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.9-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel9.7.aarch64.rpm pgdg 1.9 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.9-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.8 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel9.7.aarch64.rpm pgdg 1.8 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.8-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 login_hook_17 login_hook_17-1.6-1PGDG.rhel9.aarch64.rpm pgdg 1.6 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/login_hook_17-1.6-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel10.3.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.9-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel10.2.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.9-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel10.1.x86_64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.9-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.9-1PGSTY.el10.x86_64.rpm pigsty 1.9 26.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/login_hook_17-1.9-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel10.2.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.9-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel10.1.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.9-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.8 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel10.1.x86_64.rpm pgdg 1.8 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.8-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 login_hook_17 login_hook_17-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 18.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/login_hook_17-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel10.3.aarch64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.9-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel10.2.aarch64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.9-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.9-2PGDG.rhel10.1.aarch64.rpm pgdg 1.9 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.9-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.9-1PGSTY.el10.aarch64.rpm pigsty 1.9 26.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/login_hook_17-1.9-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel10.2.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.9-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.9-1PGDG.rhel10.1.aarch64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.9-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.8 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.8-3PGDG.rhel10.1.aarch64.rpm pgdg 1.8 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.8-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 login_hook_17 login_hook_17-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 18.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/login_hook_17-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~bookworm_amd64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~bookworm_arm64.deb pigsty 1.9 26.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~trixie_amd64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~trixie_arm64.deb pigsty 1.9 27.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~jammy_amd64.deb pigsty 1.9 29.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~jammy_arm64.deb pigsty 1.9 28.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~noble_amd64.deb pigsty 1.9 28.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~noble_arm64.deb pigsty 1.9 27.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~resolute_amd64.deb pigsty 1.9 28.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-login-hook postgresql-17-login-hook_1.9-1PGSTY~resolute_arm64.deb pigsty 1.9 27.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-17-login-hook_1.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel8.10.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/login_hook_16-1.9-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 login_hook_16 login_hook_16-1.9-1PGSTY.el8.x86_64.rpm pigsty 1.9 25.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/login_hook_16-1.9-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel8.10.x86_64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/login_hook_16-1.9-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel8.10.x86_64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/login_hook_16-1.8-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 login_hook_16 login_hook_16-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/login_hook_16-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 login_hook_16 login_hook_16-1.6-1PGDG.rhel8.x86_64.rpm pgdg 1.6 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/login_hook_16-1.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 login_hook_16 login_hook_16-1.5-1PGDG.rhel8.x86_64.rpm pgdg 1.5 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/login_hook_16-1.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel8.10.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/login_hook_16-1.9-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 login_hook_16 login_hook_16-1.9-1PGSTY.el8.aarch64.rpm pigsty 1.9 25.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/login_hook_16-1.9-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel8.10.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/login_hook_16-1.9-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel8.10.aarch64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/login_hook_16-1.8-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 login_hook_16 login_hook_16-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/login_hook_16-1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 login_hook_16 login_hook_16-1.6-1PGDG.rhel8.aarch64.rpm pgdg 1.6 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/login_hook_16-1.6-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 login_hook_16 login_hook_16-1.5-1PGDG.rhel8.aarch64.rpm pgdg 1.5 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/login_hook_16-1.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel9.9.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.9-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel9.8.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.9-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel9.7.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.9-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.9-1PGSTY.el9.x86_64.rpm pigsty 1.9 26.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/login_hook_16-1.9-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel9.8.x86_64.rpm pgdg 1.9 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.9-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel9.7.x86_64.rpm pgdg 1.9 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.9-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.8 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel9.7.x86_64.rpm pgdg 1.8 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.8-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.6-1PGDG.rhel9.x86_64.rpm pgdg 1.6 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 login_hook_16 login_hook_16-1.5-1PGDG.rhel9.x86_64.rpm pgdg 1.5 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/login_hook_16-1.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel9.9.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.9-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel9.8.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.9-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel9.7.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.9-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.9-1PGSTY.el9.aarch64.rpm pigsty 1.9 26.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/login_hook_16-1.9-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel9.8.aarch64.rpm pgdg 1.9 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.9-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel9.7.aarch64.rpm pgdg 1.9 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.9-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.8 18.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel9.7.aarch64.rpm pgdg 1.8 18.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.8-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.6-1PGDG.rhel9.aarch64.rpm pgdg 1.6 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.6-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 login_hook_16 login_hook_16-1.5-1PGDG.rhel9.aarch64.rpm pgdg 1.5 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/login_hook_16-1.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel10.3.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.9-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel10.2.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.9-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel10.1.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.9-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.9-1PGSTY.el10.x86_64.rpm pigsty 1.9 26.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/login_hook_16-1.9-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel10.2.x86_64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.9-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel10.1.x86_64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.9-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.8 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel10.1.x86_64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.8-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 login_hook_16 login_hook_16-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/login_hook_16-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel10.3.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.9-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel10.2.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.9-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.9-2PGDG.rhel10.1.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.9-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.9-1PGSTY.el10.aarch64.rpm pigsty 1.9 26.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/login_hook_16-1.9-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel10.2.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.9-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.9-1PGDG.rhel10.1.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.9-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.8-3PGDG.rhel10.1.aarch64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.8-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 login_hook_16 login_hook_16-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/login_hook_16-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~bookworm_amd64.deb pigsty 1.9 26.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~bookworm_arm64.deb pigsty 1.9 26.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~trixie_amd64.deb pigsty 1.9 26.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~trixie_arm64.deb pigsty 1.9 26.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~jammy_amd64.deb pigsty 1.9 28.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~jammy_arm64.deb pigsty 1.9 28.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~noble_amd64.deb pigsty 1.9 27.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~noble_arm64.deb pigsty 1.9 27.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~resolute_amd64.deb pigsty 1.9 27.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-login-hook postgresql-16-login-hook_1.9-1PGSTY~resolute_arm64.deb pigsty 1.9 27.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-16-login-hook_1.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel8.10.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/login_hook_15-1.9-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 login_hook_15 login_hook_15-1.9-1PGSTY.el8.x86_64.rpm pigsty 1.9 25.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/login_hook_15-1.9-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel8.10.x86_64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/login_hook_15-1.9-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel8.10.x86_64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/login_hook_15-1.8-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 login_hook_15 login_hook_15-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/login_hook_15-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 login_hook_15 login_hook_15-1.6-1PGDG.rhel8.x86_64.rpm pgdg 1.6 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/login_hook_15-1.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 login_hook_15 login_hook_15-1.5-1PGDG.rhel8.x86_64.rpm pgdg 1.5 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/login_hook_15-1.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel8.10.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/login_hook_15-1.9-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 login_hook_15 login_hook_15-1.9-1PGSTY.el8.aarch64.rpm pigsty 1.9 25.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/login_hook_15-1.9-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel8.10.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/login_hook_15-1.9-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel8.10.aarch64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/login_hook_15-1.8-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 login_hook_15 login_hook_15-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/login_hook_15-1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 login_hook_15 login_hook_15-1.6-1PGDG.rhel8.aarch64.rpm pgdg 1.6 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/login_hook_15-1.6-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 login_hook_15 login_hook_15-1.5-1PGDG.rhel8.aarch64.rpm pgdg 1.5 16.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/login_hook_15-1.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel9.9.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.9-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel9.8.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.9-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel9.7.x86_64.rpm pgdg 1.9 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.9-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.9-1PGSTY.el9.x86_64.rpm pigsty 1.9 26.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/login_hook_15-1.9-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel9.8.x86_64.rpm pgdg 1.9 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.9-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel9.7.x86_64.rpm pgdg 1.9 19.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.9-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.8 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel9.7.x86_64.rpm pgdg 1.8 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.8-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.6-1PGDG.rhel9.x86_64.rpm pgdg 1.6 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 login_hook_15 login_hook_15-1.5-1PGDG.rhel9.x86_64.rpm pgdg 1.5 16.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/login_hook_15-1.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel9.9.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.9-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel9.8.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.9-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel9.7.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.9-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.9-1PGSTY.el9.aarch64.rpm pigsty 1.9 26.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/login_hook_15-1.9-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel9.8.aarch64.rpm pgdg 1.9 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.9-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel9.7.aarch64.rpm pgdg 1.9 19.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.9-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.8 18.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel9.7.aarch64.rpm pgdg 1.8 18.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.8-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.6-1PGDG.rhel9.aarch64.rpm pgdg 1.6 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.6-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 login_hook_15 login_hook_15-1.5-1PGDG.rhel9.aarch64.rpm pgdg 1.5 16.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/login_hook_15-1.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel10.3.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.9-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel10.2.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.9-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel10.1.x86_64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.9-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.9-1PGSTY.el10.x86_64.rpm pigsty 1.9 26.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/login_hook_15-1.9-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel10.2.x86_64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.9-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel10.1.x86_64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.9-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel10.1.x86_64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.8-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 login_hook_15 login_hook_15-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/login_hook_15-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel10.3.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.9-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel10.2.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.9-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.9-2PGDG.rhel10.1.aarch64.rpm pgdg 1.9 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.9-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.9-1PGSTY.el10.aarch64.rpm pigsty 1.9 26.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/login_hook_15-1.9-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel10.2.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.9-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.9-1PGDG.rhel10.1.aarch64.rpm pgdg 1.9 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.9-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.8-3PGDG.rhel10.1.aarch64.rpm pgdg 1.8 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.8-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 login_hook_15 login_hook_15-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/login_hook_15-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~bookworm_amd64.deb pigsty 1.9 26.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~bookworm_arm64.deb pigsty 1.9 26.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~trixie_amd64.deb pigsty 1.9 26.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~trixie_arm64.deb pigsty 1.9 26.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~jammy_amd64.deb pigsty 1.9 28.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~jammy_arm64.deb pigsty 1.9 28.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~noble_amd64.deb pigsty 1.9 27.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~noble_arm64.deb pigsty 1.9 27.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~resolute_amd64.deb pigsty 1.9 27.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-login-hook postgresql-15-login-hook_1.9-1PGSTY~resolute_arm64.deb pigsty 1.9 27.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/l/login-hook/postgresql-15-login-hook_1.9-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `login_hook` 扩展的 RPM / DEB 包：

```bash
pig build pkg login_hook         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `login_hook` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install login_hook
```

```bash {tab="pig" value="pig"}
pig ext install -y login_hook -v 19  # PG 19
pig ext install -y login_hook -v 18  # PG 18
pig ext install -y login_hook -v 17  # PG 17
pig ext install -y login_hook -v 16  # PG 16
pig ext install -y login_hook -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y login_hook_19       # PG 19
dnf install -y login_hook_18       # PG 18
dnf install -y login_hook_17       # PG 17
dnf install -y login_hook_16       # PG 16
dnf install -y login_hook_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-login-hook   # PG 19
apt install -y postgresql-18-login-hook   # PG 18
apt install -y postgresql-17-login-hook   # PG 17
apt install -y postgresql-16-login-hook   # PG 16
apt install -y postgresql-15-login-hook   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "login_hook";
```

## 用法

来源：

- [官方 README](https://github.com/splendiddata/login_hook)
- [1.7 至 1.8 迁移 SQL](https://github.com/splendiddata/login_hook/blob/master/login_hook--1.7--1.8.sql)
- [扩展控制文件](https://github.com/splendiddata/login_hook/blob/master/login_hook.control)

`login_hook` 1.8 允许在用户登录数据库时执行自定义 PL/pgSQL 代码。对于 PostgreSQL 17 及以上版本，如果需求允许，应优先使用原生登录事件触发器。

```sql
CREATE EXTENSION login_hook;
```

### 配置

添加到 `postgresql.conf`：

```ini
session_preload_libraries = 'login_hook'
```

### 创建登录函数

定义一个 `login_hook.login()` 函数，该函数将在每次登录时执行：

```sql
CREATE OR REPLACE FUNCTION login_hook.login() RETURNS VOID LANGUAGE PLPGSQL AS $$
BEGIN
    IF NOT login_hook.is_executing_login_hook() THEN
        RAISE EXCEPTION 'Should only be invoked by login_hook';
    END IF;

    -- 你的登录逻辑：
    RAISE NOTICE 'Hello %', current_user;

EXCEPTION
    WHEN OTHERS THEN
        RAISE LOG 'Error in login_hook.login(): %', SQLERRM;
END
$$;
GRANT EXECUTE ON FUNCTION login_hook.login() TO PUBLIC;
```

需要 `PUBLIC` 授权，因为该函数会为每个连接用户运行。

### 函数

| 函数 | 返回类型 | 描述 |
|----------|---------|-------------|
| `login_hook.is_executing_login_hook()` | `boolean` | 仅在登录钩子执行期间调用时返回 true |
| `login_hook.get_login_hook_version()` | `text` | 返回 login_hook 的编译版本 |
| `login_hook.login()` | `void` | 用户提供的在登录时执行的函数 |
{.wide .expand}

### 重要说明

- 该函数不会在后台进程或恢复模式期间被调用
- 在函数内部处理所有异常 —— 失败将阻止普通用户登录
- 超级用户在函数失败时会收到警告但仍可登录
- 对于 PostgreSQL 17+，可考虑使用原生登录事件触发器
