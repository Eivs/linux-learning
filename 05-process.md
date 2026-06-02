# 第 5 章：进程管理与系统监控

> **学习目标**：深入理解 Linux 进程模型、进程生命周期、信号机制、进程优先级以及实时监控工具。
> **适用环境**：Ubuntu 24.04 LTS

---

## 5.1 进程概念

### 5.1.1 什么是进程

**进程（Process）** 是正在执行的程序实例。每个进程拥有独立的虚拟地址空间、打开的文件描述符、信号处理器以及至少一个执行线程。

进程与程序的区别：
- **程序**：存储在磁盘上的可执行文件（二进制代码）
- **进程**：程序在内存中的运行实例，包含代码段、数据段、堆、栈以及内核维护的进程控制块（PCB/task_struct）

```bash
# 查看当前 Shell 的进程
$ echo $$
12345
# $$ 是当前 Shell 的 PID

# 每个进程都有一个唯一的 PID
# PID 范围：1 到 /proc/sys/kernel/pid_max
$ cat /proc/sys/kernel/pid_max
4194304
```

### 5.1.2 进程关键属性

每个进程在内核中由 **task_struct** 结构体表示，包含以下关键属性：

| 属性 | 含义 | 查看方式 |
|------|------|----------|
| **PID** | 进程唯一标识符 | `echo $$`, `ps aux` |
| **PPID** | 父进程 ID | `echo $PPID`, `ps -o ppid= -p PID` |
| **UID/EUID** | 真实/有效用户 ID | `ps -o uid,euid -p PID` |
| **GID/EGID** | 真实/有效组 ID | `ps -o gid,egid -p PID` |
| **TTY** | 控制终端 | `ps -o tty -p PID` |
| **CMD** | 命令名称 | `ps -o cmd -p PID` |
| **PRI/NI** | 优先级/Nice 值 | `top`, `ps -o pri,ni -p PID` |
| **VSZ/RSS** | 虚拟/常驻内存大小 | `ps -o vsz,rss -p PID` |
| **STAT** | 进程状态 | `ps -o stat -p PID` |

### 5.1.3 进程树

除 init（PID 1）外，每个进程都有父进程，形成树状结构：

```mermaid
graph TD
    SYSTEMD["systemd (PID 1)"] --> RSYSLOG["rsyslogd"]
    SYSTEMD --> SSHD["sshd"]
    SYSTEMD --> CRON["cron"]
    SYSTEMD --> NETWORK["NetworkManager"]
    SYSTEMD --> GETTY["getty@tty1"]
    SSHD --> SSHD_S["sshd (session)"]
    SSHD_S --> BASH["bash"]
    BASH --> VIM["vim"]
    BASH --> PS["ps"]
    BASH --> GREP["grep"]
```

```bash
# 查看进程树
$ pstree -p
systemd(1)─┬─ModemManager(892)─┬─{ModemManager}(910)
           │                   └─{ModemManager}(920)
           ├─NetworkManager(893)─┬─{NetworkManager}(912)
           │                     └─{NetworkManager}(924)
           ├─cron(894)
           ├─rsyslogd(895)─┬─{rsyslogd}(927)
           │               └─{rsyslogd}(928)
           ├─sshd(896)───sshd(2345)───sshd(2347)───bash(2348)───pstree(12345)
           ...

$ pstree -p user               # 只看特定用户的进程
$ pstree -s $$                  # 显示当前 shell 的进程树链
systemd(1)───sshd(896)───sshd(2345)───sshd(2347)───bash(2348)───pstree(12346)
```

---

## 5.2 进程状态

### 5.2.1 五大进程状态

Linux 进程有以下核心状态（通过 `ps` 的 STAT 列查看）：

| 状态码 | 状态名 | 含义 | 典型场景 |
|--------|--------|------|----------|
| **R** | Running/Runnable | 正在运行或在运行队列中等待 CPU | CPU 密集型计算 |
| **S** | Interruptible Sleep | 可中断睡眠，等待事件（如 I/O） | 等待键盘输入、网络数据 |
| **D** | Uninterruptible Sleep | 不可中断睡眠（通常等待 I/O） | 磁盘读写（无法被信号中断！） |
| **T** | Stopped | 被暂停（信号 SIGSTOP 或调试器） | `Ctrl+Z` 暂停的进程 |
| **Z** | Zombie | 僵尸进程，已结束但父进程未回收 | 父进程未调用 wait() |

### 5.2.2 附加状态标志

`ps` 的 STAT 列可能包含额外标志：

| 标志 | 含义 |
|------|------|
| `<` | 高优先级（nice 值为负） |
| `N` | 低优先级（nice 值为正） |
| `L` | 有页面锁定在内存中 |
| `s` | 会话首进程 |
| `l` | 多线程进程 |
| `+` | 前台进程组中的进程 |
| `|` | 进程有 pages 锁定在内存（旧版） |

