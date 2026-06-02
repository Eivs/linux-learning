# 第 1 章：Linux 入门与安装

> **学习目标**：理解 Linux 的历史背景、发行版生态、核心概念，并掌握最基础的命令行操作。
> **适用环境**：Ubuntu 24.04 LTS (Noble Numbat)

---

## 1.1 Linux 的起源

### 1.1.1 历史背景

1991 年，芬兰赫尔辛基大学的学生 **Linus Torvalds** 因为对 Minix（Andrew Tanenbaum 开发的教学用 UNIX 系统）的局限性感到不满，开始着手编写自己的操作系统内核。1991 年 8 月 25 日，他在 comp.os.minix 新闻组发布了著名的公告：

> "I'm doing a (free) operating system (just a hobby, won't be big and professional like gnu)..."

这段谦逊的开场白开启了整个 Linux 时代。1991 年 9 月 17 日，Linux 内核 0.01 版本发布，仅有约 1 万行代码。而到今天，Linux 内核已超过 3000 万行代码，运行在从超级计算机到 Android 手机的数十亿台设备上。

### 1.1.2 GNU 项目与 GPL

Linux 的成功离不开 **GNU 项目**。1983 年，Richard Stallman 发起了 GNU（GNU's Not Unix）项目，目标是创建一个完全自由、类 UNIX 的操作系统。到 1991 年，GNU 项目已经完成了编译器（GCC）、调试器（GDB）、Shell（Bash）、编辑器（Emacs）等大量工具，但独缺一个可用的内核。

Linux 内核填补了这个空白，形成了完整的 **GNU/Linux 操作系统**。这也是为什么自由软件基金会（FSF）坚持称之为"GNU/Linux"的原因——Linux 内核加上 GNU 工具链才构成完整的系统。

**GPL（GNU General Public License）** 是 Linux 采用的许可证，其核心原则是 **Copyleft**：

- 任何人都可以自由使用、修改和分发软件
- 修改后的代码必须以同样的 GPL 许可证发布
- 衍生作品也必须保持开源
- 确保软件永远保持自由，不被私有化

这一定位奠定了整个开源运动的基石，也使得 Linux 获得了全球开发者社区的巨大贡献。

### 1.1.3 Linux 内核 vs 发行版

理解这两个概念对于学习 Linux 至关重要：

| 概念 | 说明 |
|------|------|
| **Linux 内核 (Kernel)** | 操作系统的核心，负责硬件管理、进程调度、内存管理、文件系统、网络协议栈等底层功能 |
| **Linux 发行版 (Distribution)** | 内核 + GNU 工具集 + 包管理器 + 桌面环境 + 预配置的完整操作系统 |

可以将内核类比为汽车的引擎，而发行版则是整车——同一款引擎可以用在不同的车型上。

---

## 1.2 Linux 发行版家族

### 1.2.1 三大主流家族

Linux 发行版主要分为三大派系，每种有其独特的设计哲学：

#### Debian 系（本教程重点）

- **代表发行版**：Debian, Ubuntu, Linux Mint, Kali Linux, Pop!_OS
- **包管理器**：APT (Advanced Package Tool), dpkg
- **包格式**：`.deb`
- **特点**：
  - 以稳定性著称，社区驱动
  - Debian 分为 stable/testing/unstable 三个分支
  - Ubuntu 基于 Debian unstable/testing 进行二次开发
  - 软件包生态最为丰富
  - 适合从桌面到服务器的各种场景

**Debian 分支说明：**

| 分支 | 代号示例 | 用途 |
|------|----------|------|
| **stable** | Bookworm (12) | 生产服务器，经过严格测试 |
| **testing** | Trixie | 下一个 stable 的候选，较新但经过一定测试 |
| **unstable** | Sid (永远叫 Sid) | 滚动更新，最新的软件包，开发用 |

#### Red Hat 系

- **代表发行版**：Red Hat Enterprise Linux (RHEL), Fedora, CentOS Stream, Rocky Linux, AlmaLinux
- **包管理器**：DNF/YUM, RPM
- **包格式**：`.rpm`
- **特点**：
  - 企业级支持，商业生态完善
  - SELinux 深度集成
  - Fedora 作为新技术试验田，RHEL 作为稳定企业版
  - 在美国企业市场占据主导地位

