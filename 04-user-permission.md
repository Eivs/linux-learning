# 第 4 章：用户与权限管理

> **学习目标**：深入理解 Linux 多用户模型、用户/组管理、sudo 机制、ACL 访问控制列表以及 PAM 认证框架。
> **适用环境**：Ubuntu 24.04 LTS

---

## 4.1 多用户概念与 UID/GID

### 4.1.1 Linux 多用户设计哲学

Linux 从 UNIX 继承了**真正的多用户**架构——多个用户可以同时在系统上工作（通过终端、SSH、图形界面等），彼此隔离、互不干扰。这不是 Windows 那种"多账户但单会话"的模式，而是操作系统核心层面的多用户支持。

多用户系统的关键特性：
- **资源隔离**：每个用户有自己的文件、进程和资源配额
- **权限控制**：文件的读、写、执行权限可以分别针对所有者、组和其他人
- **审计跟踪**：每个操作都可以追溯到具体用户
- **安全边界**：普通用户不能影响系统核心和其他用户的数据

### 4.1.2 UID（User ID）

每个用户都有唯一的 UID：

```bash
$ id
uid=1000(user) gid=1000(user) groups=1000(user),4(adm),27(sudo),100(users)
#   ▲           ▲               ▲ 附加组
#   UID         GID
```

UID 范围分配（定义在 `/etc/login.defs`）：

| UID 范围 | 用户类型 | 说明 |
|----------|---------|------|
| **0** | root | 超级用户，拥有所有权限 |
| **1-999** | 系统用户 | 系统服务账户（www-data, sshd, mysql 等） |
| **1000-60000** | 普通用户 | 人类用户账户 |
| **65534** | nobody | 特殊账户，权限最低 |

```bash
# 查看 UID 范围配置
$ grep -E "^UID_MIN|^UID_MAX|^SYS_UID" /etc/login.defs
UID_MIN                  1000
UID_MAX                 60000
SYS_UID_MIN               100
SYS_UID_MAX               999

# 查看所有用户（按 UID 排序）
$ sort -t: -k3 -n /etc/passwd | head -10
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
...
```

### 4.1.3 GID（Group ID）

每个用户有一个**主组**（Primary Group）和多个**附加组**（Supplementary Groups）：

```bash
$ id user
uid=1000(user) gid=1000(user) groups=1000(user),4(adm),27(sudo),100(users)
#                 ▲ 主组          ▲ 所有组（包含主组和附加组）

# 查看用户的主组
$ getent passwd user | cut -d: -f4
1000

# 主组和附加组的区别：
# - 主组：新建文件的默认组（除非所在目录有 SGID）
# - 附加组：提供额外的访问权限（如 sudo 组、docker 组）

# 查看用户的附加组
$ groups user
user : user adm sudo users
```

---

## 4.2 用户/组数据库文件

### 4.2.1 /etc/passwd — 用户账户数据库

```bash
$ cat /etc/passwd | head -5
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
```

**7 个字段详解（以 `:` 分隔）**：

| 字段 | 示例值 | 含义 |
|------|--------|------|
| 1 | `root` | **用户名**（登录名） |
| 2 | `x` | **密码占位符**（实际密码在 `/etc/shadow` 中） |
| 3 | `0` | **UID**（用户标识号） |
| 4 | `0` | **GID**（主组 ID） |
| 5 | `root` | **GECOS 字段**（用户全名或其他信息，逗号分隔的子字段） |
| 6 | `/root` | **家目录**（登录后的默认目录） |
| 7 | `/bin/bash` | **登录 Shell**（用户登录后启动的 Shell 程序） |

```bash
# 第 5 字段（GECOS）的 5 个子字段
# 全名:办公室:办公电话:家庭电话:其他
$ sudo chfn user
# 第 7 字段为 /usr/sbin/nologin 表示该用户不能交互式登录
# 这是系统服务账户的标准配置
```

### 4.2.2 /etc/shadow — 影子密码文件

实际存储密码哈希和密码策略的文件（只有 root 可读）：

```bash
$ sudo cat /etc/shadow | head -3
root:$y$j9T$abc...xyz$def...ghi:19876:0:99999:7:::
daemon:*:19876:0:99999:7:::
user:$y$j9T$mno...pqr$stu...vwx:19950:0:99999:7:::
```

**9 个字段详解**：

