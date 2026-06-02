# 第 12 章：Linux 性能分析与调优

## 目录

1. [性能分析方法论](#1-性能分析方法论)
2. [系统概览工具](#2-系统概览工具)
3. [CPU 分析](#3-cpu-分析)
4. [内存分析](#4-内存分析)
5. [磁盘 I/O 分析](#5-磁盘-io-分析)
6. [网络性能分析](#6-网络性能分析)
7. [系统调优](#7-系统调优)
8. [实践练习](#8-实践练习)

---

## 1. 性能分析方法论

### 1.1 USE 方法（Utilization / Saturation / Errors）

由 Brendan Gregg 提出，是 Linux 性能分析的**黄金法则**。对每个系统资源（CPU、内存、磁盘、网络），问三个问题：

| 维度 | 含义 | CPU 示例 | 内存示例 | 磁盘示例 |
|------|------|---------|---------|---------|
| **利用率** (Utilization) | 资源忙的时间比例 | `mpstat` %idle | `free` used/total | `iostat` %util |
| **饱和度** (Saturation) | 等待资源的任务队列 | `uptime` load avg | `vmstat` si/so | `iostat` avgqu-sz |
| **错误** (Errors) | 资源相关的错误 | `perf` 未命中 | OOM Killer | `dmesg` I/O error |

### 1.2 性能分析流程

```mermaid
flowchart TD
    A[收到性能问题报告] --> B{问题是?}
    B -->|整体慢| C[uptime: 负载平均]
    B -->|响应慢| D[top/htop: 进程排行]
    B -->|内存不足| E[free -h: 内存概览]
    B -->|磁盘慢| F[iostat: I/O 统计]

    C --> C1{负载 > CPU 核数?}
    C1 -->|是| C2[vmstat: CPU/内存详情]
    C1 -->|否| C3[检查磁盘/网络]

    D --> D1{CPU 高?}
    D1 -->|是| D2[pidstat/perf: 定位进程]
    D1 -->|否| D3{内存高?}
    D3 -->|是| E
    D3 -->|否| F

    E --> E1{swap 使用?}
    E1 -->|是| E2[smem: 找元凶进程]
    E1 -->|否| E3[排查内存泄漏]

    F --> F1{await 高?}
    F1 -->|是| F2[iotop: 找读写进程]
    F1 -->|否| F3[检查网络延迟]

    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C2 fill:#ffcdd2
    style D2 fill:#ffcdd2
    style E2 fill:#ffcdd2
    style F2 fill:#ffcdd2
```

## 2. 系统概览工具

### 2.1 uptime — 负载平均值

```bash
uptime
# 输出示例: 10:30:00 up 15 days,  3:22, 2 users,  load average: 0.15, 0.25, 0.18
```

**解读负载平均值**：

- **三个数字**：1 分钟、5 分钟、15 分钟的平均负载
- **负载 < CPU 核数**：系统正常，CPU 有余力
- **负载 = CPU 核数**：CPU 满负荷
- **负载 > CPU 核数**：有进程在排队等待 CPU，存在饱和

```bash
# 查看 CPU 核数
nproc
lscpu | grep "^CPU(s):"
```

**关键判断**：负载高 ≠ CPU 忙，也可能是因为磁盘 I/O 等待。需要结合 `vmstat` 和 `iostat` 判断。

### 2.2 vmstat — 虚拟内存统计

```bash
# 每秒采样一次，共 5 次
vmstat 1 5
```

输出解读：

```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2  0      0  1.2G   450M  3.1G    0    0    12    45  320  510  5  2 92  1  0
```

| 列 | 含义 | 关注点 |
|----|------|--------|
| **r** | 运行队列（等待 CPU 的进程数） | > CPU 核数 = 饱和 |
| **b** | 不可中断睡眠（等待 I/O） | > 0 表示 I/O 阻塞 |
| **swpd** | 已使用的 swap | > 0 且持续增长 = 内存不足 |
| **si/so** | swap 换入/换出 | > 0 持续 = 内存严重不足 |
| **bi/bo** | 块设备读/写 | 高值表示磁盘 I/O 大 |
| **us** | 用户态 CPU 时间 | 应用程序消耗 |
| **sy** | 内核态 CPU 时间 | 系统调用消耗 |
| **id** | 空闲 CPU | 越高越好 |
| **wa** | I/O 等待 | 高值表示磁盘瓶颈 |
| **st** | 被 hypervisor 偷走的时间 | 虚拟机关注 |

### 2.3 dstat — 综合工具

```bash
# 安装
sudo apt install dstat -y

# 综合视图
dstat -cdngy 1 5    # cpu, disk, net, page, system

# 显示最耗资源的进程
dstat --top-cpu --top-mem --top-io 1 5
```

## 3. CPU 分析

### 3.1 查看 CPU 信息

```bash
# CPU 详细信息
lscpu
cat /proc/cpuinfo | grep -E "model name|cpu cores|siblings" | head -5

# CPU 频率
cat /proc/cpuinfo | grep "MHz"

# CPU 架构
uname -m
lscpu | grep Architecture
```

### 3.2 mpstat — 多核 CPU 统计

```bash
# 安装
sudo apt install sysstat -y

# 查看所有 CPU 核心的统计
mpstat -P ALL 1 5

# 输出解读
# %usr: 用户态
# %sys: 内核态
# %iowait: I/O 等待（高表示磁盘瓶颈）
# %idle: 空闲
# %irq: 硬中断
# %soft: 软中断
```

### 3.3 top / htop 深度使用

```bash
# top 交互命令
top        # 启动
# 在 top 中:
#   1: 切换显示每个 CPU 核心
#   P: 按 CPU 使用率排序
#   M: 按内存使用率排序
#   c: 显示完整命令行
#   k: 杀死进程（输入 PID）
#   u: 过滤特定用户
#   f: 选择显示列
#   o: 设置排序字段
#   H: 显示/隐藏线程

# htop（更友好的界面）
sudo apt install htop -y
htop
# 在 htop 中:
#   F3: 搜索进程
#   F4: 过滤进程（只显示匹配的）
#   F5: 树状视图
#   F6: 选择排序字段
#   F9: 发送信号
#   F10: 退出
```

**top 输出关键字段**：

| 字段 | 含义 |
|------|------|
| PID | 进程 ID |
| %CPU | CPU 使用率（多核可超过 100%） |
| %MEM | 物理内存使用百分比 |
| RES | 物理内存（Resident Set Size） |
| S | 状态：R(运行) S(睡眠) D(不可中断) Z(僵尸) |
| TIME+ | 累计 CPU 时间 |
| COMMAND | 命令名 |

### 3.4 pidstat — 进程级统计

```bash
# 所有进程的 CPU 使用率，每秒采样
pidstat 1

# 显示内存使用
pidstat -r 1

# 显示 I/O 统计
pidstat -d 1

# 显示线程
pidstat -t -p $(pgrep nginx)

# 显示上下文切换
pidstat -w 1
```

### 3.5 perf — 性能分析

```bash
# 安装
sudo apt install linux-tools-common linux-tools-generic linux-tools-$(uname -r) -y

# 查看实时热点（火焰图级别）
sudo perf top

# 采样 CPU 使用，分析特定进程
sudo perf stat -p $(pidof nginx) sleep 10

# 记录性能数据
sudo perf record -p $(pidof nginx) -g --sleep 30

# 查看报告
sudo perf report

# 查看可用事件列表
sudo perf list
```

### 3.6 CPU 压力测试

```bash
# 安装
sudo apt install stress stress-ng -y

# 基础 CPU 压力（2 个 worker 持续 60 秒）
stress --cpu 2 --timeout 60s

# stress-ng 更强大的测试
stress-ng --cpu 4 --cpu-method matrixprod --timeout 60s

# 同时压测 CPU 和内存
stress-ng --cpu 4 --vm 2 --vm-bytes 512M --timeout 60s

# 在另一个终端观察效果
watch -n 1 'mpstat 1 1'
```

## 4. 内存分析

### 4.1 free — 内存概览

```bash
free -h
# 输出示例:
#               total        used        free      shared  buff/cache   available
# Mem:           7.7G        1.8G        3.2G        450M        2.7G        5.4G
# Swap:          2.0G          0B        2.0G
```

**关键理解**：

- **free**：完全未被使用的内存（传统意义上的"空闲"）
- **buff/cache**：用于缓存文件和磁盘数据的内存（可被回收）
- **available**：应用程序可用的内存（= free + 可回收的 buff/cache） — **这是最重要的数字**
- **used ≠ 占用**：Linux 会积极将空闲内存用于缓存，这是正常行为

### 4.2 /proc/meminfo 详解

```bash
cat /proc/meminfo
```

关键字段：

| 字段 | 含义 |
|------|------|
| MemTotal | 总物理内存 |
| MemFree | 完全空闲内存 |
| MemAvailable | 可分配给新进程的内存 |
| Buffers | 块设备缓冲 |
| Cached | 页缓存 |
| SwapCached | Swap 缓存 |
| Dirty | 等待写回磁盘的脏页 |
| Slab | 内核 slab 缓存 |
| CommitLimit | 可分配虚拟内存上限 |
| Committed_AS | 已承诺分配的虚拟内存 |

### 4.3 smem — 进程内存报告

```bash
# 安装
sudo apt install smem -y

# 按 PSS（Proportional Set Size）排序
smem -r -s pss

# 显示特定用户
smem -u username

# 饼图展示系统内存分布（需要 matplotlib）
smem --pie name

# 柱状图
smem --bar pid -s pss
```

**PSS vs RSS vs USS**：

| 度量 | 含义 |
|------|------|
| **RSS** (Resident Set Size) | 进程占用的物理内存（含共享库） |
| **PSS** (Proportional Set Size) | 共享库按比例分配，更准确 |
| **USS** (Unique Set Size) | 进程独占内存，最精确 |

### 4.4 内存泄漏排查思路

```mermaid
flowchart TD
    A[怀疑内存泄漏] --> B[free -h 看整体]
    B --> C{available 持续下降?}
    C -->|否| D[正常内存使用]
    C -->|是| E[top 按 M 排序]
    E --> F[定位高内存进程]
    F --> G[pmap -x PID 分析内存映射]
    G --> H{哪种内存增长?}
    H -->|堆 Heap| I[valgrind/heaptrack 分析]
    H -->|映射 mmap| J[检查文件映射]
    H -->|共享内存| K[ipcs -m 检查]
    I --> L[修复代码]
```

```bash
# 按时间段采样观察内存增长
while true; do
    ps -p PID -o rss=,vsz= >> /tmp/mem-monitor.log
    sleep 10
done

# 查看进程内存映射详情
sudo cat /proc/PID/smaps | head -50
sudo pmap -x PID
```

### 4.5 OOM Killer

当系统内存严重不足时，内核的 OOM（Out-Of-Memory）Killer 会选择并杀死进程。

```bash
# 查看 OOM 事件日志
dmesg | grep -i oom
journalctl -k | grep -i oom

# 查看进程的 OOM 分数（越高越容易被杀）
cat /proc/PID/oom_score

# 调整 OOM 分数（-1000 到 1000，-1000 表示永不杀死）
echo -1000 | sudo tee /proc/PID/oom_score_adj

# 查看 OOM 分数调整值
cat /proc/PID/oom_score_adj
```

## 5. 磁盘 I/O 分析

### 5.1 iostat — I/O 统计

```bash
# 扩展报告，每秒采样
iostat -x 1

# 设备名映射（sda → 更详细的设备信息）
iostat -xN 1

# 只显示特定设备
iostat -x -p sda 1
```

**关键指标解读**：

| 指标 | 含义 | 理想值 |
|------|------|--------|
| **await** | 平均 I/O 等待时间 (ms) | HDD < 20ms, SSD < 5ms |
| **svctm** | 平均服务时间 | 接近 await |
| **%util** | 设备利用率 | < 80% |
| **avgqu-sz** | 平均队列大小 | < 1（单个 HDD） |
| **r/s, w/s** | 每秒读写次数 (IOPS) | 取决于设备 |
| **rkB/s, wkB/s** | 每秒读写吞吐 | 取决于设备 |
| **r_await/w_await** | 读/写等待时间 | 分别考量 |

### 5.2 iotop — 实时 I/O 监控

```bash
# 安装
sudo apt install iotop-c -y

# 实时显示按 I/O 排序的进程
sudo iotop

# 只显示有 I/O 活动的进程
sudo iotop -o

# 批处理模式
sudo iotop -b -n 3

# 显示累计 I/O
sudo iotop -a
```

### 5.3 fio — 磁盘基准测试

```bash
# 安装
sudo apt install fio -y

# 随机读测试
fio --name=random-read --ioengine=libaio --iodepth=4 --rw=randread \
    --bs=4k --direct=1 --size=1G --numjobs=1 --runtime=60 \
    --group_reporting

# 随机写测试
fio --name=random-write --ioengine=libaio --iodepth=4 --rw=randwrite \
    --bs=4k --direct=1 --size=1G --numjobs=1 --runtime=60 \
    --group_reporting

# 顺序读测试
fio --name=seq-read --ioengine=libaio --iodepth=16 --rw=read \
    --bs=1M --direct=1 --size=4G --numjobs=1 --runtime=60 \
    --group_reporting

# 混合读写测试
fio --name=mixed --ioengine=libaio --iodepth=16 --rw=randrw --rwmixread=70 \
    --bs=4k --direct=1 --size=2G --numjobs=4 --runtime=60 \
    --group_reporting
```

**fio 参数说明**：

| 参数 | 含义 |
|------|------|
| --rw | read/write/randread/randwrite/randrw |
| --bs | 块大小 |
| --iodepth | I/O 队列深度 |
| --numjobs | 并发 job 数 |
| --direct=1 | 直接 I/O（绕过页缓存） |
| --size | 每个 job 的测试文件大小 |
| --runtime | 测试持续时间 |

### 5.4 I/O 调度器

```bash
# 查看当前 I/O 调度器
cat /sys/block/sda/queue/scheduler
# 输出示例: [mq-deadline] kyber bfq none

# 更改调度器
echo bfq | sudo tee /sys/block/sda/queue/scheduler

# 永久更改（添加到内核启动参数）
# /etc/default/grub: GRUB_CMDLINE_LINUX="elevator=bfq"
# sudo update-grub
```

| 调度器 | 特点 | 适用场景 |
|--------|------|---------|
| **mq-deadline** | 多队列 + 截止时间，均衡延迟和吞吐 | **通用默认** |
| **kyber** | 低延迟，适合 NVMe SSD | 高性能 SSD |
| **bfq** | 公平调度，保证低延迟 | **桌面系统推荐** |
| **none** | 无调度（NVMe 直接用硬件队列） | 高端 NVMe |

## 6. 网络性能分析

### 6.1 iftop — 实时网络流量

```bash
# 安装
sudo apt install iftop -y

# 查看指定网卡
sudo iftop -i eth0

# 显示端口号
sudo iftop -P

# 不解析主机名（更快）
sudo iftop -n
```

### 6.2 nethogs — 进程级流量

```bash
# 安装
sudo apt install nethogs -y

# 查看 eth0 的进程流量
sudo nethogs eth0

# 刷新间隔 3 秒
sudo nethogs -d 3
```

### 6.3 iperf3 — 带宽测试

```bash
# 安装
sudo apt install iperf3 -y

# === 服务端（在目标机器上运行） ===
iperf3 -s

# === 客户端（在源机器上运行） ===
# 基础 TCP 测试
iperf3 -c 192.168.1.100

# UDP 测试
iperf3 -c 192.168.1.100 -u -b 100M

# 反向测试（服务端发送，客户端接收）
iperf3 -c 192.168.1.100 -R

# 并行 4 条流
iperf3 -c 192.168.1.100 -P 4

# 测试 30 秒
iperf3 -c 192.168.1.100 -t 30
```

### 6.4 ethtool — 网卡信息

```bash
# 查看网卡设置
sudo ethtool eth0

# 查看网卡驱动信息
sudo ethtool -i eth0

# 查看统计信息
sudo ethtool -S eth0

# 检查链路状态
sudo ethtool eth0 | grep "Link detected"

# 查看网卡速度
sudo ethtool eth0 | grep Speed
```

### 6.5 网络延迟与丢包分析

```bash
# ping 基础延迟测试
ping -c 100 8.8.8.8 | tail -5

# MTR 组合 trace 和 ping（推荐）
sudo apt install mtr -y
mtr -r -c 100 8.8.8.8

# 查看接口丢包和错误
ip -s link show eth0
# RX errors/dropped/overruns 和 TX errors/dropped 表示问题

# 查看 TCP 统计
ss -s
cat /proc/net/snmp | grep Tcp
netstat -s | grep -E "retransmit|timeout|reset"
```

## 7. 系统调优

### 7.1 sysctl 内核参数调优

```bash
# 查看所有内核参数
sudo sysctl -a

# 查看特定参数
sudo sysctl vm.swappiness
sudo sysctl net.core.somaxconn

# 临时修改（重启后失效）
sudo sysctl -w vm.swappiness=10
sudo sysctl -w net.core.somaxconn=1024

# 永久修改：写入 /etc/sysctl.d/
sudo vim /etc/sysctl.d/99-custom.conf
```

**推荐的内核调优参数** `/etc/sysctl.d/99-custom.conf`：

```ini
# === 内存管理 ===
# 减少 swap 倾向（0-100，越低越不倾向于 swap）
vm.swappiness = 10
# 内存中保留脏页比例
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5

# === 网络调优 ===
# 最大连接队列
net.core.somaxconn = 1024
# TCP SYN 队列
net.ipv4.tcp_max_syn_backlog = 8192
# 启用 TCP BBR 拥塞控制（Ubuntu 24.04 默认或许已启用）
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
# TIME_WAIT 连接重用（高并发服务器）
net.ipv4.tcp_tw_reuse = 1
# TCP keepalive 时间
net.ipv4.tcp_keepalive_time = 600

# === 文件系统 ===
# 文件描述符上限
fs.file-max = 2097152
# inotify 监控上限（开发环境）
fs.inotify.max_user_watches = 524288
```

```bash
# 应用配置
sudo sysctl --system

# 验证
sudo sysctl net.ipv4.tcp_congestion_control
# 应输出: net.ipv4.tcp_congestion_control = bbr
```

### 7.2 tuned — 自动调优

```bash
# 安装
sudo apt install tuned -y

# 启动服务
sudo systemctl enable --now tuned

# 查看当前调优 profile
tuned-adm active

# 列出所有可用的 profile
tuned-adm list

# 选择合适的 profile
tuned-adm profile throughput-performance   # 高吞吐服务器
tuned-adm profile latency-performance      # 低延迟服务器
tuned-adm profile virtual-guest            # 虚拟机
tuned-adm profile desktop                  # 桌面系统

# 查看推荐
tuned-adm recommend
tuned-adm profile $(tuned-adm recommend)
```

### 7.3 systemd-cgtop — cgroup 资源监控

```bash
# 查看 cgroup 资源使用（类似 top）
systemd-cgtop

# 只显示一次
systemd-cgtop -n 1

# 查看特定 slice
systemd-cgtop -d 5 system.slice

# 显示所有 cgroup（含内核）
systemd-cgtop -k
```

## 8. 实践练习

### 练习 1：CPU 性能分析

1. 一个终端运行：`stress-ng --cpu 4 --timeout 120s`
2. 另一个终端依次运行以下命令观察：
   - `uptime` — 观察负载上升
   - `mpstat -P ALL 1` — 观察每个核心的使用率
   - `pidstat 1 | grep stress` — 定位消耗 CPU 的进程
   - `perf top` — 查看热点函数

### 练习 2：磁盘 I/O 基准测试

1. 使用 fio 对自己的磁盘运行 3 种测试：随机读、随机写、顺序读
2. 记录 IOPS 和延迟数据
3. 用 `iostat -x 1` 在测试时观察设备利用率

### 练习 3：内存分析

1. 用 `free -h` 观察系统各类内存
2. 用 `smem -r -s pss` 查看哪些进程占内存最多
3. 查看 `/proc/meminfo` 各字段含义
4. 尝试修改 `vm.swappiness` 并观察 swap 行为变化

### 练习 4：网络性能基准

1. 在两台机器（或同一台用 localhost）上运行 iperf3
2. 测试 TCP 和 UDP 吞吐量
3. 用 `ethtool` 查看网卡支持的最大速度

### 练习 5：sysctl 调优实战

1. 创建 `/etc/sysctl.d/99-learning.conf`
2. 添加 swappiness、somaxconn 等参数
3. `sudo sysctl --system` 应用
4. `sudo sysctl -a | grep` 验证参数生效

### 练习 6：编写一个系统性能快照脚本

```bash
#!/bin/bash
# 保存为 ~/perf-snapshot.sh
echo "=== SYSTEM PERFORMANCE SNAPSHOT: $(date) ==="
echo ""
echo "--- Uptime & Load ---"
uptime
echo ""
echo "--- Memory ---"
free -h
echo ""
echo "--- CPU (top 5 processes) ---"
ps aux --sort=-%cpu | head -6
echo ""
echo "--- Memory (top 5 processes) ---"
ps aux --sort=-%mem | head -6
echo ""
echo "--- Disk I/O ---"
iostat -x 1 2 | tail -n +7
echo ""
echo "--- Network ---"
ss -s
echo ""
echo "=== END ==="
```

```bash
chmod +x ~/perf-snapshot.sh
~/perf-snapshot.sh
```

---

**性能调优的核心是"测量 → 分析 → 调优 → 再测量"**。永远不要在优化前不确定瓶颈在哪里——用数据说话。
