---
title: 移除扩展
weight: 2209
description: 卸载 PostgreSQL 扩展
icon: fas fa-trash
module: [PGSQL]
categories: [参考]
---

移除扩展涉及两个层面：**删除扩展对象**（数据库层面）和 **卸载软件包**（操作系统层面）。


--------

## 删除扩展对象

使用 `DROP EXTENSION` 从数据库中删除扩展：

```sql
-- 删除扩展
DROP EXTENSION vector;

-- 如果有依赖对象，需要级联删除
DROP EXTENSION vector CASCADE;
```

> **警告**：`CASCADE` 会删除所有依赖于该扩展的对象（表、函数、视图等），请谨慎使用。

### 查看扩展依赖

删除前建议先检查依赖关系：

```sql
-- 查看对扩展成员有直接普通依赖的外部对象
WITH members AS (
    SELECT classid, objid
    FROM pg_depend
    WHERE refclassid = 'pg_extension'::regclass
      AND refobjid = (SELECT oid FROM pg_extension WHERE extname = 'vector')
      AND deptype = 'e'
)
SELECT DISTINCT pg_describe_object(d.classid, d.objid, d.objsubid) AS dependent_object
FROM members m
JOIN pg_depend d ON d.refclassid = m.classid AND d.refobjid = m.objid
WHERE d.deptype = 'n'
  AND NOT EXISTS (
    SELECT 1 FROM members own WHERE own.classid = d.classid AND own.objid = d.objid
  );

-- 查看使用了扩展类型的表
SELECT
    c.relname AS table_name,
    a.attname AS column_name,
    t.typname AS type_name
FROM pg_attribute a
JOIN pg_class c ON a.attrelid = c.oid
JOIN pg_type t ON a.atttypid = t.oid
WHERE t.typname = 'vector';
```


--------

## 移除预加载

如果扩展在 `shared_preload_libraries` 中，删除后需要从预加载列表移除：

```bash
# 修改 shared_preload_libraries，移除扩展
# 编辑现有列表，仅移除目标库并保留其余项
pg edit-config pg-meta

# 重启使配置生效
pg restart pg-meta
```


--------

## 卸载软件包

确认使用该软件安装的所有数据库和实例都已停用此扩展后，才可卸载软件包。

```bash
# EL 系统
sudo yum remove pgvector_18

# Debian/Ubuntu 系统
sudo apt remove postgresql-18-pgvector

# 使用 pig 包管理器
pig ext rm pgvector -v 18
```

> 通常保留软件包不会有问题，仅在需要释放磁盘空间或解决冲突时才需要卸载。


--------

## 注意事项

1. **数据丢失风险**：使用 `CASCADE` 会删除依赖对象，可能导致数据丢失。

2. **应用兼容性**：删除扩展前确保应用程序不再使用该扩展的功能。

3. **预加载顺序**：如果删除的是预加载扩展，务必同时从 `shared_preload_libraries` 中移除，否则数据库可能无法启动。

4. **复制环境。** 物理从库会重放主库的扩展 DDL。内置逻辑复制需要在订阅端单独管理扩展。


--------

## 操作顺序

完整的扩展移除流程：

```bash
# 1. 检查依赖关系
# 在 mydb 执行上方的依赖查询，再检查其他使用该扩展的数据库。

# 2. 删除数据库中的扩展
psql -d mydb -c "DROP EXTENSION vector;"

# 3. 如果是预加载扩展，从 shared_preload_libraries 移除
# 编辑现有列表，仅移除目标库并保留其余项
pg edit-config pg-meta

# 4. 重启数据库（如果修改了预加载配置）
pg restart pg-meta

# 5. 可选：卸载软件包
sudo yum remove pgvector_18
```
