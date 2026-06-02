# 第 15 章：Linux 故障排查实战指南

## 目录

1. [故障排查通用方法论](#1-故障排查通用方法论)
2. [系统无法启动](#2-系统无法启动)
3. [磁盘空间问题](#3-磁盘空间问题)
4. [高 CPU 排查](#4-高-cpu-排查)
5. [高内存排查](#5-高内存排查)
6. [网络故障排查](#6-网络故障排查)
7. [服务故障排查](#7-服务故障排查)
8. [常见工具速查表](#8-常见工具速查表)
9. [实践练习](#9-实践练习)

---

## 1. 故障排查通用方法论

### 1.1 五项基本原则

1. **分层诊断**：从底层到上层逐层验证（硬件 → 内核 → 系统服务 → 应用）
2. **日志优先**：在尝试任何修复前，**先查日志**
3. **最小化变量**：一次只改一个配置，改前备份，改后验证
4. **还原优先于修复**：快速恢复到已知良好状态，再分析根因
5. **复现 → 定位 → 修复 → 验证**：形成闭环

### 1.2 故障响应流程

```mermaid
flowchart TD
    A[收到告警/发现异常] --> B{服务是否可用?}
    B -->|不可用| C{能否快速恢复?}
    C -->|是<br/>重启/回滚| D[先恢复服务]
    C -->|否| E[升级为紧急事件]
    D --> F[保留现场日志]
    F --> G[分析根因]
    E --> G
    B -->|可用但异常| G
    G --> H[定位根因]
    H --> I[修复]
    I --> J[验证修复]
    J --> K[总结文档/监控改进]

    style C fill:#fff9c4
    style D fill:#c8e6c9
    style E fill:#ffcdd2
    style K fill:#e1f5fe
```

### 1.3 最低侵入原则

排查系统问题时，优先使用**只读命令**。以下命令不会修改任何状态：

```bash
# 信息收集类（安全无副作用）
uptime top htop free df du
ps netstat ss ip
dmesg journalctl systemctl status
cat /proc/* /sys/*
```

## 2. 系统无法启动

### 2.1 GRUB Rescue 模式修复

**症状**：启动后进入 `grub rescue>` 提示符。

```
grub rescue> ls              # 列出所有分区
(hd0) (hd0,gpt1) (hd0,gpt2) (hd0,gpt3)

grub rescue> ls (hd0,gpt2)   # 逐个检查分区，找到 /boot
grub rescue> ls (hd0,gpt2)/  # 查看内容，确认是根分区

grub rescue> set root=(hd0,gpt2)
grub rescue> set prefix=(hd0,gpt2)/boot/grub
grub rescue> insmod normal
grub rescue> normal           # 进入正常 GRUB 菜单
```

进入系统后修复 GRUB：

```bash
# 重新安装 GRUB
sudo grub-install /dev/sda

# 更新配置
sudo update-grub
```

### 2.2 initramfs BusyBox 修复

**症状**：启动后进入 `(initramfs)` busybox 提示符。通常是根文件系统检测失败。

```
(initramfs) exit     # 尝试退出，看到具体错误
# 常见错误: "ALERT! UUID=xxx does not exist"

(initramfs) blkid    # 列出所有分区的 UUID
# 对比 /etc/fstab 中的 UUID 是否匹配

# 如果 UUID 变更了（如在虚拟机中克隆磁盘后）
# 1. 记下 blkid 输出中的正确 UUID
# 2. 正常启动后用 Live CD 修复 /etc/fstab
```

使用 **Live CD** 修复：

```bash
# 1. Live CD 启动后
sudo fdisk -l                        # 找到 Linux 分区
sudo mount /dev/sda2 /mnt            # 挂载根分区
sudo mount /dev/sda1 /mnt/boot       # 如果有独立的 /boot
sudo mount /dev/sda1 /mnt/boot/efi   # UEFI 系统

# 2. chroot 进入系统
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt /bin/bash

# 3. 现在在原始系统中进行修复
vim /etc/fstab        # 修正 UUID
update-grub           # 更新 GRUB
update-initramfs -u   # 更新 initramfs
grub-install /dev/sda

# 4. 退出并重启
exit
sudo umount -R /mnt
sudo reboot
```

### 2.3 文件系统修复（fsck）

```bash
# 检查文件系统前务必先卸载
sudo umount /dev/sda2

# 检查并修复（y 自动回答 yes）
sudo fsck -y /dev/sda2

# 强制检查（即使标记为 clean）
sudo fsck -f /dev/sda2

# 修复坏块
sudo fsck -c /dev/sda2

# 如提示 "device is busy"，说明分区仍在挂载
# 可以用 tune2fs 设置下次启动时自动检查
sudo tune2fs -c 1 /dev/sda2     # 下次挂载时检查
sudo tune2fs -l /dev/sda2 | grep "Mount count"
```

### 2.4 恢复误删的 GRUB

```bash
# 使用 Live CD 启动后
sudo mount /dev/sda2 /mnt
sudo mount /dev/sda1 /mnt/boot/efi   # UEFI

# chroot
for d in dev proc sys; do sudo mount --bind /$d /mnt/$d; done
sudo chroot /mnt

# 重新安装 GRUB
grub-install --target=x86_64-efi --efi-directory=/boot/efi
update-grub

exit
sudo reboot
```

## 3. 磁盘空间问题

### 3.1 快速定位空间占用

```bash
# 查看各分区使用情况
df -h

# 查看 inode 使用（文件数量限制）
df -i

# 查找大文件（>100M）
sudo find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null | sort -k5 -hr | head -20

# 查看当前目录各子目录大小
du -sh ./* | sort -hr | head -10

# 递归查看（限制深度）
du -h --max-depth=1 /var | sort -hr
```

### 3.2 ncdu — 交互式磁盘分析

```bash
# 安装
sudo apt install ncdu -y

# 分析根目录
sudo ncdu /

# 分析指定目录
sudo ncdu /var

# 导出为 JSON（用于自动化）
sudo ncdu -o /tmp/disk-usage.json /
```

**ncdu 快捷键**：

| 键 | 功能 |
|----|------|
| ↑↓ | 导航 |
| d | 删除文件/目录 |
| t | 切换排序（默认按大小） |
| g | 切换百分比/图形/最小显示 |
| n | 按名称排序 |
| s | 按大小排序 |
| q | 退出 |

### 3.3 已删除但未释放的文件

**经典场景**：删除了大日志文件，但 `df -h` 显示空间未释放。

**原因**：有进程仍然持有该文件的文件描述符。

```bash
# 查找已删除但仍被进程持有的文件
sudo lsof | grep deleted

# 示例输出:
# nginx   1234  www-data  5w  REG  8,2  2147483648  123456 /var/log/nginx/access.log (deleted)

# 查看按大小排序
sudo lsof | grep deleted | awk '{print $7, $1, $2}' | sort -hr | head -10

# 解决方法：
# 方法 1: 重启持有文件的进程
sudo systemctl restart nginx

# 方法 2: 截断文件描述符（如果不想重启）
# ls -la /proc/1234/fd/5  → 找到文件描述符
# : > /proc/1234/fd/5     → 清空内容
```

### 3.4 日志清理策略

```bash
# 查看日志目录大小
du -sh /var/log/*

# 清理 systemd 日志
# 保留最近 7 天的日志
sudo journalctl --vacuum-time=7d
# 限制日志大小为 500MB
sudo journalctl --vacuum-size=500M
# 只保留最近 1000 条
sudo journalctl --vacuum-size=500M

# 配置日志轮转 /etc/systemd/journald.conf
[Journal]
SystemMaxUse=500M
MaxRetentionSec=7day
```

```bash
# 清理 APT 缓存
sudo apt clean                  # 删除所有 .deb 缓存
sudo apt autoclean              # 只删除过时的缓存
sudo apt autoremove --purge     # 删除不需要的依赖

# 清理 Snap 旧版本
sudo snap list --all | grep disabled
# 手动删除旧的 snap 版本
# snap remove --revision <rev> <snap>

# 清理旧内核
dpkg -l | grep linux-image | awk '{print $2}'
# 手动删除旧内核（保留当前和上一版）
# sudo apt remove --purge linux-image-x.x.x-xx-generic
```

## 4. 高 CPU 排查

### 4.1 定位 CPU 消耗进程

```bash
# 快速查看
top -o %CPU
# 或
htop

# 用 ps 按 CPU 排序
ps aux --sort=-%cpu | head -10

# 持续监控
pidstat 1 5

# 查看单个进程的线程 CPU 使用
top -H -p PID
ps -Lf PID
```

### 4.2 strace — 跟踪系统调用

```bash
# 跟踪进程的系统调用
sudo strace -p PID

# 统计系统调用耗时
sudo strace -c -p PID
# Ctrl+C 后显示统计

# 只跟踪特定系统调用
sudo strace -e trace=open,read,write -p PID

# 跟踪子进程
sudo strace -f -p PID

# 记录到文件
sudo strace -o /tmp/trace.log -p PID
```

### 4.3 perf top — 实时热点分析

```bash
# 实时显示 CPU 热点函数（类似 top）
sudo perf top

# 按进程过滤（-p 指定 PID）
sudo perf top -p PID

# 按 CPU 过滤
sudo perf top -C 0,1

# 采样记录（用于后续分析）
sudo perf record -p PID -g -- sleep 30
sudo perf report
```

### 4.4 特殊场景

**死循环检测**：

```bash
# 高 CPU 但 strace 输出很少 → 死循环（用户态）
# 用 perf top 查看热点函数，定位到具体代码行

# 高 CPU + strace 大量系统调用 → 可能是系统调用风暴
sudo strace -c -p PID   # 统计哪些系统调用最多
```

**fork 炸弹应对**：

```bash
# fork 炸弹示例（不要运行！）
# :(){ :|:& };:

# 应对措施：
# 1. 限制用户进程数 /etc/security/limits.conf
#    username    hard    nproc    100
# 2. 使用 cgroup pids 控制器限制
# 3. 紧急处理：killall -STOP 暂停所有可疑进程，再选择性 kill
```

## 5. 高内存排查

### 5.1 定位内存消耗进程

```bash
# Top 内存消耗进程
ps aux --sort=-%mem | head -10

# 更精确（PSS 排序）
sudo smem -r -s pss | head -20

# 实时监控
watch -n 2 'ps aux --sort=-%mem | head -10'
```

### 5.2 OOM Killer 日志分析

```bash
# 查看 OOM 事件
dmesg | grep -i "out of memory"
dmesg | grep -i "killed process"

# 或者
journalctl -k | grep -i oom

# 分析 OOM 输出的关键信息：
# - oom_score_adj: 该进程的 OOM 分数调整值
# - Total-VM: 虚拟内存总量
# - anon-rss: 匿名页物理内存
# - file-rss: 文件映射内存
```

### 5.3 内存泄漏初步判断

```bash
# 思路：观察进程内存是否持续单向增长

# 1. 建立基线
ps -p PID -o rss=,vsz=,comm=

# 2. 每隔 30 秒采样，持续 10 分钟
for i in {1..20}; do
    echo "$(date): $(ps -p PID -o rss=,vsz=)"
    sleep 30
done | tee /tmp/mem-monitor.log

# 3. 如果 RSS 持续增长而不回落 → 疑似内存泄漏
```

### 5.4 /proc/PID/smaps 详细分析

```bash
# 查看进程的详细内存映射
sudo cat /proc/PID/smaps | less

# 查看各映射区的 RSS（物理内存占用）
sudo cat /proc/PID/smaps | grep -E "^[0-9a-f]|^Rss:" | paste - - | sort -t: -k2 -hr | head -20

# 查看共享内存段
sudo cat /proc/PID/smaps | grep -E "^[0-9a-f]|^Shared" | paste - -

# 统计 PSS
sudo awk '/^Pss:/{sum+=$2} END{print sum " kB"}' /proc/PID/smaps
```

## 6. 网络故障排查

### 6.1 分层排查流程

```mermaid
flowchart TD
    A[网络不通] --> B[物理层<br/>网线/网卡灯亮?]
    B -->|正常| C[链路层<br/>ip link show UP?]
    B -->|异常| B1[检查物理连接/网卡驱动]
    C -->|正常| D[网络层<br/>有 IP? 有路由?]
    C -->|异常| C1[ip link set up / 重启网卡]
    D -->|正常| E[传输层<br/>端口监听? 防火墙?]
    D -->|异常| D1[配置 IP/添加路由]
    E -->|正常| F[应用层<br/>服务配置? 应用日志?]
    E -->|异常| E1[启动服务/开放端口]
    F --> G[定位具体问题]

    style B fill:#e3f2fd
    style C fill:#c8e6c9
    style D fill:#fff3e0
    style E fill:#f3e5f5
    style F fill:#ffcdd2
```

### 6.2 逐层检查命令

```bash
# === 物理层 ===
# 检查网卡是否被识别
lspci | grep -i ethernet
dmesg | grep -i eth
# 检查链路状态（Link detected: yes = 物理连接正常）
sudo ethtool eth0 | grep "Link detected"

# === 链路层 ===
# 检查接口状态
ip link show
ip link show eth0
# 状态应为 UP，如果 DOWN: sudo ip link set eth0 up

# === 网络层 ===
# 检查 IP 地址
ip addr show eth0
# 检查路由表
ip route show
route -n
# 检查默认网关可达性
ping -c 3 <网关IP>
# 检查外网可达性
ping -c 3 8.8.8.8

# === 传输层 ===
# 检查端口监听
ss -tlnp                    # TCP 监听端口
ss -ulnp                    # UDP 监听端口
# 检查防火墙
sudo iptables -L -n -v
sudo ufw status verbose
# 测试端口连通性
nc -zv <IP> <端口>
telnet <IP> <端口>

# === 应用层 ===
# DNS 解析测试
nslookup example.com
dig example.com
host example.com
# 应用日志查看
sudo tail -f /var/log/nginx/error.log
```

### 6.3 路由表异常排查

```bash
# 查看路由表
ip route show
route -n

# 典型问题 1：没有默认路由
# 症状：能 ping 局域网但无法访问外网
# 解决：
sudo ip route add default via 192.168.1.1

# 典型问题 2：多条默认路由冲突
# 解决：删除多余的
sudo ip route del default via 错误的IP

# 典型问题 3：路由优先级不对
# 查看路由表（metric 小的优先）
ip route show | grep default

# 查看路由决策过程
ip route get 8.8.8.8
```

### 6.4 DNS 解析故障

```bash
# 测试 DNS 解析
nslookup google.com
dig google.com +short
host google.com

# 如果解析失败
# 1. 检查 DNS 配置
cat /etc/resolv.conf

# 2. 测试 DNS 服务器
dig @8.8.8.8 google.com
nslookup google.com 8.8.8.8

# 3. 如果 /etc/resolv.conf 是 systemd-resolved 管理的符号链接
resolvectl status
resolvectl query google.com

# 4. 清除 DNS 缓存
sudo resolvectl flush-caches
```

### 6.5 tcpdump 抓包分析

```bash
# 安装
sudo apt install tcpdump -y

# 抓取所有流量（默认网卡）
sudo tcpdump -i eth0

# 只抓 SSH 流量
sudo tcpdump -i eth0 port 22

# 只抓 HTTP 流量并显示 ASCII 内容
sudo tcpdump -i eth0 -A port 80

# 抓取特定主机
sudo tcpdump -i eth0 host 192.168.1.100

# 组合过滤：来自某 IP 的 HTTP 流量
sudo tcpdump -i eth0 'src 192.168.1.100 and tcp port 80'

# 保存到文件（pcap 格式，可用 Wireshark 分析）
sudo tcpdump -i eth0 -w /tmp/capture.pcap

# 读取 pcap 文件
sudo tcpdump -r /tmp/capture.pcap

# 抓取 ICMP（ping 包）
sudo tcpdump -i eth0 icmp

# 限制抓包数量
sudo tcpdump -i eth0 -c 100

# 不解析主机名和端口名（更快）
sudo tcpdump -i eth0 -n -nn

# 显示详细时间戳
sudo tcpdump -i eth0 -tttt
```

**常用 tcpdump 过滤表达式**：

```bash
# 看三次握手
sudo tcpdump -i eth0 'tcp[tcpflags] & (tcp-syn|tcp-ack) != 0'

# 看 RST 包（连接被拒绝）
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-rst != 0'

# 排除 SSH 流量（避免干扰自己）
sudo tcpdump -i eth0 not port 22

# 特定源和目标
sudo tcpdump -i eth0 'src 10.0.1.5 and dst 10.0.1.10'
```

### 6.6 MTU 问题

```bash
# 查看 MTU
ip link show eth0 | grep mtu

# 测试路径 MTU
ping -M do -s 1472 8.8.8.8    # 1472 + 28 (ICMP+IP 头) = 1500
# 如果 ping 失败，减小 -s 值找到最优 MTU

# 修改 MTU
sudo ip link set dev eth0 mtu 1400

# pmtud（Path MTU Discovery）问题排查
# 症状: SSH 连接成功但 scp 大文件卡住、某些网站打不开
# 原因: 路径中某个设备 MTU 较小，且 ICMP Frag Needed 被防火墙屏蔽
# 解决: 降低 MTU 或确保 ICMP 不被过滤
```

### 6.7 端口占用检查

```bash
# 查看特定端口是否被占用
ss -tlnp | grep :80
lsof -i :80

# 查看所有监听端口
ss -tlnp

# 查看哪些进程在使用网络
sudo lsof -i

# 查看特定进程的网络连接
sudo lsof -i -a -p PID
```

## 7. 服务故障排查

### 7.1 systemd 服务诊断

```bash
# 查看服务状态
systemctl status nginx

# 查看完整日志
journalctl -u nginx

# 查看最近日志并跟踪
journalctl -u nginx -f

# 查看错误级别日志
journalctl -u nginx -p err

# 查看特定时间范围
journalctl -u nginx --since "2024-01-01" --until "2024-01-02"

# 查看本次启动的日志
journalctl -u nginx -b

# 导出日志
journalctl -u nginx --output=json > /tmp/nginx-logs.json

# 检查服务依赖
systemctl list-dependencies nginx
systemctl list-dependencies nginx --reverse    # 谁依赖这个服务
```

### 7.2 常见服务问题处理

```bash
# 问题 1: 服务启动失败
systemctl status nginx --no-pager -l           # 查看错误信息
journalctl -xe -u nginx                         # 查看详细日志
sudo nginx -t                                    # 测试配置文件

# 问题 2: 端口已被占用
sudo ss -tlnp | grep :80

# 问题 3: 权限问题
sudo ls -la /var/www/html
sudo ls -la /var/log/nginx

# 问题 4: 配置文件错误
sudo nginx -t      # Nginx
sudo apache2ctl -t # Apache
sudo sshd -t       # SSH
```

### 7.3 常规检查流程

```bash
#!/bin/bash
# 服务健康检查脚本框架
SERVICE=$1
echo "=== 检查 $SERVICE ==="
echo "--- 状态 ---"
systemctl is-active $SERVICE
echo "--- 最近错误 ---"
journalctl -u $SERVICE -p err --since "1 hour ago" --no-pager | tail -20
echo "--- 资源使用 ---"
systemctl show $SERVICE | grep -E "MemoryCurrent|CPUUsageNSec|TasksCurrent"
echo "--- 端口监听 ---"
ss -tlnp | grep $(systemctl show $SERVICE -p MainPID --value) 2>/dev/null
```

## 8. 常见工具速查表

### 8.1 系统信息

| 命令 | 用途 |
|------|------|
| `uname -a` | 内核版本、架构 |
| `hostnamectl` | 主机名、操作系统 |
| `lsb_release -a` | Ubuntu 版本 |
| `cat /etc/os-release` | OS 详细信息 |
| `uptime` | 运行时间 + 负载 |
| `who` / `w` | 当前登录用户 |
| `last` | 最近登录记录 |

### 8.2 硬件信息

| 命令 | 用途 |
|------|------|
| `lscpu` | CPU 详情 |
| `lspci` | PCI 设备（网卡、显卡） |
| `lsusb` | USB 设备 |
| `lsblk` | 块设备（磁盘、分区） |
| `lshw -short` | 硬件概览 |
| `dmidecode -t memory` | 内存详情（插槽、大小） |
| `hwinfo --short` | 综合硬件信息 |

### 8.3 进程管理

| 命令 | 用途 |
|------|------|
| `ps aux` | 所有进程 |
| `pstree -p` | 进程树 |
| `pgrep -l nginx` | 按名称查找 PID |
| `kill -9 PID` | 强制终止进程 |
| `pkill -f pattern` | 按模式终止 |
| `nice -n 10 command` | 降低优先级运行 |
| `renice -n 5 PID` | 调整运行中进程优先级 |

### 8.4 日志文件速查

| 日志文件 | 内容 |
|----------|------|
| `/var/log/syslog` | 通用系统日志 |
| `/var/log/auth.log` | 认证日志（登录、sudo） |
| `/var/log/kern.log` | 内核日志 |
| `/var/log/dmesg` | 启动内核消息 |
| `/var/log/dpkg.log` | 软件包操作 |
| `/var/log/apt/` | APT 相关日志 |
| `/var/log/nginx/` | Nginx 日志 |
| `/var/log/mysql/` | MySQL 日志 |
| `/var/log/boot.log` | 启动日志 |
| `/var/log/cron` | Cron 任务日志 |
| `/var/log/mail.log` | 邮件日志 |
| `/var/log/fail2ban.log` | Fail2ban 日志 |
| `/var/log/ufw.log` | UFW 防火墙日志 |
| `/var/log/unattended-upgrades/` | 自动更新日志 |

### 8.5 实时监控命令速查

| 命令 | 监控目标 |
|------|---------|
| `watch -n 1 'command'` | 每秒执行一次命令 |
| `vmstat 1` | CPU/内存/IO 综合 |
| `iostat -x 1` | 磁盘 I/O |
| `mpstat -P ALL 1` | 每核 CPU |
| `sar -n DEV 1` | 网络流量 |
| `dstat -cdngy 1` | 综合仪表盘 |

## 9. 实践练习

### 练习 1：磁盘空间排查

1. 创建一个大文件填满 `/tmp`（用 `dd` 和 `tmpfs`）
2. 观察 `df -h` 输出
3. 用 `du -sh` 和 `ncdu` 定位大文件
4. 删除大文件恢复空间

```bash
# 模拟磁盘满（在 /tmp 中）
dd if=/dev/zero of=/tmp/bigfile bs=1M count=500
df -h /tmp
ncdu /tmp
```

### 练习 2："已删除但未释放"的场景复现

```bash
# 终端 1
cat > /tmp/testfile << 'EOF'
# (写入一些内容)
EOF
# 用程序打开文件并保持
tail -f /tmp/testfile &
# 记下 tail 的 PID

# 终端 2
rm /tmp/testfile
df -h /tmp    # 空间未释放
lsof | grep deleted | grep testfile

# 终端 1: Ctrl+C 结束 tail
# 终端 2: df -h /tmp → 空间已释放
```

### 练习 3：tcpdump 抓包实战

1. 在一个终端：`sudo tcpdump -i lo -n port 80`
2. 在另一个终端：`curl http://localhost`
3. 观察 TCP 三次握手过程（SYN → SYN-ACK → ACK）
4. 进阶：抓取并保存为 pcap，用 Wireshark 打开分析

### 练习 4：网络故障模拟排查

```bash
# 模拟 1：禁用网卡
sudo ip link set eth0 down

# 排查流程：
ip link show eth0          # state DOWN
sudo ethtool eth0          # 检查链路
sudo ip link set eth0 up   # 修复

# 模拟 2：删除默认路由
sudo ip route del default
ping 8.8.8.8               # connect: Network is unreachable
# 修复：
sudo ip route add default via 192.168.1.1

# 模拟 3：修改错误 DNS
# 编辑 /etc/resolv.conf 为不存在的 DNS
# 测试：
nslookup google.com        # 超时
# 修复：改回正确 DNS
```

### 练习 5：OOM 场景复现

```bash
# 创建一个内存受限的 cgroup
sudo mkdir /sys/fs/cgroup/oom-test
echo 100M | sudo tee /sys/fs/cgroup/oom-test/memory.max
echo $$ | sudo tee /sys/fs/cgroup/oom-test/cgroup.procs

# 尝试分配超过限制的内存
stress-ng --vm 1 --vm-bytes 200M --timeout 10s

# 查看 OOM 日志
dmesg | tail -20

# 清理
sudo rmdir /sys/fs/cgroup/oom-test
```

### 练习 6：编写故障排查助手脚本

```bash
#!/bin/bash
# 保存为 ~/troubleshoot.sh
echo "=== 系统故障快速诊断: $(date) ==="
echo ""
echo "--- 1. 系统负载 ---"
uptime
echo ""
echo "--- 2. 内存使用 ---"
free -h
echo ""
echo "--- 3. 磁盘使用 ---"
df -h | grep -vE "tmpfs|snap|loop"
echo ""
echo "--- 4. CPU Top 5 ---"
ps aux --sort=-%cpu | head -6
echo ""
echo "--- 5. 内存 Top 5 ---"
ps aux --sort=-%mem | head -6
echo ""
echo "--- 6. 最近错误日志 ---"
journalctl -p err --since "1 hour ago" --no-pager | tail -10
echo ""
echo "--- 7. 监听端口 ---"
ss -tlnp | grep LISTEN
echo ""
echo "--- 8. 防火墙状态 ---"
sudo ufw status 2>/dev/null || echo "ufw 未安装"
echo ""
echo "--- 9. 失败登录 ---"
sudo grep "Failed password" /var/log/auth.log 2>/dev/null | tail -5
echo ""
echo "=== 诊断完毕 ==="
```

```bash
chmod +x ~/troubleshoot.sh
~/troubleshoot.sh
```

---

## 故障排查黄金法则总结

1. **保持冷静，先收集信息，再动手修复**
2. **永远先做备份（cp /etc/xxx.conf /etc/xxx.conf.$(date +%Y%m%d)）**
3. **一次只改一个变量，改完立即验证**
4. **查日志！查日志！查日志！** — 90% 的问题都能在日志中找到线索
5. **记录修复过程** — 下次遇到也不会慌

> 一个好的系统管理员不是'不出问题'，而是'出了问题能快速定位并恢复'。
