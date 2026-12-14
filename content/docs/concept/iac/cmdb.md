---
title: 元数据库
weight: 216
description: 用 PostgreSQL 保存和查询 Pigsty 清单，验证变量优先级，在静态 YAML 和 CMDB 动态清单之间切换。
icon: fa-solid fa-database
module: [PIGSTY]
categories: [概念]
---

## 概览

Pigsty 默认从 [`pigsty.yml`](/docs/concept/iac/inventory/) 读取部署清单。需要从 SQL 查询配置、按角色授权或对接其他系统时，可以将清单存入 PostgreSQL 的 `pigsty` 模式。Ansible 用 `inventory.sh` 读取动态清单。修改数据库后，下一次读取清单时可见变更。把变更应用到服务器仍需执行对应的剧本。

[`conf/meta.yml`](https://github.com/pgsty/pigsty/blob/main/conf/meta.yml#L52) 为 `pg-meta` 的 `meta` 数据库指定了 `cmdb.sql` 基线。先查目标库是否已有相应对象。使用其他数据库时，在控制节点为它配置一个已核对的 libpq 服务名。

> [!CAUTION] 覆盖范围
> `baseline: cmdb.sql` 会在每次置备 `meta` 库时执行。首次初始化后，应从该库的清单条目中移除 `baseline`，或在更新时 [跳过基线 SQL](/docs/pgsql/config/db/#baseline)。
> `files/cmdb.sql` 会删除并重建 `pigsty` 和 `pglog` 两个模式。`bin/inventory_load` 会替换五张清单表中的数据。`make cmdb` 先导入再切换配置源。日常查询、切换配置源或修复动态清单视图都不需要重新初始化数据库。


--------

## 工作原理

`bin/inventory_load` 将 YAML 声明导入数据库。`bin/inventory_cmdb` 在 Pigsty 目录生成可执行的 `inventory.sh`，并将 `ansible.cfg` 的 `inventory` 指向该脚本。每次读取时，脚本执行 `SELECT text FROM pigsty.inventory`，返回 Ansible 所需的 JSON。

```mermaid
flowchart LR
    yaml["pigsty.yml"] --> load["bin/inventory_load"]
    load --> db[("PostgreSQL")]
    db --> view["pigsty.inventory"]
    view --> script["inventory.sh"]
    script --> ansible["Ansible"]
    yaml --> ansible
```

两种模式没有自动双向同步。可以用 `-i pigsty.yml` 或 `-i ./inventory.sh` 显式指定本次操作的清单。`bin/inventory_conf` 把默认源切回本地文件。


--------

## 数据模型

[`files/cmdb.sql`](https://github.com/pgsty/pigsty/blob/main/files/cmdb.sql) 定义了清单表、查询视图与 [参数基线](/docs/ref/param/)。当前基线含 12 个模块、54 个登记分组、406 个参数。

### 核心数据表

| 表 | 内容 | 主键 |
|:---|:---|:---|
| `pigsty.group` | `all.children` 下的分组 | `cls` |
| `pigsty.host` | 分组与主机 IP 的对应关系 | `(cls, ip)` |
| `pigsty.global_var` | `all.vars` | `key` |
| `pigsty.group_var` | 分组变量 | `(cls, key)` |
| `pigsty.host_var` | 某组内声明的主机变量 | `(cls, ip, key)` |
| `pigsty.default_var` | 参数默认值、类型、层级与说明 | `key` |
| `pigsty.package_map` | 操作系统的软件包别名映射 | `key` |
| `pigsty.job` | 作业记录 | `id` |
{.full-width}

### 表结构详解

`host.ip` 使用 `inet` 类型。同一 IP 可以在不同组中各声明一次。三张变量表的 `value` 列都是 `jsonb`，写入时要保留字符串、布尔值和数值的类型。删除分组会级联删除相关主机关系与变量。

合并同一 IP 的变量时，先应用全局变量，再应用分组变量，最后应用各组内的主机变量。后写入的同名键覆盖先前的值。

1. 分组按 `ansible_group_priority` 从低到高合并，未指定时为 `1`。优先级相同时按 `C` 排序规则下的组名顺序合并。
2. 主机变量按 `pigsty.host.ctime` 和组名合并。当前导入器按声明顺序写入主机关系。旧数据可能有相同的时间戳，此时组名排序靠后的声明优先。

### 核心视图

| 视图 | 用途 |
|:---|:---|
| `pigsty.inventory` | Ansible 动态清单，结果在 `text` 列中 |
| `pigsty.raw_config` | 从声明表重组的 JSON，结果列名为 `jsonb_build_object` |
| `pigsty.global_config` | 显式全局变量与参数默认值 |
| `pigsty.group_config` | 各组的主机和变量 |
| `pigsty.host_config` | 按 IP 汇总的所属组、组变量和主机变量 |
| `pigsty.pg_cluster` | 带有 `pg_cluster` 组变量的 PostgreSQL 集群 |
| `pigsty.pg_instance` | 按 IP 汇总的 PostgreSQL 实例有效配置 |
| `pigsty.pg_database`、`pigsty.pg_users`、`pigsty.pg_service` | 数据库、用户和服务定义 |
| `pigsty.pg_hba`、`pigsty.pgb_hba`、`pigsty.pg_remote` | 认证规则与远程数据库 |
{.full-width}

空清单的 `all.children` 为 `[]`，`_meta.hostvars` 为 `{}`。有分组时，`all.children` 保留兼容用的 `meta` 子组。没有主机的组返回 `"hosts": []`。

`pg_instance.ins` 由生效的 `pg_cluster` 和 `pg_seq` 组成。`role`、`offline_query`、`weight` 和 `upstream` 也来自合并结果。`instance` 只保存所选成员关系下的原始主机变量。例如，同一 IP 在 PostgreSQL 组中声明 `pg_seq: 3`，随后在另一组中声明 `pg_seq: 2`，查询可能得到 `seq = 2` 和 `instance->>'pg_seq' = '3'`。


--------

## 工具脚本

### inventory_load

[`bin/inventory_load`](https://github.com/pgsty/pigsty/blob/main/bin/inventory_load) 使用 Python 3、PyYAML 和 psycopg2。它读取 `all.vars` 及 `all.children` 下各组的 `vars` 和 `hosts`。主机使用 IP 地址，空组也要写 `hosts: {}`。有嵌套子组、主机别名或其他清单插件时，先在独立库验证导入结果。

- `-p` 指定 YAML 文件，默认读取 `$PIGSTY_HOME/pigsty.yml`。未设置 `PIGSTY_HOME` 时使用 `~/pigsty`。
- `-d` 指定连接串。省略时读取 `METADB_URL`，未设置时交给 libpq 选择默认连接。脚本会打印连接串，请使用不含口令的服务名。
- `-n` 只参与命令行解析，不能隔离清单。同一库中的多次导入会相互覆盖。

脚本先解析 YAML，再在一个事务中清空并重载 `group`、`host`、`global_var`、`group_var`、`host_var`。提交后，若有可用的操作系统变量文件，脚本会另开连接更新 `default_var` 中的平台默认值和 `package_map`。检查日志中的跳过和警告信息，这一步失败时已提交的清单仍会保留。

### inventory_cmdb

[`bin/inventory_cmdb`](https://github.com/pgsty/pigsty/blob/main/bin/inventory_cmdb) 生成 `inventory.sh` 时写入当时的 `METADB_URL`，未设置时使用 `service=meta`。之后变更环境变量，需要再次执行脚本才能更新连接目标。生成的文件权限是 `0755`，请使用简短的 `service=服务名`，将认证信息留在受保护的 libpq 配置中。

### inventory_conf

[`bin/inventory_conf`](https://github.com/pgsty/pigsty/blob/main/bin/inventory_conf) 把 `ansible.cfg` 的默认清单改回 `pigsty.yml`。数据库内容和 `inventory.sh` 均会保留，本地 YAML 也会保留原来的内容。


--------

## 使用流程

### 首次启用 CMDB

以下命令在控制节点的 Pigsty 目录中执行。将 `cmdb_review` 替换为已配置的 libpq 服务名。先核实目标数据库、用户、服务器和已有对象。通过 Unix 套接字连接时，`inet_server_addr()` 为空。

```bash
cd ~/pigsty
export PIGSTY_HOME="$PWD"
export METADB_URL='service=cmdb_review'
psql -Xw -v ON_ERROR_STOP=1 -d "$METADB_URL" -c "
  SELECT current_database(), current_user, inet_server_addr(), current_setting('port'),
         to_regnamespace('pigsty'), to_regnamespace('pglog'), to_regclass('pigsty.inventory')"
```

**仅限两个模式都不存在的专用空库**，用基线初始化。已经通过 `baseline: cmdb.sql` 建库的环境跳过此步。

```bash
psql -Xw -1 -v ON_ERROR_STOP=1 -d "$METADB_URL" -f files/cmdb.sql
```

旧库遇到空清单或空分组问题时，先在副本上按 [CMDB 视图迁移说明](https://github.com/pgsty/pigsty/tree/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/migration/cmdb-inventory) 保存回滚 SQL、检查自定义条件、迁移并核对清单。该迁移只更新 `pigsty.inventory` 视图，其他视图仍保留原定义。

**首次导入前**，先备份已有数据，确认五张清单表可以替换。数据库中已有要使用的清单时跳过导入。对照静态清单的分组和主机数，检查导入日志。

```bash
ansible-inventory -i pigsty.yml --graph
bin/inventory_load -p "$PIGSTY_HOME/pigsty.yml" -d "$METADB_URL"
psql -Xw -v ON_ERROR_STOP=1 -d "$METADB_URL" -c "
  SELECT g.cls, count(h.ip) AS hosts
  FROM pigsty.group g LEFT JOIN pigsty.host h USING (cls)
  GROUP BY g.cls ORDER BY g.cls"
```

**切换并验证**。两个切换脚本都会编辑 `ansible.cfg`。若对它或 `inventory.sh` 做过定制，请先保存副本。确认 Ansible 读取的是本目录的配置，检查分组和实际限制范围。以下示例使用 `pg-meta`。

```bash
bin/inventory_cmdb
ansible --version
ansible-inventory -i ./inventory.sh --graph
ansible-inventory --graph
ansible all -l pg-meta --list-hosts
```

### 查询配置

只查询需要的字段。完整的 `pigsty.inventory`、`pg_users` 和变量值可能包含凭据。

```sql
SELECT cls, ins, ip, seq, role, offline_query, weight, upstream
FROM pigsty.pg_instance ORDER BY cls, seq;
SELECT cls, datname, owner, encoding FROM pigsty.pg_database;
SELECT cls, name, login, superuser FROM pigsty.pg_users;
SELECT ip, groups, vars->>'pg_seq' AS pg_seq FROM pigsty.host_config;
```

### 修改配置

下面的事务演示如何预览一个分组变量的变更。示例默认回滚，执行前请核实组名、已有值和主机级覆盖。

```sql
BEGIN;
INSERT INTO pigsty.group_var (cls, key, value)
VALUES ('pg-meta', 'pg_weight', '80'::jsonb)
ON CONFLICT (cls, key) DO UPDATE
SET value = EXCLUDED.value, mtime = now();
SELECT ins, weight FROM pigsty.pg_instance WHERE cls = 'pg-meta';
ROLLBACK;
```

### 切换回静态配置

先确认本地 YAML 包含需要保留的变更，再切换并复核。

```bash
ansible-inventory -i pigsty.yml --graph
bin/inventory_conf
ansible-inventory --graph
```


--------

## 高级用法

### 配置导出

以下命令将声明导出到私有临时目录。`raw_config` 重建的 JSON 不保留 YAML 注释、锚点和原始声明顺序，空组或未定义的变量也可能表示为 `null`。保留源 YAML 和数据库备份，多组主机尤其要核对覆盖顺序。`ansible-inventory --list` 提供合并后的运行视图，也可能包含凭据。

```bash
umask 077
saved=$(mktemp -d)
psql -XqAtw -v ON_ERROR_STOP=1 -d "$METADB_URL" \
  -c 'SELECT jsonb_pretty(jsonb_build_object) FROM pigsty.raw_config' > "$saved/declarations.json"
```

### 配置审计

`mtime` 可帮助定位写入时间。直接更新变量时需显式维护这个字段。重新导入会替换记录和时间戳。若要追溯操作者和历次变更，请另外保存变更记录。

```sql
SELECT cls, key, mtime FROM pigsty.group_var ORDER BY mtime DESC LIMIT 10;
```

### 与外部系统集成

为报表或外部系统建立只包含必要列的视图，并按 [最小权限](/docs/concept/sec/ac/) 授权。写入方应在事务中验证清单变更，避免与全量导入并发。


--------

## 注意事项

- 保留独立于元数据库的可用静态清单。维护或恢复 CMDB 所在集群之前，先用 `-i pigsty.yml` 和 `--list-hosts` 核对目标。
- 保护导出文件、连接配置和备份。排查故障时优先使用 `--graph` 和 `--list-hosts`。
- 动态清单脚本需要在执行 Ansible 的环境中找到 `psql` 和相应的 libpq 服务配置。


--------

## 小结

| 目的 | 操作 |
|:---|:---|
| 从 YAML 全量导入 | `bin/inventory_load` |
| 默认读取动态清单 | `bin/inventory_cmdb` |
| 仅本次读取静态清单 | `-i pigsty.yml` |
| 恢复默认读取 YAML | `bin/inventory_conf` |
{.full-width}