| 字段位置 | 字段名 | 示例 | 含义 |
|----------|--------|------|------|
| 1 | 用户名 | `user` | 登录名 |
| 2 | 加密密码 | `$y$j9T$...` | `$y$` = yescrypt 算法（Ubuntu 24.04 默认），`!` 或 `*` 表示禁用 |
| 3 | 上次修改日期 | `19950` | 从 1970-01-01 算起的天数 |
| 4 | 最小密码天数 | `0` | 密码修改后多少天才能再次修改 |
| 5 | 最大密码天数 | `99999` | 密码有效期（99999 ≈ 永不过期） |
| 6 | 警告天数 | `7` | 密码过期前多少天提醒 |
| 7 | 非活跃天数 | (空) | 密码过期后多少天账户被锁定 |
| 8 | 过期日期 | (空) | 从 1970-01-01 算起，到期后账户禁用 |
| 9 | 保留字段 | (空) | 预留 |

```bash
# 查看密码算法
$ sudo cat /etc/shadow | grep '^\$' | head -1 | cut -d$ -f2
y           # yescrypt（自 Ubuntu 22.04 起）

# 密码字段 ! 或 * 开头的含义
# * — 账户被锁定，不能通过密码登录（但可通过 SSH 密钥）
# ! — 密码被手动锁定（passwd -l）
```

### 4.2.3 /etc/group — 组数据库

```bash
$ cat /etc/group | head -5
root:x:0:
daemon:x:1:
bin:x:2:
sys:x:3:
adm:x:4:syslog,user
```

**4 个字段详解**：

| 字段位置 | 示例 | 含义 |
|----------|------|------|
| 1 | `adm` | 组名 |
| 2 | `x` | 组密码占位符（实际在 `/etc/gshadow`） |
| 3 | `4` | GID |
| 4 | `syslog,user` | 组成员列表（逗号分隔） |

```bash
# /etc/gshadow — 组影子文件
$ sudo cat /etc/gshadow | head -3
root:*::
daemon:*::
adm:*::syslog,user
# 格式：组名:加密密码:组管理员:成员列表
```

---

## 4.3 用户管理

### 4.3.1 useradd — 添加用户

```bash
# 基础用法
$ sudo useradd alice                        # 创建用户（使用默认配置）

# 常用选项
$ sudo useradd -m bob                       # 创建用户并创建家目录（-m）
$ sudo useradd -m -s /bin/bash bob         # 指定登录 Shell
$ sudo useradd -m -g developers bob        # 指定主组（-g）
$ sudo useradd -m -G sudo,docker bob       # 指定附加组（-G 逗号分隔）
$ sudo useradd -m -u 1500 bob              # 指定 UID（-u）
$ sudo useradd -m -d /custom/home/bob bob  # 指定家目录位置
$ sudo useradd -c "Bob Smith,Dev,1234" bob # GECOS 注释

# 完整示例
$ sudo useradd -m -s /bin/bash -g developers -G sudo,docker -c "Alice Wang" alice

# 查看 useradd 默认配置
$ useradd -D
GROUP=100                   # 默认组（100 = users）
HOME=/home                  # 默认家目录基路径
INACTIVE=-1                 # 密码过期后不锁定
EXPIRE=                     # 账户永不过期
SHELL=/bin/bash             # 默认 Shell
SKEL=/etc/skel              # 家目录骨架模板
CREATE_MAIL_SPOOL=no        # 不创建邮件池文件

# /etc/skel/ — 新用户家目录的模板
$ ls -la /etc/skel/
-rw-r--r-- 1 root root   220  4月 30 18:00 .bash_logout
-rw-r--r-- 1 root root  3771  4月 30 18:00 .bashrc
-rw-r--r-- 1 root root   807  4月 30 18:00 .profile
# 创建用户时，这些文件自动复制到新用户的家目录
```

### 4.3.2 usermod — 修改用户

```bash
$ sudo usermod -l newname oldname          # 修改用户名（-l）
$ sudo usermod -g newgroup username         # 修改主组（-g）
$ sudo usermod -aG docker username          # 追加附加组（-aG，注意 -a 必须！）
$ sudo usermod -G sudo,docker username      # 设置附加组（覆盖，-G 不带 -a）
$ sudo usermod -s /usr/bin/zsh username     # 修改登录 Shell
$ sudo usermod -d /new/home username        # 修改家目录路径
$ sudo usermod -m -d /new/home username     # 移动家目录内容到新位置
$ sudo usermod -c "New Comment" username    # 修改 GECOS
$ sudo usermod -L username                  # 锁定账户（Lock）
$ sudo usermod -U username                  # 解锁账户（Unlock）
$ sudo usermod -e 2025-12-31 username       # 设置账户过期日期
```

**重要警告**：使用 `-G` 而不带 `-a` 会从用户所有附加组中移除，只保留指定的组！务必养成 `-aG` 的习惯！

```bash
# 危险示例
$ groups alice
alice : alice adm sudo docker users
$ sudo usermod -G docker alice        # 只保留 docker！
$ groups alice
alice : alice docker                  # sudo 权限丢失！
# 修正
$ sudo usermod -aG sudo,adm,users alice
```

