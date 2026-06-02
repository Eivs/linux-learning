# 第 3 章：Linux 文件系统深度解析

> **学习目标**：掌握 Linux 文件系统层次结构标准（FHS）、inode 概念、文件权限体系、挂载管理以及不同文件系统类型。
> **适用环境**：Ubuntu 24.04 LTS

---

## 3.1 FHS 标准目录结构

**FHS（Filesystem Hierarchy Standard）** 是 Linux 文件系统目录结构的标准规范，确保不同发行版之间的一致性。

### 3.1.1 目录树总览

```mermaid
graph TD
    ROOT["/ (根目录)"] --> bin["/bin"]
    ROOT --> boot["/boot"]
    ROOT --> dev["/dev"]
    ROOT --> etc["/etc"]
    ROOT --> home["/home"]
    ROOT --> lib["/lib"]
    ROOT --> media["/media"]
    ROOT --> mnt["/mnt"]
    ROOT --> opt["/opt"]
    ROOT --> proc["/proc"]
    ROOT --> root_dir["/root"]
    ROOT --> run["/run"]
    ROOT --> sbin["/sbin"]
    ROOT --> sys["/sys"]
    ROOT --> tmp["/tmp"]
    ROOT --> usr["/usr"]
    ROOT --> var["/var"]

    home --> user1["/home/user1/"]
    home --> user2["/home/user2/"]

    usr --> usr_bin["/usr/bin"]
    usr --> usr_lib["/usr/lib"]
    usr --> usr_local["/usr/local"]
    usr --> usr_share["/usr/share"]
    usr --> usr_sbin["/usr/sbin"]

    usr_local --> ul_bin["/usr/local/bin"]
    usr_local --> ul_etc["/usr/local/etc"]
    usr_local --> ul_lib["/usr/local/lib"]

    var --> var_log["/var/log"]
    var --> var_cache["/var/cache"]
    var --> var_lib["/var/lib"]
    var --> var_spool["/var/spool"]
    var --> var_tmp["/var/tmp"]

    etc --> etc_apt["/etc/apt/"]
    etc --> etc_ssh["/etc/ssh/"]
    etc --> etc_systemd["/etc/systemd/"]
    etc --> etc_network["/etc/network/"]

    proc --> proc_cpu["/proc/cpuinfo"]
    proc --> proc_mem["/proc/meminfo"]
    proc --> proc_pid["/proc/[PID]/"]
```

### 3.1.2 各目录详解

#### /（根目录）

一切文件系统的起点。**所有文件和目录都从根目录开始**，即使是不同分区或设备上的文件系统，也通过挂载点统一在根目录下呈现。这是 Linux "一切皆文件"哲学的重要体现。

#### /bin — 基础用户命令

存放系统启动和单用户模式下必需的**基本用户命令**。在 Ubuntu 24.04 中，`/bin` 实际上是指向 `/usr/bin` 的软链接（UsrMerge 特性）：

```bash
$ ls -ld /bin
lrwxrwxrwx 1 root root 7  4月  15  2024 /bin -> usr/bin
```

包含的命令：`ls`, `cp`, `mv`, `rm`, `cat`, `echo`, `bash`, `grep`, `sed`, `awk`, `tar`, `gzip`, `mount`, `kill` 等。

#### /sbin — 系统管理命令

存放**系统管理**相关的命令。同样在 Ubuntu 24.04 中链接到 `/usr/sbin`：

```bash
$ ls -ld /sbin
lrwxrwxrwx 1 root root 8  4月  15  2024 /sbin -> usr/sbin
```

包含的命令：`fdisk`, `fsck`, `mkfs`, `ifconfig`, `route`, `iptables`, `shutdown`, `reboot`, `init` 等。

#### /etc — 配置文件

**Linux 系统的配置中心**。`/etc` 最初的含义是 "et cetera"（其他），现在存放几乎所有系统和应用的配置文件：

```bash
# 核心配置文件总览
$ ls /etc/
apt/            # APT 包管理器配置
cron.d/         # 定时任务配置
crontab         # 主 crontab 文件
default/        # 默认配置
fstab           # 文件系统挂载表（最关键！）
group           # 组信息
gshadow         # 组密码（影子文件）
hostname        # 主机名
hosts           # 主机名-IP 映射
issue           # 登录前显示的信息
modprobe.d/     # 内核模块加载配置
network/        # 网络接口配置
nsswitch.conf   # 名称服务切换配置
pam.d/          # PAM 认证模块配置
passwd          # 用户账户信息
profile         # 系统级 Shell 环境配置
resolv.conf     # DNS 解析器配置
security/       # 安全策略
ssh/            # SSH 服务器和客户端配置
sudoers         # sudo 权限配置
sysctl.d/       # 内核参数配置
systemd/        # systemd 配置
udev/           # 设备管理规则
```

#### /var — 可变数据

存放**运行时持续变化**的数据，通常增长速度较快：

| 子目录 | 用途 |
|--------|------|
| `/var/log/` | 系统日志文件（syslog, auth.log, kern.log） |
| `/var/cache/` | 应用程序缓存（apt cache, man page cache） |
| `/var/lib/` | 应用状态数据（dpkg 数据库, mysql 数据, docker 数据） |
| `/var/spool/` | 待处理的任务队列（打印队列, 邮件队列, cron） |
| `/var/tmp/` | 临时文件（重启后保留，不像 /tmp 会被清除） |
| `/var/backups/` | 系统备份文件 |

