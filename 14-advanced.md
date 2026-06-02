# 第 14 章：Linux 高级主题

## 目录

1. [Linux 启动过程深度解析](#1-linux-启动过程深度解析)
2. [GRUB2 引导加载程序](#2-grub2-引导加载程序)
3. [内核模块管理](#3-内核模块管理)
4. [编译内核简介](#4-编译内核简介)
5. [cgroup v2 资源控制](#5-cgroup-v2-资源控制)
6. [高级网络配置](#6-高级网络配置)
7. [KSM 与大页内存](#7-ksm-与大页内存)
8. [实践练习](#8-实践练习)

---

## 1. Linux 启动过程深度解析

### 1.1 完整启动流程

```mermaid
sequenceDiagram
    participant HW as 硬件
    participant FW as BIOS/UEFI
    participant GRUB as GRUB2
    participant KERNEL as Linux Kernel
    participant INITRAMFS as initramfs
    participant SYSTEMD as systemd
    participant LOGIN as 登录界面

    HW->>FW: 按下电源键
    FW->>FW: POST 自检
    FW->>FW: 初始化硬件设备
    FW->>GRUB: 加载引导程序到内存
    GRUB->>GRUB: 显示引导菜单
    GRUB->>KERNEL: 加载内核 + initramfs 到内存
    KERNEL->>KERNEL: 初始化 CPU、内存、设备驱动
    KERNEL->>INITRAMFS: 挂载临时根文件系统
    INITRAMFS->>INITRAMFS: 加载存储驱动、解密磁盘、LVM
    INITRAMFS->>SYSTEMD: pivot_root 切换到真实根文件系统
    SYSTEMD->>SYSTEMD: 启动 default.target
    Note over SYSTEMD: parallel execution
    SYSTEMD->>SYSTEMD: 挂载文件系统
    SYSTEMD->>SYSTEMD: 启动服务(sockets, timers, services)
    SYSTEMD->>SYSTEMD: 设置网络、主机名、时区
    SYSTEMD->>LOGIN: 启动 getty/显示管理器
```

### 1.2 各阶段详解

**阶段 1：BIOS/UEFI**

- **BIOS**（传统）：读取 MBR（主引导记录）中 446 字节的引导代码
- **UEFI**（现代）：读取 ESP（EFI 系统分区）中的 `.efi` 文件，支持 GPT 分区表和安全启动

```bash
# 检查启动模式
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "BIOS"

# 查看固件信息
sudo dmidecode -t bios | head -20
```

**阶段 2：GRUB2**

GRUB2 加载内核镜像（vmlinuz）和 initramfs 到内存，传递内核参数。

**阶段 3：Kernel 初始化**

```bash
# 查看内核启动过程（启动时打印的消息）
dmesg | head -50

# 查看内核命令行参数（启动时传递给内核）
cat /proc/cmdline
```

**阶段 4：initramfs**

initramfs 是一个临时的小型根文件系统（cpio 归档），包含必要的驱动和工具。

```bash
# 列出 initramfs 内容
lsinitramfs /boot/initrd.img-$(uname -r) | head -20

# 解压查看（研究用）
mkdir /tmp/initramfs
cd /tmp/initramfs
sudo unmkinitramfs /boot/initrd.img-$(uname -r) .
ls -la
```

**阶段 5：systemd**

```bash
# 查看启动时间分析
systemd-analyze
systemd-analyze blame                     # 各服务启动耗时
systemd-analyze critical-chain            # 关键路径
systemd-analyze plot > boot.svg           # 生成 SVG 启动图

# 查看默认 target
systemctl get-default
# graphical.target 或 multi-user.target

# 查看启动日志
journalctl -b                             # 本次启动
journalctl -b -1                          # 上次启动
```

## 2. GRUB2 引导加载程序

### 2.1 配置文件

```bash
# 主配置文件位置
ls /etc/default/grub
ls /etc/grub.d/
```

`/etc/default/grub` 关键参数：

```ini
# 默认启动项（0 = 第一个）
GRUB_DEFAULT=0

# 超时时间（秒）
GRUB_TIMEOUT=5

# 隐藏菜单（按住 Shift 显示）
GRUB_TIMEOUT_STYLE=menu

# 内核命令行参数
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""

# 分辨率
GRUB_GFXMODE=1024x768

# 禁用子菜单（显示所有内核）
GRUB_DISABLE_SUBMENU=y
```

### 2.2 常用内核参数

```bash
# 单用户模式（救援）
systemd.unit=rescue.target

# 紧急 shell（最小化环境）
systemd.unit=emergency.target

# 禁用 SELinux/AppArmor
selinux=0
apparmor=0

# 指定根文件系统
root=/dev/sda2

# 静默启动 + 显示启动 Logo
quiet splash

# 详细启动日志（调试用）
# 去掉 quiet splash

# IOMMU 支持（虚拟化直通）
intel_iommu=on amd_iommu=on
```

### 2.3 生成与更新 GRUB 配置

```bash
# 生成 GRUB 配置
sudo grub-mkconfig -o /boot/grub/grub.cfg

# Ubuntu 的简化命令（等效）
sudo update-grub

# 安装 GRUB 到磁盘
sudo grub-install /dev/sda

# 安装 GRUB 到 ESP（UEFI 系统）
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=Ubuntu

# 查看 /etc/grub.d/ 中的脚本
ls /etc/grub.d/
# 00_header  05_debian_theme  10_linux  20_linux_xen  30_os-prober  40_custom  41_custom
```

### 2.4 initramfs 管理

```bash
# 更新 initramfs（适用于当前内核）
sudo update-initramfs -u

# 为所有内核更新
sudo update-initramfs -u -k all

# 为特定内核版本更新
sudo update-initramfs -u -k 6.8.0-31-generic

# 查看 initramfs 配置
cat /etc/initramfs-tools/initramfs.conf

# 添加自定义模块到 initramfs
echo "virtio" | sudo tee /etc/initramfs-tools/modules
sudo update-initramfs -u
```

### 2.5 系统 Rescue 模式

**进入方式**：

1. 在 GRUB 菜单选中内核，按 `e` 编辑
2. 在 `linux` 行末尾添加：`systemd.unit=rescue.target`
3. 或添加：`systemd.unit=emergency.target`
4. 按 Ctrl+X 或 F10 启动

```bash
# 进入 rescue 模式后
# 1. 输入 root 密码
# 2. 重新挂载根文件系统为读写
mount -o remount,rw /

# 常见修复操作：
# 修复损坏的 fstab
vim /etc/fstab

# 重置忘记的 root 密码
passwd root

# 修复 GRUB（如果被覆盖）
grub-install /dev/sda
update-grub

# 磁盘检查
fsck /dev/sda2

# 重新挂载为只读后重启
mount -o remount,ro /
reboot
```

## 3. 内核模块管理

### 3.1 模块基础命令

```bash
# 列出已加载的模块
lsmod

# 查看模块详细信息
modinfo ext4
modinfo -p ext4           # 只显示参数

# 加载模块
sudo modprobe vfat

# 卸载模块
sudo modprobe -r vfat
sudo rmmod vfat            # 低级命令，不处理依赖

# 加载时传递参数
sudo modprobe btusb reset=1

# 查看模块依赖
modprobe --show-depends ext4
```

### 3.2 模块配置

```bash
# 模块配置文件
ls /etc/modprobe.d/
cat /etc/modprobe.d/blacklist.conf

# 示例：禁止加载某个模块（用于使用替代驱动）
echo "blacklist nouveau" | sudo tee /etc/modprobe.d/blacklist-nouveau.conf

# 示例：模块参数
echo "options snd_hda_intel power_save=1" | sudo tee /etc/modprobe.d/audio-power.conf

# 模块存放路径
ls /lib/modules/$(uname -r)/
# kernel/           # 内核模块目录
# modules.alias     # 模块别名
# modules.dep       # 模块依赖
# modules.builtin   # 编译进内核的模块
```

### 3.3 DKMS — 动态内核模块支持

DKMS 让第三方内核模块（如 VirtualBox、NVIDIA 驱动）在内核升级后自动重新编译。

```bash
# 安装 DKMS
sudo apt install dkms -y

# 查看 DKMS 管理的模块
sudo dkms status

# 添加模块到 DKMS
sudo dkms add -m mymodule -v 1.0

# 构建模块
sudo dkms build -m mymodule -v 1.0

# 安装模块
sudo dkms install -m mymodule -v 1.0

# 移除模块
sudo dkms remove -m mymodule -v 1.0 --all
```

## 4. 编译内核简介

> **注意**：编译内核是高级操作，通常不需要。仅在需要启用新特性、打补丁、或极度精简内核时考虑。

```bash
# 1. 安装编译依赖
sudo apt build-dep linux-image-$(uname -r) -y
sudo apt install build-essential libncurses-dev bison flex libssl-dev libelf-dev -y

# 2. 获取内核源码
apt source linux-image-$(uname -r)
# 或从 kernel.org 下载：
# wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.8.tar.xz
# tar xf linux-6.8.tar.xz && cd linux-6.8

cd linux-*

# 3. 配置（基于当前运行的内核配置）
cp /boot/config-$(uname -r) .config
make olddefconfig          # 使用默认值更新配置
# 或交互式配置
# make menuconfig

# 4. 编译（使用所有 CPU 核心）
make -j$(nproc)

# 5. 安装模块
sudo make modules_install

# 6. 安装内核
sudo make install

# 7. 更新 GRUB
sudo update-grub

# 8. 重启进入新内核
sudo reboot
```

**编译内核的常见原因**：
- 启用特定硬件支持（新网卡、文件系统）
- 应用安全补丁（如 grsecurity）
- 实时内核（PREEMPT_RT）用于低延迟场景
- 内核开发/调试

## 5. cgroup v2 资源控制

### 5.1 cgroup v2 概述

Ubuntu 24.04 默认使用 cgroup v2（统一层级）。

```bash
# 确认使用 cgroup v2
mount | grep cgroup
# 输出: cgroup2 on /sys/fs/cgroup type cgroup2

# 查看可用的控制器
cat /sys/fs/cgroup/cgroup.controllers
# cpuset cpu io memory hugetlb pids rdma misc

# 查看子 cgroup
ls /sys/fs/cgroup/
```

### 5.2 cgroup v2 文件系统结构

```bash
# 查看 system.slice 下的服务 cgroup
ls /sys/fs/cgroup/system.slice/

# 以 ssh.service 为例
ls /sys/fs/cgroup/system.slice/ssh.service/
# cgroup.procs    # 进程列表
# memory.current  # 当前内存使用
# memory.max      # 内存上限
# cpu.weight      # CPU 权重
# pids.current    # 当前 PID 数
# pids.max        # PID 上限
```

### 5.3 手动创建和限制 cgroup

```bash
# 创建一个新的 cgroup
sudo mkdir /sys/fs/cgroup/my-test

# 限制 CPU（设置权重，默认 100）
echo 50 | sudo tee /sys/fs/cgroup/my-test/cpu.weight

# 限制内存（200MB）
echo 200M | sudo tee /sys/fs/cgroup/my-test/memory.max

# 限制进程数
echo 20 | sudo tee /sys/fs/cgroup/my-test/pids.max

# 将进程移入 cgroup
echo $$ | sudo tee /sys/fs/cgroup/my-test/cgroup.procs

# 现在当前 shell 及其子进程都受上述限制

# 验证
cat /sys/fs/cgroup/my-test/cgroup.procs
cat /sys/fs/cgroup/my-test/memory.current

# 清理（先确保没有子进程后删除）
sudo rmdir /sys/fs/cgroup/my-test
```

### 5.4 systemd-run 临时资源限制

```bash
# 临时限制某个命令的 CPU 和内存
systemd-run --user --scope -p MemoryMax=512M -p CPUWeight=50 \
    stress-ng --cpu 2 --vm 2 --timeout 30s

# 在资源限制下运行 shell
systemd-run --user --scope -p MemoryMax=256M -p CPUQuota=50% \
    bash

# 限制 I/O
systemd-run --user --scope -p IOWeight=10 \
    dd if=/dev/zero of=/tmp/test bs=1M count=1000

# 查看运行中的 scope
systemctl --user list-units --type=scope
```

## 6. 高级网络配置

### 6.1 VLAN（虚拟局域网）

```bash
# 安装 VLAN 工具
sudo apt install vlan -y

# 加载 8021q 模块
sudo modprobe 8021q

# 创建 VLAN 接口
# 在 eth0 上创建 VLAN 100
sudo ip link add link eth0 name eth0.100 type vlan id 100
sudo ip addr add 192.168.100.10/24 dev eth0.100
sudo ip link set eth0.100 up

# 查看 VLAN 接口
ip -d link show eth0.100

# 删除 VLAN 接口
sudo ip link delete eth0.100

# Netplan 永久配置 (/etc/netplan/01-vlan.yaml)
# network:
#   version: 2
#   vlans:
#     eth0.100:
#       id: 100
#       link: eth0
#       addresses: [192.168.100.10/24]
```

### 6.2 网桥（Bridge）

网桥连接多个网络接口，模拟交换机行为。常用于虚拟化/容器场景。

```bash
# 安装 bridge 工具
sudo apt install bridge-utils -y

# 创建网桥
sudo ip link add name br0 type bridge
sudo ip link set br0 up

# 将物理接口加入网桥
sudo ip link set eth0 master br0
sudo ip link set eth1 master br0

# 给网桥分配 IP
sudo ip addr add 192.168.1.1/24 dev br0

# 查看网桥
brctl show
bridge link show

# Netplan 配置 bridge
# network:
#   version: 2
#   bridges:
#     br0:
#       interfaces: [eth0, eth1]
#       addresses: [192.168.1.1/24]
```

### 6.3 网卡绑定（Bonding）

将多个物理网卡绑定为一个逻辑接口，提供**冗余**和**带宽聚合**。

| 模式 | 名称 | 说明 |
|------|------|------|
| 0 | balance-rr | 轮询，负载均衡 + 容错 |
| 1 | active-backup | 主备，仅容错（最常用） |
| 2 | balance-xor | 基于 MAC 哈希负载均衡 |
| 4 | 802.3ad (LACP) | 需交换机支持，动态聚合 |
| 5 | balance-tlb | 自适应发送负载均衡 |
| 6 | balance-alb | 自适应负载均衡（收发） |

```bash
# 加载 bonding 模块
sudo modprobe bonding

# 创建 bond 接口（模式 1: active-backup）
sudo ip link add bond0 type bond mode active-backup miimon 100
sudo ip link set eth0 master bond0
sudo ip link set eth1 master bond0

# 查看 bond 状态
cat /proc/net/bonding/bond0

# Netplan 配置 /etc/netplan/01-bond.yaml
# network:
#   version: 2
#   bonds:
#     bond0:
#       interfaces: [eth0, eth1]
#       parameters:
#         mode: active-backup
#         mii-monitor-interval: 100
#       addresses: [192.168.1.10/24]
```

### 6.4 WireGuard VPN

```bash
# 安装
sudo apt install wireguard -y

# 生成密钥对
wg genkey | tee privatekey | wg pubkey > publickey
sudo chmod 600 privatekey

# 服务端配置 /etc/wireguard/wg0.conf
cat << 'EOF' | sudo tee /etc/wireguard/wg0.conf
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <服务端私钥>

[Peer]
PublicKey = <客户端公钥>
AllowedIPs = 10.0.0.2/32
EOF

# 客户端配置
cat << 'EOF' | sudo tee /etc/wireguard/wg0.conf
[Interface]
Address = 10.0.0.2/24
PrivateKey = <客户端私钥>

[Peer]
PublicKey = <服务端公钥>
Endpoint = server.example.com:51820
AllowedIPs = 10.0.0.0/24
PersistentKeepalive = 25
EOF

# 启动
sudo systemctl enable --now wg-quick@wg0

# 查看状态
sudo wg show
```

### 6.5 systemd-networkd

Ubuntu 默认使用 NetworkManager，但在服务器上 `systemd-networkd` 更轻量。

```bash
# 启用 systemd-networkd
# 注意：先停用 NetworkManager 避免冲突
sudo systemctl stop NetworkManager
sudo systemctl disable NetworkManager
sudo systemctl enable --now systemd-networkd
sudo systemctl enable --now systemd-resolved

# 配置文件 /etc/systemd/network/20-wired.network
cat << 'EOF' | sudo tee /etc/systemd/network/20-wired.network
[Match]
Name=eth0

[Network]
DHCP=no
Address=192.168.1.100/24
Gateway=192.168.1.1
DNS=8.8.8.8
DNS=1.1.1.1
EOF

# 重启
sudo systemctl restart systemd-networkd

# 查看状态
networkctl status eth0
networkctl list
```

## 7. KSM 与大页内存

### 7.1 KSM（Kernel Same-page Merging）

KSM 扫描内存中内容相同的页面并合并，释放出物理内存。主要用于**虚拟化**场景（多个 VM 运行相同 OS）。

```bash
# 查看 KSM 状态
cat /sys/kernel/mm/ksm/run           # 0=关闭, 1=开启, 2=只对标记的内存
cat /sys/kernel/mm/ksm/pages_sharing # 共享页面数
cat /sys/kernel/mm/ksm/pages_shared  # 合并的页面数

# 启用 KSM
echo 1 | sudo tee /sys/kernel/mm/ksm/run

# 调整扫描间隔和每次扫描页面数
echo 200 | sudo tee /sys/kernel/mm/ksm/sleep_millisecs
echo 1000 | sudo tee /sys/kernel/mm/ksm/pages_to_scan
```

**注意**：KSM 有 CPU 开销（扫描内存）。仅在**内存确实紧张**且有大量**内容相同页面**的场景（如虚拟化）启用。

### 7.2 HugePages（大页内存）

默认内存页面大小为 4KB。大页（通常 2MB 或 1GB）可减少 TLB（Translation Lookaside Buffer）缺失，提升性能。

```bash
# 查看页面大小
getconf PAGE_SIZE   # 4096 = 4KB

# 查看当前大页配置
cat /proc/meminfo | grep Huge

# 查看透明大页状态
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never  → always 表示始终启用

# 启用透明大页
echo always | sudo tee /sys/kernel/mm/transparent_hugepage/enabled

# 查看透明大页使用
cat /proc/meminfo | grep AnonHugePages

# 预留固定大页（不通过透明大页）
echo 100 | sudo tee /proc/sys/vm/nr_hugepages
# 或在 /etc/sysctl.d/99-hugepages.conf 中设置
# vm.nr_hugepages = 100
sudo sysctl -p /etc/sysctl.d/99-hugepages.conf
```

**透明大页（THP）vs 固定大页（HugeTLB）**：

| 特性 | THP | HugeTLB |
|------|-----|---------|
| 使用方式 | 自动透明 | 应用显式请求 |
| 配置 | always/madvise/never | 预留固定数量 |
| 适用场景 | 通用（数据库、Java） | 高性能计算、DPDK |

## 8. 实践练习

### 练习 1：启动过程分析

1. 运行 `systemd-analyze` 查看总启动时间
2. 运行 `systemd-analyze blame` 找出最慢的 5 个服务
3. 运行 `systemd-analyze critical-chain` 查看关键路径
4. 生成启动图：`systemd-analyze plot > boot.svg`，在浏览器中查看
5. 练习：通过 GRUB 进入 rescue 模式，重新挂载读写，然后退出重启

### 练习 2：内核模块实验

1. 用 `lsmod` 查看已加载模块，找一个不常用的（如 `floppy`）
2. 用 `modinfo` 查看其详细信息
3. 尝试卸载：`sudo modprobe -r floppy`
4. 重新加载：`sudo modprobe floppy`
5. 创建一个 blacklist 文件禁止某个模块自动加载

### 练习 3：cgroup v2 手动控制

1. 在 `/sys/fs/cgroup/` 下手动创建 cgroup
2. 设置 `memory.max` 为 100M
3. 将当前 shell 移入这个 cgroup
4. 尝试分配超过 100M 的内存，观察行为

### 练习 4：系统资源限制

1. 使用 `systemd-run --scope` 限制一个命令的内存
   ```bash
   systemd-run --scope -p MemoryMax=200M stress-ng --vm 1 --vm-bytes 500M --timeout 10s
   ```
2. 观察 OOM Killer 的行为（`dmesg | tail`）

### 练习 5：WireGuard VPN 搭建

1. 在两台机器上安装 WireGuard
2. 生成密钥对
3. 配置 `/etc/wireguard/wg0.conf`
4. 启动隧道并测试 `ping` 对端

### 练习 6：网卡绑定

1. 如果有两台虚拟机（各有两个网卡），尝试配置 bonding mode 1（active-backup）
2. 用 `cat /proc/net/bonding/bond0` 查看状态
3. 故意断开一条链路，验证 failover 是否工作

---

**这些高级主题为系统管理员和 DevOps 工程师提供了更深入的系统掌控能力。** 不是每天都需要用到，但了解它们能帮助你在关键时刻处理复杂问题。
