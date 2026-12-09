---
title: ivory
weight: 440
description: IvorySQL 内核，提供 Oracle 语法与 PL/SQL 兼容能力
icon: fa-solid fa-gem
categories: [参考]
---

`ivory` 配置模板（`conf/fork/ivory.yml`，可通过 `-c ivory` 或 `-c fork/ivory` 选择）使用瀚高的 IvorySQL 数据库内核替代原生 PostgreSQL，提供 Oracle 语法与 PL/SQL 兼容能力。

完整教程请参考：**[IvorySQL (Oracle兼容) 内核使用说明](/docs/pgsql/kernel/ivorysql/)**


--------

## 配置概览

- 配置名称： `ivory`（显式路径：`fork/ivory`）
- 节点数量： 单节点
- 配置说明：使用 IvorySQL Oracle 兼容内核
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)

启用方式：

```bash
./configure -c ivory [-i <primary_ip>]
```


--------

## 配置内容

源文件地址：[`pigsty/conf/fork/ivory.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/ivory.yml)

{{< include file="yaml/fork/ivory.yml" code=true lang="yaml" >}}


--------

## 配置解读

`ivory` 模板使用瀚高开源的 IvorySQL 内核，提供 Oracle 数据库兼容能力。

**关键特性**：
- 支持 Oracle PL/SQL 语法
- 兼容 Oracle 数据类型（NUMBER、VARCHAR2 等）
- 支持 Oracle 风格的包（Package）
- 保留 PostgreSQL 的所有标准功能

**适用场景**：
- 从 Oracle 迁移到 PostgreSQL
- 需要同时支持 Oracle 和 PostgreSQL 语法的应用
- 希望利用 PostgreSQL 生态同时保持 PL/SQL 兼容性
- 评估 IvorySQL 特性的测试环境

**注意事项**：
- 默认安装基于 PostgreSQL 19.0 的 IvorySQL 6.0。需要 IvorySQL 5.6 和专用扩展包时，使用 `./configure -c ivory -v 18`。
- 模板通过 `shared_preload_libraries` 加载 Oracle 解析器 `liboracle_parser` 和 Oracle 兼容函数库 `ivorysql_ora`。
- `pg_mode: ivory` 会为 pgBackRest 备份和 PITR 配置对应的 PostgreSQL 主版本。
- 当前软件包矩阵覆盖 EL8/9/10、Debian 12/13、Ubuntu 22/24/26 与双架构；
