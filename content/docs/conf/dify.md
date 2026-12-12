---
title: app/dify
weight: 820
description: 使用 Pigsty 托管的 PostgreSQL 部署 Dify AI 应用开发平台
icon: fa-solid fa-brain
categories: [参考]
---

`app/dify` 配置模板提供了自建 Dify AI 应用开发平台的参考配置，使用 Pigsty 托管的 PostgreSQL 和 pgvector 作为向量存储。

更多细节，请参考 **[Dify 部署教程](/docs/app/dify/)**


--------

## 配置概览

- 配置名称： `app/dify`
- 节点数量： 单节点
- 配置说明：使用 Pigsty 托管的 PostgreSQL 部署 Dify
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)

启用方式：

```bash
./configure -c app/dify [-i <primary_ip>]
```


--------

## 配置内容

源文件地址：[`pigsty/conf/app/dify.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/dify.yml)

{{< include file="yaml/app/dify.yml" code=true lang="yaml" >}}


--------

## 配置解读

Pigsty v4.7.0 模板使用 Dify `1.20.0`、plugin daemon `0.6.15-local` 和代码执行沙箱 `0.2.15`。2026-11-30 在 amd64 与 PostgreSQL 18.7 上验证了 API 与 Socket.IO 握手。

插件调试端口默认绑定 `127.0.0.1:5003`。如需远程调试或升级到 `1.21.0`，请先阅读 [**Dify 配置与升级说明**](/docs/app/dify/)。

**Dify 是什么**：
- 开源的 LLM 应用开发平台
- 支持 RAG、Agent、Workflow 等 AI 应用模式
- 提供可视化的 Prompt 编排和应用构建界面
- 支持多种 LLM 后端（OpenAI、Claude、本地模型等）

**关键特性**：
- 使用 Pigsty 管理的 PostgreSQL 替代 Dify 自带的数据库
- 使用 pgvector 作为向量存储（替代 Weaviate/Qdrant）
- 启用 `collaboration` Compose Profile 与 WebSocket 边车
- 支持 HTTPS 和自定义域名
- API 与插件文件使用 `/data/dify`；Redis、Sandbox 依赖与 Agent 命名卷也需分别备份

**访问方式**：

```bash
# 直接访问 Dify Web 界面
http://<IP>:5001

# 或通过 Nginx 代理
https://dify.pigsty
```

**适用场景**：
- 企业内部 AI 应用开发平台
- RAG 知识库问答系统
- LLM 驱动的自动化工作流
- AI Agent 开发与部署

**注意事项**：
- 必须修改 `SECRET_KEY` 和三个 `DIFY_AGENT_*` 示例密钥，生成方式见 [部署教程](/docs/app/dify/#检查清单)；自 Dify 1.18 起 `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` 不能为空
- Dify v1.16 起原生支持 PostgreSQL 18 的 `uuidv7()`，不需要本地迁移补丁
- 需要配置 LLM API 密钥（如 OpenAI API Key）
- Docker 网络需要能访问 PostgreSQL（模板已为本机 Docker 网段配置 `172.16.0.0/12` HBA 规则）
- 建议配置代理以加速 Python 包下载