```bash
# 查看不同状态的进程
$ ps aux | head -20
USER   PID %CPU %MEM    VSZ   RSS TTY STAT START   TIME COMMAND
root     1  0.0  0.1 169352 12812 ?   Ss   09:15   0:02 /sbin/init
root     2  0.0  0.0      0     0 ?   S    09:15   0:00 [kthreadd]
root     3  0.0  0.0      0     0 ?   S    09:15   0:00 [pool_workqueue_release]
root    15  0.0  0.0      0     0 ?   I<   09:15   0:00 [kblockd]
root    16  0.0  0.0      0     0 ?   I    09:15   0:00 [kworker/0:1-events]
```

### 5.2.3 进程生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> Created: fork()
    Created --> Runnable: ready
    Runnable --> Running: scheduled
    Running --> Runnable: preempted
    Running --> Sleeping_S: wait event (interruptible)
    Running --> Sleeping_D: wait I/O (uninterruptible)
    Sleeping_S --> Runnable: event occurs / signal
    Sleeping_D --> Runnable: I/O completes
    Running --> Stopped: SIGSTOP / SIGTSTP
    Stopped --> Runnable: SIGCONT
    Running --> Zombie: exit / SIGKILL
    Sleeping_S --> Zombie: SIGKILL
    Sleeping_D --> Zombie: I/O completes then exit
    Zombie --> [*]: parent calls wait()
```

### 5.2.4 僵尸进程深入

**僵尸进程** 是已终止但父进程尚未调用 `wait()` 读取其退出状态的进程。僵尸进程不占用内存资源（代码段、数据段已释放），只占用一个进程表条目：

```bash
# 制造一个僵尸进程
$ cat > zombie.c << 'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();
    if (pid == 0) {
        // 子进程：立即退出
        printf("Child (PID %d) exiting...\n", getpid());
        exit(0);
    } else {
        // 父进程：睡眠 60 秒，不回收子进程
        printf("Parent (PID %d) sleeping, child is PID %d\n", getpid(), pid);
        printf("Run: ps -o pid,ppid,stat,cmd | grep Z\n");
        sleep(60);
        wait(NULL);  // 回收子进程
        printf("Child reaped\n");
    }
    return 0;
}
EOF

$ gcc zombie.c -o zombie
$ ./zombie &
# 在 60 秒内，用另一个终端查看：
$ ps aux | grep Z
user    23456  0.0  0.0      0     0 pts/0  Z+  11:00   0:00 [zombie] <defunct>
# STAT 列为 Z+

# 处理僵尸进程的方法：
# 1. 向父进程发送 SIGCHLD 信号，让它调用 wait()
# 2. 如果父进程也不正常，杀死父进程（僵尸被 init 收养并清理）
# 3. init/systemd 会自动清理其所收养的僵尸进程
```

### 5.2.5 孤儿进程

当父进程先于子进程终止时，子进程成为**孤儿进程**，被 init（PID 1）收养。这不是异常情况，init 会负责在孤儿进程终止时调用 `wait()` 回收资源，防止产生僵尸进程。

---

## 5.3 线程 vs 进程

### 5.3.1 Linux 中的线程实现

在 Linux 中，线程使用一种独特的设计——**NPTL（Native POSIX Thread Library）**。不同于其他操作系统，Linux 将线程实现为**共享资源的特殊进程**：

```bash
# Linux 中线程的本质
# 线程 = 进程 + CLONE_THREAD 标志
# 同一进程的所有线程共享：
#   - 虚拟地址空间（同一页表）
#   - 文件描述符表
#   - 信号处理器
#   - 工作目录
# 每个线程独立拥有：
#   - 线程 ID（TID，即 Linux 中的 PID）
#   - 寄存器集
#   - 栈空间
#   - 信号掩码
#   - errno 变量
```

```bash
# 查看线程
$ ps -eLf | head -20
# -L 显示线程信息
# LWP 列：Light Weight Process ID（即 TID）
# NLWP 列：Number of LWPs（线程数）

$ ls /proc/$$/task/            # 查看当前 Shell 的线程
12345/
# 号简单任务只有一个线程

$ cat /proc/$$/status | grep Threads
Threads:        1

# 查看多线程进程（例如 chrome）
$ pgrep chrome | head -1
5678
$ cat /proc/5678/status | grep Threads
Threads:        48
$ ls /proc/5678/task/ | wc -l
48
```

---

## 5.4 进程查看

### 5.4.1 ps — 进程快照

`ps` 是查看进程信息的基础命令。注意它是**静态快照**，不像 `top` 那样实时更新。

```bash
# === Unix 风格（BSD 选项） ===
$ ps aux
# a = 所有用户（all users，包含无终端进程）的进程
# u = 用户格式（user format）
# x = 包含没有控制终端的进程

USER   PID %CPU %MEM    VSZ   RSS TTY STAT START   TIME COMMAND
root     1  0.0  0.1 169352 12812 ?   Ss   09:15   0:02 /sbin/init splash
root   896  0.0  0.0  20156  6240 ?   Ss   09:15   0:00 sshd: /usr/sbin/sshd
user  2348  0.0  0.1  10148  8192 pts/0 Ss  09:30   0:00 -bash