```bash
$ du -sh /var/log/
25M    /var/log/

$ ls -lh /var/log/
-rw-r----- 1 syslog adm    256K  6月  2 10:00 syslog
-rw-r----- 1 syslog adm    1.2M  6月  1 23:59 syslog.1
-rw-r----- 1 syslog adm    512K  5月 31 23:59 syslog.2.gz
```

#### /usr — 用户系统资源

`/usr`（Unix System Resources）曾是 "user" 的缩写，存放**共享的只读数据**：

| 子目录 | 用途 |
|--------|------|
| `/usr/bin/` | 大部分用户命令 |
| `/usr/sbin/` | 系统管理命令（非必需） |
| `/usr/lib/` | 共享库文件（*.so） |
| `/usr/local/` | 本地安装的软件（不受包管理器管理） |
| `/usr/share/` | 架构无关的共享数据（文档、图标、字体） |
| `/usr/include/` | C/C++ 头文件 |
| `/usr/src/` | 内核源码 |

`/usr/local/` 的层次结构与 `/usr` 完全一致，用于手动编译安装的软件，不会被系统更新覆盖：

```
/usr/local/
├── bin/       # 本地安装的可执行文件
├── etc/       # 本地安装的配置
├── include/   # 本地安装的头文件
├── lib/       # 本地安装的库文件
├── sbin/      # 本地安装的管理命令
├── share/     # 本地安装的共享数据
└── src/       # 本地源码
```

#### /opt — 可选软件包

存放**第三方商业应用**或大型独立的第三方软件包：

```bash
$ ls /opt/
google/         # Google Chrome
containerd/     # Docker 依赖
microsoft/      # Microsoft Teams 或其他
```

与 `/usr/local` 的区别：`/opt` 倾向于每个应用独占一个子目录，`/usr/local` 倾向于按功能分散到 bin/lib/share 等目录。

#### /home — 用户主目录

普通用户的个人空间，如 `/home/user/`。每个用户登录后默认进入自己的家目录，其中包含：

```bash
$ ls -a ~/
.bashrc         # Shell 个性化配置
.bash_history   # 命令历史记录
.ssh/           # SSH 密钥和配置
.config/        # XDG 用户配置
.local/         # XDG 用户数据
.cache/         # XDG 用户缓存
.profile        # 登录 Shell 配置
```

#### /root — root 用户主目录

root 超级用户的专属家目录（不在 `/home/` 下）。这是一项安全设计：即使 `/home` 分区损坏或无法挂载，root 仍能登录系统进行修复。

#### /tmp — 临时文件

所有用户和程序共享的临时文件目录。**重启后清空**（在 Ubuntu 24.04 使用 systemd，`/tmp` 是 tmpfs 内存文件系统）：

```bash
$ df -h /tmp
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           3.9G  2.1M  3.9G   1% /tmp

# 查看 /tmp 清理策略
$ systemctl show tmp.mount | grep Options
```

#### /proc — 进程和内核信息伪文件系统

`/proc` 是**虚拟**文件系统，内容存在于内存中，反映内核和进程的实时状态：

```bash
$ ls /proc/
1/       108/     15/      2/       30/      45/     cpuinfo    meminfo
10/      11/      16/      23/      4/       58/     filesystems modules
100/     13/      17/      28/      44/      7/      loadavg    uptime

# 数字目录对应每个 PID
# 文本文件提供系统信息
```

重要文件：
- `/proc/cpuinfo` — CPU 详细信息
- `/proc/meminfo` — 内存使用情况
- `/proc/loadavg` — 系统平均负载
- `/proc/uptime` — 系统运行时间
- `/proc/version` — 内核版本信息
- `/proc/filesystems` — 支持的文件系统列表
- `/proc/mounts` — 当前挂载信息
- `/proc/partitions` — 分区信息

#### /sys — 内核和设备信息

类似于 `/proc`，但结构更有组织性，专门用于**设备和驱动**信息：

```bash
$ ls /sys/
block/    bus/    class/    dev/    devices/   firmware/
fs/       kernel/  module/   power/
```

#### /dev — 设备文件

一切设备皆文件！硬件设备表示为特殊文件：

| 设备文件 | 说明 |
|----------|------|
| `/dev/sda`, `/dev/sdb` | SCSI/SATA 磁盘 |
| `/dev/sda1`, `/dev/sda2` | 磁盘分区 |
| `/dev/nvme0n1` | NVMe SSD |
| `/dev/tty1` ~ `/dev/tty6` | 虚拟控制台 |
| `/dev/pts/0` | 伪终端（终端模拟器） |
| `/dev/null` | 数据黑洞 |
| `/dev/zero` | 无限零字节流 |
| `/dev/random`, `/dev/urandom` | 随机数生成器 |
| `/dev/loop0` | 回环设备（用于挂载 ISO 等） |
| `/dev/stdin`, `/dev/stdout`, `/dev/stderr` | 标准流 |

#### /boot — 启动文件

存放**引导**系统所需的文件：