#### Arch 系

- **代表发行版**：Arch Linux, Manjaro, EndeavourOS
- **包管理器**：pacman
- **包格式**：`.pkg.tar.zst`
- **特点**：
  - 滚动发布（Rolling Release），没有版本号概念
  - 极简主义，安装后只提供基础系统
  - AUR (Arch User Repository) 社区驱动，几乎涵盖所有软件
  - 适合喜欢深度定制和"折腾"的高级用户
  - 拥有极佳的技术文档——Arch Wiki

### 1.2.2 为什么选择 Ubuntu 24.04

本教程选择 Ubuntu 24.04 LTS（代号 Noble Numbat）作为教学环境，原因如下：

1. **LTS 长期支持**：提供 5 年安全更新（至 2029 年），Ubuntu Pro 可延长至 12 年
2. **社区最大**：遇到问题容易找到解决方案，Ask Ubuntu 和论坛资源丰富
3. **软件生态最好**：绝大多数 Linux 软件都有 `.deb` 包或 Snap 包
4. **新手友好**：安装简单，默认配置开箱即用
5. **服务器首选**：在云端部署中市场占有率最高

### 1.2.3 Ubuntu 24.04 新特性

Ubuntu 24.04 LTS 于 2024 年 4 月发布，带来了多项重要更新：

- **内核**：Linux Kernel 6.8，支持更新的硬件
- **桌面环境**：GNOME 46，带来改进的文件管理器、设置面板和性能优化
- **安装器**：全新的 Flutter 界面安装器，支持无障碍功能
- **网络**：Netplan 1.0 作为默认网络配置工具
- **安全**：默认启用 TPM 全磁盘加密（FDE）支持
- **软件更新**：GCC 14, Python 3.12, OpenJDK 21, Rust 1.77
- **App Center**：全新的软件中心，整合 Snap 和 DEB 应用

---

## 1.3 核心概念

### 1.3.1 内核（Kernel）

Linux 内核是操作系统的心脏，运行在最高特权级别（Ring 0）。其主要职责包括：

- **进程管理**：创建、调度、终止进程；多任务处理
- **内存管理**：虚拟内存、分页、内存映射
- **设备驱动**：管理硬件设备，提供统一接口
- **文件系统**：VFS（虚拟文件系统交换层），支持多种文件系统
- **网络协议栈**：TCP/IP、UDP、Socket 抽象
- **安全**：权限检查、capabilities、namespace 隔离

查看当前内核版本：

```bash
$ uname -r
6.8.0-31-generic
```

内核版本号含义：
- **6**：主版本号
- **8**：次版本号（奇数=开发版，偶数=稳定版）
- **0**：修订号
- **31-generic**：发行版补丁级别和内核类型

### 1.3.2 Shell

Shell 是用户与内核之间的命令行解释器。它接收用户输入的命令，解析后调用相应的程序。

**两大主流 Shell：**

| Shell | 全称 | 特点 |
|-------|------|------|
| **bash** | Bourne Again SHell | Linux 默认 Shell，兼容 POSIX，功能全面 |
| **zsh** | Z Shell | 更强的自动补全、主题支持（oh-my-zsh）、插件系统 |

查看当前使用的 Shell：

```bash
$ echo $SHELL
/bin/bash

$ cat /etc/shells    # 查看系统安装的所有 Shell
/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
/usr/bin/rbash
/usr/bin/sh
/usr/bin/dash
/bin/zsh
/usr/bin/zsh
```

### 1.3.3 终端与终端模拟器

**终端（Terminal）** 的历史可追溯到大型机时代的电传打字机。在 Linux 中：

- **物理终端（tty）**：`/dev/tty1` ~ `/dev/tty6`，Ctrl+Alt+F1~F6 切换
- **伪终端（pty）**：终端模拟器内部使用
- **终端模拟器**：在图形环境中模拟终端的程序
  - GNOME Terminal（Ubuntu 默认）
  - Konsole（KDE）
  - Alacritty（GPU 加速）
  - Tmux/Screen（终端复用器）

按 `Ctrl+Alt+F3` 进入纯文本终端，按 `Ctrl+Alt+F1` 返回图形界面。

### 1.3.4 图形系统：X Window 与 Wayland

Linux 的图形系统采用客户端-服务器架构：

