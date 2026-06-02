# 第 6 章：Linux 软件包管理

> **目标读者**：具备基础 Linux 操作经验的系统管理员与运维工程师  
> **环境要求**：Ubuntu 24.04 LTS (Noble Numbat)  
> **预计学习时间**：6-8 小时  

---

## 6.1 为什么需要包管理

### 6.1.1 从源码编译的痛苦

想象你需要在 100 台服务器上安装 Nginx。如果采用源码编译方式，你需要：

1. 手动下载源码包
2. 安装编译依赖（gcc、make、pcre-devel、zlib-devel……）
3. 逐个解决依赖问题（A 依赖 B v1.2，但 C 需要 B v1.5）
4. 执行 `./configure && make && make install`
5. 重复以上步骤 100 次
6. 三个月后：哪个文件是 Nginx 的？如何卸载？如何升级？

包管理系统正是为了解决这些问题而诞生的。

### 6.1.2 包管理器的核心功能

| 功能 | 说明 | 对应命令示例 |
|------|------|-------------|
| **依赖解析** | 自动计算并安装所有依赖包 | `apt install nginx` 自动拉取 libpcre3 等 |
| **版本管理** | 跟踪已安装版本，支持升级/降级 | `apt list --upgradable` |
| **卸载追踪** | 清楚知道哪些文件属于哪个包 | `dpkg -L nginx` |
| **完整性校验** | 验证文件是否被篡改 | `dpkg --verify` |
| **仓库管理** | 集中管理软件源 | `/etc/apt/sources.list` |
| **签名验证** | 确保包来源可信 | GPG 密钥验证 |

### 6.1.3 Debian 系包管理架构

```mermaid
graph TD
    A["上游软件开发者"] -->|"发布源码"| B["Debian 维护者"]
    B -->|"打包 .deb"| C["APT 仓库 mirrors.ubuntu.com"]
    C -->|"apt update<br/>下载索引"| D["本地包索引<br/>/var/lib/apt/lists/"]
    D -->|"apt install<br/>依赖解析"| E["APT 前端<br/>apt/apt-get/aptitude"]
    E -->|"调用底层工具"| F["dpkg<br/>安装/配置/删除"]
    F -->|"写入数据库"| G["/var/lib/dpkg/<br/>status + info/"]
    F -->|"安装文件"| H["系统文件系统<br/>/usr/bin, /etc, /lib"]
    E -->|"下载 .deb"| I["/var/cache/apt/archives/"]
```

---

## 6.2 dpkg 底层包管理工具

`dpkg` 是 Debian 系最底层的包管理工具，直接操作 `.deb` 文件。APT 等前端工具最终都会调用 `dpkg` 完成实际安装。

### 6.2.1 安装本地 .deb 包

```bash
# 安装本地 .deb 文件
$ sudo dpkg -i /tmp/example_1.0_amd64.deb
Selecting previously unselected package example.
(Reading database ... 185234 files and directories currently installed.)
Preparing to unpack /tmp/example_1.0_amd64.deb ...
Unpacking example (1.0) ...
Setting up example (1.0) ...
Processing triggers for man-db (2.12.0-3) ...

# 如果缺少依赖，dpkg 会报错但不自动解决
$ sudo dpkg -i some-package.deb
dpkg: dependency problems prevent configuration of some-package:
 some-package depends on libfoo (>= 2.0); however:
  Package libfoo is not installed.

# 修复依赖（让 apt 帮你安装缺失的依赖）
$ sudo apt install -f
Reading package lists... Done
Building dependency tree... Done
The following NEW packages will be installed:
  libfoo
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
```

### 6.2.2 删除软件包

```bash
# 删除包但保留配置文件（以后重新安装可复用配置）
$ sudo dpkg -r nginx
(Reading database ... 185234 files and directories currently installed.)
Removing nginx (1.24.0-2ubuntu2) ...

# 完全清除（删除配置文件）
$ sudo dpkg -P nginx
(Reading database ... 185234 files and directories currently installed.)
Removing nginx (1.24.0-2ubuntu2) ...
Purging configuration files for nginx (1.24.0-2ubuntu2) ...
```