### 4.3.3 userdel — 删除用户

```bash
$ sudo userdel alice                        # 删除用户（保留家目录）
$ sudo userdel -r alice                     # 删除用户及其家目录和邮件池
$ sudo userdel -f alice                     # 强制删除（即使用户已登录）
```

### 4.3.4 passwd — 密码管理

```bash
$ passwd                                    # 修改自己的密码
$ sudo passwd alice                         # root 修改 alice 的密码
$ sudo passwd -l alice                      # 锁定用户密码（Lock）
$ sudo passwd -u alice                      # 解锁用户密码（Unlock）
$ sudo passwd -d alice                      # 删除密码（空密码，危险！）
$ sudo passwd -e alice                      # 强制用户下次登录修改密码
$ sudo passwd -S alice                      # 查看密码状态（Status）
$ sudo passwd -n 7 alice                    # 设置最小密码天数
$ sudo passwd -x 90 alice                   # 设置最大密码天数（90天过期）
$ sudo passwd -w 7 alice                    # 设置过期警告天数
$ sudo passwd -i 14 alice                   # 设置过期后非活跃天数

# 密码状态示例
$ sudo passwd -S alice
alice P 05/15/2025 0 90 7 14
#      │ │           │ │  │ └─ 非活跃天数
#      │ │           │ │  └─── 警告天数
#      │ │           │ └────── 最大天数
#      │ │           └──────── 最小天数
#      │ └─── P=密码已设置, L=已锁定, NP=无密码
#      └── 用户名
```

---

## 4.4 组管理

### 4.4.1 基本命令

```bash
# 创建组
$ sudo groupadd developers
$ sudo groupadd -g 2000 designers          # 指定 GID
$ sudo groupadd -r systemgroup              # 创建系统组（GID < 1000）

# 修改组
$ sudo groupmod -n dev developers           # 重命名组
$ sudo groupmod -g 3000 dev                 # 修改 GID

# 删除组
$ sudo groupdel developers                  # 删除组

# 管理组成员
$ sudo gpasswd -a alice developers          # 将用户加入组（-a add）
$ sudo gpasswd -d alice developers          # 将用户从组中移除（-d delete）
$ sudo gpasswd -M alice,bob,charlie dev     # 批量设置组成员（-M，覆盖）
$ sudo gpasswd -A alice developers          # 设置组管理员

# 组密码（用于 newgrp）
$ sudo gpasswd developers                   # 设置组密码
```

### 4.4.2 newgrp — 切换当前组

```bash
$ id
uid=1000(user) gid=1000(user) groups=1000(user),1001(developers)

$ newgrp developers                         # 切换到 developers 为主组
$ id
uid=1000(user) gid=1001(developers) groups=1001(developers),1000(user)

$ touch testfile
$ ls -l testfile
-rw-r--r-- 1 user developers 0 ... testfile
# 新文件的组是 developers，而不是 user
```

---

## 4.5 用户查看命令

```bash
# id — 查看用户身份（最常用）
$ id
$ id alice
$ id -u alice                  # 只显示 UID
$ id -g alice                  # 只显示 GID（主组）
$ id -G alice                  # 显示所有组 ID
$ id -nG alice                 # 显示所有组名

# who — 当前登录的用户
$ who
user     tty2         2025-06-02 09:15 (:0)
alice    pts/1        2025-06-02 10:30 (192.168.1.101)
$ who -b                       # 系统启动时间
$ who -r                       # 当前运行级别
$ who -q                       # 显示用户数和用户名

# w — 谁在登录、在做什么
$ w
 10:35:00 up  1:20,  2 users,  load average: 0.15, 0.20, 0.18
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
user     tty2     :0               09:15    1:20m  0.05s  0.00s /usr/bin/gnome-shell
alice    pts/1    192.168.1.101    10:30    5:00   0.12s  0.03s vim test.txt

# last — 最近登录记录
$ last | head -10
$ last alice                   # 查看特定用户
$ last reboot                  # 查看重启记录
$ last -n 20                   # 限制输出行数

# lastlog — 所有用户的最后登录时间
$ lastlog | head -10
$ lastlog -u alice
$ lastlog -t 30                # 最近 30 天内登录的用户

# finger — 用户详细信息（需要安装）
$ sudo apt install finger
$ finger alice
Login: alice           Name: Alice Wang
Directory: /home/alice Shell: /bin/bash
Last login Tue Jun 2 10:30 (CST) on pts/1 from 192.168.1.101
No mail.
No Plan.
```

---

## 4.6 su — 切换用户

### 4.6.1 su 的两种模式