**X Window System (X11/Xorg)**：
- 1984 年诞生于 MIT
- 服务器负责管理显示、输入设备
- 客户端（应用程序）通过网络协议与服务器通信
- 历经 40 年，架构老旧，存在安全性和性能问题

**Wayland**：
- 新一代显示协议，旨在替代 X11
- 更简单的架构，更好的安全性（每个客户端相互隔离）
- Ubuntu 24.04 默认使用 Wayland
- 不兼容部分老旧应用

```bash
$ echo $XDG_SESSION_TYPE   # 查看当前显示协议
wayland

$ echo $WAYLAND_DISPLAY    # 查看 Wayland 套接字
wayland-0
```

---

## 1.4 虚拟机安装要点

### 1.4.1 VirtualBox 配置建议

在 VirtualBox 中安装 Ubuntu 24.04 的推荐配置：

| 配置项 | 推荐值 | 说明 |
|--------|--------|------|
| **内存** | 4096 MB 以上 | 少于 2GB 会严重影响体验 |
| **CPU** | 2 核以上 | 编译等任务需要多核 |
| **显存** | 128 MB | 启用 3D 加速 |
| **磁盘** | 25 GB 以上 | 动态分配 VDI 格式 |
| **网络** | NAT + Host-Only | NAT 上外网，Host-Only 用于 SSH |

### 1.4.2 安装后必做配置

```bash
# 1. 安装 Guest Additions（增强功能）
sudo apt update
sudo apt install build-essential dkms linux-headers-$(uname -r)
# 然后在 VirtualBox 菜单：设备 → 安装增强功能

# 2. 将用户加入 vboxsf 组（共享文件夹权限）
sudo usermod -aG vboxsf $USER

# 3. 更换国内镜像源（提升下载速度）
sudo sed -i 's/archive.ubuntu.com/mirrors.aliyun.com/g' /etc/apt/sources.list.d/ubuntu.sources

# 4. 安装常用工具
sudo apt install -y vim git curl wget htop net-tools openssh-server
```

---

## 1.5 首次登录命令

登录系统后，打开终端，逐一尝试以下命令。每个命令都会验证你对系统的认知。

### 1.5.1 身份与环境

```bash
$ whoami
user
# whoami 告诉你"你是谁"——当前登录的用户名

$ echo "Hello, Linux World!"
Hello, Linux World!
# echo 将文本输出到屏幕

$ echo $USER
user
# $USER 是环境变量，存储当前用户名

$ who
user     tty2         2025-06-02 09:15 (tty2)
user     pts/0        2025-06-02 09:30 (192.168.1.100)
# who 列出当前所有登录的用户及其终端

$ w
 09:35:21 up 20 min,  2 users,  load average: 0.08, 0.12, 0.15
USER   TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
user   tty2     tty2             09:15   20:00   0.02s  0.00s /usr/bin/gnome-shell
user   pts/0    192.168.1.100    09:30    0.00s  0.05s  0.01s w
# w 比 who 更详细，包含系统负载和用户当前活动

$ id
uid=1000(user) gid=1000(user) groups=1000(user),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users)
# id 显示用户的 UID、GID 和附加组
```

### 1.5.2 日期与时间

```bash
$ date
2025年 06月 02日 星期一 09:36:42 CST
# date 显示当前日期和时间

$ date +"%Y-%m-%d %H:%M:%S"
2025-06-02 09:36:45
# 自定义日期格式

$ cal
      六月 2025
日 一 二 三 四 五 六
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
29 30
# cal 显示日历

$ uptime
 09:37:01 up 22 min,  2 users,  load average: 0.05, 0.10, 0.13
# uptime 显示系统运行了多久
```

### 1.5.3 主机与系统信息

```bash
$ hostname
ubuntu-server
# hostname 显示主机名

$ hostname -I
192.168.1.100 10.0.2.15
# -I 显示所有网络接口的 IP 地址

$ uname
Linux
# uname 显示系统名称

$ uname -a
Linux ubuntu-server 6.8.0-31-generic #31-Ubuntu SMP PREEMPT_DYNAMIC \
  Tue Apr 30 12:34:56 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux
# -a 显示完整系统信息：
#   内核名称、主机名、内核版本、发行信息
#   构建时间、CPU 架构、操作系统

$ uname -r          # 仅内核版本
6.8.0-31-generic

$ uname -m          # 仅硬件架构
x86_64

$ lsb_release -a    # Ubuntu 发行版信息
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 24.04 LTS
Release:        24.04
Codename:       noble
```