> **关键区别**：`dpkg -r` 删除程序和文档，但保留 `/etc/` 下的配置。  
> `dpkg -P` 连配置文件一起删除，是真正的"完全清除"。

### 6.2.3 查询包信息

```bash
# 列出所有已安装的包（极大输出，建议配合 grep）
$ dpkg -l | head -n 5
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name           Version      Architecture Description
+++-==============-============-============-=================================
ii  acl            2.3.2-1      amd64        access control list - utilities

# 搜索包含特定名称的包
$ dpkg -l | grep ssh
ii  openssh-client  1:9.6p1-3ubuntu13  amd64  secure shell (SSH) client
ii  openssh-server  1:9.6p1-3ubuntu13  amd64  secure shell (SSH) server

# 查看包安装的所有文件
$ dpkg -L openssh-server
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d
/etc/ssh/sshd_config.d/50-cloudimg-settings.conf
/lib/systemd/system/ssh.service
/usr/sbin/sshd
/usr/share/man/man5/sshd_config.5.gz
/usr/share/man/man8/sshd.8.gz
...

# 反向查找：某个文件属于哪个包
$ dpkg -S /usr/sbin/sshd
openssh-server: /usr/sbin/sshd

$ dpkg -S /etc/ssh/sshd_config
openssh-server: /etc/ssh/sshd_config
```

### 6.2.4 包完整性检查

```bash
# 检查指定包的完整性
$ sudo dpkg -C openssh-server
# 如果无输出，表示完整；否则列出问题

# 检查所有已安装软件的完整性
$ sudo dpkg --verify
# 输出被修改过的文件（字符含义：c=md5不匹配, 5=模式不匹配, U=属主不匹配）
??5??????   c /etc/ssh/sshd_config
??5??????     /etc/cron.daily/plocate
```

### 6.2.5 导出/恢复包选择状态

```bash
# 导出已安装包列表（用于迁移/备份）
$ dpkg --get-selections > ~/package-selections.txt
$ head -5 ~/package-selections.txt
acl                                             install
acpi-support                                    install
adduser                                         install
adwaita-icon-theme                              install
alsa-ucm-conf                                   install

# 在新机器上恢复安装
$ sudo dpkg --set-selections < ~/package-selections.txt
$ sudo apt-get dselect-upgrade
```

---

## 6.3 APT 架构详解

### 6.3.1 sources.list 格式

APT 的核心配置文件是 `/etc/apt/sources.list`，Ubuntu 24.04 已将主配置拆分到 `/etc/apt/sources.list.d/ubuntu.sources` 中。