```bash
# su username — 保持原用户的环境变量
$ su alice
Password:
$ whoami
alice
$ echo $HOME
/home/user                    # 仍然是原来的 HOME！
$ pwd
/home/user                    # 仍在原用户的工作目录

# su - username — 模拟完整登录（推荐！）
$ su - alice
Password:
$ whoami
alice
$ echo $HOME
/home/alice                   # 新用户的 HOME
$ pwd
/home/alice                   # 进入新用户的家目录
$ env | head -5               # 环境变量全部重置
```

### 4.6.2 su 不加参数

```bash
$ su                           # 等同于 su root（保持环境）
$ su -                         # 等同于 su - root，模拟 root 登录
```

**su 和 su - 的关键区别**：

| 特性 | `su username` | `su - username` |
|------|--------------|-----------------|
| 家目录 | 不切换 | 切换到目标用户家目录 |
| 环境变量 | 大部分保留 | 完全重置为目标用户的环境 |
| `$PATH` | 保留 | 重置为目标的 PATH |
| `$HOME` | 保留 | 重置为目标 HOME |
| 工作目录 | 不改变 | 改变为目标家目录 |
| 适用场景 | 临时执行个别命令 | 完整切换执行管理任务 |

---

## 4.7 sudo 深度理解

### 4.7.1 sudo 工作原理

`sudo`（Super User DO）允许授权的用户以 root 或其他用户身份执行命令。与 `su` 不同，`sudo` 执行的是**单条命令**而不是打开一个新的 Shell 会话。

```bash
# sudo 执行流程
$ sudo apt update
#  1. sudo 检查 /etc/sudoers 文件，确认当前用户是否有权限
#  2. 如果有权限，提示输入当前用户的密码（不是 root 密码！）
#  3. 密码验证通过后，sudo 创建子进程
#  4. 子进程的 euid 变为 0（root），执行命令
#  5. 命令执行完成后，返回结果并退出
#  6. sudo 缓存认证（默认 15 分钟内再次使用 sudo 不需要密码）

# sudo 缓存管理
$ sudo -v                      # 更新 sudo 时间戳（延长 15 分钟）
$ sudo -k                      # 立即使 sudo 时间戳失效
$ sudo -K                      # 彻底移除 sudo 时间戳
```

### 4.7.2 visudo — 安全编辑 sudoers

**永远**使用 `visudo` 而不是直接编辑 `/etc/sudoers`！`visudo` 会在保存前进行语法检查，防止配置错误导致所有用户失去 sudo 权限：

```bash
$ sudo visudo                   # 编辑 /etc/sudoers
$ sudo visudo -f /etc/sudoers.d/custom  # 编辑特定文件
```

### 4.7.3 sudoers 语法详解

```bash
# 基本语法格式：
# 用户   主机=(以谁的身份)  命令
# user  host=(runas)      commands

# === 示例 1：给用户授权 ===
alice   ALL=(ALL:ALL) ALL
# │      │   │   │      └─ 可以执行任何命令
# │      │   │   └──────── 可以以任何组的身份运行
# │      │   └──────────── 可以以任何用户的身份运行
# │      └──────────────── 在任何主机上（对 sudo 部署在多机器环境有意义）
# └─────────────────────── 授权给 alice 用户

# === 示例 2：免密码 ===
alice   ALL=(ALL:ALL) NOPASSWD: ALL

# === 示例 3：限制特定命令 ===
bob     ALL=(ALL:ALL) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
# bob 只能重启和查看 nginx

# === 示例 4：命令别名 ===
Cmnd_Alias WEB_ADMIN = /usr/bin/systemctl restart nginx, \
                       /usr/bin/systemctl reload nginx, \
                       /usr/bin/systemctl status nginx, \
                       /usr/bin/nginx -t

alice   ALL=(ALL:ALL) WEB_ADMIN

# === 示例 5：组授权 ===
%developers  ALL=(ALL:ALL) ALL
%sudo        ALL=(ALL:ALL) ALL    # Ubuntu 默认 sudo 组成员可执行一切

# === 示例 6：无需密码的特定命令 ===
alice   ALL=(ALL:ALL) NOPASSWD: /usr/bin/apt update, /usr/bin/apt upgrade

# === 示例 7：以特定用户身份运行 ===
deploy  ALL=(www-data:www-data) NOPASSWD: /usr/bin/systemctl restart app.service
# deploy 用户只能以 www-data 身份重启 app 服务
```

### 4.7.4 用户别名完整示例