# 各字段含义：
# USER   - 进程所有者
# PID    - 进程 ID
# %CPU   - CPU 使用率
# %MEM   - 物理内存使用比例
# VSZ    - 虚拟内存大小（KB）
# RSS    - 常驻内存大小（KB，实际物理内存）
# TTY    - 控制终端（? 表示无终端，pts/N 表示伪终端）
# STAT   - 进程状态
# START  - 启动时间
# TIME   - 累计 CPU 时间
# COMMAND - 命令和参数

# === Unix 风格（标准语法）===
$ ps -ef
# -e = 显示所有进程
# -f = 完整格式（full format）

UID  PID PPID  C STIME TTY      TIME CMD
root   1    0  0 09:15 ?    00:00:02 /sbin/init splash
root 896    1  0 09:15 ?    00:00:00 sshd: /usr/sbin/sshd
user 2348 2347 0 09:30 pts/0 00:00:00 -bash

# === 自定义输出 ===
$ ps -eo pid,ppid,user,pri,ni,vsz,rss,stat,time,cmd --sort=-%mem | head -20
# -o = 指定输出格式
# --sort = 排序（按内存降序）

$ ps -eo pid,user,comm,pmem,pcpu --sort=-pcpu | head -10
$ ps -C nginx -o pid,user,%cpu,%mem,stat,cmd
# -C = 指定命令名
```

### 5.4.2 pgrep — 按名称查找进程

```bash
$ pgrep sshd             # 按名称查找，返回 PID
896
2345
2347

$ pgrep -l sshd          # 显示进程名
896 sshd
2345 sshd
2347 sshd

$ pgrep -u user          # 按用户查找
$ pgrep -u user -l bash  # user 用户的 bash 进程
$ pgrep -f "python app"  # 匹配完整命令行（-f full）
$ pgrep -x nginx         # 精确匹配（-x exact）
$ pgrep -P 896           # 查找父进程为 896 的所有进程
```

---

## 5.5 实时监控

### 5.5.1 top — 交互式进程查看器

```bash
$ top

top - 11:05:30 up  1:50,  2 users,  load average: 0.15, 0.20, 0.18
Tasks: 245 total,   1 running, 244 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.3 us,  1.0 sy,  0.0 ni, 96.5 id,  0.2 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   7804.2 total,   2345.1 free,   3456.7 used,   2002.4 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   3890.5 avail Mem

  PID USER  PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
 1234 user  20   0 4856348 245680 102400 S   2.0   3.1   0:15.23 gnome-shell
 3456 user  20   0  845620 120456  65000 S   1.0   1.5   0:08.12 alacritty
```

**top 信息头详解**：

| 行 | 内容 | 关键指标 |
|----|------|----------|
| 第 1 行 | 系统概况 | load average: 1分钟/5分钟/15分钟 的平均负载 |
| 第 2 行 | 任务统计 | total, running, sleeping, stopped, zombie |
| 第 3 行 | CPU 状态 | us(用户), sy(系统), ni(nice), id(空闲), wa(IO等待), hi(硬中断), si(软中断), st(虚拟机偷取) |
| 第 4 行 | 内存状态 | total, free, used, buff/cache |
| 第 5 行 | 交换分区 | total, free, used, avail Mem |

**top 交互命令**：

| 按键 | 功能 |
|------|------|
| `1` | 显示每个 CPU 核心的使用率 |
| `P` | 按 CPU 使用率排序 |
| `M` | 按内存使用率排序 |
| `T` | 按运行时间排序 |
| `k` | 杀死进程（提示输入 PID 和信号） |
| `r` | 修改 nice 值（renice） |
| `u` | 仅显示指定用户的进程 |
| `f` | 选择要显示的列 |
| `c` | 切换完整命令行/程序名 |
| `V` | 树状视图（父子关系） |
| `H` | 显示线程 |
| `d` | 修改刷新间隔（秒） |
| `s` | 修改刷新间隔（秒） |
| `W` | 保存当前配置到 `~/.toprc` |
| `h` | 帮助 |
| `q` | 退出 |

```bash
# top 命令行选项
$ top -u user                     # 只显示 user 用户的进程
$ top -p 1234,5678                # 只监视特定 PID
$ top -d 2                        # 每 2 秒刷新
$ top -n 5                        # 刷新 5 次后退出
$ top -b -n 1 > top_output.txt    # 批处理模式，输出到文件
$ top -o %MEM                     # 按内存使用排序启动
```

### 5.5.2 htop — 增强版 top

```bash
$ sudo apt install htop
$ htop

# htop 相比 top 的优势：
# 1. 彩色界面，更易读
# 2. 鼠标支持（点击列标题排序）
# 3. 垂直和水平滚动
# 4. 进程树直接显示
# 5. 无需输入 PID 即可管理进程（选中 → F9 Kill → 选择信号）
# 6. 图形化的 CPU 和内存使用条