```bash
# 查看 Ubuntu 24.04 的软件源配置
$ cat /etc/apt/sources.list.d/ubuntu.sources
Types: deb
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-backports
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg

Types: deb
URIs: http://security.ubuntu.com/ubuntu/
Suites: noble-security
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

**传统单行格式**（`/etc/apt/sources.list` 中也支持）：

```
deb http://archive.ubuntu.com/ubuntu/ noble main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ noble-updates main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ noble-backports main restricted universe multiverse
deb http://security.ubuntu.com/ubuntu/ noble-security main restricted universe multiverse
```

格式解析：`deb <URI> <发行版/版本代号> <组件1> <组件2> ...`

### 6.3.2 仓库组件（Components）

| 组件 | 说明 | 典型内容 |
|------|------|---------|
| **main** | Ubuntu 官方支持的自由软件 | bash, systemd, apt |
| **universe** | 社区维护的自由软件 | htop, neofetch, docker.io |
| **multiverse** | 非自由软件 | ubuntu-restricted-extras |
| **restricted** | 官方支持但非自由的驱动 | nvidia-driver-* |

### 6.3.3 仓库目录结构

当 APT 执行 `apt update` 时，会下载每个源的以下索引文件：

```
dists/noble/
├── Release                    # 仓库元信息（签名、组件列表）
├── Release.gpg                # GPG 签名
├── main/
│   ├── binary-amd64/
│   │   ├── Packages.gz        # 包元信息（名称、版本、依赖）
│   │   ├── Packages.xz
│   │   └── Release
│   ├── binary-i386/
│   └── source/
│       └── Sources.gz
├── universe/
│   └── ...
└── ...
```

---

## 6.4 apt vs apt-get vs apt-cache

Ubuntu 16.04 起推荐使用 `apt` 命令，它整合了 `apt-get` 和 `apt-cache` 的常用功能。

| 功能 | apt | apt-get | apt-cache |
|------|-----|---------|-----------|
| 安装包 | `apt install` | `apt-get install` | — |
| 删除包 | `apt remove` | `apt-get remove` | — |
| 更新索引 | `apt update` | `apt-get update` | — |
| 升级包 | `apt upgrade` | `apt-get upgrade` | — |
| 搜索包 | `apt search` | — | `apt-cache search` |
| 显示包信息 | `apt show` | — | `apt-cache show` |
| 列出包 | `apt list` | — | — |
| 编辑软件源 | `apt edit-sources` | — | — |
| 进度条 | ✅ 彩色进度条 | ❌ | ❌ |
| 脚本稳定性 | ❌（输出格式可能变化） | ✅（输出稳定） | ✅（输出稳定） |

> **最佳实践**：日常操作使用 `apt`，脚本中使用 `apt-get`。

---

## 6.5 apt 命令详解

### 6.5.1 更新与升级

```bash
# 更新包索引（必须执行此命令才能看到最新变化）
$ sudo apt update
Hit:1 http://security.ubuntu.com/ubuntu noble-security InRelease
Hit:2 http://archive.ubuntu.com/ubuntu noble InRelease
Hit:3 http://archive.ubuntu.com/ubuntu noble-updates InRelease
Hit:4 http://archive.ubuntu.com/ubuntu noble-backports InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
15 packages can be upgraded. Run 'apt list --upgradable' to see them.

# 查看可升级的包
$ apt list --upgradable
Listing... Done
curl/noble-updates 8.5.0-2ubuntu10.3 amd64 [upgradable from: 8.5.0-2ubuntu10.2]
libcurl4/noble-updates 8.5.0-2ubuntu10.3 amd64 [upgradable from: 8.5.0-2ubuntu10.2]
openssh-client/noble-updates 1:9.6p1-3ubuntu13.4 amd64 [upgradable from: 1:9.6p1-3ubuntu13.3]

# 升级所有已安装的包（保守升级，不删除包）
$ sudo apt upgrade

# 完全升级（必要时会删除冲突的旧包）
$ sudo apt full-upgrade

# 列出所有已安装的包
$ apt list --installed | wc -l
1923

# 列出所有可升级的包
$ apt list --upgradable
```

### 6.5.2 安装与删除

```bash
# 安装单个包
$ sudo apt install nginx
Reading package lists... Done
Building dependency tree... Done
The following additional packages will be installed:
  nginx-common nginx-core
Suggested packages:
  fcgiwrap nginx-doc
The following NEW packages will be installed:
  nginx nginx-common nginx-core
0 upgraded, 3 newly installed, 0 to remove and 0 not upgraded.
Need to get 589 kB of archives.
After this operation, 2,173 kB of additional disk space will be used.
Do you want to continue? [Y/n]

# 安装多个包
$ sudo apt install vim htop curl git

# 安装特定版本
$ sudo apt install nginx=1.24.0-2ubuntu2

# 下载 .deb 但不安装（到 /var/cache/apt/archives/）
$ sudo apt download nginx

# 模拟安装（只显示会做什么，不实际执行）
$ sudo apt install -s nginx