---

## 1.6 帮助系统

Linux 拥有非常完善的帮助系统。学会查阅文档是成为 Linux 高手的第一步。

### 1.6.1 man — 系统参考手册

`man`（manual）是最重要的帮助命令。手册共分 9 个章节：

| 章节 | 内容 |
|------|------|
| 1 | 用户命令（如 ls, cp） |
| 2 | 系统调用（如 open, read） |
| 3 | 库函数（如 printf, malloc） |
| 4 | 设备文件和特殊文件（如 /dev/null） |
| 5 | 配置文件格式（如 /etc/passwd） |
| 6 | 游戏 |
| 7 | 杂项（如 signal, socket） |
| 8 | 系统管理命令（如 mount） |
| 9 | 内核例程 |

```bash
$ man ls                    # 查看 ls 命令的手册
$ man 5 passwd              # 查看 /etc/passwd 文件格式（第 5 章）
$ man 2 open                # 查看 open 系统调用（第 2 章）
$ man -k password           # 搜索密码相关的手册页（等同于 apropos）
$ man -f passwd             # 查看 passwd 在各章节中的条目（等同于 whatis）
```

在 man 页面中常用的快捷键：

| 按键 | 功能 |
|------|------|
| `Space` / `f` | 向下翻一页 |
| `b` | 向上翻一页 |
| `Enter` / `j` | 向下滚一行 |
| `k` | 向上滚一行 |
| `/关键词` | 向下搜索关键词 |
| `?关键词` | 向上搜索关键词 |
| `n` | 跳到下一个搜索结果 |
| `N` | 跳到上一个搜索结果 |
| `g` | 跳到开头 |
| `G` | 跳到末尾 |
| `q` | 退出 |

### 1.6.2 --help 选项

大多数命令支持 `--help` 选项，提供简洁的使用说明：

```bash
$ ls --help
用法：ls [选项]... [文件]...
列出目录内容。

必选参数对长短选项同时适用。
  -a, --all                  不隐藏任何以 . 开始的项目
  -l                          使用较长格式列出信息
  -h, --human-readable        与 -l 或 -s 一起，以人类可读的格式输出大小
  ...

$ grep --help | head -20
用法: grep [选项]... 模式 [文件]...
在每个文件或标准输入中查找模式。
模式默认为基本正则表达式（BRE）。
```

### 1.6.3 info — GNU 超文本文档

`info` 是 GNU 项目的超文本帮助系统，比 man 更详细，支持内部链接导航：

```bash
$ info coreutils     # 查看 coreutils 的 info 文档
$ info grep          # 查看 grep 的详细文档
```

info 中的导航键：
- `n` — 下一节点
- `p` — 上一节点
- `u` — 上一层节点
- `l` — 返回上一个访问的节点
- `Tab` — 跳转到下一个超链接
- `Enter` — 跟随超链接
- `q` — 退出

### 1.6.4 命令定位工具

```bash
$ type ls
ls 是 `ls --color=auto' 的别名
# type 告诉你一个命令是别名、内置命令还是外部程序

$ type cd
cd 是 shell 内建
# cd 是 Shell 内置命令，不是外部程序

$ which ls
/usr/bin/ls

$ which cp rm mv
/usr/bin/cp
/usr/bin/rm
/usr/bin/mv

$ whereis ls
ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz
# whereis 同时显示二进制文件、源码和手册页位置

$ whatis ls
ls (1)               - 列目录内容

$ apropos "directory list"
dir (1)              - 简单地列出目录内容
ls (1)               - 列目录内容
vdir (1)             - 列出目录内容
```

---

## 1.7 关机与重启

### 1.7.1 关机命令对比

Linux 有多个关机相关命令，它们之间的关系和区别常常令人困惑：

| 命令 | 功能 | 适用场景 |
|------|------|----------|
| `shutdown -h now` | 安全关机，通知用户，停止服务 | **推荐**，最安全 |
| `shutdown -r now` | 安全重启 | **推荐**，最安全 |
| `shutdown -h +10` | 10 分钟后关机 | 计划性维护 |
| `shutdown -c` | 取消计划的关机 | 取消之前的 shutdown 命令 |
| `poweroff` | 立即关机 | 等同于 `shutdown -P now` |
| `halt` | 停止系统但不切断电源 | 老旧设备使用 |
| `reboot` | 立即重启 | 等同于 `shutdown -r now` |
| `systemctl poweroff` | systemd 方式关机 | 现代 Linux 推荐 |

### 1.7.2 实际使用

```bash
# 立即关机
$ sudo shutdown -h now
# 或
$ sudo poweroff