# htop 快捷键
# F2 (Setup)  - 配置界面、仪表和显示选项
# F3 (Search) - 搜索进程
# F4 (Filter) - 过滤进程（只显示匹配项）
# F5 (Tree)   - 进程树视图
# F6 (SortBy) - 选择排序列
# F7/F8       - 调整 nice 值（降低/提高优先级）
# F9 (Kill)   - 发送信号
# F10 (Quit)  - 退出
```

---

## 5.6 /proc 文件系统深度探索

### 5.6.1 进程特定信息

每个 PID 都对应一个 `/proc/[PID]/` 目录：

```bash
$ ls /proc/$$/
arch_status  cgroup      comm           cwd      fd       io        map_files
mem          mountinfo   net            ns       oom_adj  pagemap   personality
root         sched       setgroups      smaps    stat     statm     status
syscall      task        timers         uid_map  wchan

# === 关键文件详解 ===

# cmdline — 进程的完整命令行（用 \0 分隔）
$ cat /proc/$$/cmdline | tr '\0' ' '
/bin/bash

# environ — 进程的环境变量
$ cat /proc/$$/environ | tr '\0' '\n'
USER=user
HOME=/home/user
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
...

# fd/ — 打开的文件描述符
$ ls -la /proc/$$/fd/
lrwx------ 1 user user 64 Jun  2 11:00 0 -> /dev/pts/0
lrwx------ 1 user user 64 Jun  2 11:00 1 -> /dev/pts/0
lrwx------ 1 user user 64 Jun  2 11:00 2 -> /dev/pts/0
lrwx------ 1 user user 64 Jun  2 11:00 255 -> /dev/pts/0

# cwd — 当前工作目录（软链接）
$ ls -l /proc/$$/cwd
lrwxrwxrwx 1 user user 0 Jun  2 11:00 /proc/12345/cwd -> /home/user

# exe — 程序可执行文件（软链接）
$ ls -l /proc/$$/exe
lrwxrwxrwx 1 user user 0 Jun  2 11:00 /proc/12345/exe -> /usr/bin/bash

# status — 进程状态摘要
$ cat /proc/$$/status
Name:   bash
Umask:  0022
State:  S (sleeping)
Tgid:   12345
Ngid:   0
Pid:    12345
PPid:   2347
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
FDSize: 256
Groups: 4 24 27 30 46 100 1000
VmPeak:   10248 kB
VmSize:   10148 kB
VmLck:        0 kB
VmPin:        0 kB
VmHWM:     8192 kB
VmRSS:     8192 kB
Threads:  1
...

# maps — 内存映射（地址空间布局）
$ cat /proc/$$/maps | head -10
55a8b2c00000-55a8b2d00000 rw-p 00000000 00:00 0            [heap]
7f1234000000-7f1234021000 r--p 00000000 08:01 131234       /usr/lib/x86_64-linux-gnu/libc.so.6
...

# limits — 资源限制
$ cat /proc/$$/limits
Limit                     Soft Limit           Hard Limit           Units
Max cpu time              unlimited            unlimited            seconds
Max file size             unlimited            unlimited            bytes
Max data size             unlimited            unlimited            bytes
Max stack size            8388608              unlimited            bytes
Max core file size        0                    unlimited            bytes
Max resident set          unlimited            unlimited            bytes
Max processes             62927                62927                processes
Max open files            1024                 1048576              files
...
```

### 5.6.2 系统信息文件

```bash
# /proc/cpuinfo — CPU 详细信息
$ cat /proc/cpuinfo
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 142
model name      : Intel(R) Core(TM) i7-8565U CPU @ 1.80GHz
cpu MHz         : 1992.000
cache size      : 8192 KB
siblings        : 4
cpu cores       : 4

$ grep "model name" /proc/cpuinfo                 # CPU 型号
$ grep -c "^processor" /proc/cpuinfo               # 逻辑 CPU 数
$ grep "^flags" /proc/cpuinfo | head -1            # CPU 特性

# /proc/meminfo — 内存信息
$ cat /proc/meminfo | head -15
MemTotal:        7991560 kB      # 物理内存总量
MemFree:         2401234 kB      # 完全空闲内存
MemAvailable:    3984567 kB      # 可用内存（含可回收缓存）
Buffers:          456789 kB      # 内核缓冲区
Cached:          1545678 kB      # 页面缓存
SwapCached:            0 kB
Active:          2345678 kB      # 活跃内存
Inactive:        1234567 kB      # 非活跃内存
SwapTotal:       2097152 kB      # 交换分区总量
SwapFree:        2097152 kB

$ free -h                          # 更人性化的内存查看
              total   used   free   shared   buff/cache   available
Mem:          7.6Gi   3.3Gi   2.3Gi   234Mi       2.0Gi       3.8Gi
Swap:         2.0Gi      0B   2.0Gi

