---
title: OpenTofu
weight: 390
description: 使用 OpenTofu 在公有云上创建虚拟机环境
icon: fa-solid fa-cloud
module: [PIGSTY]
categories: [教程]
---

[**OpenTofu**](https://opentofu.org/) 是一个开源的“基础设施即代码”工具，您可以使用它在公有云上一键创建虚拟机。

下面直接使用 `tofu` 命令操作云模板。目录中的 `Makefile`、`./ssh` 与 `./check` 辅助脚本同样默认使用 `IAC_CLI=tofu`，并可通过设置 `IAC_CLI=terraform` 切换为 Terraform。源码提供兼容两者的 `.tf` 示例模板，覆盖阿里云、AWS（全球与中国区）、Azure、GCP、腾讯云、Hetzner、Vultr、DigitalOcean 与 Linode；其中 `aliyun-s3.tf` 还会为 S3/pgBackRest 场景创建私有 OSS Bucket 与专用 RAM 读写凭据。


----------------

## 快速开始

### 安装 OpenTofu

在 macOS 上，您可以使用 [**Homebrew**](https://brew.sh/) 安装 OpenTofu：

```bash
brew install opentofu
tofu version
```

Debian、Ubuntu、RHEL 与其他平台请参考 [**OpenTofu 官方安装指南**](https://opentofu.org/docs/intro/install/)；软件包名和命令名都是 `tofu`。

### 初始化与应用

进入云模板目录，选择模板，初始化提供商插件，然后应用配置：

```bash
cd ~/pigsty/terraform
cp spec/aliyun.tf terraform.tf         # 选择模板
tofu init                              # 安装云提供商插件（首次使用时）
tofu plan                              # 审阅执行计划
tofu apply                             # 交互确认后创建资源
```

审阅计划后运行 `tofu apply`，并按提示输入 `yes` 确认，OpenTofu 才会创建虚拟机及相关云资源。

### 获取 IP 地址

创建完成后，打印管理节点的公网 IP 地址：

```bash
tofu output -raw meta_ip
```

### 配置 SSH 访问

全球云模板通常同时提供可直接执行的 `ssh_command` 输出：

```bash
tofu output -raw ssh_command
```

仓库中的 `./ssh` 是面向旧式“全部输出都是 IP、root 密码为 `PigstyDemo4`”模板的兼容脚本（运行前会检查 `IAC_CLI` 与 `jq` 是否已安装）：它会通过 `$IAC_CLI output -json` 遍历 IaC 输出，将其当作 IP 写入 `~/.ssh/pigsty_config`，再用 `sshpass` 分发密钥。因此它适用于 `aliyun.tf`、`aliyun-full.tf`、`aliyun-oss.tf`、`aliyun-pro.tf` 这类兼容模板；不要对包含 `ssh_command`、私网 IP 或访问密钥输出的现代模板运行它。

`./ssh` 默认调用 `tofu`（如需使用 Terraform 可执行 `IAC_CLI=terraform ./ssh`）。使用兼容脚本时：

```bash
./ssh       # 写入 SSH 配置并分发密钥
ssh meta    # 使用主机名而非 IP 登录
```

> [!NOTE] 使用 SSH 配置文件
> 如果您希望使用 `~/.ssh/pigsty_config` 中的配置，请确保在 `~/.ssh/config` 中包含以下内容：
>
> ```bash
> Include ~/.ssh/pigsty_config
> ```

### 销毁资源

测试完成后，可以一键销毁所有创建的云资源：

```bash
tofu destroy
```


----------------

## Terraform 兼容与迁移

目录和文件名继续保留为 `terraform/`、`.tf`、`terraform.tfvars`、`.terraform.lock.hcl` 与 `terraform.tfstate`，因为 OpenTofu 正式支持这些兼容名称。`Makefile`、`./ssh` 与 `./check` 均支持通过 `IAC_CLI=terraform` 选择 Terraform：

```bash
make IAC_CLI=terraform plan
```

同一个工作目录同一时间只使用一种 CLI。迁移现有 state 前应先保留副本，并比较两边的执行计划：

```bash
cp -p terraform.tfstate "terraform.tfstate.pre-tofu.$(date +%Y%m%d%H%M%S)"
terraform plan
tofu init
tofu plan
```

只有当 OpenTofu 计划与预期一致时才继续操作。重新初始化 provider 时，切勿删除 `terraform.tfstate`。


----------------

## 模板规格

Pigsty 在 [`terraform/spec/`](https://github.com/pgsty/pigsty/tree/main/terraform/spec) 目录下提供了多种预定义的云资源模板：

| 模板文件                                                                                          | 云厂商          | 说明                                                |
|-----------------------------------------------------------------------------------------------|--------------|---------------------------------------------------|
| [`aliyun.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aliyun.tf)             | 阿里云          | 单节点元节点模板，支持所有发行版和 AMD/ARM（默认）                     |
| [`aliyun-s3.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aliyun-s3.tf)       | 阿里云          | 单节点 + 私有 OSS Bucket 与 RAM 读写凭据，供 S3/pgBackRest 使用 |
| [`aliyun-full.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aliyun-full.tf)   | 阿里云          | 4 节点沙箱模板，支持所有发行版和 AMD/ARM                         |
| [`aliyun-oss.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aliyun-oss.tf)     | 阿里云          | 6 节点构建模板，支持所有发行版和 AMD/ARM                         |
| [`aliyun-pro.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aliyun-pro.tf)     | 阿里云          | 7 节点多发行版测试模板，用于跨操作系统测试                            |
| [`aws.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aws.tf)                   | AWS          | AWS 全球区域单节点，Debian 12/13，AMD/ARM                  |
| [`aws-cn.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aws-cn.tf)             | AWS          | AWS 中国区旧式单节点环境                                    |
| [`azure.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/azure.tf)               | Azure        | Azure 单节点，Debian 12/13，AMD/ARM                    |
| [`gcp.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/gcp.tf)                   | GCP          | GCP 单节点，Debian 12/13，AMD/ARM                      |
| [`qcloud.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/qcloud.tf)             | 腾讯云          | 腾讯云单节点环境                                          |
| [`hetzner.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/hetzner.tf)           | Hetzner      | 单节点，Debian 12/13，AMD/ARM                          |
| [`vultr.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/vultr.tf)               | Vultr        | 单节点，Debian 12/13，当前仅 AMD（基于 `vultr_vpc` 私有网络）       |
| [`digitalocean.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/digitalocean.tf) | DigitalOcean | 单节点，仅支持 Debian 13（`d13`），当前仅 AMD                    |
| [`linode.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/linode.tf)             | Linode       | 单节点，Debian 12/13，当前仅 AMD                          |
{.full-width .wide .expand}

使用模板时，将模板文件复制为 `terraform.tf`：

```bash
cd ~/pigsty/terraform
cp spec/aliyun-full.tf terraform.tf   # 使用阿里云 4 节点沙箱模板
tofu init && tofu apply
```


----------------

## 变量配置

各模板的变量并不完全相同。阿里云模板支持完整的多发行版矩阵，默认 `u26`；AWS 全球、Azure、GCP 与 Hetzner 支持 Debian 12/13 并可选 AMD/ARM，默认 `d12`/`amd64`；腾讯云还要求目标地域提供与实例规格兼容的 Debian 镜像。Vultr 与 Linode 支持 Debian 12/13（默认 `d12`）且当前只提供 AMD 实例选择；DigitalOcean 已下线 Debian 12 镜像，默认且仅支持 `d13`（Debian 13）与 AMD 实例。

### 架构与发行版

```hcl
variable "architecture" {
  description = "架构类型 (amd64 或 arm64)"
  type        = string
  default     = "amd64"    # 注释此行以使用 arm64
  #default     = "arm64"   # 取消注释以使用 arm64
}

variable "distro" {
  description = "发行版代码（具体集合由模板决定）"
  type        = string
  default     = "d12"       # 多数全球云模板默认 d12；DigitalOcean 仅支持且默认 d13；阿里云默认 u26
}
```

### 资源配置

阿里云模板可在 `locals` 块中配置以下资源参数；其他云模板使用各自提供商的实例、磁盘与网络变量或本地值，请以所选 `.tf` 文件为准：

```hcl
locals {
  bandwidth        = 100                    # 公网带宽 (Mbps)
  disk_size        = 40                     # 系统盘大小 (GB)
  spot_policy      = "SpotWithPriceLimit"   # 竞价策略：NoSpot, SpotWithPriceLimit, SpotAsPriceGo
  spot_price_limit = 5                      # 最高竞价价格 (仅在 SpotWithPriceLimit 时有效)
}
```


----------------

## 阿里云配置

### 凭证设置

将您的阿里云凭证添加到环境变量中，例如在 `~/.bash_profile` 或 `~/.zshrc` 中：

```bash
export ALICLOUD_ACCESS_KEY="<your_access_key>"
export ALICLOUD_SECRET_KEY="<your_secret_key>"
export ALICLOUD_REGION="cn-shanghai"
```

### 支持的镜像

Pigsty 当前推荐 Rocky Linux 10.3 / 9.9 和 Debian 13.8 / 12.15，完整列表见 [**Linux 兼容性**](/docs/ref/linux/)。

阿里云模板先按实例规格筛选公共镜像。Rocky 固定到小版本；Debian 按所选大版本与架构取最高可用小版本，再取该版本最新的标准 20 GB `alibase` 构建。下表是源码记录的 2026-12-09 上海地域（`cn-shanghai`）匹配结果。Rocky 9.9、10.3 和 Debian 13.8 在两种架构上的构建号均为 `20261126`，Debian 12.15 为 `20261123`。 [**阿里云公共镜像**](https://help.aliyun.com/zh/ecs/user-guide/public-mirroring-overview)

| 发行版                   | 代码     | x86_64 镜像前缀                       | aarch64 镜像前缀                        |
|-----------------------|--------|-----------------------------------|-------------------------------------|
| CentOS 7.9            | `el7`  | `centos_7_9_x64`                  | -                                   |
| Rocky 8.10            | `el8`  | `rockylinux_8_10_x64`             | `rockylinux_8_10_arm64`             |
| Rocky 9.9             | `el9`  | `rockylinux_9_9_x64`              | `rockylinux_9_9_arm64`              |
| Rocky 10.3            | `el10` | `rockylinux_10_3_x64`             | `rockylinux_10_3_arm64`             |
| Debian 11.11          | `d11`  | `debian_11_11_x64`                | -                                   |
| Debian 12.15          | `d12`  | `debian_12_15_x64`                | `debian_12_15_arm64`                |
| Debian 13.8           | `d13`  | `debian_13_8_x64`                 | `debian_13_8_arm64`                 |
| Ubuntu 22.04 LTS      | `u22`  | `ubuntu_22_04_x64_20G`            | `ubuntu_22_04_arm64_20G`            |
| Ubuntu 24.04 LTS      | `u24`  | `ubuntu_24_04_x64_20G`            | `ubuntu_24_04_arm64_20G`            |
| Ubuntu 26.04 LTS      | `u26`  | `ubuntu_26_04_x64_20G`            | `ubuntu_26_04_arm64_20G`            |
| Anolis 8.10           | `an8`  | `anolisos_8_10_x64`               | `anolisos_8_10_arm64`               |
| Alibaba Cloud Linux 3 | `al3`  | `aliyun_3_x64_20G_alibase_[0-9]+` | `aliyun_3_arm64_20G_alibase_[0-9]+` |
{.full-width .wide .expand}

### OSS 存储配置

`aliyun-s3.tf` 模板会额外创建 OSS 存储桶及相关权限，用于 PostgreSQL 的 PITR 备份：

- **OSS Bucket**：创建名为 `pigsty-oss` 的私有存储桶
- **RAM 用户**：创建专用的 `pigsty-oss-user` 用户
- **访问密钥**：生成 AccessKey 并保存到 `~/pigsty.sk`
- **RAM 策略**：面向读写场景，为该用户授予存储桶及桶内对象的 `oss:*` 权限


----------------

## AWS 配置

### 凭证设置

全球与中国区模板都可以读取标准 AWS 环境变量或凭证文件：

```bash
export AWS_ACCESS_KEY_ID="<your_access_key>"
export AWS_SECRET_ACCESS_KEY="<your_secret_key>"
export AWS_REGION="us-west-2"

# ~/.aws/config
[default]
region = us-west-2

# ~/.aws/credentials
[default]
aws_access_key_id = <YOUR_AWS_ACCESS_KEY>
aws_secret_access_key = <AWS_ACCESS_SECRET>
```

`aws.tf` 默认读取 `~/.ssh/id_rsa.pub`；旧式中国区 `aws-cn.tf` 则读取以下专用公钥：

```bash
~/.aws/pigsty-key.pub
```

> [!WARNING] AWS 模板需要调整
> `aws.tf` 按 Debian 大版本、HVM 和 EC2 规格支持的架构选择最新官方 AMI。源码记录的 2026-12-09 快照中，`us-west-2` 的 Debian 12 和 13 构建号分别为 `20261130-2678` 和 `20261208-2686`。`aws-cn.tf` 使用中国区固定 AMI 和 `~/.aws/pigsty-key.pub`，部署前应核对目标区域、AMI 与密钥。


----------------

## 腾讯云配置

### 凭证设置

将腾讯云凭证添加到环境变量中：

```bash
export TENCENTCLOUD_SECRET_ID="<your_secret_id>"
export TENCENTCLOUD_SECRET_KEY="<your_secret_key>"
export TENCENTCLOUD_REGION="ap-beijing"
```

腾讯云按实例规格、架构和就绪状态筛选 Debian 公共镜像，优先选择最高小版本，再取最新构建。目标地域若无匹配镜像，规划阶段会给出版本、架构、机型和地域。此项预检需要 OpenTofu 或 Terraform 1.2 及以上。

Azure 根据 VM 规格选择 `gen2` 或 `arm64` SKU 的 `latest`，GCP 根据机型选择 `debian-cloud` 的 Debian 12/13 系列（Arm 使用 `-arm64`）。Hetzner 从服务器规格读取架构并匹配系统镜像。DigitalOcean 使用 `debian-13-x64`，Linode 与 Vultr 的模板使用 x86 规格与相应的大版本镜像。

### 其他云凭证

```bash
# Azure：推荐先 az login；服务主体方式使用以下四项
export ARM_CLIENT_ID="<client_id>"
export ARM_CLIENT_SECRET="<client_secret>"
export ARM_SUBSCRIPTION_ID="<subscription_id>"
export ARM_TENANT_ID="<tenant_id>"

# GCP：也可使用 gcloud auth application-default login
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"

# Hetzner / Vultr / DigitalOcean / Linode
export HCLOUD_TOKEN="<api_token>"
export VULTR_API_KEY="<api_key>"
export DIGITALOCEAN_TOKEN="<api_token>"
export LINODE_TOKEN="<api_token>"
```

GCP 模板还要求提供 `project` 变量，例如 `tofu apply -var="project=my-project"`。除 AWS 中国区外，使用密钥认证的当前模板默认读取 `~/.ssh/id_rsa.pub`（AWS EC2 与 Azure 建机接口不支持导入 ECDSA 公钥，跨云初始密钥建议使用 RSA-4096：`ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ''`）；如需其他公钥路径，请直接修改所选模板。


----------------

## 快捷命令

Pigsty 提供默认使用 OpenTofu（`IAC_CLI ?= tofu`）的 Makefile 快捷命令与模板校验脚本；如需 Terraform，显式设置 `IAC_CLI=terraform`。

```bash
cd ~/pigsty/terraform

make init          # tofu init
make validate      # tofu validate
make plan          # tofu plan
make up            # 交互式 tofu apply + 运行旧式 ./ssh（别名 make u，仅兼容模板）
make up-auto       # 免确认 tofu apply -auto-approve + 运行旧式 ./ssh（仅兼容模板）
make apply         # 交互式 tofu apply
make apply-auto    # 免确认 tofu apply -auto-approve
make destroy       # 交互式 tofu destroy（别名 make d）
make destroy-auto  # 免确认 tofu destroy -auto-approve
make out           # tofu output
make ssh           # 运行 ./ssh 脚本配置 SSH 访问
make reset         # 重置 terraform.tf 到版本库状态（别名 make r）
./check validate   # 在隔离临时目录中批量校验 terraform.tf 与全部 spec/*.tf（等价于 ./check）
```

对于带有 `ssh_command`、私网 IP 或其他非 IP 输出的现代模板（例如升级至 `vultr_vpc` 资源的 `vultr.tf`），请直接运行 `tofu apply` 或 `make apply`，不要使用会随后调用旧式 `./ssh` 的 `make up` / `make u`。只有名称明确的 `up-auto`、`apply-auto` 与 `destroy-auto` 目标才会跳过交互确认。


----------------

## 注意事项

> [!WARNING] 云资源费用
> 使用 OpenTofu 创建的云资源会产生费用。测试完成后，请及时使用 `tofu destroy` 销毁资源，避免不必要的开支。
>
> 建议使用按量付费的实例类型进行测试。模板默认使用竞价实例（Spot Instance）以降低成本。

> [!NOTE] 默认密码
> 阿里云模板与腾讯云模板默认设置 root 密码 `PigstyDemo4`；Linode 因密码复杂度要求使用 `PigstyDemo4!`。
> AWS、Azure、GCP、Hetzner、Vultr 与 DigitalOcean 的当前模板主要使用 SSH 公钥认证，并没有统一的默认 root 密码。示例密码只能用于临时测试，生产环境必须更换或禁用密码登录。

> [!NOTE] 安全组配置
> 这些模板面向演示/开发，当前安全组或云防火墙会从 `0.0.0.0/0`（部分同时含 `::/0`）开放全部或近乎全部入站流量，而不只是 Pigsty 必需端口。
> 部署前应先限制来源网段与端口；不要原样用于生产环境。

> [!NOTE] SSH 访问
> 创建完成后，使用以下命令 SSH 登录到管理节点：
>
> ```bash
> ssh root@<public_ip>
> ```
>
> 兼容旧式输出与密码约定的阿里云模板还可以使用 `./ssh` 或 `make ssh` 写入 SSH 别名；其他模板请使用其 `ssh_command` 输出。
