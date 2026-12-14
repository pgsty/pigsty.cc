---
title: demo/minio
weight: 1040
description: 四节点 x 四盘位的高可用 S3 对象存储集群演示，默认使用 Silo。
icon: fa-solid fa-box-archive
categories: [参考]
aliases: [/docs/conf/rustfs/]
---

`demo/minio` 配置模板演示如何部署四节点 x 四盘位、总计十六盘的高可用 S3 对象存储集群。模板沿用 MINIO 模块的兼容命名，并显式设置 `minio_type: silo`；自 Pigsty v4.5 起只接受这一取值，部署与移除角色也都默认使用 `silo`。删除前仍应把该值连同精确目标、集群身份和数据盘路径一并核对。

更多教程，请参考 **[MINIO](/docs/minio/)** 模块文档。


--------

## 配置概览

- 配置名称： `demo/minio`
- 节点数量： 四节点
- 配置说明：高可用多节点多盘 S3 对象存储集群演示（默认 Silo）
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)

在全新环境的管理节点上运行以下命令。`-s` 会保留示例地址，`-g` 会生成随机密码。

```bash
./bootstrap
./configure -s -g -c demo/minio
```

编辑 `pigsty.yml`，核对四台主机的地址、`admin_ip`、VIP、`vip_vrid`、网卡与 `node_etc_hosts`。请分配未被占用的 VIP 和 VRID，并更换 [仍在使用的示例凭据](/docs/setup/security/)。还要更新 HAProxy 后端和控制台入口地址。逐台确认 `/data1` 到 `/data4` 已分别挂载到独立磁盘，再开始部署。

```bash
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,all' --list-hosts --list-tasks
./deploy.yml -i pigsty.yml -l 'localhost,all'
```

`deploy.yml` 在安装 INFRA 与 NODE 后部署 Silo。首次安装成功后，无需再跑 `minio.yml`。完整重跑会并行重启所选成员，详见 [MINIO 剧本](/docs/minio/playbook/)。

模板设置 `repo_enabled: false`，四个节点直接使用 `node_repo_modules: node,infra,pgsql` 指定的上游仓库。`pgsql` 提供部分系统工具的依赖，清单中没有 PostgreSQL 集群。离线部署前请另行 [**准备本地仓库**](/docs/infra/admin/repo/)，并确认其中包含 Silo 软件包。


--------

## 配置内容

源文件地址：[`pigsty/conf/demo/minio.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/minio.yml)

{{< include file="yaml/demo/minio.yml" code=true lang="yaml" >}}


--------

## 配置解读

`demo/minio` 模板是对象存储生产部署的参考配置，展示了多节点多盘（MNMD）架构。其卷布局、HAProxy 健康检查与客户端仍使用 MinIO 兼容接口。

**关键特性**：
- **多节点多盘架构**：4 节点 × 4 盘，共 16 块数据盘
- **L2 VIP 高可用**：通过 Keepalived 绑定虚拟 IP
- **HAProxy 负载均衡**：9002 端口统一访问入口
- **细粒度权限**：为不同应用创建独立用户和存储桶

剧本为部署用户写入 `sss` 别名。在管理节点上检查 VIP、在线磁盘数与存储桶。

```bash
curl -fsS --cacert /etc/pki/ca.crt -o /dev/null -w '%{http_code}\n' https://sss.pigsty:9002/minio/health/live
mcli admin info sss
mcli ls sss/
```

预期返回 HTTP 200，16 块数据盘全部在线，并列出 `data`、`meta` 和 `pgsql` 三个桶。配置域名解析后，可通过 `https://m.pigsty` 访问控制台。

**适用场景**：
- 需要 S3 兼容对象存储的环境
- PostgreSQL 备份存储（pgBackRest 远程仓库）
- 大数据和 AI 工作负载的数据湖
- 需要高可用对象存储的生产环境

**注意事项**：
- 每个节点需要准备 4 块独立磁盘挂载到 `/data1` - `/data4`
- Barn 读取 `vm_image` 和 `vm_disks`。本例指定 `u24`，每个节点配四块 64 GiB 数据盘。Vagrant 与 Terraform 使用各自的规格，已有主机需要单独准备挂载点。
- 生产环境建议至少 4 节点以实现纠删码冗余
- VIP 需要正确配置网络接口（`vip_interface`）