# /proc/loadavg — 系统负载
$ cat /proc/loadavg
0.15 0.20 0.18 1/1034 12345
# │    │    │    │  │    └─ 最近创建的进程 PID
# │    │    │    │  └──── 当前运行的进程数/总进程数
# │    │    │    └─────── 15 分钟平均负载
# │    │    └──────────── 5 分钟平均负载
# │    └───────────────── 1 分钟平均负载
# └────────────────────── 最后一个创建的 PID

# /proc/uptime — 系统运行时间
$ cat /proc/uptime
6600.42 25500.12
# │       └─ 所有 CPU 空闲总时间（秒）
# └───────── 系统运行总时间（秒）

$ uptime                          # 更直观的显示
 11:10:00 up  1:50,  2 users,  load average: 0.15, 0.20, 0.18
```

---

## 5.7 信号

### 5.7.1 信号概述

**信号（Signal）** 是 Linux 中进程间通信的一种异步通知机制。当进程收到信号时，有三种处理方式：

1. **默认动作**（Default）：大多数信号终止进程，某些生成 core dump
2. **忽略**（Ignore）：进程可以忽略大多数信号（SIGKILL 和 SIGSTOP 除外）
3. **捕获**（Catch）：进程注册信号处理函数（handler）

### 5.7.2 常用信号表

```bash
$ kill -l                        # 列出所有信号
 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP
 6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR1
11) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM
16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP
21) SIGTTIN     22) SIGTTOU     23) SIGURG      24) SIGXCPU     25) SIGXFSZ
26) SIGVTALRM   27) SIGPROF     28) SIGWINCH    29) SIGIO       30) SIGPWR
31) SIGSYS      34) SIGRTMIN    64) SIGRTMAX
```

| 信号编号 | 信号名 | 默认动作 | 触发方式 | 用途 |
|----------|--------|----------|----------|------|
| **1** | SIGHUP | Terminate | 终端挂断 | 重新加载配置（守护进程重读配置） |
| **2** | SIGINT | Terminate | `Ctrl+C` | 中断进程 |
| **3** | SIGQUIT | Core dump | `Ctrl+\` | 退出并生成 core dump |
| **9** | SIGKILL | Terminate | `kill -9` | **强制杀死**（不可捕获/忽略/阻塞） |
| **11** | SIGSEGV | Core dump | 段错误 | 非法内存访问 |
| **15** | SIGTERM | Terminate | `kill`（默认） | **优雅终止**（推荐，给进程清理机会） |
| **17** | SIGCHLD | Ignore | 子进程状态变化 | 子进程退出或停止 |
| **18** | SIGCONT | Continue | `kill -18` | 继续已停止的进程 |
| **19** | SIGSTOP | Stop | `kill -19` | **暂停进程**（不可捕获/忽略/阻塞） |
| **20** | SIGTSTP | Stop | `Ctrl+Z` | 终端暂停 |

### 5.7.3 kill — 发送信号

```bash
# 语法：kill [-信号] PID

$ kill 12345                     # 发送 SIGTERM（15）（优雅终止）
$ kill -15 12345                 # 等同于上面（明确指定）
$ kill -TERM 12345               # 使用信号名
$ kill -9 12345                  # 发送 SIGKILL（强制杀死）
$ kill -KILL 12345               # 同上

# 区别 SIGTERM vs SIGKILL
# SIGTERM: 进程可以捕获，执行清理（关闭文件、保存状态），然后退出
# SIGKILL: 内核直接终止进程，进程无法做任何处理

# 验证进程是否存在
$ kill -0 12345                  # 不发送信号，只检查进程是否存在
$ echo $?
0                                # 进程存在

# 杀死多个进程
$ kill -TERM 1234 5678 9012
$ kill -TERM $(pgrep firefox)    # 杀死所有 firefox 进程
```

### 5.7.4 killall — 按名称杀死进程

```bash
$ killall firefox                # 杀死所有 firefox 进程
$ killall -9 nginx               # 强制杀死所有 nginx 进程
$ killall -u alice               # 杀死 alice 用户的所有进程
$ killall -w nginx               # 等待进程实际终止
$ killall -o 1h firefox          # 杀死运行超过 1 小时的 firefox 进程
$ killall -y 10m nginx           # 杀死运行超过 10 分钟的 nginx
```

### 5.7.5 pkill — 模式匹配杀死

```bash
$ pkill firefox                  # 按名称模式杀死进程
$ pkill -9 -f "python app.py"    # 匹配完整命令行
$ pkill -u alice                 # 杀死 alice 用户的进程
$ pkill -t pts/2                 # 杀死特定终端上的进程
$ pkill -P 1234                  # 杀死父进程为 1234 的子进程
$ pkill -x sshd                  # 精确匹配（不匹配 sshd-session 等）
```

---

## 5.8 进程优先级

### 5.8.1 Nice 值

Linux 使用 **nice 值**来控制进程优先级。nice 值范围是 **-20（最高优先级）到 19（最低优先级）**，默认为 0：

```bash
# 查看进程的 nice 值
$ ps -eo pid,user,pri,ni,comm | head -10
 PID USER      PRI  NI COMMAND
   1 root       20   0 systemd
 896 root       20   0 sshd