# 删除包（保留配置文件）
$ sudo apt remove nginx

# 完全清除（删除配置文件）
$ sudo apt purge nginx

# 自动删除不再需要的依赖
$ sudo apt autoremove
Reading package lists... Done
Building dependency tree... Done
The following packages will be REMOVED:
  libapache2-mod-php8.3 nginx-common nginx-core
0 upgraded, 0 newly installed, 3 to remove and 0 not upgraded.

# 清理下载的 .deb 缓存
$ sudo apt autoclean         # 只删除已过时的包
$ sudo apt clean             # 删除所有缓存的 .deb
```

### 6.5.3 搜索与查看

```bash
# 搜索包（名称和描述）
$ apt search webserver
Sorting... Done
Full Text Search... Done
apache2/noble 2.4.58-1ubuntu5 amd64
  Apache HTTP Server
nginx/noble 1.24.0-2ubuntu2 amd64
  small, powerful, scalable web/proxy server
caddy/noble 2.7.6-1 amd64
  Fast, multi-platform web server

# 查看包详细信息
$ apt show nginx
Package: nginx
Version: 1.24.0-2ubuntu2
Priority: optional
Section: web
Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
Depends: nginx-core (>= 1.24.0-2ubuntu2) | nginx-full (>= 1.24.0-2ubuntu2)
Suggests: fcgiwrap, nginx-doc
Homepage: https://nginx.org
Download-Size: 3,656 B
APT-Sources: http://archive.ubuntu.com/ubuntu noble/main amd64 Packages
Description: small, powerful, scalable web/proxy server
 Nginx is a web server and a reverse proxy server for HTTP, SMTP,
 POP3 and IMAP protocols.
```

---

## 6.6 apt-mark 锁定软件版本

在生产环境中，有时需要锁定特定软件版本防止意外升级。

```bash
# 锁定 nginx 版本（阻止升级）
$ sudo apt-mark hold nginx
nginx set on hold.

# 查看被锁定的包
$ apt-mark showhold
nginx

# 解除锁定
$ sudo apt-mark unhold nginx
Canceled hold on nginx.

# 标记为手动安装（防止被 autoremove 删除）
$ sudo apt-mark manual nginx

# 查看哪些包是自动安装的
$ apt-mark showauto | head -5
```

---

## 6.7 PPA 个人软件包存档

PPA（Personal Package Archive）是 Launchpad 提供的第三方软件仓库。

```bash
# 添加 PPA
$ sudo add-apt-repository ppa:deadsnakes/ppa
Repository: 'deb https://ppa.launchpadcontent.net/deadsnakes/ppa/ubuntu/ noble main'
Description:
 Python versions maintained by the deadsnakes team.
More info: https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa
Adding repository.
Press [ENTER] to continue or Ctrl-c to cancel.
Adding deb entry to /etc/apt/sources.list.d/deadsnakes-ubuntu-ppa-noble.list
Adding deb-src entry to /etc/apt/sources.list.d/deadsnakes-ubuntu-ppa-noble.list
Get:1 https://ppa.launchpadcontent.net/deadsnakes/ppa/ubuntu noble InRelease [18.1 kB]
Hit:2 http://archive.ubuntu.com/ubuntu noble InRelease
...
OK

# 添加 PPA 后更新索引
$ sudo apt update

# 从指定 PPA 安装包
$ sudo apt install python3.12

# 列出已添加的 PPA
$ ls /etc/apt/sources.list.d/
deadsnakes-ubuntu-ppa-noble.list

# 移除 PPA
$ sudo add-apt-repository --remove ppa:deadsnakes/ppa
```

### PPA 安全性考量

| 风险 | 缓解措施 |
|------|---------|
| 恶意代码 | 仅添加可信来源的 PPA |
| 依赖冲突 | PPA 可能替换系统关键库 |
| 缺乏维护 | 检查 PPA 的活跃度和支持版本 |
| 升级问题 | 发行版升级前移除所有 PPA |

```bash
# 查看 PPA 包的优先级
$ apt-cache policy python3.12
python3.12:
  Installed: (none)
  Candidate: 3.12.3-1+noble1
  Version table:
     3.12.3-1+noble1 500
        500 https://ppa.launchpadcontent.net/deadsnakes/ppa/ubuntu noble/main amd64 Packages