```bash
$ ls -lh /boot/
-rw-r--r-- 1 root root 281K  4月 30 18:00 config-6.8.0-31-generic
drwx------ 2 root root 4.0K  5月 15 10:00 grub/
-rw------- 1 root root  14M  5月 15 10:00 initrd.img-6.8.0-31-generic
-rw-r--r-- 1 root root 1.9M  4月 30 18:00 System.map-6.8.0-31-generic
-rw------- 1 root root  14M  4月 30 18:00 vmlinuz-6.8.0-31-generic
```

- `vmlinuz-*` — 压缩后的内核镜像
- `initrd.img-*` — 初始内存盘（initramfs），包含启动必要的驱动和工具
- `System.map-*` — 内核符号表
- `config-*` — 编译内核时的配置
- `grub/` — GRUB 引导加载器配置

#### /media 和 /mnt — 挂载点

- `/media` — 系统**自动挂载**可移动媒体的位置（USB 驱动器、CD-ROM）：`/media/username/DEVICE_NAME/`
- `/mnt` — 管理员**手动挂载**文件系统的位置（传统用法）

#### /run — 运行时变量数据

自系统启动以来的运行时数据，存储在 **tmpfs（内存）** 中：

```bash
$ ls /run/
user/           # 用户运行时数据（uid 命名）
lock/           # 锁文件
systemd/        # systemd 运行时数据
sshd.pid        # SSH 守护进程 PID 文件
```

#### /lib — 共享库（已合并到 /usr/lib）

```bash
$ ls -ld /lib
lrwxrwxrwx 1 root root 7  4月  15  2024 /lib -> usr/lib
```

---

## 3.2 inode 深入理解

### 3.2.1 什么是 inode

**inode（索引节点，Index Node）** 是文件系统中存储文件元数据的核心数据结构。每个文件（或目录）对应一个唯一的 inode。注意：文件名**不**存储在 inode 中，而是存储在目录的 dentry（目录项）中。

inode 包含的信息：

| 属性 | 说明 |
|------|------|
| 文件类型 | 普通文件、目录、链接、设备等 |
| 权限 | rwx 权限位 |
| 所有者 | UID（用户ID） |
| 所属组 | GID（组ID） |
| 文件大小 | 字节数 |
| 时间戳 | atime（访问时间）、mtime（修改时间）、ctime（状态改变时间） |
| 链接计数 | 指向此 inode 的硬链接数量 |
| 数据块指针 | 指向文件实际数据在磁盘上的位置 |
| **不包含** | 文件名（存储在目录的 dentry 中） |

### 3.2.2 查看 inode 信息

```bash
$ ls -li /etc/hosts
131078 -rw-r--r-- 1 root root 221  6月  2 09:30 /etc/hosts
# 131078 就是 inode 号

$ stat /etc/hosts
  文件：/etc/hosts
  大小：221             块：8          IO 块：4096   普通文件
设备：252,1     Inode：131078      硬链接：1
权限：(0644/-rw-r--r--)  Uid：(    0/    root)   Gid：(    0/    root)
最近访问：2025-06-02 09:30:15.123456789 +0800
最近更改：2025-06-01 18:00:00.987654321 +0800
最近改动：2025-06-01 18:00:00.987654321 +0800
创建时间：-    # ext4 不存储创建时间（birth time）

# 三个时间戳的含义：
# Access (atime)：最近读取文件的时间
# Modify (mtime)：最近修改文件内容的时间
# Change (ctime)：最近修改文件属性（权限/所有者/inode）的时间
```

### 3.2.3 inode 耗尽问题

每个文件系统创建时，会根据大小分配固定数量的 inode。如果创建了大量小文件，可能 inode 用完了但磁盘空间还有剩余：

```bash
$ df -i                       # 查看 inode 使用情况
文件系统        Inode 已用(I) 可用(I) 已用(I)% 挂载点
/dev/sda1      6553600  245678 6307922       4% /

$ df -h                       # 查看磁盘空间
文件系统        大小  已用  可用 已用% 挂载点
/dev/sda1        98G   25G   69G   27% /
```

**典型场景**：邮件服务器积累大量小邮件、Docker 产生大量容器层、npm/node_modules 包含海量小文件。

```bash
# 找出哪个目录消耗了最多 inode
$ for dir in /*; do
    echo "$(find "$dir" -xdev -type f 2>/dev/null | wc -l) $dir"
  done | sort -rn | head -10
```

### 3.2.4 inode 与文件名

文件名不存储在 inode 中，而是存储在目录文件中。目录本质上是一个映射表：

```
目录的数据内容：
┌─────────────────┬──────────┐
│ 文件名          │ inode 号  │
├─────────────────┼──────────┤
│ .               │ 131072   │
│ ..              │ 2        │
│ hosts           │ 131078   │
│ hostname        │ 131079   │
│ resolv.conf     │ 131080   │
└─────────────────┴──────────┘
```

这也是为什么：
- **重命名**（在同一文件系统内）是 O(1) 操作——只是修改目录项中的文件名
- **硬链接**只是新增一个指向相同 inode 的目录项
- 删除文件只是移除目录项并减少 inode 的链接计数

---

## 3.3 硬链接与软链接深度对比

我们在第 2 章介绍了基本概念，这里深入对比两者的原理和差异。

### 3.3.1 原理图解