2348 user       20   0 bash

# NI 列就是 nice 值
# PRI 列是实际调度优先级（内核计算，受 nice 影响）
```

nice 值的命名是反直觉的：**nice 值越大，进程越"友好"（让出 CPU 越多），优先级越低**。

```
高优先级                    低优先级
←───────────────────────────────────→
-20         -10          0          10          19
实时优先级  ↑                     ↑           最友好
            root 权限              普通用户（限制 ≥ 0）
```

### 5.8.2 nice — 以指定优先级启动进程

```bash
$ nice -n 10 gzip largefile.tar       # 低优先级压缩
$ nice -n -5 myprogram                # 高优先级（需要 root）
$ nice -n 19 batch_process.sh         # 最低优先级批处理
$ nice --adjustment=10 command         # 等价写法
```

### 5.8.3 renice — 修改运行中进程的优先级

```bash
$ sudo renice -n 10 -p 12345          # 降低 PID 12345 的优先级
$ sudo renice -n -5 -p 12345          # 提高优先（需要 root）
$ sudo renice -n 19 -u alice          # 降低 alice 所有进程的优先级
$ sudo renice -n 0 -g developers      # 重置 developers 组的优先级

# 普通用户只能增加 nice 值（降低自己的进程优先级）
# 只有 root 可以降低 nice 值（提高优先级）
$ renice -n 5 -p 12345                # 普通用户可以降低优先级
$ renice -n -5 -p 12345               # 普通用户不能提高优先级！
renice: failed to set priority for 12345 (process ID): Permission denied
```

---

## 5.9 前后台与作业控制

### 5.9.1 作业控制基本操作

```bash
# & — 在后台启动进程
$ gzip largefile.tar &
[1] 12345
# [1] 是作业号，12345 是 PID

$ sleep 1000 &
[2] 12346

# jobs — 查看当前 Shell 的作业
$ jobs
[1]-  Running                 gzip largefile.tar &
[2]+  Running                 sleep 1000 &
# + 表示当前作业，- 表示前一个作业

# fg — 将后台作业调到前台
$ fg               # 将当前作业（+ 标记）调到前台
$ fg %1            # 将作业 1 调到前台
$ fg %gzip         # 将 gzip 开头的作业调到前台
$ fg %?large       # 将包含 large 的作业调到前台

# Ctrl+Z — 暂停前台作业
$ sleep 1000
^Z
[3]+  Stopped                 sleep 1000

# bg — 让暂停的作业在后台继续运行
$ bg %3
[3]+ sleep 1000 &
```

### 5.9.2 nohup — 不受挂断影响

```bash
# 默认情况下，终端关闭时会向所有进程发送 SIGHUP
$ nohup command &
# nohup 让进程忽略 SIGHUP 信号
# 默认输出重定向到 nohup.out

$ nohup ./long_running_script.sh &
nohup: ignoring input and appending output to 'nohup.out'

$ nohup command > output.log 2>&1 &
# 自定义输出文件
```

### 5.9.3 disown — 从作业列表中移除

```bash
$ ./long_task &
[1] 12345

$ disown %1         # 从作业列表中移除作业 1
# 进程继续运行，但不再受 Shell 控制
# 关闭终端也不会发送 SIGHUP

$ disown -h %1      # 不从作业表移除，但标记为不受 SIGHUP 影响
$ disown -a         # 移除所有作业
$ disown -r         # 只移除运行中的作业
```

### 5.9.4 screen / tmux — 终端复用

**tmux** 是更现代的终端复用器：

```bash
$ sudo apt install tmux

# === 基础操作 ===

# 创建新会话
$ tmux new -s mysession

# 分离会话（detach）
$ tmux detach          # 或者 Ctrl+B, d

# 列出会话
$ tmux ls
mysession: 1 windows (created Tue Jun  2 11:30:00 2025)

# 重新附加（attach）
$ tmux attach -t mysession

# 创建新窗口（Ctrl+B, c）
# 切换窗口（Ctrl+B, 0-9）
# 重命名窗口（Ctrl+B, ,）
# 垂直分屏（Ctrl+B, %）
# 水平分屏（Ctrl+B, "）
# 切换窗格（Ctrl+B, 方向键）

# 杀死会话
$ tmux kill-session -t mysession
```

`screen`（更老的工具）：

```bash
$ sudo apt install screen
$ screen -S mysession         # 创建会话
$ Ctrl+A, d                   # 分离
$ screen -ls                  # 列出
$ screen -r mysession         # 重新连接
```

### 5.9.5 实操对比

```bash
# 场景：SSH 连接中运行一个需要 2 小时的脚本

# 方案 1：nohup（简单但无交互）
$ nohup ./2hour_task.sh > task.log 2>&1 &
# 缺点：不能重新连接查看进度、无法交互