```bash
# 完整的 /etc/sudoers.d/developers 配置示例
$ sudo visudo -f /etc/sudoers.d/developers

# 定义用户别名
User_Alias  WEB_TEAM = alice, bob, charlie
User_Alias  DB_TEAM  = david, eve

# 定义命令别名
Cmnd_Alias  WEB_CMDS = /usr/bin/systemctl start nginx, \
                       /usr/bin/systemctl stop nginx, \
                       /usr/bin/systemctl restart nginx, \
                       /usr/bin/systemctl reload nginx, \
                       /usr/bin/systemctl status nginx

Cmnd_Alias  DB_CMDS  = /usr/bin/systemctl start mysql, \
                       /usr/bin/systemctl stop mysql, \
                       /usr/bin/systemctl status mysql

Cmnd_Alias  PKG_CMDS = /usr/bin/apt update, /usr/bin/apt upgrade, \
                       /usr/bin/apt install *

# 授权
WEB_TEAM  ALL=(ALL:ALL) NOPASSWD: WEB_CMDS, PKG_CMDS
DB_TEAM   ALL=(ALL:ALL) PASSWD:   DB_CMDS
```

### 4.7.5 sudo 常用选项

```bash
$ sudo -u alice whoami           # 以 alice 身份执行命令
alice

$ sudo -g developers whoami      # 以 developers 组身份执行
$ sudo -l                        # 查看当前用户可执行的 sudo 命令
$ sudo -ll                       # 更详细的列表（长格式）
$ sudo -l -U alice               # 查看 alice 的 sudo 权限
$ sudo -i                        # 模拟 root 登录 Shell
$ sudo -s                        # 以 root 身份启动 Shell（保持环境）

$ sudo -E command                # 保留当前用户的环境变量
$ sudo -b command                # 在后台运行命令
$ sudo -H command                # 将 HOME 设为目标用户的家目录
```

---

## 4.8 ACL（访问控制列表）

标准的 rwx 权限模型只有三个层级（所有者/组/其他人）。当权限需求更复杂时，需要 **ACL（Access Control List）**。

### 4.8.1 准备工作

```bash
# Ubuntu 24.04 默认使用 ext4，已启用 ACL 支持
$ mount | grep " / "
/dev/sda1 on / type ext4 (rw,relatime,errors=remount-ro)
# ext4 默认启用 ACL

# 安装 ACL 工具
$ sudo apt install acl
```

### 4.8.2 getfacl — 查看 ACL

```bash
$ touch file.txt
$ getfacl file.txt
# file: file.txt
# owner: user
# group: user
user::rw-
group::r--
other::r--

# 设置了 ACL 的文件，ls -l 会显示 + 号
$ setfacl -m u:alice:rw file.txt
$ ls -l file.txt
-rw-rw-r--+ 1 user user 0 ... file.txt
#          ▲ 这个 + 号表示有 ACL
```

### 4.8.3 setfacl — 设置 ACL

```bash
# === 基础 ACL 操作 ===

# -m 修改 ACL（Modify）
$ setfacl -m u:alice:rw file.txt            # 给 alice 用户读写权限
$ setfacl -m u:bob:r file.txt               # 给 bob 用户只读权限
$ setfacl -m g:developers:rwx file.txt      # 给 developers 组 rwx 权限
$ setfacl -m u::rwx file.txt               # 修改文件所有者的 ACL
$ setfacl -m g::rw file.txt                # 修改文件组的 ACL
$ setfacl -m o:: file.txt                  # 修改其他人的 ACL（设为空）

# -x 删除 ACL（Remove）
$ setfacl -x u:alice file.txt              # 删除 alice 的 ACL
$ setfacl -x g:developers file.txt         # 删除 developers 组的 ACL

# -b 清除所有扩展 ACL（Base）
$ setfacl -b file.txt                      # 清除所有 ACL，只保留基本权限

# -R 递归
$ setfacl -R -m u:alice:rwx /shared/project/  # 递归应用到目录下所有文件

# -d 默认 ACL（对目录有效）
$ setfacl -d -m u:alice:rwx /shared/project/  # 设置默认 ACL
# 默认 ACL 影响该目录下新创建的文件和子目录
```

### 4.8.4 ACL 综合示例

```bash
# 场景：项目共享目录，需求如下：
# - alice（项目经理）：完全控制
# - bob（开发者）：读写
# - developers 组：只读
# - charlie（外包）：只能读，不能列出目录内容

$ mkdir /shared/project
$ chmod 750 /shared/project

# 设置 ACL
$ setfacl -m u:alice:rwx /shared/project
$ setfacl -m u:bob:rwx /shared/project
$ setfacl -m g:developers:r-x /shared/project

# charlie 只能访问已知文件名（无目录 x 权限就不能 ls）
$ setfacl -m u:charlie:r /shared/project  # 只给文件读权限，不给目录 x
# charlie 可以读取 /shared/project/* 中已知名称的文件，但不能 ls

# 查看结果
$ getfacl /shared/project
# file: /shared/project
# owner: root
# group: root
user::rwx
user:alice:rwx
user:bob:rwx
user:charlie:r--
group::r-x
group:developers:r-x
mask::rwx
other::---
```

