---
title: build/oss
weight: 1050
description: Pigsty 开源版离线软件包构建环境配置
icon: fa-solid fa-hammer
categories: [参考]
---

`build/oss` 配置模板是 Pigsty 开源版离线软件包的构建环境配置，用于在多个操作系统上批量构建离线安装包。

此配置仅供开发者和贡献者使用。


--------

## 配置概览

- 配置名称： `build/oss`
- 节点数量： 七节点（el9, el10, d12, d13, u22, u24, u26）
- 配置说明：Pigsty 开源版离线软件包构建环境
- 适用系统：`el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`、`aarch64`

`bin/release` 打包时排除了 `conf/build/`。在 Git 工作树根目录将构建模板复制到独立文件，按下文调整机器和镜像地址，再通过 `-i build-oss.yml` 指定清单。若使用标准源码包，请直接将本页 YAML 另存为 `build-oss.yml`，跳过复制命令。

```bash
cp -i conf/build/oss.yml build-oss.yml
```

> 模板中的 IP、`ansible_host` 和 `m0.vonng.com` 软件镜像属于维护者的构建环境。移植时请调整清单地址和 SSH 主机名，并将 `repo_upstream` 中的镜像替换为本地可达的软件源，或移除整个 `repo_upstream` 配置以使用各平台的默认源。


--------

## 配置内容

源文件地址：[`pigsty/conf/build/oss.yml`](https://github.com/pgsty/pigsty/blob/main/conf/build/oss.yml)

{{< include file="yaml/build/oss.yml" code=true lang="yaml" >}}


--------

## 配置解读

`build/oss` 模板是 Pigsty 开源版离线软件包的构建配置。

**构建内容**：
- PostgreSQL 18 及所有分类扩展包
- 基础设施软件包（VictoriaMetrics、Grafana、Nginx 等）
- 节点软件包（监控代理、工具等）
- 额外模块（extra-modules）

`vm_cpu`、`vm_mem`、`vm_image` 是清单中的描述性元数据，Vagrant 与 Terraform 模板不会读取这些值。实际资源应在相应的虚拟机规格中设置；当前 `vagrant/spec/oss.rb` 为每个节点分配 2 vCPU、2048 MiB 内存。

**支持的操作系统**：
- EL9 (Rocky/Alma/RHEL 9)
- EL10 (Rocky 10 / RHEL 10)
- Debian 12 (Bookworm)
- Debian 13 (Trixie)
- Ubuntu 22.04 (Jammy)
- Ubuntu 24.04 (Noble)
- Ubuntu 26.04 (Resolute)

按清单在各构建节点准备本地仓库，然后打包并取回离线包。

```bash
bin/validate build-oss.yml
./infra.yml -i build-oss.yml -l infra -t repo --list-hosts
./infra.yml -i build-oss.yml -l infra -t repo
./cache.yml -i build-oss.yml -l infra
```

已有 `repo_complete` 的节点会复用现有仓库。调整包清单后，请先按 [本地仓库管理](/docs/infra/admin/repo/) 说明重新构建。`cache_src` 只在管理节点找到匹配的源码归档时才会复制它。若需要随包分发源码，打包前准备该归档并检查仓库内有无遗留副本，打包后核对实际内容。

**适用场景**：
- Pigsty 开发者构建新版本
- 贡献者测试新扩展
- 企业用户自定义离线包
