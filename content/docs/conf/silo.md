---
title: app/silo
weight: 875
description: v4.6.0 独立 Silo 清单及其在 v4.7 中的替代部署方式
icon: fa-solid fa-box-archive
categories: [参考]
---

从 v4.7 起，`configure` 已移除 `app/silo` 模板。单节点 Docker 部署可直接使用 [**Silo Compose 应用**](/docs/app/silo/)；由 Pigsty 管理的集群、备份仓库和监控使用 [**MINIO 模块**](/docs/minio/) 和 [**`demo/minio` 清单**](/docs/conf/minio/)。

维护旧部署时可查阅 [**v4.6.0 原始清单**](https://github.com/pgsty/pigsty/blob/v4.6.0/conf/app/silo.yml)。