# 方案 2：screen（传统可靠）
$ screen -S task
$ ./2hour_task.sh
# Ctrl+A, d 分离
# screen -r task 重新连接

# 方案 3：tmux（推荐，功能更强）
$ tmux new -s task
$ ./2hour_task.sh
# Ctrl+B, d 分离
# tmux attach -t task 重新连接
```

---

## 5.10 systemd-cgls — Cgroup 层级查看

### 5.10.1 Control Groups (cgroups) 概述

cgroups 是 Linux 内核的机制，用于限制、记账和隔离进程组使用的资源（CPU、内存、磁盘 I/O、网络等）。systemd 利用 cgroups 来组织所有系统进程：

```bash
# 查看 cgroup 树
$ systemd-cgls

Control group /:
-.slice
├─user.slice
│ └─user-1000.slice
│   ├─user@1000.service
│   │ ├─session.slice
│   │ │ ├─gnome-shell.service
│   │ │ ├─alacritty.service
│   │ │ └─...
│   │ └─...
│   └─...
├─init.scope
│ └─1 /sbin/init splash
├─system.slice
│ ├─sshd.service
│ ├─nginx.service
│ ├─mysql.service
│ ├─cron.service
│ └─...
└─machine.slice

$ systemd-cgls -u user           # 只看特定用户的 slice
$ systemd-cgls /system.slice      # 只看 system.slice
```

### 5.10.2 查看进程的 cgroup

```bash
$ cat /proc/$$/cgroup
0::/user.slice/user-1000.slice/session-3.scope

# systemd 层次结构：
# -.slice（根 slice）
#   ├── system.slice（系统服务）
#   │   ├── sshd.service
#   │   └── nginx.service
#   ├── user.slice（用户会话）
#   │   └── user-1000.slice
#   │       └── session-3.scope
#   └── init.scope（PID 1）
```

### 5.10.3 cgroup 资源限制

```bash
# 使用 systemd-run 创建有资源限制的临时任务
$ systemd-run --user --scope \
    -p MemoryMax=512M \
    -p CPUQuota=50% \
    -p TasksMax=10 \
    ./memory_hungry_app

# 查看 cgroup 资源使用
$ systemd-cgtop                     # 类似于 top，按 cgroup 查看
```

### 5.10.4 systemd-cgtop

```bash
$ systemd-cgtop
Control Group           Tasks   %CPU   Memory  Input/s Output/s
/                          245   2.3     3.4G        -        -
/system.slice              123   1.2     1.2G        -        -
/system.slice/nginx.svc      8   0.5   234.5M        -        -
/system.slice/mysql.svc     20   0.3   567.8M        -        -
/user.slice                 98   0.8     1.8G        -        -
/user.slice/user-1000       85   0.7     1.6G        -        -
```

---

## 5.11 实践练习

### 练习 1：进程树追踪

```bash
# 1. 使用 pstree 查看完整进程树
$ pstree -p | less

# 2. 找到你的当前 Shell 在进程树中的位置
$ echo $$
$ pstree -s $$

# 3. 追踪从 systemd(1) 到你的 Shell 的完整路径
#    例如：systemd → sshd → sshd → bash

# 4. 打开多个程序（浏览器、编辑器、终端），再次运行 pstree
#    观察新进程出现的位置

# 5. 使用 ps -ef --forest 查看树状进程信息
$ ps -ef --forest | less
```

---

### 练习 2：进程状态实验

```bash
# 1. 创建并观察 Running(R) 状态
$ dd if=/dev/zero of=/dev/null bs=1M count=100000 &
$ ps -p $! -o pid,stat,cmd
# 观察 R 状态

# 2. 创建并观察 Sleeping(S) 状态
$ sleep 1000 &
$ ps -p $! -o pid,stat,cmd
# 观察 S 状态

# 3. 创建并观察 Stopped(T) 状态
$ sleep 1000
^Z                              # 按 Ctrl+Z
$ ps -p <PID> -o pid,stat,cmd
# 观察 T 状态
$ kill -CONT <PID>              # 继续进程
$ kill -STOP <PID>              # 再次暂停

# 4. 创建并观察僵尸进程(Z)
$ gcc -o zombie zombie.c
$ ./zombie &
$ ps aux | grep Z               # 在子进程退出后、父进程 sleep 期间查找
# 观察 Z+ 状态
```

---

### 练习 3：信号处理脚本

编写并测试一个信号处理程序：

```bash
cat > ~/signal_test.sh << 'SCRIPT'
#!/bin/bash

# 信号处理函数
cleanup() {
    echo ""
    echo "收到 SIGINT (Ctrl+C)，正在清理..."
    echo "信号处理函数执行完毕"
    exit 0
}

trap_usr1() {
    echo "收到 SIGUSR1 信号！"
}

# 注册信号处理器
trap cleanup SIGINT SIGTERM
trap trap_usr1 SIGUSR1