# 立即重启
$ sudo shutdown -r now
# 或
$ sudo reboot

# 定时关机（30 分钟后）
$ sudo shutdown -h +30 "系统将在30分钟后维护，请保存工作"

# 指定时间关机
$ sudo shutdown -h 22:00

# 取消定时关机
$ sudo shutdown -c

# 发送关机广播但不关机
$ sudo shutdown -k +5 "这只是测试消息"
```

### 1.7.3 关机时的执行顺序

当你执行 shutdown 命令时，系统按以下顺序操作：

1. 向所有登录用户发送 wall 广播消息
2. 阻止新的用户登录（创建 `/etc/nologin` 或 `/run/nologin`）
3. 向所有运行中的进程发送 SIGTERM 信号（给进程时间保存工作）
4. 等待超时后发送 SIGKILL 信号强制终止
5. 停止所有系统服务
6. 卸载所有文件系统（sync 写入缓冲数据）
7. 发送 ACPI 断电信号或重启

---

## 1.8 实践练习

### 练习 1：探索系统信息

在终端中依次执行以下命令，将输出记录下来：
```bash
uname -a
lsb_release -a
hostname
whoami
id
echo $SHELL
cat /etc/shells
echo $XDG_SESSION_TYPE
```

**目标**：能够解释每条输出每一部分的含义。

---

### 练习 2：man 手册导航

1. 使用 `man man` 阅读 man 自身的帮助手册
2. 找出 man 命令的 `-k` 选项的作用
3. 使用 `man -k cron` 找出所有与 cron 相关的命令
4. 阅读 `man 5 crontab` 了解 crontab 文件格式
5. 在 man 页面中使用 `/` 搜索 "example"，记录第 3 个匹配结果

**目标**：熟练使用 man 手册查阅文档，学会搜索和导航。

---

### 练习 3：帮助系统比较

对于 `ls` 命令，分别使用以下方式获取帮助，比较它们提供的信息量和适用场景：
```bash
man ls
ls --help
info ls
whatis ls
```

**目标**：理解不同帮助系统的适用场景。man 用于详细参考，--help 用于快速查找选项，info 用于 GNU 工具的深入理解，whatis 用于快速确认命令用途。

---

### 练习 4：shutdown 计划练习

1. 使用 `shutdown` 命令设置一个 5 分钟后的关机计划
2. 在另一个终端中，使用 `wall` 命令查看广播消息（如果有权限）
3. 在倒计时期间，使用 `shutdown -c` 取消关���计划
4. 解释为什么取消后系统不会关机

**目标**：理解 shutdown 的工作流程和取消机制。

---

### 练习 5：内核版本探究

1. 使用 `uname -r` 查看内核完整版本号
2. 输出格式为 `6.8.0-31-generic`，请解释每个部分的含义
3. 查阅 `/proc/version` 文件，与 `uname -a` 输出对比
4. 使用 `dpkg -l | grep linux-image` 查看已安装的内核包
5. Ubuntu 系统保留了多少个内核版本？为什么？

**目标**：理解内核版本命名规则，以及 Ubuntu 的内核管理机制。

---

### 练习 6：选择你的发行版思维导图

在纸上或思维导图软件中，绘制 Linux 三大发行版家族的对比图，包含：
- 每个家族的代表发行版（至少 3 个）
- 各自的包管理器和包格式
- 主要特点和适用场景
- 最新稳定版的内核版本

**目标**：建立对 Linux 发行版生态的整体认知框架。

---

> **本章小结**：你现在应该理解 Linux 的历史背景（Linus Torvalds + GNU 项目 + GPL 许可证），了解三大发行版家族的区别，掌握帮助系统的使用，以及基础的关机重启操作。下一章将深入命令行操作。