```mermaid
graph LR
    subgraph "硬链接"
        DN1["目录项: file1"] --> INODE1["inode #100"]
        DN2["目录项: file2"] --> INODE1
        INODE1 --> DATA1["数据块"]
    end

    subgraph "软链接"
        DN3["目录项: fileA"] --> INODE2["inode #200"]
        DN4["目录项: symlink<br/>(l型文件)"] --> INODE3["inode #300<br/>存储路径: /path/to/fileA"]
        INODE2 --> DATA2["数据块"]
        INODE3 -.-> DN3
    end
```

### 3.3.2 关键差异

```bash
# === 实验 1：跨文件系统 ===
$ echo "test" > /tmp/testfile
$ ln /tmp/testfile /home/user/hardlink
ln: 无法创建硬链接 '/home/user/hardlink' => '/tmp/testfile': 无效的跨设备连接

$ ln -s /tmp/testfile /home/user/softlink
$ ls -l /home/user/softlink
lrwxrwxrwx 1 user user 15  6月  2 10:30 /home/user/softlink -> /tmp/testfile
# 软链接跨文件系统成功！因为只存了路径字符串

# === 实验 2：链接目录 ===
$ ln /etc link_to_etc
ln: /etc: 不允许创建硬链接——目录硬链接不允许

$ ln -s /etc link_to_etc
$ ls -ld link_to_etc
lrwxrwxrwx 1 user user 4  6月  2 10:31 link_to_etc -> /etc
# 软链接目录成功！

# === 实验 3：查找硬链接 ===
$ ls -li | grep "131078"
131078 -rw-r--r-- 2 root root 221  6月  2 09:30 file_a
# 注意链接计数为 2，说明还有一个硬链接

$ find / -samefile file_a 2>/dev/null
/etc/hosts
/home/user/file_a
# find -samefile 根据 inode 查找所有硬链接
```

### 3.3.3 链接计数

```bash
$ mkdir testdir
$ ls -ld testdir
drwxr-xr-x 2 user user 4096  6月  2 10:32 testdir
# 链接计数为 2（目录名 testdir + 目录内的 .）

$ cd testdir && mkdir sub1 sub2 sub3
$ ls -ld ..
drwxr-xr-x 5 user user 4096  6月  2 10:33 ..
# 链接计数 = 2 + 3(子目录数) = 5
# 因为每个子目录都有一个 .. 指向父目录
```

---

## 3.4 文件权限体系

### 3.4.1 rwx 权限详解

权限位由 10 个字符表示：

```
类型  所有者   所属组   其他人
│    └─┬──┘  └─┬──┘  └─┬──┘
-     rwx      r-x      r--
│     │││      │││      │││
│     ││└─ x    ││└─ x    ││└─ x
│     │└── w    │└── w    │└── w
│     └─── r    └─── r    └─── r
│              执行      读      写
└ 文件类型
```

**对文件的含义**：

| 权限 | 字母 | 数字 | 含义 |
|------|------|------|------|
| 读 | r | 4 | 可以查看文件内容（cat, less, vim） |
| 写 | w | 2 | 可以修改文件内容 |
| 执行 | x | 1 | 可以作为程序运行（./script.sh 或二进制文件） |

**对目录的含义**：

| 权限 | 字母 | 数字 | 含义 |
|------|------|------|------|
| 读 | r | 4 | 可以列出目录内容（ls） |
| 写 | w | 2 | 可以在目录中创建/删除/重命名文件 |
| 执行 | x | 1 | 可以进入目录（cd）并访问其中的文件 |

> **关键区别**：目录的 `r` 让你看到文件名列表；`x` 让你进入目录；`w` 让你增删改内���文件。三个权限配合使用。

```bash
# 实验：目录权限的效果
$ mkdir perm_test
$ touch perm_test/file.txt
$ echo "secret" > perm_test/file.txt

$ chmod 644 perm_test              # rw-r--r-- 无 x
$ cd perm_test
cd: 权限不够: perm_test            # 没有 x 不允许进入

$ chmod 744 perm_test              # rwxr--r--
$ cd perm_test && ls                # 可以进入和查看
file.txt

$ chmod 544 perm_test              # r-xr--r-- 无 w
$ rm perm_test/file.txt
rm: 无法删除 'perm_test/file.txt': 权限不够
# 没有 w 不能删除文件（即使文件本身有写权限！）
```

### 3.4.2 chmod — 修改权限

```bash
# === 符号模式 ===
$ chmod u+x file            # 所有者(u)添加执行权限
$ chmod g-w file            # 组(g)移除写权限
$ chmod o=r file            # 其他人(o)设置为只读
$ chmod a+x file            # 所有人(a)添加执行权限
$ chmod u+x,g+x,o+x file   # 同时多种操作
$ chmod u=rwx,g=rx,o= file # 精确设置（o= 表示无权限）
$ chmod -R u+rwX dir/       # 递归，X 只给目录和已有执行权限的文件加 x

# === 数字模式 ===
$ chmod 755 script.sh       # rwxr-xr-x
$ chmod 644 config.txt      # rw-r--r--
$ chmod 600 id_rsa           # rw------- （SSH 私钥必须如此！）
$ chmod 777 shared_dir/     # rwxrwxrwx（永远不要如此！极度不安全）

# 数字权限速查表
# 7 = rwx = 4+2+1
# 6 = rw- = 4+2
# 5 = r-x = 4+1
# 4 = r-- = 4
# 3 = -wx = 2+1
# 2 = -w- = 2
# 1 = --x = 1
# 0 = --- = 0
```