### 4.8.5 ACL Mask 概念

**ACL mask** 是一个特殊的权限掩码，限制所有**命名用户**和**命名组**的最大权限（不包括文件所有者和"其他"）：

```bash
# Mask 的作用
$ setfacl -m u:alice:rwx file.txt
$ getfacl file.txt
user::rw-
user:alice:rwx              # effective: rwx
group::r--
mask::rwx
other::r--

# 如果修改 mask
$ setfacl -m m::r file.txt
$ getfacl file.txt
user::rw-
user:alice:rwx              # effective: r--   ← 即使设置了 rwx，实际只有 r
group::r--
mask::r--
other::r--

# mask 的计算：
# 每次设置 ACL 时，mask 自动重新计算为：
# max(所有命名用户ACL, 所有命名组ACL, 组ACL)
```

---

## 4.9 PAM（可插拔认证模块）

### 4.9.1 PAM 概述

**PAM（Pluggable Authentication Modules）** 是 Linux 的统一认证框架。与其让每个程序自己实现认证逻辑，PAM 提供了标准化的 API，应用程序只需调用 PAM，具体的认证策略由管理员配置。

```bash
# PAM 配置目录
$ ls /etc/pam.d/
chfn          common-account   common-session-noninteractive  login      passwd   su
chpasswd      common-auth      cups                          newusers   polkit-1  sudo
chsh          common-password  gdm-password                  other      ppp       su-l
cron          common-session   gdm-smartcard                 passwd     sshd      vlock

# PAM 配置文件格式
# 模块类型    控制标志    模块路径      模块参数
# type        control     module        arguments

# 例如 /etc/pam.d/common-password
password    requisite    pam_pwquality.so retry=3
password    [success=1 default=ignore]  pam_unix.so obscure yescrypt
```

### 4.9.2 PAM 模块类型

| 类型 | 说明 | 示例 |
|------|------|------|
| **auth** | 用户身份认证（你是谁） | 密码验证、指纹、智能卡 |
| **account** | 账户状态检查（你允许吗） | 账户是否过期、时间限制 |
| **password** | 密码更新管理 | 密码强度、密码修改 |
| **session** | 会话管理（登录/登出操作） | 创建家目录、挂载、日志 |

### 4.9.3 PAM 控制标志

| 标志 | 含义 |
|------|------|
| **required** | 必须成功，但即使失败也继续执行后续模块（最终仍会失败） |
| **requisite** | 必须成功，失败立即返回（不再执行后续模块） |
| **sufficient** | 如果成功且前面没有 required 失败，立即返回成功 |
| **optional** | 结果不影响最终认证，除非它是堆栈中唯一的模块 |
| **include** | 包含另一个 PAM 配置文件 |
| **substack** | 类似于 include，但模块结果返回到当前堆栈 |

### 4.9.4 常用 PAM 模块

**pam_unix** — 传统的 Unix 密码认证：
```bash
# /etc/pam.d/common-auth
auth    [success=1 default=ignore]  pam_unix.so nullok
# nullok 允许空密码登录（不推荐）
```

**pam_tally2 / pam_faillock** — 登录失败锁定：
```bash
# /etc/pam.d/common-auth
auth    required    pam_faillock.so preauth silent deny=5 unlock_time=600
auth    required    pam_faillock.so authfail deny=5 unlock_time=600
# deny=5：5 次失败后锁定
# unlock_time=600：锁定 10 分钟

# 查看失败记录
$ sudo faillock --user alice
# 重置失败计数
$ sudo faillock --user alice --reset
```

**pam_limits** — 资源限制：
```bash
# 在 /etc/pam.d/common-session 中
session    required    pam_limits.so
```

**pam_mkhomedir** — 自动创建家目录：
```bash
# 在 /etc/pam.d/common-session 中
session    required    pam_mkhomedir.so umask=0022 skel=/etc/skel
```

---

## 4.10 资源限制（limits.conf）

### 4.10.1 /etc/security/limits.conf

```bash
$ cat /etc/security/limits.conf
# 格式：
# <domain>  <type>  <item>    <value>
# domain: 用户名, @组名, * 通配
# type:   soft（软限制，用户可自行提升到 hard）, hard（硬限制）, -（同时设置）
# item:   要限制的资源

# === 常见配置示例 ===

# 限制 alice 最多打开 1024 个文件
alice           soft    nofile          1024
alice           hard    nofile          4096

# 限制 developers 组的进程数
@developers     soft    nproc           100
@developers     hard    nproc           200

# 限制所有用户的 core dump 大小
*               soft    core            0

# 设置最大文件大小（KB）
*               soft    fsize           10485760   # 10GB

# MySQL 用户可以锁定内存
mysql           hard    memlock         unlimited

# 设置 CPU 时间（分钟）
@students       hard    cpu             60
```