```

---

## 6.8 /etc/apt/preferences.d/ Pinning 包优先级

当多个源提供同一个包的不同版本时，APT 通过优先级（pin priority）决定安装哪个版本。

```bash
# 创建 pinning 配置文件
$ sudo cat > /etc/apt/preferences.d/nginx-pin << 'EOF'
Package: nginx
Pin: release a=noble-backports
Pin-Priority: 1001

Package: nginx
Pin: version 1.18.*
Pin-Priority: 50
EOF

# 优先级含义：
# 1001+ : 即使会降级也安装
# 990-1000 : 当目标发行版没有此包时安装（--target-release）
# 500-989 : 包版本高于已安装版本时安装
# 100-499 : 包版本高于已安装版本且没有更新版本来自优先级更高的源时
# 1-99 : 只有当没有其他版本可用时才安装
# -1 : 永远不安装（完全阻止）
# 0 : 未指定优先级

# 查看包的优先级
$ apt-cache policy nginx
nginx:
  Installed: 1.24.0-2ubuntu2
  Candidate: 1.24.0-2ubuntu2
  Version table:
 *** 1.24.0-2ubuntu2 500
        500 http://archive.ubuntu.com/ubuntu noble/main amd64 Packages
        100 /var/lib/dpkg/status
```

---

## 6.9 .deb 包内部结构

`.deb` 文件本质是 `ar` 归档文件，包含三部分：

```bash
# 解剖 .deb 包
$ mkdir /tmp/deb-inspect && cd /tmp/deb-inspect
$ apt download nginx
$ ar x nginx_1.24.0-2ubuntu2_amd64.deb
$ ls -la
-rw-r--r-- 1 root root      12 debian-binary    # deb 格式版本号（通常是 2.0）
-rw-r--r-- 1 root root 2885680 control.tar.zst   # 控制信息归档
-rw-r--r-- 1 root root    3640 data.tar.zst      # 要安装的文件归档

# 查看 control 文件
$ tar --zstd -xf control.tar.zst
$ ls
control  md5sums  postinst  postrm  preinst  prerm  templates

# control 文件示例
$ cat control
Package: nginx
Version: 1.24.0-2ubuntu2
Architecture: amd64
Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
Depends: nginx-core (>= 1.24.0-2ubuntu2) | nginx-full (>= 1.24.0-2ubuntu2)
Suggests: fcgiwrap, nginx-doc
Description: small, powerful, scalable web/proxy server
```

### 维护者脚本说明

| 脚本 | 执行时机 |
|------|---------|
| **preinst** | 安装前，解包完成后 |
| **postinst** | 安装后，文件安装完成后 |
| **prerm** | 删除前 |
| **postrm** | 删除后 |

```mermaid
graph LR
    A["dpkg -i pkg.deb"] --> B["解包 data.tar"]
    B --> C["preinst 执行"]
    C --> D["安装文件到系统"]
    D --> E["postinst 执行"]
    E --> F["安装完成"]

    G["dpkg -r pkg"] --> H["prerm 执行"]
    H --> I["删除文件"]
    I --> J["postrm 执行"]
    J --> K["删除完成"]
```

---

## 6.10 Snap 快照包管理

Snap 是 Canonical 推出的跨发行版包管理方案，自带沙箱隔离。

```bash
# 查找 snap 包
$ snap find vscode
Name              Version        Publisher   Notes    Summary
code              1.97.2         snapcrafters classic  Visual Studio Code

# 安装 snap 包
$ sudo snap install code --classic
code 1.97.2 from Snapcrafters installed