### 3.4.3 chown 和 chgrp

```bash
# 修改文件所有者
$ sudo chown alice file
$ sudo chown alice:staff file       # 同时修改所有者和组

# 修改文件组
$ chgrp staff file
$ sudo chgrp developers /project

# 递归修改
$ sudo chown -R alice:staff /home/alice/

# 仅修改所有者
$ sudo chown alice: file            # 组设为 alice 的默认组

# 引用模式（权限同 reference）
$ sudo chown --reference=good_owner.txt bad_owner.txt
$ chmod --reference=template.txt new.txt
```

### 3.4.4 umask — 默认权限

`umask`（User File Creation Mask）定义新建文件和目录时的**默认权限掩码**：

```bash
$ umask                   # 查看当前 umask
0022

# 新建文件/目录的默认权限计算：
# 文件：0666 - umask = 0666 - 0022 = 0644 (rw-r--r--)
# 目录：0777 - umask = 0777 - 0022 = 0755 (rwxr-xr-x)

# 注意：文件默认不给 x 权限（安全原因）
# 所以文件的计算是：0666 - umask，而不是 0777 - umask

$ touch newfile && ls -l newfile
-rw-r--r-- 1 user user 0  6月  2 10:40 newfile    # 644

$ mkdir newdir && ls -ld newdir
drwxr-xr-x 2 user user 4096  6月  2 10:40 newdir  # 755
```

常见 umask 值：

| umask | 文件权限 | 目录权限 | 使用场景 |
|-------|---------|----------|---------|
| 022 | 644 (rw-r--r--) | 755 (rwxr-xr-x) | 默认值，普通安全 |
| 002 | 664 (rw-rw-r--) | 775 (rwxrwxr-x) | 协作环境，同组可写 |
| 077 | 600 (rw-------) | 700 (rwx------) | 高安全，仅所有者可访问 |
| 027 | 640 (rw-r-----) | 750 (rwxr-x---) | 组内共享，其他人完全不可见 |

```bash
# 临时修改 umask
$ umask 027
$ touch test && ls -l test
-rw-r----- 1 user user 0 ... test    # 640

# 永久修改：写入 ~/.profile 或 /etc/profile
$ echo "umask 027" >> ~/.profile
```

---

## 3.5 特殊权限

除了基本的 rwx 权限，Linux 还有三种特殊权限：

### 3.5.1 SUID（Set User ID）— 数字 4

SUID 设置在**可执行文件**上，该文件被运行时，进程的**有效用户 ID** 变为文件所有者的 UID（而不是执行者的 UID）：

```bash
# 经典例子：passwd 命令
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 59976  4月 30 18:00 /usr/bin/passwd
#   ▲ 所有者 x 位上显示 s，表示 SUID

# passwd 命令需要修改 /etc/shadow（只有 root 可写）
# 普通用户执行时，SUID 使 passwd 以 root 权限运行，从而能修改密码

$ ls -l /usr/bin/sudo
-rwsr-xr-x 1 root root 232760  4月 30 18:00 /usr/bin/sudo

# 设置 SUID
$ sudo chmod u+s /path/to/program
$ sudo chmod 4755 /path/to/program  # 前面的 4 表示 SUID
# 权限显示为 -rwsr-xr-x
```

**安全警告**：SUID 是潜在的安全风险！如果 SUID 程序存在漏洞，攻击者可以获取 root 权限。应尽量避免编写 SUID 程序，转而使用 sudo 或 capabilities。

### 3.5.2 SGID（Set Group ID）— 数字 2

**设置在可执行文件上**：进程的有效组 ID 变为文件的所属组。

**设置在目录上**：在该目录下创建的新文件会**自动继承目录的组**，而不是创建者的默认组：

```bash
# 创建共享目录
$ sudo mkdir /shared/project
$ sudo chgrp developers /shared/project
$ sudo chmod 2775 /shared/project
# 前面的 2 表示 SGID

$ ls -ld /shared/project
drwxrwsr-x 2 root developers 4096  6月  2 10:45 /shared/project
#    ▲ 组的 x 位上显示 s

# 现在任何用户在该目录下创建的文件都自动属于 developers 组
$ touch /shared/project/test
$ ls -l /shared/project/test
-rw-r--r-- 1 alice developers 0  6月  2 10:46 test
# alice 创建的文件，组却是 developers！

# 设置 SGID
$ chmod g+s /path/to/directory
$ chmod 2755 /path/to/directory
```

### 3.5.3 Sticky Bit（粘滞位）— 数字 1

只对**目录**有效。设置了粘滞位的目录，任何人都可以在其中创建文件，但**只有文件所有者**（或 root）才能删除自己的文件：

```bash
# 经典例子：/tmp 目录
$ ls -ld /tmp
drwxrwxrwt 20 root root 4096  6月  2 10:50 /tmp
#         ▲ 其他人的 x 位显示 t

# 设置粘滞位
$ chmod +t /shared/sticky_dir
$ chmod 1777 /shared/sticky_dir
# 前面的 1 表示 Sticky Bit

# 实验
$ mkdir sticky_test
$ chmod 1777 sticky_test
$ ls -ld sticky_test
drwxrwxrwt 2 user user 4096  6月  2 10:52 sticky_test
```

