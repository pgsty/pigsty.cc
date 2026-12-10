---
title: build/dev
weight: 1060
description: v4.6.0 本地构建开发清单及其在 v4.7 中的合并替代方式
icon: fa-solid fa-hammer
categories: [参考]
---

从 v4.7 起，`conf/build/dev.yml` 已合并入七节点跨发行版构建清单 [**`build/oss`**](/docs/conf/oss/)（[`conf/build/oss.yml`](https://github.com/pgsty/pigsty/blob/main/conf/build/oss.yml)），统一覆盖 EL 9/10、Debian 12/13 与 Ubuntu 22.04/24.04/26.04 的仓库构建与离线包验证。

维护旧构建环境时可查阅 [**v4.6.0 原始清单**](https://github.com/pgsty/pigsty/blob/v4.6.0/conf/build/dev.yml)。