### 4.10.2 常用限制项

| 项目 | 说明 |
|------|------|
| `nofile` | 最大打开文件数 |
| `nproc` | 最大进程数 |
| `core` | core dump 文件大小限制 |
| `memlock` | 最大锁定内存 |
| `fsize` | 最大文件大小 |
| `cpu` | CPU 时间（分钟） |
| `data` | 最大数据段大小 |
| `stack` | 最大栈段大小 |
| `rss` | 最大常驻内存集 |
| `as` | 最大地址空间 |

### 4.10.3 查看和修改限制

```bash
$ ulimit -a                      # 查看当前所有限制
core file size          (blocks, -c) 0
data seg size           (kbytes, -d) unlimited
scheduling priority             (-e) 0
file size               (blocks, -f) unlimited
pending signals                 (-i) 62927
max locked memory       (kbytes, -l) 2052048
max memory size         (kbytes, -m) unlimited
open files                      (-n) 1024
pipe size            (512 bytes, -p) 8
POSIX message queues     (bytes, -q) 819200
real-time priority              (-r) 0
stack size              (kbytes, -s) 8192
cpu time               (seconds, -t) unlimited
max user processes              (-u) 62927
virtual memory          (kbytes, -v) unlimited
file locks                      (-x) unlimited

$ ulimit -n 4096                 # 临时修改打开文件数限制
$ ulimit -c unlimited            # 允许 core dump

# 永久修改需要 /etc/security/limits.conf
```

---

## 4.11 chage — 账户过期管理

```bash
$ sudo chage -l alice            # 查看账户过期信息
最近一次密码修改时间                  ：5月 15, 2025
密码过期时间                        ：从不
密码失效时间                        ：从不
帐户过期时间                        ：从不
两次改变密码之间相距的最小天数          ：0
两次改变密码之间相距的最大天数          ：99999
在密码过期之前警告的天数               ：7

# 设置密码过期策略
$ sudo chage -M 90 alice          # 密码 90 天后过期（Max）
$ sudo chage -m 7 alice           # 密码最少使用 7 天（Min）
$ sudo chage -W 14 alice          # 过期前 14 天警告（Warning）
$ sudo chage -I 30 alice          # 过期后 30 天锁定（Inactive）
$ sudo chage -E 2025-12-31 alice  # 账户 2025-12-31 过期（Expire）
$ sudo chage -d 0 alice           # 强制下次登录改密码（date 设为 0）
```

---

## 4.12 实践练习

### 练习 1：用户生命周期管理

```bash
# 场景：新员工 Charlie 入职，所属 developers 组

# 1. 创建用户
$ sudo groupadd developers
$ sudo useradd -m -s /bin/bash -g developers -G docker -c "Charlie Brown" charlie

# 2. 设置初始密码
$ sudo passwd charlie

# 3. 查看创建结果
$ id charlie
$ ls -la /home/charlie/
$ sudo cat /etc/passwd | grep charlie
$ sudo cat /etc/shadow | grep charlie

# 4. 设置密码策略（90 天过期，7 天警告）
$ sudo chage -M 90 -W 7 charlie
$ sudo chage -l charlie

# 5. 模拟离职：锁定账户
$ sudo usermod -L charlie         # 查看 /etc/shadow 密码字段变化
$ sudo passwd -S charlie

# 6. 30 天后删除
$ sudo userdel -r charlie
#      思考：删除前需要检查什么？
#      - 是否有运行的进程？   ps -u charlie
#      - 是否有 cron 任务？   crontab -u charlie -l
#      - 家目录是否有重要数据？ ls -la /home/charlie/
```

---

### 练习 2：sudo 权限配置

```bash
# 场景：
# 运维团队（ops 组）需要能管理 nginx 和 mysql，但不需要完整 root 权限

# 1. 创建组和用户
$ sudo groupadd ops
$ sudo useradd -m -G ops opsadmin

# 2. 配置 sudoers
$ sudo visudo -f /etc/sudoers.d/ops

# 写入以下内容：
# Cmnd_Alias  SVC_MGMT = /usr/bin/systemctl start nginx, \
#                        /usr/bin/systemctl stop nginx, \
#                        /usr/bin/systemctl restart nginx, \
#                        /usr/bin/systemctl reload nginx, \
#                        /usr/bin/systemctl status nginx, \
#                        /usr/bin/systemctl start mysql, \
#                        /usr/bin/systemctl stop mysql, \
#                        /usr/bin/systemctl restart mysql, \
#                        /usr/bin/systemctl status mysql
#
# Cmnd_Alias  LOG_VIEW = /usr/bin/tail -f /var/log/nginx/*, \
#                        /usr/bin/less /var/log/nginx/*
#
# %ops  ALL=(ALL:ALL) NOPASSWD: SVC_MGMT
# %ops  ALL=(ALL:ALL) PASSWD: LOG_VIEW

# 3. 测试
$ su - opsadmin
$ sudo -l                          # 查看权限
$ sudo systemctl status nginx      # 应该无需密码
$ sudo tail -f /var/log/nginx/access.log  # 应该要求密码
```

