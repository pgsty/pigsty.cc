---
title: 3坏2应急处理
weight: 2001
date: 2025-01-11
description: 高可用典型场景处理预案：三节点坏了两个节点，高可用不生效了，怎么从紧急状态中恢复？
icon: fa-solid fa-arrow-right-from-bracket
module: [PGSQL]
categories: [任务, 概念]
---


如果经典3节点高可用部署同时出现两台（多数主体）故障，系统通常无法自动完成故障切换，需要人工介入：

首先判断另外两台服务器的情况，如果短时间内可以拉起，优先选择拉起另外两台服务。否则进入 **紧急止血流程**

本例假设管理节点 `10.10.10.10` 和另一成员 `10.10.10.11` 故障，只有从库 `10.10.10.12` 存活。手工提升前，先隔离另外两台主机，确认旧主库无法接受写入，并保持隔离直到逐台重入。检查幸存从库已重放的位置，确认可以接受尚未复制过来的事务丢失后，再执行以下步骤。

- 调整 HAProxy 配置，将流量指向主库。
- 关闭 Patroni，手动提升 PostgreSQL 从库为主库。


--------

## 调整HAProxy配置

如果你通过其他方式绕开 HAProxy 访问集群，那么可以跳过这一步。
如果你通过 HAProxy 方式访问数据库集群，那么你需要调整负载均衡配置，将读写流量手工指向主库。

- 编辑 `/etc/haproxy/conf.d/<pg_cluster>-primary.cfg` 配置文件，其中 `<pg_cluster>` 为你的 PostgreSQL 集群名称，例如 `pg-meta`。
- 将健康检查配置选项注释，停止进行健康检查。
- 将服务器列表中，其他两台故障的机器注释掉，只保留当前主库服务器。

```ini
listen pg-meta-primary
    bind *:5433
    mode tcp
    maxconn 5000
    balance roundrobin

    # 注释掉以下四行健康检查配置
    #option httpchk                               # <---- remove this
    #option http-keep-alive                       # <---- remove this
    #http-check send meth OPTIONS uri /primary    # <---- remove this
    #http-check expect status 200                 # <---- remove this

    default-server inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100
    server pg-meta-3 10.10.10.12:6432 weight 100 # <---- 移除 check port 8008，避免停掉 Patroni 后健康检查立刻失败

    # 注释掉其他两台故障的机器
    #server pg-meta-2 10.10.10.11:6432 check port 8008 weight 100 <---- comment this
    #server pg-meta-1 10.10.10.10:6432 check port 8008 weight 100 <---- comment this
```

配置调整完成后，先不着急执行 `systemctl reload haproxy` 重载生效，等待后续主库提升后一起执行。
以上配置的效果是，HAProxy 将不再进行主库健康检查（默认使用 Patroni），而是直接将写入流量指向当前主库


--------

## 手工提升备库

以下命令在幸存的从库上执行，使用默认数据目录 `/pg/data`。停止 Patroni 后检查 PostgreSQL 状态。如果实例已停止，先确认原数据目录中有 `standby.signal`，再执行启动命令。

```bash
sudo systemctl stop patroni
sudo -iu postgres pg_ctl -D /pg/data status
```

```bash
# 仅在 PostgreSQL 已停止时执行
sudo -iu postgres test -f /pg/data/standby.signal && sudo -iu postgres pg_ctl -D /pg/data -w start
```

```bash
sudo -iu postgres psql -X -c 'SELECT pg_is_in_recovery();'
```

确认 `pg_is_in_recovery()` 返回 `t`，再手工提升。提升后的检查应返回 `f`。

```bash
sudo -iu postgres pg_ctl -D /pg/data -w promote
sudo -iu postgres psql -X -c 'SELECT pg_is_in_recovery();'
```