echo "进程 PID: $$"
echo "测试方法："
echo "  1. 按 Ctrl+C → 触发 SIGINT"
echo "  2. kill -USR1 $$ → 触发 SIGUSR1"
echo "  3. kill $$ → 触发 SIGTERM"
echo "  4. kill -9 $$ → SIGKILL（无法捕获）"
echo "-----------------------------------"

while true; do
    echo -n "."
    sleep 1
done
SCRIPT

chmod +x ~/signal_test.sh

# 运行并在不同终端中测试信号
# 终端 A:
$ ./signal_test.sh

# 终端 B:
$ kill -USR1 <PID>    # 观察终端 A 的输出
$ kill -TERM <PID>    # 观察终端 A 的清理过程
```

**问题**：
- SIGKILL (9) 为什么不能被捕获？
- SIGTERM 和 SIGINT 的默认动作都是终止，有什么区别？

---

### 练习 4：实时监控分析

```bash
# 1. 运行一个 CPU 密集型任务
$ dd if=/dev/zero of=/dev/null bs=1M count=1000000 &

# 2. 使用 top 观察：
#    - 按 1 查看各 CPU 核心负载
#    - 按 P 按 CPU 排序
#    - 找到 dd 进程，观察 %CPU（应接近 100%）
#    - 按 M 按内存排序
#    - 记录以下指标：
#      * load average 的值
#      * CPU us/sy/id/wa 的百分比
#      * dd 进程的 PR 和 NI 值

# 3. 使用 htop：
#    - 按 F2 进入设置，添加 CPU 平均负载仪表盘
#    - 搜索 dd 进程
#    - 选中 dd 进程，按 F7/F8 调整 nice 值
#    - 观察 CPU 使用率的变化

# 4. 使用 renice 降低 dd 的优先级
$ sudo renice -n 19 -p <dd_pid>
# 在 top 中观察 %CPU 是否下降（当有其他进程竞争 CPU 时）

# 5. 停止 dd
$ kill <dd_pid>
```

---

### 练习 5：前后台与 tmux

```bash
# 1. 基础前后台练习
$ sleep 100 &              # 后台启动
$ jobs                     # 查看作业
$ sleep 200 &              # 再启动一个
$ jobs
$ fg %1                    # 调作业 1 到前台
^Z                         # 暂停
$ bg %1                    # 让它在后台继续
$ kill %1 %2               # 杀死两个作业

# 2. tmux 练习
$ tmux new -s practice
# 在 tmux 中：
#   - 创建 3 个窗口（Ctrl+B, c）
#   - 在窗口 0 中：运行 top
#   - 在窗口 1 中：编辑一个文件
#   - 在窗口 2 中：运行 watch df -h
#   - 在窗口 2 中分屏（Ctrl+B, "）
#   - 在分屏中运行 tail -f /var/log/syslog
#   - 重命名每个窗口为其功能名
#   - 分离会话（Ctrl+B, d）

$ tmux ls
$ tmux attach -t practice
# 关闭所有窗口后退出
```

---

### 练习 6：/proc 文件系统探索

编写一个脚本，收集系统中所有正在运行的进程的关键信息：

```bash
cat > ~/ps_info.sh << 'SCRIPT'
#!/bin/bash

echo "=== 系统进程信息收集 ==="
echo "收集时间: $(date)"
echo ""

echo "=== 系统概况 ==="
echo "运行时间: $(uptime -p)"
echo "总进程数: $(ls -d /proc/[0-9]* 2>/dev/null | wc -l)"
echo ""

echo "=== 进程状态分布 ==="
for pid in /proc/[0-9]*; do
    if [ -f "$pid/status" ]; then
        state=$(awk '/^State:/ {print $2}' "$pid/status")
        echo "$state"
    fi
done | sort | uniq -c | sort -rn

echo ""
echo "=== TOP 5 CPU 消耗者 ==="
ps -eo pid,user,%cpu,%mem,comm --sort=-%cpu | head -6

echo ""
echo "=== TOP 5 内存消耗者 ==="
ps -eo pid,user,%cpu,%mem,comm --sort=-%mem | head -6

echo ""
echo "=== 僵尸进程检查 ==="
zombie_count=$(ps aux | awk '$8 ~ /Z/ {print}' | wc -l)
if [ "$zombie_count" -gt 0 ]; then
    echo "发现 $zombie_count 个僵尸进程："
    ps aux | awk '$8 ~ /Z/ {print $2, $11}'
else
    echo "无僵尸进程"
fi
SCRIPT

chmod +x ~/ps_info.sh
./ps_info.sh
```

**问题**：
- 哪些进程状态占大多数？为什么？
- 如何判断系统是否有资源压力？
- 解释 `load average` 的三个数值的含义。

---

> **本章小结**：进程是操作系统中最重要的抽象之一。从 fork 创建到 exit 消亡，从信号通信到 cgroup 资源限制，理解进程管理让你能够诊断性能问题、编写健壮的服务程序。下一篇将进入软件包管理，学习如何高效安装和管理 Linux 软件。