### 3.5.4 特殊权限组合示例

```bash
# 小写 s/t：权限位有执行权限的情况（SUID + x = s）
# 大写 S/T：权限位没有执行权限的情况（SUID 但没有 x = S）

# 危险示例（大写 S 表示没有 x，文件不可执行，SUID 可能不生效）
-rwSr--r-- 1 root root ... broken_suid

# 正确示例
-rwsr-xr-x 1 root root ... correct_suid

# 查看所有 SUID 文件（安全审计常用）
$ sudo find / -perm -4000 -type f 2>/dev/null
# 查看所有 SGID 文件
$ sudo find / -perm -2000 -type f 2>/dev/null
# 查看所有粘滞位目录
$ sudo find / -perm -1000 -type d 2>/dev/null
```

---

## 3.6 文件属性（lsattr / chattr）

ext 系列文件系统支持额外的文件属性，提供超越 rwx 的权限控制：

### 3.6.1 常用属性

```bash
$ lsattr file               # 查看文件属性
--------------e------- file

$ sudo chattr +i file       # 设置不可变（immutable）
$ sudo chattr +a file       # 设置只追加（append only）
$ sudo chattr +A file       # 不更新访问时间（atime）
$ sudo chattr +s file       # 安全删除（用零覆写内容）
$ sudo chattr +c file       # 自动压缩
$ sudo chattr +j file       # 数据日志（仅 ext3/4）

$ sudo chattr -i file       # 移除不可变属性
$ sudo lsattr file          # 查看当前属性
----i---------e------- file
```

### 3.6.2 属性详解

| 属性 | 效果 | 典型用途 |
|------|------|----------|
| `+i` | 不可变（immutable）：不能被修改、删除、重命名、创建硬链接 | 保护关键配置文件 |
| `+a` | 只追加（append only）：文件只能追加内容，不能修改已有内容 | 日志文件防篡改 |
| `+A` | 不更新 atime（No Atime updates） | 减少 SSD 写入 |
| `+s` | 安全删除：删除时用零覆写数据块 | 敏感数据安全删除 |
| `+c` | 自动压缩：内核自动压缩/解压文件内容 | 节省磁盘空间 |
| `+j` | 数据日志：先写日志再写数据（仅 ext3/4） | 数据库文件增强可靠性 |
| `+d` | 不使用 dump 命令备份 | 排除不需要备份的文件 |
| `+e` | extent 格式（默认，不可通过 chattr 移除） | ext4 extent tree 优化大文件 |

### 3.6.3 实际应用

```bash
# 保护关键配置文件
$ sudo chattr +i /etc/ssh/sshd_config
$ sudo chattr +i /etc/sudoers
$ sudo rm -f /etc/ssh/sshd_config
rm: 无法删除 '/etc/ssh/sshd_config': 不允许的操作
# 即使是 root 也无法删除！必须先 chattr -i

# 安全日志：只允许追加
$ sudo chattr +a /var/log/audit/audit.log
$ echo "test" | sudo tee -a /var/log/audit/audit.log  # 追加可以
$ sudo truncate -s 0 /var/log/audit/audit.log           # 清空失败
truncate: 无法打开 '/var/log/audit/audit.log' 以写入: 不允许的操作

# 查看带属性的文件
$ sudo lsattr /etc/ssh/sshd_config
----i---------e----- /etc/ssh/sshd_config
```

---

## 3.7 挂载管理

### 3.7.1 基本概念

**挂载（Mount）** 是将文件系统关联到目录树中的某个目录（挂载点），使得该文件系统上的内容可以通过该目录访问。

```bash
# 查看当前挂载信息
$ mount | head -5
sysfs on /sys type sysfs (rw,nosuid,nodev,noexec,relatime)
proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
udev on /dev type devtmpfs (rw,nosuid,relatime,size=...)
devpts on /dev/pts type devpts (rw,nosuid,noexec,relatime,...)
/dev/sda1 on / type ext4 (rw,relatime,errors=remount-ro)

$ findmnt                          # 更美观的挂载树
$ findmnt -t ext4                  # 只显示 ext4 文件系统
$ findmnt /home                    # 查看特定挂载点
$ lsblk                            # 列出块设备
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   100G  0 disk
├─sda1   8:1    0    99G  0 part /
└─sda2   8:2    0     1G  0 part [SWAP]

$ lsblk -f                         # 显示文件系统类型和 UUID
NAME   FSTYPE FSVER LABEL UUID                                 MOUNTPOINTS
sda
├─sda1 ext4   1.0         a1b2c3d4-...                         /
└─sda2 swap   1           e5f6g7h8-...                         [SWAP]
```

### 3.7.2 mount / umount 命令