通过直连确认业务账户可以提交写事务，再在 HAProxy 节点校验并重载已修改的配置。严格同步复制模式下，如果没有可用的同步从库，提交可能继续等待。

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d && sudo systemctl reload haproxy
```

--------

## 避免脑裂

在旧节点重入前，保持其数据库服务与客户端隔离，并让应用只连接 `10.10.10.12` 上已经确认可写的主库。

然后应当根据具体情况，决定下一步的操作：

- A：这两台服务器是临时故障（比如断网断电），可以原地修复后继续服务
- B：这两台故障服务器是永久故障（比如硬件损坏），将移除并下线。



--------

## 临时故障后的复原

逐台恢复故障节点，优先恢复管理节点上的 etcd。启动机器前先阻止 Patroni 和 PostgreSQL 自动启动。恢复 etcd 成员间的通信，让原集群重新取得法定人数，同时继续隔离旧数据库实例。

在幸存的新主库上启动 Patroni。用 `pg list` 确认它持有主锁且可写后，再逐台安排其他成员跟随它。先保留旧数据目录的副本。时间线已分叉的节点须满足 `pg_rewind` 的条件才能倒回，否则从新主库 [重建从库](/docs/pgsql/admin/patroni/#重做从库)。确认各从库已连接并重放新主库的 WAL 后，恢复 HAProxy 的 Patroni 健康检查。

--------

## 永久故障后的复原

出现永久故障后，首先需要恢复管理节点上的 `~/pigsty` 目录，主要是需要 `pigsty.yml` 与 `files/pki/ca/ca.key` 两个核心文件。

> 如果您无法取回或没有备份这两个文件，您可以选择部署一套新的 Pigsty，并通过 [备份集群](/docs/pgsql/config/cluster#备份集群) 的方式将现有集群迁移至新部署中。
>
> 定期加密备份清单 `pigsty.yml` 和 CA 目录 `files/pki/ca/`，限制备份访问权限，并验证可恢复原 CA 证书和私钥。



### 配置修复

您可以将幸存的节点作为新的管理节点，将 `~/pigsty` 目录拷贝到新的管理节点上，然后开始调整配置。
例如，将原本默认的管理节点 `10.10.10.10` 替换为幸存节点 `10.10.10.12`

```yaml
all:
  vars:
    admin_ip: 10.10.10.12               # 使用新的管理节点地址
    node_etc_hosts: [10.10.10.12 i.pigsty sss.pigsty]
    infra_portal: {}                    # 一并修改其他引用旧管理节点 IP (10.10.10.10) 的配置

  children:

    infra:                              # 调整 Infra 集群
      hosts:
        # 10.10.10.10: { infra_seq: 1 } # 老的 Infra 节点
        10.10.10.12: { infra_seq: 3 }   # 新增 Infra 节点

    etcd:                               # 调整 ETCD 集群
      hosts:
        #10.10.10.10: { etcd_seq: 1 }   # 注释掉此故障节点
        #10.10.10.11: { etcd_seq: 2 }   # 注释掉此故障节点
        10.10.10.12: { etcd_seq: 3 }    # 保留幸存节点
      vars:
        etcd_cluster: etcd

    pg-meta:                            # 调整 PGSQL 集群配置
      hosts:
        #10.10.10.10: { pg_seq: 1, pg_role: primary }
        #10.10.10.11: { pg_seq: 2, pg_role: replica }
        #10.10.10.12: { pg_seq: 3, pg_role: replica , pg_offline_query: true }
        10.10.10.12: { pg_seq: 3, pg_role: primary , pg_offline_query: true }
      vars:
        pg_cluster: pg-meta
```


### ETCD修复

本演练假设另两个成员已永久下线并隔离，旧 DCS 数据已另行保存，且决定新建单节点 etcd。先用 `--list-hosts` 核对修改后的清单，`etcd` 组应只列出幸存节点 `10.10.10.12`。删除剧本会清除该机原有的 etcd 数据。

```bash
./etcd.yml -l etcd --list-hosts
./etcd-rm.yml -l 10.10.10.12 -e etcd_safeguard=false
./etcd.yml -l 10.10.10.12
```

根据 [ETCD重载配置](/docs/etcd/admin#重载配置) 的说明，调整对 ETCD Endpoint 的引用。


### INFRA修复

如果幸存节点上没有 INFRA 模块，请在当前节点上配置新的 INFRA 模块并安装。执行以下命令，将 INFRA 模块部署到幸存节点上：

```bash
./infra.yml -l 10.10.10.12
```

修复当前节点的监控

```bash
./node.yml -l 10.10.10.12 -t monitor
```


### PGSQL修复

```bash
./pgsql.yml -l 10.10.10.12 -t pg_conf                            # 重新生成 PG 配置文件
sudo systemctl start patroni                       # 在幸存主库启动 Patroni
```

核对 `pg list`、可写状态和应用连接。恢复 HAProxy 的 Patroni 健康检查，然后按标准扩容流程加入新节点。
