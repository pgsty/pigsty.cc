---
title: pgtde
weight: 480
description: Percona PostgreSQL 内核，提供透明数据加密 (pg_tde) 能力
icon: fa-solid fa-lock
categories: [参考]
---

`pgtde` 配置模板（`conf/fork/pgtde.yml`，可通过 `-c pgtde` 或 `-c fork/pgtde` 选择）使用 Percona PostgreSQL 数据库内核，提供透明数据加密 (Transparent Data Encryption, TDE) 能力。


--------

## 配置概览

- 配置名称： `pgtde`（显式路径：`fork/pgtde`）
- 节点数量： 单节点
- 配置说明：Percona PostgreSQL 透明数据加密配置
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)

启用方式：

```bash
./configure -c pgtde [-i <primary_ip>]
```


--------

## 配置内容

源文件地址：[`pigsty/conf/fork/pgtde.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgtde.yml)

{{< include file="yaml/fork/pgtde.yml" code=true lang="yaml" >}}


--------

## 配置解读

`pgtde` 模板设置 `pg_mode: pgtde` 并安装 `pgtde` 包别名。Pigsty 会将私有
FHS 前缀 `/usr/pgtde-$v`（按大版本取 `/usr/pgtde-19` 或 `/usr/pgtde-18`）链接到稳定
入口 `/usr/pgsql`。

**关键特性**：
- **透明数据加密**：数据在磁盘上自动加密，对应用透明
- **密钥管理**：支持本地密钥和外部密钥管理系统 (KMS)
- **表级加密**：可选择性加密敏感表
- **完整兼容**：与原生 PostgreSQL 完全兼容

**适用场景**：
- 需要满足数据安全合规要求（如 PCI-DSS、HIPAA）
- 存储敏感数据（如个人信息、金融数据）
- 需要静态数据加密的场景
- 对数据安全有严格要求的企业环境

**使用方法**（pg_tde 2.x，参见 [**密钥管理函数**](https://docs.percona.com/pg-tde/functions.html)）：

```sql
CREATE EXTENSION pg_tde;

SELECT pg_tde_add_database_key_provider_file(
    'local-file',
    '/secure/path/pg_tde_keys'
);
SELECT pg_tde_create_key_using_database_key_provider('app-principal-key', 'local-file');
SELECT pg_tde_set_key_using_database_key_provider('app-principal-key', 'local-file');

-- 创建加密表
CREATE TABLE sensitive_data (
    id SERIAL PRIMARY KEY,
    ssn VARCHAR(11)
) USING tde_heap;

-- 或对现有表启用加密
ALTER TABLE existing_table SET ACCESS METHOD tde_heap;
```

**注意事项**：
- `fork/pgtde` 默认安装 Percona Server for PostgreSQL 19.0.1（PG19，`pg_tde` 2.3）。需要 PG18 时使用 `./configure -c fork/pgtde -v 18`；在 EL8 上请选择 PG18。内核与 contrib 安装在 `/usr/pgtde-$v`，模板通过 `pgsql` 仓库获取配套包。
- 启用 WAL 加密时，请先保护备份仓库并配置 [**`pgbackrest_tde_wal`**](/docs/pgsql/param/#pgbackrest_tde_wal)。
- 加密会带来一定性能开销（通常 5-15%）
- 需要妥善管理加密密钥
- 上述发行版均提供 `x86_64` 与 `aarch64` 软件包