```bash
# 手动挂载
$ sudo mount /dev/sdb1 /mnt/data

# 挂载时指定选项
$ sudo mount -t ext4 -o rw,noatime /dev/sdb1 /mnt/data
$ sudo mount -t ntfs-3g -o uid=1000,gid=1000 /dev/sdb2 /mnt/windows

# 常用挂载选项
#    rw / ro          读写 / 只读
#    sync / async     同步 / 异步写入
#    noatime          不更新文件访问时间（提升性能）
#    relatime         相对访问时间更新（折中）
#    noexec           禁止执行文件
#    nosuid           忽略 SUID/SGID 位
#    nodev            不解释字符/块设备文件
#    user             允许普通用户挂载
#    defaults         默认选项（rw, suid, dev, exec, auto, nouser, async）

# 挂载 ISO 文件
$ sudo mount -o loop ubuntu-24.04.iso /mnt/iso

# 卸载
$ sudo umount /mnt/data
$ sudo umount /dev/sdb1         # 两种方式等效

# 卸载失败时
$ sudo umount -l /mnt/data       # 懒卸载（lazy unmount）
$ sudo umount -f /mnt/data       # 强制卸载（用于 NFS 等）
$ sudo fuser -mv /mnt/data       # 查看谁在使用挂载点
```

### 3.7.3 /etc/fstab 详解

`/etc/fstab`（File System Table）定义系统启动时自动挂载的文件系统：

```bash
$ cat /etc/fstab
# <设备>              <挂载点>  <类型> <选项>     <dump> <pass>
UUID=a1b2c3d4-...    /         ext4   defaults    0      1
UUID=e5f6g7h8-...    none      swap   sw          0      0
UUID=i9j0k1l2-...    /home     ext4   defaults    0      2
UUID=m3n4o5p6-...    /boot     ext4   defaults    0      2
//192.168.1.100/share /mnt/nas cifs   credentials=/etc/samba/cred,uid=1000,gid=1000 0 0
```

**6 个字段详解**：

| 字段 | 名称 | 说明 |
|------|------|------|
| 1 | **设备 (device)** | UUID=xxx, LABEL=xxx, /dev/sda1, 或网络路径 |
| 2 | **挂载点 (mount point)** | 文件系统中的目录路径，swap 用 `none` |
| 3 | **文件系统类型 (type)** | ext4, xfs, btrfs, ntfs, nfs, cifs, swap 等 |
| 4 | **挂载选项 (options)** | 逗号分隔的选项列表，`defaults` 最常用 |
| 5 | **dump** | 0=不备份，1=备份（dump 命令使用，通常设为 0） |
| 6 | **pass (fsck order)** | 0=不检查，1=最先检查（根分区），2=之后检查 |

```bash
# 查看可用设备的 UUID
$ sudo blkid
/dev/sda1: UUID="a1b2c3d4-5678-..." TYPE="ext4" PARTUUID="..."
/dev/sda2: UUID="e5f6g7h8-..." TYPE="swap" PARTUUID="..."

# 使用 UUID 的好处：设备名可能变化（/dev/sda 变 /dev/sdb），UUID 不变

# 测试 fstab 配置（不重启验证）
$ sudo mount -a          # 挂载 fstab 中所有条目
$ sudo mount -fav        # 假执行，查看会做什么（verbose + fake）
```

---

## 3.8 文件系统类型对比

### 3.8.1 Linux 原生文件系统

| 特性 | ext4 | XFS | Btrfs | ZFS |
|------|------|-----|-------|-----|
| 发布年份 | 2008 | 1994 | 2009 | 2005 |
| 最大卷大小 | 1 EiB | 8 EiB | 16 EiB | 256 ZiB |
| 最大文件大小 | 16 TiB | 8 EiB | 16 EiB | 16 EiB |
| 最大文件数 | 40亿 | 动态 | 2^64 | 2^48 |
| 快照 | ✗ | ✗ | ✓ | ✓ |
| 压缩 | ✗ | ✗ | ✓ (zlib/lzo/zstd) | ✓ (多种) |
| 写时复制(COW) | ✗ | ✗ | ✓ | ✓ |
| 数据完整性校验 | ✗ | ✗ | ✓ (CRC-32C) | ✓ (SHA-256) |
| 子卷 | ✗ | ✗ | ✓ | ✓ |
| RAID 支持 | ✗ | ✗ | ✓ (内置) | ✓ (内置) |
| 日志 | 元数据 | 元数据 | COW 树 | ZIL intent log |
| Ubuntu 24.04 默认 | ✓ | ✗ | ✗ | ✗ (需安装) |
| 成熟度 | 非常成熟 | 非常成熟 | 成熟但仍在发展 | 成熟 |
| 最佳场景 | 通用 | 大文件/数据库 | 高级功能需求 | 数据完整性要求高 |

### 3.8.2 非 Linux 文件系统支持

| 特性 | NTFS (Windows) | exFAT | FAT32 |
|------|---------------|-------|-------|
| 最大文件大小 | 16 EiB | 16 EiB | 4 GiB |
| 最大卷大小 | 256 TiB | 128 PiB | 2 TiB |
| 权限支持 | ✓ (ACL) | ✗ | ✗ |
| Linux 驱动 | ntfs3 (内核 5.15+) | exfat (内核 5.4+) | vfat |
| 适用场景 | Windows 双启动 | U 盘/SD 卡 >4GB | 旧设备兼容 |

```bash
# Ubuntu 中挂载 NTFS（内核原生支持）
$ sudo mount -t ntfs3 /dev/sdb1 /mnt/windows

# 挂载 exFAT（已内置于 Ubuntu 24.04 内核）
$ sudo mount -t exfat /dev/sdc1 /mnt/usb
# 可能需要安装工具包
$ sudo apt install exfatprogs
```