---

### 练习 3：ACL 复杂权限

```bash
# 场景：共享研发目录，不同角色权限不同

$ sudo mkdir /shared/rd
$ sudo groupadd rd

# 设置基本权限和默认 ACL
$ sudo chgrp rd /shared/rd
$ sudo chmod 2770 /shared/rd        # SGID
$ sudo setfacl -d -m g::rwx /shared/rd
$ sudo setfacl -d -m o:: /shared/rd

# 需求：
# - bob（架构师）：完全控制（rwx）
# - alice、charlie（开发）：读写（rw-）
# - code-reviewer 组：只读（rx）
# - 实习生 dave：只读但不能 ls

$ sudo setfacl -m u:bob:rwx /shared/rd
$ sudo setfacl -m u:alice:rw- /shared/rd
$ sudo setfacl -m u:charlie:rw- /shared/rd
$ sudo setfacl -m g:code-reviewer:r-x /shared/rd
$ sudo setfacl -m u:dave:r-- /shared/rd   # 无 x，不能 ls

# 验证
$ getfacl /shared/rd
# 切换不同用户，测试访问：
# - bob 能否创建删除文件
# - alice 能否编辑 bob 创建的文件
# - dave 能否 ls（预期失败）
# - dave 能否 cat /shared/rd/known_file（预期成功）
```

---

### 练习 4：PAM 登录失败锁定

```bash
# 配置登录失败锁定策略

# 1. 安装 failock（现代替代 pam_tally2）
# Ubuntu 24.04 默认包含

# 2. 编辑 /etc/pam.d/common-auth
$ sudo vim /etc/pam.d/common-auth

# 在 pam_unix.so 之前添加：
# auth    required    pam_faillock.so preauth silent deny=5 unlock_time=300
# 在 pam_unix.so 之后添加：
# auth    [default=die] pam_faillock.so authfail deny=5 unlock_time=300

# 3. 测试（谨慎！最好在虚拟机中）
#    故意 5 次输入错误密码
#    第 6 次观察提示信息
#    等待 5 分钟后重试
$ sudo faillock --user testuser --reset
```

---

### 练习 5：资源限制

```bash
# 1. 设置开发者用户的资源限制
$ sudo vim /etc/security/limits.conf

# 添加：
# @developers    soft    nproc    200
# @developers    hard    nproc    500
# @developers    soft    nofile   4096
# @developers    hard    nofile   8192

# 2. 验证
$ su - alice
$ ulimit -a
$ ulimit -n                        # 查看打开文件限制

# 3. 测试进程限制
#    创建 fork 炸弹（仅在测试环境！）
#    :(){ :|:& };:
#    观察是否被 limits 限制

# 4. systemd 方式（现代方法，推荐）
$ systemctl set-property user-1000.slice TasksMax=200
# 或在用户服务文件中设置
$ systemctl --user set-property <service> MemoryMax=1G
```

---

### 练习 6：用户数据库安全审计

```bash
# 1. 审计无密码用户
$ sudo awk -F: '($2 == "" || $2 == "!") {print $1}' /etc/shadow

# 2. 审计 UID=0 的用户（不应存在 root 以外的 UID 0 用户）
$ awk -F: '($3 == 0) {print $1}' /etc/passwd

# 3. 审计可登录的系统账户
$ awk -F: '($3 >= 1 && $3 < 1000 && $7 != "/usr/sbin/nologin" && $7 != "/bin/false") {print $1}' /etc/passwd

# 4. 审计有 sudo 权限的用户
$ grep -v "^#" /etc/sudoers /etc/sudoers.d/* 2>/dev/null | grep -v "^$"

# 5. 审计最近修改过的用户账户
$ sudo find /etc -name "passwd" -o -name "shadow" -o -name "group" -mtime -7

# 6. 编写安全审计报告（列出问题和建议）
```

---

> **本章小结**：用户与权限管理是 Linux 安全体系的核心。从 UID/GID 基础到 sudoers 精细控制，从 ACL 灵活权限到 PAM 认证框架，掌握这些内容才能构建安全的 Linux 系统。下一章将深入进程管理。
