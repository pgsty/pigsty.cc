---
title: 离线安装
weight: 280
description: 在没有互联网访问的环境中，使用离线安装包安装 Pigsty
icon: fa-solid fa-download
module: [PIGSTY]
categories: [教程]
---


Pigsty 默认从互联网上游 [**安装**](/docs/setup/install/) 所需软件包，但有些环境与互联网隔离。
为了解决这个问题，Pigsty 支持使用 [**离线软件包**](#离线软件包) 进行离线安装。
您可以将其视作 Linux 原生版本的 Docker 镜像。


----------------

## 概览

**离线软件包** 打包了所有需要的 RPM/DEB 软件包及其依赖；它是常规 [**安装**](/docs/setup/install/) 后的本地 APT / YUM 仓库的快照。

在 [**严肃的生产环境部署**](/docs/deploy/) 中，我们 **强烈推荐** 您使用离线安装包进行安装。
它可以确保后续所有新节点的软件版本与现有环境保持一致，
并且可以避免上游变动导致的在线安装失败（相当常见！），
确保您能独立自主运行它至地老天荒。

> [!TIP] 使用离线软件包的优点
> - 可以简单方便地在互联网隔离的环境中交付实施。
> - 一次性预下载所有软件包，可以有效加速安装过程。
> - 无需担心上游依赖项的变动导致依赖错漏或安装失败。
> - 如果有多个节点，那么所有软件包只需要下载一次，节省带宽资源。
> - 可以通过本地仓库确保所有节点的软件版本一致，实行统一版本管理。

> [!WARNING] 使用离线软件包的缺点
> - 离线安装包针对 **特定的操作系统小版本制作**，通常不能跨版本使用。
> - 仅为制作时刻的快照，可能不包含最新的更新和操作系统安全补丁。
> - 归档包含整套软件包及依赖。磁盘空间有限时可选择在线安装，只下载所需软件。


------

## 离线软件包

[**Pigsty v4.7.0**](https://github.com/pgsty/pigsty/releases/tag/v4.7.0) 提供 14 份离线包，覆盖七种 Linux 系统和两种 CPU 架构，每份 1.48–1.72 GiB。用 `uname -m` 查看架构，用 `/etc/os-release` 确认系统小版本。点击表中的平台代码可从国内镜像下载，也可以将代码传给 `bin/get-pkg -o`。

这批离线包以 PostgreSQL 18.7 为基线，包含 PIG 1.14.0、PG Exporter 1.8.0 和 lego 5.10.3。联网安装从所选仓库解析版本。EL8 支持在线安装原生 PG15–18，本批未提供 EL8 离线包。

| 目标系统 | x86_64 | aarch64 |
|:---|:---|:---|
| Rocky Linux 9.9 | [`el9.x86_64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.el9.x86_64.tgz) | [`el9.aarch64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.el9.aarch64.tgz) |
| Rocky Linux 10.3 | [`el10.x86_64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.el10.x86_64.tgz) | [`el10.aarch64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.el10.aarch64.tgz) |
| Debian 12.15 | [`d12.x86_64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.d12.x86_64.tgz) | [`d12.aarch64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.d12.aarch64.tgz) |
| Debian 13.8 | [`d13.x86_64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.d13.x86_64.tgz) | [`d13.aarch64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.d13.aarch64.tgz) |
| Ubuntu 22.04.5 | [`u22.x86_64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.u22.x86_64.tgz) | [`u22.aarch64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.u22.aarch64.tgz) |
| Ubuntu 24.04.5 | [`u24.x86_64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.u24.x86_64.tgz) | [`u24.aarch64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.u24.aarch64.tgz) |
| Ubuntu 26.04.1 | [`u26.x86_64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.u26.x86_64.tgz) | [`u26.aarch64`](https://repo.pigsty.cc/pro/pigsty-pkg-v4.7.0.u26.aarch64.tgz) |

同一 EL 大版本下，OpenSSL 等系统库的依赖也可能随小版本变化。如果目标系统不匹配，可在相同小版本和架构上 [**制作离线包**](#制作离线软件包)。

在联网的 Linux 主机上新建一个空目录，下载 [**源码包**](https://repo.pigsty.cc/pro/pigsty-v4.7.0.tgz)、目标平台的离线包和 [**SHA256SUMS**](https://repo.pigsty.cc/pro/SHA256SUMS)。以 Rocky Linux 9 x86_64 为例，保留两个归档的原始文件名进行校验。

```bash
base=https://repo.pigsty.cc/pro
curl -fSLO "$base/SHA256SUMS" &&
  curl -fSLO "$base/pigsty-v4.7.0.tgz" &&
  curl -fSLO "$base/pigsty-pkg-v4.7.0.el9.x86_64.tgz" &&
  sha256sum --check --ignore-missing SHA256SUMS
```

确认两个归档都显示 `OK` 后再传入隔离环境。在目标节点将离线包放到 `/var/tmp/pkg.tgz`，源码包单独解压。 [**发布资产验证**](/docs/repo/gpg/#github-发布资产验证)

已有 Pigsty 源码时，也可在联网节点的源码目录执行 `bin/get-pkg -c -v v4.7.0 -o el9.x86_64`。省略 `-o` 可自动识别当前平台。若全新的管理节点能联网，可直接下载源码、获取本机离线包并运行 `bootstrap`。

```bash
curl -fsSL https://repo.pigsty.cc/pkg | bash -s {{< param version >}}
```

----------------

## 使用离线软件包

**离线安装的步骤**：

1. 下载与目标系统匹配的 Pigsty 离线软件包，将其放到 **`/var/tmp/pkg.tgz`**
2. 下载与离线包版本一致的 Pigsty 源码包，解压并进入目录（假设解压到家目录：**`cd ~/pigsty`**）
3. [**`./bootstrap -p /var/tmp/pkg.tgz`**](#bootstrap)，它将解压软件包并配置使用本地仓库（并从中离线安装 [**`ansible`**](/docs/setup/playbook/)）
4. **`./configure -g -c rich`**，您可以直接使用配置好离线安装的模板 [**`rich`**](/docs/conf/rich/)，或者自行配置
5. 照常运行 **`./deploy.yml`**，从本地仓库安装核心链路所需软件；其他可选模块仍需执行各自的剧本

{{< asciinema file="demo/install-offline.cast" markers="0:上传软件包,55:解压与使用,66:配置,80:部署" speed="1.3" autoplay="true" loop="true" >}}

> [!WARNING]
> 如果出现 “No package nginx available” 等错误，请先核对离线包版本、系统与架构，并检查 `/www/pigsty/repo_complete` 和仓库内容。`bootstrap` 在解包失败或缺少完成标记时会清理不完整输出并报错；已有有效仓库则直接复用。需要更换已有仓库时，请先移走或备份旧仓库目录再重新解包。

如果您想要在自己的配置中，使用已经解包配置好的离线软件包，请修改并确保以下配置项：

- [**`repo_enabled`**](/docs/infra/param/#repo_enabled)：将此参数打开，设置为 **`true`**，则会构建本地软件源（在大部分配置中被显式关闭）
- [**`node_repo_modules`**](/docs/node/param/#node_repo_modules)：将此参数设置为 **`local`**，则环境中所有节点都从本地软件仓库安装
  - 在大部分模板中，此参数被显式配置为：`node,infra,pgsql`，即直接从这些上游软件仓库安装。
  - 将其设置为 `local`，则会使用本地软件仓库安装所有软件包，速度最快，没有其他仓库的变数干扰。
  - 如果你想同时使用本地软件仓库和上游软件仓库，可以将其设置为 `local,node,infra,pgsql`。

第一个参数如果打开，Pigsty 会创建 **本地软件仓库**，第二个参数如果包含 `local`，则环境中的所有节点会使用这个本地软件仓库。
如果只包含 `local`，那么它会成为所有节点的唯一软件源；如果你还想要从其他上游软件仓库继续安装额外软件包（例如独立拆分出的 `nginx`、`docker` 仓库模块），可以将对应模块名称一并添加进去，例如 `local,node,infra,pgsql,docker`。

**混合安装模式**

如果您的环境有互联网访问，那么有一种混合方法可以融合离线安装与在线安装的优点。
您可以使用离线软件包作为基础，并在线补足不匹配的增量软件包。

在同一 Linux 大版本与架构内，如果离线包缺少当前系统需要的依赖，可在具有互联网访问的构建节点上执行 `make repo-build` 补充软件包，再重新制作离线包并验证安装。
这种方式依然依赖上游仓库；只有完成下载、重建元数据和安装验证后的制品，才能用于隔离环境。




-------

## 制作离线软件包

为 v4.7.0 自建离线仓库时，请按目标系统、架构和启用的模块核对软件包。需要为 Nginx 门户申请公网证书时，仓库应提供 lego 5 或更高版本。`demo/vault`、`demo/minio` 与 `demo/mysql` 默认直接使用上游源（`repo_enabled: false`）。改用离线仓库时，先将所需软件包加入缓存，例如为 VAULT 设置 `repo_extra_packages: [openbao]`。MySQL 还需要 [**启用对应的上游仓库与包组**](/docs/mysql/config/#选择软件源)。使用 KES 或 JuiceFS 时，也要显式加入对应的软件包。 [**包别名**](/docs/pgsql/config/alias/) · [**VAULT 清单**](/docs/conf/vault/)

如果您选择的操作系统不在默认列表中，您可以使用内置的 [**`cache.yml`**](https://github.com/pgsty/pigsty/blob/main/cache.yml) 剧本制作自己的离线软件包：

1. 找到一台运行完全相同操作系统版本，且可以访问互联网的节点。
2. 使用 [**`rich`**](/docs/conf/rich/) 配置模板执行 [**在线安装**](/docs/setup/install/)（`./configure -c rich`），并确认目标 Infra 节点的 `/www/pigsty` 本地仓库已经生成；若尚未生成，可先对该节点执行 `./infra.yml -i pigsty.yml -l <infra-host> -t repo`。
3. 选择一个已有本地仓库的 Infra 节点，制作并取回离线包。以下示例输出到 `/var/tmp/pigsty-dist/`：

   ```bash
   cd ~/pigsty
   ./cache.yml -i pigsty.yml -l <infra-host> -e 'cache_pkg_dir=/var/tmp/pigsty-dist/${version}'
   ```

4. 从管理节点的 `/var/tmp/pigsty-dist/<version>/` 取出 `pigsty-pkg-<version>.<os>.<arch>.tgz`，传到离线环境的 `/var/tmp/pkg.tgz`，再运行 `./bootstrap -p /var/tmp/pkg.tgz`。

将 `<infra-host>` 替换为清单中的一台构建机。管理节点和构建机都要安装 `rsync`。同一平台的默认输出文件名相同，每个平台一次只选择一台构建机。

**打包会就地修改构建机上的主仓库。** 先用 `sow help create` 确认支持 `--trim` 和 `--protect`，并使用与下载软件包时相同的清单。

- 仅打包主仓库时，`cache_create` 执行 `sow create --pigsty --trim`。它将展开后的 `repo_packages`、`repo_extra_packages` 和 `repo_url_packages` 文件名交给 `--protect`，保护显式请求的包。无法确定下载文件名时会关闭可选裁剪。
- EL9 及以上系统可裁剪可选的 `proj-data` 包。Debian 和 Ubuntu 会保留 PROJ 依赖的数据包以及 `gpg-agent` 需要的 `pinentry-curses`，裁剪未被请求的备用前端及其独占依赖。
- 多仓库打包不启用 `--trim`，以保留跨仓库依赖。只执行 `-t cache_tgz` 会按目录现状在构建机上归档，不会取回文件或重算摘要。已裁掉的包需要重新下载。

完整剧本在构建机的 `cache_tmp_dir` 下生成临时归档，通过 `gzip -t` 后替换 `pkg.tgz`。`cache_fetch` 将文件拉回管理节点，再由 `cache_info` 生成校验清单。

`cache.yml` 的主要参数如下，可使用额外变量覆盖：

| 参数               | 默认值                                       | 说明                     |
|:-----------------|:------------------------------------------|:-----------------------|
| `cache_pkg_name` | `pigsty-pkg-${version}.${os}.${arch}.tgz` | 离线包文件名模板               |
| `cache_pkg_dir`  | `dist/${version}`                         | 管理节点上的输出目录             |
| `cache_tmp_dir`  | `/var/tmp`                                | 目标节点生成归档的临时目录，打包时自动创建 |
| `cache_repo`     | `pigsty`                                  | 从目标节点打包的本地仓库；多个仓库用逗号分隔 |
{.wide .expand}

`cache_src` 只从管理节点的 `dist/<version>/pigsty-<version>.tgz` 查找预先构建的源码包。仅当文件存在且打包范围包含主仓库时，才会将它复制进去。修改 `cache_pkg_dir` 只会更改输出目录。

**校验自建归档。** v4.7.0 的 `cache_info` 为管理节点输出目录中的每个 `*.tgz` 计算 SHA-256，写入 `SHA256SUMS` 和内容相同的普通文件 `checksums`。在该目录运行 `sha256sum -c SHA256SUMS`，macOS 可用 `shasum -a 256 -c SHA256SUMS`。如果只传输一个包并改名为 `/var/tmp/pkg.tgz`，在目标节点运行 `sha256sum /var/tmp/pkg.tgz`，与清单中原文件名对应的摘要核对。

若重新生成了源码包或替换了任何平台包，先把整套归档放入同一输出目录，再用原构建清单运行 `./cache.yml -i pigsty.yml -l <infra-host> -t cache_info --skip-tags always -e 'cache_pkg_dir=/var/tmp/pigsty-dist/${version}'`。该命令跳过构建节点的信息采集，在管理节点重算摘要。最后执行 `sha256sum -c SHA256SUMS`。

我们也提供 [**付费服务**](/docs/about/service/)，按指定 Linux 基线制作并验证离线软件包，参考价格为 **¥300**，具体范围与报价请联系确认。



----------------

## Bootstrap

`bootstrap` 用于在运行 Pigsty 剧本前准备软件源与 Ansible。手工下载或克隆源码后，可以用它安装部署依赖；离线安装时，可以用它解包并启用本地软件仓库。

### 参数

| 参数 | 说明 |
|:-----|:-----|
| `-h`、`--help` | 显示用法并退出，不执行引导操作 |
| `-r <region>`、`--region <region>` | 镜像区域：`default`、`china` 或 `europe`；省略时探测网络，自动选择 `default` 或 `china`。实际镜像取决于发行版 |
| `-p <path>`、`--path <path>`、`--pkg <path>` | 指定已有离线包的路径，默认为 `/var/tmp/pkg.tgz` |
| `-k`、`--keep` | 跳过将现有软件源文件批量移到备份目录的步骤；仍可能写入或覆盖脚本生成的软件源文件，详见下文 |
{.full-width}

请先将离线包放置就绪，再通过 `-p` 指定路径（或放在默认的 `/var/tmp/pkg.tgz`）。

常用示例：

```bash
./bootstrap --help                                       # 查看参数
./bootstrap -r china                                     # 使用中国镜像
./bootstrap -p /var/tmp/pkg.tgz                          # 使用已下载的离线包
./bootstrap --region china --pkg /var/tmp/pkg.tgz --keep # 组合使用参数
```

### 执行流程

在 Linux 上，脚本按以下顺序执行：

1. 检查系统、架构和包管理器。当前用户须为 `root` 或具有免密 sudo 权限；脚本只检查 sudo 并在不满足要求时退出，不会自动修改 sudo 配置。
2. 检查当前用户免密 SSH 到 `127.0.0.1` 的能力，必要时优先复用已有的无口令密钥（`id_ecdsa`、`id_ed25519`、`id_rsa`）或生成 ECDSA P-384 密钥（`~/.ssh/id_ecdsa`），并将公钥加入本机的 `~/.ssh/authorized_keys`。这不会向远程节点分发密钥。
3. 准备本地仓库：若 `/www/pigsty/repo_complete` 已存在，则直接复用，传入 `-p` 也不会重新解包。否则，若指定的离线包存在，则解压到 `/www`；解压失败或缺少完成标记时，清理不完整的 `/www/pigsty` 并报错退出。
4. 若本地仓库已就绪，则配置指向 `/www/pigsty` 的本地文件软件源；否则，联网探测成功时配置所选区域的上游源，探测失败时保留现有源。随后刷新包管理器缓存。
5. 若 `ansible-playbook` 已在 `PATH` 中，则跳过安装；否则从可用软件源安装 Ansible 及引导工具，如 `unzip`、`wget`、`sshpass` 和相应平台的依赖，并检查 Ansible 是否可用。已有 Ansible 不会跳过前面的 SSH、仓库准备和缓存刷新步骤。

当未显式覆盖包路径且默认的 `/var/tmp/pkg.tgz` 不存在、但 `/tmp/pkg.tgz` 存在时，脚本会自动回退兼容 `/tmp/pkg.tgz`。建议统一使用 `/var/tmp/pkg.tgz`（避免 `/tmp` 为内存 `tmpfs` 时空间不足或重启丢失）。即使指定的离线包不存在，脚本也会继续按上述软件源选择流程尝试在线引导。

脚本不会安装或启动 Nginx；此阶段通过本地文件软件源读取离线包。完成后再运行 `./configure` 和相应的部署剧本。

### 软件源变更

> [!WARNING] 现有软件源与 `--keep` 的边界
> 在启用本地仓库或配置上游源前，默认会将现有软件源文件 **移到备份目录**：EL 为 `/etc/yum.repos.d/backup`，Debian / Ubuntu 为 `/etc/apt/backup`。脚本结束时不会自动恢复这些文件。
>
> `-k/--keep` 跳过这一步批量移走操作，但仍会写入软件源文件：本地模式会写入 `pigsty-local.repo` 或 `pigsty-local.list`；在线上游模式会写入 `/etc/yum.repos.d/el<版本>.repo` 或覆盖 `/etc/apt/sources.list`。旧的 EL7 上游配置分支仍会移走已有 `.repo` 文件，即使使用了 `-k`。
>
> ```bash
> ./bootstrap -k # 等同于 --keep
> ```

### macOS

macOS 只能作为管理节点。脚本会跳过 Linux 的 sudo、SSH、离线解包和软件源配置步骤；若未找到 Ansible，只提示手工运行 `brew install ansible`，不会自动执行 Homebrew 安装。