### 3.8.3 文件系统选择指南

```
需要快照/回滚？         → Btrfs（Ubuntu 原生支持好）
需要数据完整性校验？    → ZFS（需要安装 zfsutils-linux）
处理大文件/数据库？     → XFS
通用桌面/服务器？       → ext4（最稳妥）
跨平台 U 盘？          → exFAT（>4GB 文件）或 FAT32（<4GB 文件）
```

---

## 3.9 实践练习

### 练习 1：FHS 目录探索

逐层探索根目录，填写以下表格：

```bash
# 对每个目录执行
$ ls -ld /<目录名>
$ du -sh /<目录名> 2>/dev/null
$ ls /<目录名> | head -10
```

| 目录 | 类型（链接/真实目录） | 大小 | 主要内容 |
|------|----------------------|------|---------|
| /bin | | | |
| /boot | | | |
| /dev | | | |
| /etc | | | |
| /home | | | |
| /proc | | | |
| /sys | | | |
| /tmp | | | |
| /var | | | |
| /usr | | | |

解释为什么 `/proc` 和 `/sys` 的大小显示为 0。

---

### 练习 2：inode 深入实验

```bash
# 1. 查看 ext4 文件系统的 inode 配置
$ sudo tune2fs -l /dev/sda1 | grep -i inode

# 2. 查看当前 inode 使用情况
$ df -i

# 3. 创建 10000 个小文件（用一个脚本）
$ mkdir ~/inode-test
$ for i in {1..10000}; do echo "$i" > ~/inode-test/file_$i; done
$ df -i ~/inode-test

# 4. 找出当前目录下 inode 号最大的文件
$ ls -li | sort -n | tail

# 5. 创建一个文件，用 stat 查看时间戳
#    然后用 cat/touch 分别改变 atime 和 mtime
$ stat testfile
```

---

### 练习 3：权限矩阵

创建一个目录和文件，完成以下权限实验：

```bash
$ mkdir ~/perm-lab
$ echo "test" > ~/perm-lab/data.txt
$ mkdir ~/perm-lab/subdir
$ echo "nested" > ~/perm-lab/subdir/nested.txt

# 依次测试以下权限组合，记录"能不能 cd、能不能 ls、能不能 cat 文件"
# 1. 目录 000
# 2. 目录 400（r--------）
# 3. 目录 200（-w-------）
# 4. 目录 100（--x------）
# 5. 目录 500（r-x------）
# 6. 目录 300（-wx------）

# 实验命令模板：
$ chmod <权限> ~/perm-lab
$ cd ~/perm-lab             # 记录能否进入
$ ls ~/perm-lab             # 记录能否列出
$ cat ~/perm-lab/data.txt   # 记录能否读取
```

---

### 练习 4：特殊权限实践

```bash
# 1. 查找系统中所有 SUID 文件
$ sudo find /usr/bin /usr/sbin /bin /sbin -perm -4000 -exec ls -l {} \;

# 2. 创建共享目录并设置 SGID
$ sudo mkdir /shared/team
$ sudo groupadd team
$ sudo chgrp team /shared/team
$ sudo chmod 2770 /shared/team
$ ls -ld /shared/team
# 记录输出中 s 出现的位置

# 3. 在不同用户下在 /shared/team 中创建文件，观察组所有权

# 4. 验证 Sticky Bit
$ mkdir /tmp/sticky-test
$ chmod 1777 /tmp/sticky-test
# 切换为用户 alice 创建文件
# 切换为用户 bob 尝试删除 alice 的文件
# 记录结果
```

---

### 练习 5：chattr 属性测试

```bash
# 1. 创建测试文件
$ echo "protected data" > ~/test-protected

# 2. 设置不可变属性
$ sudo chattr +i ~/test-protected
$ lsattr ~/test-protected

# 3. 尝试各种操作，观察错误信息
#    - 用 echo 追加内容
#    - 用 rm 删除
#    - 用 mv 重命名
#    - 用 vim 编辑并保存
#    每种操作的结果是什么？

# 4. 移除属性
$ sudo chattr -i ~/test-protected

# 5. 设置只追加属性
$ sudo chattr +a ~/test-appended
#    测试：echo >> 追加 vs echo > 覆盖
```

---

### 练习 6：/etc/fstab 分析

```bash
# 1. 查看当前系统 fstab 配置
$ cat /etc/fstab

# 2. 识别各字段
#    对每个条目，指出：
#    - 设备标识方式（UUID/LABEL/设备路径）
#    - 挂载点
#    - 文件系统类型
#    - 挂载选项的含义
#    - dump 和 pass 值

# 3. 使用 lsblk 和 blkid 验证
$ sudo lsblk -f
$ sudo blkid

# 4. 解释为什么根分区通常 pass=1、其他分区 pass=2
# 5. 为什么 swap 的 dump=0 且 pass=0
```

---

> **本章小结**：文件系统是 Linux 的基础。从 FHS 标准到 inode 机制，从权限体系到挂载管理，这些概念构成了"一切皆文件"哲学的底层支柱。深刻理解文件系统，才能游刃有余地管理和排错。下一章将进入用户与权限管理。
