---
title: app/silo
weight: 875
description: 使用 Silo Compose 应用或 MINIO 模块部署 Silo
icon: fa-solid fa-box-archive
categories: [参考]
---

从 v4.7.0 起，`configure` 已移除 `app/silo` 模板。单节点 Docker 部署可直接使用 [**Silo Compose 应用**](/docs/app/silo/)；由 Pigsty 管理的集群、备份仓库和监控使用 [**MINIO 模块**](/docs/minio/) 和 [**`demo/minio` 清单**](/docs/conf/minio/)。

维护旧部署时可查阅 [**历史清单**](https://github.com/pgsty/pigsty/blob/d71d9de86bf63aa4aa2886baeb542af66dbdfba6/conf/app/silo.yml)。
