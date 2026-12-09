---
title: "pg_plan_guard"
linkTitle: "pg_plan_guard"
description: "捕获 PostgreSQL 查询计划基线并检测计划变化"
weight: 6100
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Manuelreyesbravo/pg_plan_guard">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">Manuelreyesbravo/pg_plan_guard</div>
    <div class="ext-card__desc">https://github.com/Manuelreyesbravo/pg_plan_guard</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_plan_guard-1.2.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_plan_guard-1.2.0.tar.gz</div>
    <div class="ext-card__desc">pg_plan_guard-1.2.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_plan_guard`**](/ext/e/pg_plan_guard) | `1.2.0` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang plpgsql" href="/ext/language#plpgsql">PLpgSQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6100  | [**`pg_plan_guard`**](/ext/e/pg_plan_guard) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `plan_guard` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_hint_plan`](/ext/e/pg_hint_plan) [`plan_filter`](/ext/e/plan_filter) [`pg_qualstats`](/ext/e/pg_qualstats) [`auto_explain`](/ext/e/auto_explain) [`pg_show_plans`](/ext/e/pg_show_plans) [`pg_overexplain`](/ext/e/pg_overexplain) [`pg_plan_advice`](/ext/e/pg_plan_advice) [`pg_stash_advice`](/ext/e/pg_stash_advice) [`pg_living_assertions`](/ext/e/pg_living_assertions) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Plan capture uses the PG19 pg_plan_advice library.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "19" >}} | `pg_plan_guard` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "19" >}} | `pg_plan_guard_$v` | `postgresql$v-contrib` |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "19" >}} | `postgresql-$v-pg-plan-guard` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm pigsty 1.2.0 33.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm pigsty 1.2.0 33.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm pigsty 1.2.0 33.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm pigsty 1.2.0 33.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb pigsty 1.2.0 24.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb pigsty 1.2.0 24.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_plan_guard` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_plan_guard         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_plan_guard` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_plan_guard
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_plan_guard -v 19  # PG 19
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_plan_guard_19       # PG 19
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-plan-guard   # PG 19
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_plan_guard";
```

## 用法

来源：

- [CHANGELOG 1.2.0](https://github.com/Manuelreyesbravo/pg_plan_guard/blob/v1.2.0/CHANGELOG.md)
- [pg_plan_guard--1.1.12--1.2.0.sql](https://github.com/Manuelreyesbravo/pg_plan_guard/blob/v1.2.0/pg_plan_guard--1.1.12--1.2.0.sql)
- [README.md](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/README.md)
- [pg_plan_guard.control](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/pg_plan_guard.control)
- [CHANGELOG.md](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/CHANGELOG.md)
- [pg_plan_guard--1.1.10--1.1.11.sql](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/pg_plan_guard--1.1.10--1.1.11.sql)
- [pg_plan_guard--1.1.11--1.1.12.sql](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/pg_plan_guard--1.1.11--1.1.12.sql)

`pg_plan_guard` 1.1.12 保存认可的 PostgreSQL 19 计划 advice，在重新规划已有查询时检测变化。计划捕获会加载 PostgreSQL 19 的 contrib 库 `pg_plan_advice`。普通监控角色执行捕获时，需要先通过 `shared_preload_libraries` 预加载该库。

### 核心用法

```sql
LOAD 'pg_plan_advice';
CREATE EXTENSION pg_plan_guard;

SELECT plan_guard.capture(
    'semantic_search',
    'SELECT id FROM docs ORDER BY embedding <=> ''[1,2,3]'' LIMIT 10',
    'must use the vector index'
);

SELECT * FROM plan_guard.verify();
SELECT * FROM plan_guard.status WHERE state <> 'ok';
```

### 运行边界

`plan_guard.capture()` 保存查询、advice、作者和搜索路径。`plan_guard.verify()` 重新规划，`plan_guard.status` 提供状态；`plan_guard.drift_log` 记录状态转换并拒绝修改。规划在只读且回滚的子事务中以记录的作者身份执行，检查角色须有权切换到该身份。1.1.7 之前的基线没有作者记录，必须重新捕获，否则返回错误。安装会拒绝使用由无关普通角色预先创建的模式。规划可能调用函数，因此仍须只保存可信 SQL 并审查基线。`plan_guard.watch()` 可选使用 `pg_living_assertions` 0.5.6 或更高版本，普通捕获和验证不依赖它。`plan_guard.sync_stash()` 额外要求预加载 `pg_stash_advice`、重启并配置 stash。Apache-2.0 从 1.1.3 开始适用。

### 1.1.9 的角色隔离

1.1.9 在需要角色隔离时，通过作者拥有的临时 `SECURITY DEFINER` 函数规划已保存的 SQL。规划器求值的函数不能再通过重置角色或会话授权取回执行者身份。临时函数在只读规划子事务中创建并回滚。需要该执行环境时，作者须拥有数据库的 `TEMP` 权限，执行者须有权代理作者；权限不足会记录为基线错误。这修复了 1.1.7/1.1.8 中重置角色的逃逸路径，但保存的 SQL 仍须可信。

### 1.1.11 兼容性与依赖

1.1.11 在 PostgreSQL 18 及更早版本拒绝 `CREATE EXTENSION`，因为 `pg_plan_advice` 仅在 PostgreSQL 19 提供。PGXN META 元数据将 `pg_plan_advice` 视为必需依赖，将 `pg_living_assertions` 作为 `watch()` 的可选依赖。`sync_stash()` 在扩展安装模式中解析 `pg_stash_advice`；若该伴随扩展不存在，会把操作记录为失败。当前 SQL 版本为 1.1.12；替换文件后遵循提供的升级路径并重新连接。

### 1.1.10 的 Watch 权限

1.1.10 撤销 `PUBLIC` 对 `plan_guard.watch()` 的执行权限，应仅向允许登记监控任务的可信运维角色显式授权。1.1.9 的作者身份隔离、数据库 TEMP 权限及代理作者角色要求仍然有效。

### 当前兼容性

1.1.12 更新文档及已测试的兼容性，不改变 SQL 对象。上游记录的范围为 PostgreSQL 19.0。提供的 1.1.11 至 1.1.12 SQL 升级只推进扩展版本，上述角色权限与依赖要求继续适用。

### 升级到 1.2.0

上游 1.2.0 的 `capture()` 支持参数化语句，`verify()` 检查其通用计划。应用使用预备语句时，请用应用实际提交的参数化形式采集计划。

```sql
ALTER EXTENSION pg_plan_guard UPDATE TO '1.2.0';
```