# 列出已安装的 snap
$ snap list
Name    Version        Rev    Tracking       Publisher   Notes
code    1.97.2         192    latest/stable  snapcraft☁  classic
core22  20240408       1122   latest/stable  canonical✓  base
snapd   2.63           20630  latest/stable  canonical✓  snapd

# 查看 snap 详情
$ snap info code
name:      code
summary:   Visual Studio Code
publisher: Snapcrafters
store-url: https://snapcraft.io/code
channels:
  latest/stable:    1.97.2               2025-02-15 (192) 108MB classic
  latest/candidate: 1.98.0-rc1           2025-02-20 (196) 108MB classic
  latest/beta:      ↑
  latest/edge:      1.99.0-1740546878    2025-02-26 (198) 112MB classic

# 刷新（升级）所有 snap
$ sudo snap refresh

# 回滚到上一个版本
$ sudo snap revert code

# 删除 snap
$ sudo snap remove code
```

### Snap 隔离模式（Confinement）

| 模式 | 说明 |
|------|------|
| **strict** | 完全沙箱隔离，只能通过 interfaces 与系统交互 |
| **classic** | 类似传统包，可完整访问系统（需审核） |
| **devmode** | 开发模式，宽松限制，仅用于开发 |

---

## 6.11 Snap vs Flatpak vs AppImage

| 特性 | Snap | Flatpak | AppImage |
|------|------|---------|----------|
| **开发者** | Canonical | 社区（Red Hat 支持） | 社区 |
| **沙箱** | 强制（strict/classic/devmode） | 强制（Bubblewrap） | 无 |
| **中央商店** | Snap Store | Flathub | 无（自行分发） |
| **自动更新** | ✅ 自动后台更新 | ✅ 可选自动更新 | ❌ 需手动替换 |
| **依赖** | 无（包含所有运行时） | 需要 Runtime | 无（完全自包含） |
| **安装大小** | 较大 | 较大（共享 Runtime） | 最大 |
| **桌面集成** | 好 | 好 | 一般 |
| **启动速度** | 较慢（首次需解压） | 较慢 | 快 |
| **适用场景** | Ubuntu 生态 | 跨发行版桌面应用 | 便携/一次性应用 |
| **包管理** | `snap` 命令 | `flatpak` 命令 | .AppImage 文件 |

---

## 6.12 源码编译安装

当仓库中版本过旧或需要自定义编译选项时，需要从源码编译。

### 6.12.1 编译环境准备

```bash
# 安装基础编译工具链
$ sudo apt install build-essential
# build-essential 包含：
#   gcc/g++ : GNU C/C++ 编译器
#   make    : 构建自动化工具
#   libc6-dev : C 标准库头文件
#   dpkg-dev : Debian 包开发工具

# 安装常用编译依赖
$ sudo apt install pkg-config autoconf automake libtool cmake
```

### 6.12.2 典型编译流程

以下以编译安装 Nginx 为示例：

```bash
# 1. 下载源码
$ wget https://nginx.org/download/nginx-1.26.0.tar.gz
$ tar xzf nginx-1.26.0.tar.gz
$ cd nginx-1.26.0/

# 2. 安装编译依赖（根据 ./configure 输出补全）
$ sudo apt install libpcre3-dev zlib1g-dev libssl-dev

# 3. 配置（检测系统环境、设置选项）
$ ./configure \
    --prefix=/usr/local/nginx \
    --sbin-path=/usr/local/nginx/sbin/nginx \
    --conf-path=/usr/local/nginx/conf/nginx.conf \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_gzip_static_module
checking for OS
 + Linux 6.8.0-31-generic x86_64
checking for C compiler ... found
 + using GNU C compiler
 + gcc version: 13.2.0 (Ubuntu 13.2.0-23ubuntu4)
