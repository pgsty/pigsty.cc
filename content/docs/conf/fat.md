---
title: fat
weight: 240
description: 单节点全功能测试模板，缓存 PostgreSQL 15–18 的内核与扩展包。
icon: fa-solid fa-database
categories: [参考]
---

`fat` 是 Pigsty 的 **功能全测试模板**（Feature-All-Test）。它在单节点上为所选 PostgreSQL 版本安装各类扩展包，并在本地软件源中缓存 PostgreSQL 15、16、17、18 的内核与扩展包。

这是一个用于测试与开发的全功能配置，适合需要完整软件包缓存或测试全部扩展的场景。


--------

## 配置概览

默认缓存 PG15–18。选择 `./configure -c fat -v 19` 时，会额外缓存 PG19 及其扩展包。

- 配置名称： `fat`
- 节点数量： 单节点
- 配置说明：单节点安装扩展，构建覆盖 PG15–18 的本地软件源
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)，[`slim`](/docs/conf/slim/)，[`rich`](/docs/conf/rich/)

启用方式：

```bash
./configure -c fat [-i <primary_ip>]
```

`-v` 选择本机实例的大版本，默认 PG18，可选 PG15–19（EL8 最高 PG18）。`repo_packages` 保留 PG15–18 的缓存清单。选 PG19 时，`repo_extra_packages` 会追加所需的内核与扩展包。

```bash
./configure -c fat -v 16   # 使用 PostgreSQL 16
```


--------

## 配置内容

源文件地址：[`pigsty/conf/fat.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fat.yml)

{{< include file="yaml/fat.yml" code=true lang="yaml" >}}


--------

## 配置解读

`fat` 模板是 Pigsty 的 **全功能测试配置**，专为完整性测试和离线包构建设计。

**关键特性**：
- **全扩展安装**：安装所选 PostgreSQL 版本的各类扩展包
- **多版本软件源**：缓存 PostgreSQL 15–18 的内核及扩展包
- **完整组件栈**：包含 Silo 备份、Docker 应用、VIP 等功能
- **企业级组件**：包含 Kafka、PolarDB、IvorySQL、TigerBeetle 等

**软件源内容**：

| 分类 | 说明 |
|:--|:--|
| PostgreSQL 15–18 | 四个大版本的内核及各类扩展包 |
| 扩展分类包 | `time`, `gis`, `rag`, `fts`, `olap`, `feat`, `lang`, `type`, `util`, `func`, `admin`, `stat`, `sec`, `fdw`, `sim`, `etl` |
| 企业组件 | `kafka-stack`、Java 运行时、Sealos、TigerBeetle |
| 数据库内核 | PolarDB 17、IvorySQL 6.0（PG19）以及 IvorySQL 5.6（PG18，含 contrib） |

**与 rich 的区别**：
- `fat` 默认缓存 PG15–18，选用 PG19 时再加入 PG19。`rich` 只缓存所选大版本的包
- `fat` 包含额外的企业组件（Kafka、PolarDB、IvorySQL 等）
- `fat` 需要更大的磁盘空间和更长的构建时间

**适用场景**：
- Pigsty 开发测试与功能验证
- 构建完整的多版本离线软件包
- 需要测试全部扩展兼容性的场景
- 企业环境预先缓存所有软件包

**注意事项**：
- 需要较大磁盘空间（建议 100GB+）用于存储所有软件包
- 构建本地软件源需要较长时间
- 部分扩展在 ARM64 架构不可用
- 默认密码为示例密码，生产环境务必修改