checking for PCRE library ... found
checking for OpenSSL library ... found
Configuration summary
  + using system PCRE library
  + using system OpenSSL library
  + using system zlib library
  nginx path prefix: "/usr/local/nginx"
  nginx binary file: "/usr/local/nginx/sbin/nginx"

# 4. 编译（-j$(nproc) 使用所有 CPU 核心并行编译）
$ make -j$(nproc)

# 5. 安装
$ sudo make install

# 6. 验证
$ /usr/local/nginx/sbin/nginx -V
nginx version: nginx/1.26.0
built by gcc 13.2.0 (Ubuntu 13.2.0-23ubuntu4)
configure arguments: --prefix=/usr/local/nginx --with-http_ssl_module ...
```

### 6.12.3 checkinstall 替代 make install

`checkinstall` 能追踪 `make install` 安装的所有文件，生成并安装 `.deb` 包，便于后续卸载。

```bash
# 安装 checkinstall
$ sudo apt install checkinstall

# 用 checkinstall 替代 make install
$ sudo checkinstall --pkgname=nginx-custom \
    --pkgversion=1.26.0 \
    --pkgrelease=1 \
    --maintainer="admin@example.com" \
    --provides=nginx \
    make install

# 输出示例：
# Done. The new package has been installed and saved to
# /home/user/nginx-1.26.0/nginx-custom_1.26.0-1_amd64.deb

# 现在可以用 dpkg/apt 管理了
$ dpkg -l | grep nginx-custom
ii  nginx-custom  1.26.0-1  amd64  Package created with checkinstall

# 卸载也很简单
$ sudo apt remove nginx-custom
```

---

## 6.13 实践练习

### 练习 1：基础 APT 操作
1. 执行 `sudo apt update` 查看有哪些源在更新
2. 使用 `apt list --upgradable` 列出可升级的包
3. 使用 `apt search "http server"` 搜索 Web 服务器包
4. 使用 `apt show apache2` 查看 Apache 的详细信息
5. 安装 `htop` 并使用它

### 练习 2：包信息查询
1. 使用 `dpkg -L htop` 查看 htop 安装的所有文件
2. 使用 `dpkg -S /usr/bin/htop` 确认该文件属于哪个包
3. 使用 `dpkg -l | grep python3` 查看所有已安装的 Python3 相关包
4. 使用 `apt-cache policy systemd` 查看 systemd 的版本来源和优先级

### 练习 3：版本锁定
1. 安装一个包（如 `curl`）
2. 使用 `apt-mark hold curl` 锁定它
3. 执行 `apt-mark showhold` 确认锁定
4. 尝试 `sudo apt upgrade` 观察 curl 是否被跳过
5. 使用 `apt-mark unhold curl` 解除锁定

### 练习 4：PPA 管理
1. 添加 `ppa:deadsnakes/ppa`
2. 查看 `/etc/apt/sources.list.d/` 下的新文件
3. 使用 `apt-cache policy python3.12` 查看优先级
4. 移除该 PPA 并清理

### 练习 5：源码编译
1. 下载最新的 `htop` 源码（从 GitHub）
2. 安装编译依赖（`build-essential libncurses-dev`）
3. 执行 `./autogen.sh && ./configure && make`
4. 用 `checkinstall` 打包为 `.deb` 并安装
5. 验证安装并通过 `dpkg -l | grep htop` 确认

### 练习 6：Snap 操作
1. 使用 `snap find "text editor"` 搜索编辑器
2. 安装 `snap install notes` 或另一个轻量 snap
3. 使用 `snap list` 查看所有 snap
4. 使用 `snap connections <snap名>` 查看接口权限
5. 删除该 snap

---

> **📝 章节小结**  
> 本章覆盖了 Ubuntu 软件包管理的完整生态：从底层 `dpkg` 到高级 `apt`，再到跨发行版的 Snap/Flatpak/AppImage，以及源码编译和 `checkinstall`。掌握这些技能后，你将能自信地管理任何 Debian 系 Linux 系统的软件生命周期。
