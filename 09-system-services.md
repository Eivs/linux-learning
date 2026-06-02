# 第 9 章：系统服务与定时任务管理

> **目标读者**：系统管理员、SRE/DevOps 工程师  
> **环境要求**：Ubuntu 24.04 LTS (Noble Numbat)  
> **预计学习时间**：8-10 小时  

---

## 9.1 初始化系统演进

### 9.1.1 从 SysV init 到 systemd

```mermaid
timeline
    title Linux 初始化系统演进
    1992 : SysV init (System V)
         : 串行启动, shell 脚本
         : 简单但慢
    2006 : Upstart (Ubuntu 6.10)
         : 事件驱动, 并行启动
         : 但配置复杂, 未被广泛采用
    2010 : systemd (Fedora 15 首个默认)
         : 并行启动, socket 激活
         : 统一管理, 依赖解决
    2024 : systemd 成为所有主流发行版标准
         : Ubuntu 24.04 默认使用 systemd 255
```

| 特性 | SysV init | Upstart | systemd |
|------|:---:|:---:|:---:|
| 启动方式 | 串行 | 事件驱动 | 并行+依赖 |
| 配置文件 | Shell 脚本 | Upstart job 文件 | unit 文件（声明式） |
| 启动速度 | 慢 | 较快 | 快 |
| 依赖管理 | 编号顺序 | 事件依赖 | 显式依赖声明 |
| 服务监控 | ❌ | ❌ | ✅ (cgroups) |
| 日志管理 | syslog | syslog | journald |
| Socket 激活 | ❌ | ❌ | ✅ |

```bash
# 确认当前使用的 init 系统
$ stat /sbin/init
  File: /sbin/init -> /usr/lib/systemd/systemd
  Size: 20  Blocks: 0  IO Block: 4096  symbolic link

$ pstree -p 1
systemd(1)─┬─ModemManager(887)
           ├─accounts-daemon(882)
           ├─cron(906)
           ├─dbus-daemon(902)
           ├─networkd-dispat(903)
           ├─polkitd(901)
           ├─rsyslogd(905)
           ├─sshd(1008)
           ├─systemd-journal(489)
           ├─systemd-logind(897)
           ├─systemd-resolve(820)
           ├─systemd-udevd(530)
           └─udisksd(908)
```

---

## 9.2 systemd 核心概念

### 9.2.1 Unit 类型

systemd 管理的每一个资源称为一个 **Unit**。

| Unit 类型 | 文件后缀 | 说明 | 示例 |
|-----------|---------|------|------|
| **service** | `.service` | 系统服务 | ssh.service, nginx.service |
| **socket** | `.socket` | IPC/网络套接字 | sshd.socket, docker.socket |
| **timer** | `.timer` | 定时任务（替代 cron） | fstrim.timer, apt-daily.timer |
| **mount** | `.mount` | 挂载点 | home.mount, boot.mount |
| **target** | `.target` | 同步点/运行级别 | multi-user.target |
| **device** | `.device` | 由 udev 管理的设备 | dev-sda.device |
| **scope** | `.scope` | 外部创建的进程组 | session-1.scope |
| **slice** | `.slice` | 资源控制分组 | user-1000.slice |
| **path** | `.path` | 基于文件系统事件的触发 | cups.path |
| **swap** | `.swap` | 交换空间 | dev-sda5.swap |
| **automount** | `.automount` | 自动挂载 | proc-sys-fs-binfmt_misc.automount |

### 9.2.2 Ubuntu 24.04 启动流程

```mermaid
graph TB
    A["UEFI / BIOS"] --> B["GRUB2 引导加载器"]
    B --> C["Linux Kernel 加载"]
    C --> D["initramfs<br/>（加载驱动、挂载根文件系统）"]
    D --> E["systemd (PID=1)<br/>初始化系统"]
    E --> F["default.target<br/>（通常为 graphical.target）"]

    E --> F1["basic.target"]
    F1 --> F2["sysinit.target<br/>（系统初始化：挂载、swap、udev）"]
    F2 --> F3["sockets.target<br/>（socket 激活的单元）"]
    F3 --> F4["timers.target<br/>（定时器）"]
    F4 --> F5["multi-user.target<br/>（多用户模式，服务启动）"]
    F5 --> F6["graphical.target<br/>（显示管理器登录界面）"]

    style E fill:#f9f,stroke:#333,stroke-width:2px
    style F6 fill:#9f9,stroke:#333,stroke-width:2px
```

---

## 9.3 systemctl 命令详解

### 9.3.1 服务生命周期管理

```bash
# —— 启动/停止/重启 ——
$ sudo systemctl start nginx        # 启动服务
$ sudo systemctl stop nginx         # 停止服务
$ sudo systemctl restart nginx      # 重启（stop + start）
$ sudo systemctl reload nginx       # 重载配置（不中断连接，支持该操作的服务）
$ sudo systemctl reload-or-restart nginx  # 优先 reload，不支持则 restart

# —— 启用/禁用 ——
$ sudo systemctl enable nginx       # 开机自启
Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → ...

$ sudo systemctl disable nginx      # 取消开机自启
Removed /etc/systemd/system/multi-user.target.wants/nginx.service

$ sudo systemctl mask nginx         # 完全屏蔽（连手动启动也不行）
Created symlink /etc/systemd/system/nginx.service → /dev/null

$ sudo systemctl unmask nginx       # 取消屏蔽

# —— 状态查询 ——
$ systemctl is-active nginx         # 是否正在运行
active

$ systemctl is-enabled nginx        # 是否开机自启
enabled

$ systemctl is-failed nginx         # 是否处于失败状态
inactive

# —— 查看状态 ——
$ systemctl status nginx
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Mon 2025-06-02 10:30:00 CST; 2h 15min ago
       Docs: man:nginx(8)
   Main PID: 1234 (nginx)
      Tasks: 5 (limit: 9381)
     Memory: 8.2M
        CPU: 1.234s
     CGroup: /system.slice/nginx.service
             ├─1234 nginx: master process /usr/sbin/nginx
             ├─1235 nginx: worker process
             └─1236 nginx: worker process
```

### 9.3.2 系统级操作

```bash
# 查看所有已加载的 unit
$ systemctl list-units
  UNIT                              LOAD   ACTIVE SUB       DESCRIPTION
  proc-sys-fs-binfmt_misc.automount loaded active waiting   Arbitrary Executable File Formats File System
  dev-sda1.device                   loaded active plugged   Samsung_SSD_860
  -.mount                           loaded active mounted   Root Mount
  accounts-daemon.service           loaded active running   Accounts Service
  cron.service                      loaded active running   Regular background program processing daemon

# 仅查看特定类型的 unit
$ systemctl list-units --type=service
$ systemctl list-units --type=timer
$ systemctl list-units --type=socket
$ systemctl list-units --type=mount

# 查看所有已安装的 unit 文件（包括未激活的）
$ systemctl list-unit-files
UNIT FILE                                  STATE           PRESET
proc-sys-fs-binfmt_misc.automount          static          -
snap-core22-1122.mount                     enabled         enabled
accounts-daemon.service                    enabled         enabled
apt-daily-upgrade.timer                    enabled         enabled
cron.service                               enabled         enabled

# 查看 unit 的依赖关系
$ systemctl list-dependencies nginx.service
nginx.service
● ├─system.slice
● ├─sysinit.target
● │ ├─apparmor.service
● │ ├─systemd-journald.socket
● │ └─...
● └─network.target

# 反向依赖（哪些 unit 依赖此 unit）
$ systemctl list-dependencies nginx.service --reverse

# 查看定时器
$ systemctl list-timers
NEXT                        LEFT          LAST                        PASSED  UNIT
Mon 2025-06-02 15:00:00 CST 1h 30min left Mon 2025-06-02 14:00:00 CST 30min  apt-daily.timer
Tue 2025-06-03 00:00:00 CST 10h left      Mon 2025-06-02 00:00:00 CST 14h    logrotate.timer
Tue 2025-06-03 06:15:00 CST 16h left      Mon 2025-06-02 06:15:54 CST 8h     fstrim.timer

# 切换运行级别
$ sudo systemctl isolate multi-user.target      # 切换到多用户模式（文本）
$ sudo systemctl isolate graphical.target       # 切换到图形模式

# 救援/紧急模式
$ sudo systemctl rescue                          # 救援模式（单用户，挂载文件系统）
$ sudo systemctl emergency                       # 紧急模式（最小环境，initramfs 类似）

# 关机/重启
$ sudo systemctl poweroff
$ sudo systemctl reboot
$ sudo systemctl suspend
$ sudo systemctl hibernate
```

### 9.3.3 关键 Target

| Target | 说明 | 对应 SysV runlevel |
|--------|------|:---:|
| `poweroff.target` | 关机 | 0 |
| `rescue.target` | 救援模式（单用户） | 1, S |
| `multi-user.target` | 多用户文本模式 | 3 |
| `graphical.target` | 多用户图形模式 | 5 |
| `reboot.target` | 重启 | 6 |
| `emergency.target` | 紧急 Shell | — |

```bash
# 查看当前运行级别
$ systemctl get-default
graphical.target

# 设置默认运行级别
$ sudo systemctl set-default multi-user.target
Removed "/etc/systemd/system/default.target".
Created symlink "/etc/systemd/system/default.target" → "/lib/systemd/system/multi-user.target".
```

---

## 9.4 编写 systemd Service 文件

### 9.4.1 文件位置

| 路径 | 用途 | 优先级 |
|------|------|:---:|
| `/lib/systemd/system/` | 发行版包管理器安装的默认 unit | 最低 |
| `/run/systemd/system/` | 运行时临时 unit | 中 |
| `/etc/systemd/system/` | 用户自定义 unit（覆盖默认） | 最高 |

```bash
# 查看服务文件的来源
$ systemctl show nginx.service -p FragmentPath
FragmentPath=/lib/systemd/system/nginx.service

# systemctl edit 会在 /etc/systemd/system/ 下创建覆盖文件
$ sudo systemctl edit nginx.service
# 这会创建 /etc/systemd/system/nginx.service.d/override.conf
```

### 9.4.2 Service 文件结构

```
[Unit]
Description=    # 服务描述
Documentation=  # 文档 URL
After=          # 在哪些 unit 之后启动
Before=         # 在哪些 unit 之前启动
Requires=       # 强依赖（失败则本 unit 失败）
Wants=          # 弱依赖（失败不影响本 unit）
Conflicts=      # 互斥 unit
Condition*=     # 条件检查（ConditionPathExists= 等）

[Service]
Type=           # simple / forking / oneshot / notify / idle
ExecStart=      # 启动命令（必须）
ExecStop=       # 停止命令
ExecReload=     # 重载命令
ExecStartPre=   # 启动前执行的命令
ExecStartPost=  # 启动后执行的命令
User=           # 运行用户
Group=          # 运行组
WorkingDirectory= # 工作目录
Restart=        # 重启策略
RestartSec=     # 重启延迟（秒）
Environment=    # 环境变量
EnvironmentFile= # 从文件加载环境变量
StandardOutput= # 标准输出（journal/syslog/file:path/null）
StandardError=  # 标准错误
TimeoutStartSec= # 启动超时
TimeoutStopSec=  # 停止超时
KillMode=       # control-group / process / mixed / none
LimitNOFILE=    # 文件描述符限制
PrivateTmp=     # 独立 /tmp 目录（安全）

[Install]
WantedBy=       # 被哪些 target 需要（通常是 multi-user.target）
RequiredBy=     # 被哪些 target 强依赖
Alias=          # 别名
```

### 9.4.3 Type 参数详解

| Type | 说明 | systemd 如何判断服务"已启动" |
|------|------|-----------------------------|
| **simple** | 默认。ExecStart 的进程即主进程 | 执行即视为已启动 |
| **forking** | 父进程 fork 后退出，子进程成为主进程 | 父进程退出后视为已启动（需 PIDFile） |
| **oneshot** | 一次性任务，进程退出即完成 | exec 退出后视为已启动（后续 unit 等待） |
| **notify** | 服务就绪时发送 `sd_notify()` 通知 | 收到通知后视为已启动 |
| **idle** | 类似 simple，但在所有其他 job 完成后才执行 | 执行即视为已启动 |

### 9.4.4 Restart 策略

| Restart 值 | 说明 |
|-----------|------|
| `no` | 不自动重启（默认） |
| `always` | 无论何种退出，总是重启 |
| `on-success` | 仅在退出码为 0 时重启 |
| `on-failure` | 仅在退出码非 0 或无响应时重启 |
| `on-abnormal` | 仅在信号崩溃/超时时重启 |
| `on-watchdog` | 仅在看门狗超时时重启 |

### 9.4.5 完整示例：Node.js 应用

```bash
# 假设应用位于 /opt/myapp，入口 server.js
$ sudo cat > /etc/systemd/system/myapp.service << 'EOF'
[Unit]
Description=My Node.js Web Application
Documentation=https://docs.example.com
After=network.target postgresql.service
Wants=postgresql.service

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment=NODE_ENV=production
Environment=PORT=3000
EnvironmentFile=/opt/myapp/.env
ExecStart=/usr/bin/node server.js
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
TimeoutStopSec=30
KillMode=mixed
StandardOutput=journal
StandardError=journal
SyslogIdentifier=myapp

# 安全加固
PrivateTmp=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/opt/myapp/uploads
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

# 创建应用用户
$ sudo useradd -r -s /bin/false -d /opt/myapp myapp

# 重载 systemd 配置
$ sudo systemctl daemon-reload

# 启动并设置开机自启
$ sudo systemctl enable --now myapp

# 验证
$ systemctl status myapp
$ curl http://localhost:3000
```

### 9.4.6 完整示例：Python Flask 应用

```bash
$ sudo cat > /etc/systemd/system/flask-api.service << 'EOF'
[Unit]
Description=Flask API Service
After=network.target redis.service

[Service]
Type=simple
User=flask
Group=flask
WorkingDirectory=/opt/flask-api
Environment=FLASK_ENV=production
EnvironmentFile=/opt/flask-api/.env.production
ExecStart=/opt/flask-api/venv/bin/gunicorn \
    --workers 4 \
    --bind 0.0.0.0:8000 \
    --access-logfile /var/log/flask-api/access.log \
    --error-logfile /var/log/flask-api/error.log \
    app:app
ExecReload=/bin/kill -HUP $MAINPID
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal
PrivateTmp=yes
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
EOF

# 创建用户、目录和安装依赖
$ sudo useradd -r -s /bin/false flask
$ sudo mkdir -p /opt/flask-api /var/log/flask-api
$ sudo chown -R flask:flask /opt/flask-api /var/log/flask-api

# 启用并启动
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now flask-api
```

---

## 9.5 journalctl 日志管理

systemd 使用 `journald` 统一管理所有服务的日志，日志以二进制格式存储在 `/var/log/journal/`（持久化时）。

### 9.5.1 基本用法

```bash
# 查看所有日志（最旧的在前面）
$ journalctl

# 查看最近日志
$ journalctl -n 50                     # 最近 50 条
$ journalctl -n 20 -f                  # 最近 20 条 + 持续跟踪（类似 tail -f）

# 倒序显示（最新的在前）
$ journalctl -r

# 不调用分页器
$ journalctl --no-pager
```

### 9.5.2 按 Unit 过滤

```bash
# 查看特定服务的日志
$ journalctl -u nginx.service
$ journalctl -u nginx.service -f       # 持续跟踪
$ journalctl -u nginx.service -n 100   # 最近 100 条

# 查看多个服务的日志
$ journalctl -u nginx.service -u php8.3-fpm.service

# 仅查看当前启动以来的日志（-b = --boot）
$ journalctl -u nginx.service -b

# 查看上一次启动的日志
$ journalctl -u nginx.service -b -1
```

### 9.5.3 时间过滤

```bash
# 时间段查询
$ journalctl --since "2025-06-02 10:00:00" --until "2025-06-02 12:00:00"

# 相对时间
$ journalctl --since "1 hour ago"
$ journalctl --since "2 days ago"
$ journalctl --since "30 minutes ago" --until "10 minutes ago"

# 简写
$ journalctl --since today
$ journalctl --since yesterday
```

### 9.5.4 日志级别过滤

```bash
# 按优先级过滤
$ journalctl -p err                    # 仅错误及以上
$ journalctl -p crit                   # 仅严重
$ journalctl -p warning                # 警告及以上
$ journalctl -p info                   # 信息及以上

# 优先级从高到低：
# emerg (0) → alert (1) → crit (2) → err (3) → warning (4) → notice (5) → info (6) → debug (7)

# 内核日志
$ journalctl -k
$ journalctl -k --since "1 hour ago"
```

### 9.5.5 输出格式

```bash
# JSON 输出（便于程序解析）
$ journalctl -o json-pretty -n 5

# ISO 8601 时间戳
$ journalctl -o short-iso -n 5

# 详细输出（含所有字段）
$ journalctl -o verbose -n 5

# 仅消息内容
$ journalctl -o cat -u nginx.service -n 10

# 导出为 JSON
$ journalctl -o json > /tmp/journal-export.json
```

### 9.5.6 持久化与清理

```bash
# 启用持久化（日志写入磁盘而非内存）
$ sudo mkdir -p /var/log/journal
$ sudo systemd-tmpfiles --create --prefix /var/log/journal
$ sudo systemctl restart systemd-journald

# 或修改配置文件
$ sudo cat > /etc/systemd/journald.conf << 'EOF'
[Journal]
Storage=persistent
Compress=yes
Seal=yes
SystemMaxUse=500M
SystemKeepFree=1G
RuntimeMaxUse=100M
RuntimeKeepFree=200M
MaxRetentionSec=2weeks
EOF

$ sudo systemctl restart systemd-journald

# 清理日志
$ sudo journalctl --vacuum-size=500M         # 保留最近的 500M
$ sudo journalctl --vacuum-time=2weeks       # 保留 2 周
$ sudo journalctl --vacuum-files=5           # 保留 5 个日志文件

# 查看日志占用空间
$ journalctl --disk-usage
Archived and active journals take up 384.0M in the file system.
```

---

## 9.6 定时任务

### 9.6.1 Cron 语法

```
# ┌───────── 分钟 (0 - 59)
# │ ┌───────── 小时 (0 - 23)
# │ │ ┌───────── 日 (1 - 31)
# │ │ │ ┌───────── 月 (1 - 12)
# │ │ │ │ ┌───────── 星期 (0 - 7, 0 和 7 都表示周日)
# │ │ │ │ │
# * * * * * <要执行的命令>
```

| 表达式 | 说明 |
|--------|------|
| `0 2 * * *` | 每天凌晨 2:00 |
| `*/15 * * * *` | 每 15 分钟 |
| `0 9 * * 1-5` | 工作日（周一至周五）上午 9:00 |
| `0 0 1 * *` | 每月 1 号 0:00 |
| `30 4 * * 0` | 周日凌晨 4:30 |
| `0 0,12 * * *` | 每天 0:00 和 12:00 |
| `0 */6 * * *` | 每 6 小时 |

### 9.6.2 crontab 命令

```bash
# 编辑当前用户的 crontab
$ crontab -e
# 首次执行会提示选择编辑器

# 查看当前用户的 crontab
$ crontab -l
# Edit this file to introduce tasks to be run by cron.
# ...
0 2 * * * /opt/scripts/backup.sh
*/30 * * * * /opt/scripts/health-check.sh
@reboot /opt/scripts/startup-notify.sh

# 删除当前用户的 crontab
$ crontab -r

# 以指定用户身份编辑 crontab（需 root）
$ sudo crontab -u alice -e
```

### 9.6.3 特殊时间字符串

```cron
@reboot    # 系统启动时执行
@yearly    # 每年一次（0 0 1 1 *）
@annually  # 同 @yearly
@monthly   # 每月一次（0 0 1 * *）
@weekly    # 每周一次（0 0 * * 0）
@daily     # 每天一次（0 0 * * *）
@hourly    # 每小时一次（0 * * * *）
```

### 9.6.4 系统级 Cron

```bash
# /etc/crontab — 系统级 crontab（可指定运行用户）
$ cat /etc/crontab
SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# m h dom mon dow user  command
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }
47 6    * * 7   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.weekly; }
52 6    1 * *   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.monthly; }

# /etc/cron.d/ — 放置独立 cron 任务文件
$ cat /etc/cron.d/logrotate
0 0 * * * root /usr/sbin/logrotate /etc/logrotate.conf

# /etc/cron.{hourly,daily,weekly,monthly}/ — 按周期执行的脚本目录
$ ls /etc/cron.daily/
apt-compat  dpkg  logrotate  man-db  plocate
```

---

## 9.7 systemd Timer 定时器

### 9.7.1 Timer 与 Cron 对比

| 特性 | systemd Timer | Cron |
|------|:---:|:---:|
| 日志集成 | ✅ 自动记录到 journalctl | ❌ 需手动重定向 |
| 依赖管理 | ✅ 可依赖其他 unit | ❌ |
| 精确调度 | ✅ 纳秒级 | ❌ 分钟级 |
| 错过的任务 | ✅ Persistent=yes 补执行 | ❌ 不会补执行 |
| 随机延迟 | ✅ RandomizedDelaySec | ❌ |
| CPU/内存限制 | ✅ cgroup 限制 | ❌ |
| 复杂性 | 需要两个文件（.timer + .service） | 一行 cron |

### 9.7.2 Timer 时间参数

```ini
# OnCalendar=       # 日历事件（类似 cron）
# OnBootSec=        # 启动后 N 秒执行
# OnStartupSec=     # systemd 启动后 N 秒执行
# OnUnitActiveSec=  # 对应 service 上次激活后 N 秒
# OnUnitInactiveSec=# 对应 service 上次停用后 N 秒
# Persistent=       # 是否补执行错过的任务
# RandomizedDelaySec= # 随机延迟（分散负载）
# AccuracySec=      # 定时精度（默认 1min）
```

### 9.7.3 OnCalendar 语法

```
# 格式: DayOfWeek Year-Month-Day Hour:Minute:Second
# * 表示匹配任何值
# .. 表示范围
# / 表示重复间隔
# , 表示列表

# 示例:
Mon *-*-* 02:00:00           # 每周一 2:00
*-*-01 00:00:00              # 每月 1 号 0:00
*:0/15                       # 每 15 分钟
Mon..Fri *-*-* 09:00:00      # 工作日 9:00
*-*-01,15 03:00:00           # 每月 1 号和 15 号 3:00
```

### 9.7.4 完整示例：每 30 分钟备份数据库

**步骤 1：创建 service 文件**

```bash
$ sudo cat > /etc/systemd/system/db-backup.service << 'EOF'
[Unit]
Description=Database Backup Service
After=network.target mysql.service

[Service]
Type=oneshot
User=backup
Group=backup
ExecStart=/opt/scripts/db-backup.sh
StandardOutput=journal
StandardError=journal
PrivateTmp=yes

# 安全加固
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/backup/db
NoNewPrivileges=yes
EOF
```

**步骤 2：创建备份脚本**

```bash
$ sudo cat > /opt/scripts/db-backup.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail

BACKUP_DIR="/backup/db"
DB_NAME="myapp"
RETENTION_DAYS=7
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/${DB_NAME}-${TIMESTAMP}.sql.gz"

mkdir -p "$BACKUP_DIR"

# 执行备份
mysqldump --defaults-extra-file=/etc/mysql/backup.cnf \
          --single-transaction --routines --triggers \
          "$DB_NAME" | gzip > "$BACKUP_FILE"

# 验证备份
if [[ -s "$BACKUP_FILE" ]]; then
    echo "备份成功: $BACKUP_FILE ($(du -h "$BACKUP_FILE" | cut -f1))"
else
    echo "备份失败: 文件为空" >&2
    exit 1
fi

# 清理旧备份
find "$BACKUP_DIR" -name "${DB_NAME}-*.sql.gz" -mtime +"$RETENTION_DAYS" -delete
echo "清理了 ${RETENTION_DAYS} 天前的旧备份"
SCRIPT

$ sudo chmod +x /opt/scripts/db-backup.sh
```

**步骤 3：创建 timer 文件**

```bash
$ sudo cat > /etc/systemd/system/db-backup.timer << 'EOF'
[Unit]
Description=Database Backup Timer (every 30 minutes)
Requires=db-backup.service

[Timer]
OnCalendar=*:0/30
Persistent=yes
AccuracySec=1s

[Install]
WantedBy=timers.target
EOF
```

**步骤 4：启用并启动定时器**

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now db-backup.timer

# 查看定时器状态
$ systemctl status db-backup.timer
● db-backup.timer - Database Backup Timer (every 30 minutes)
     Loaded: loaded (/etc/systemd/system/db-backup.timer; enabled; preset: enabled)
     Active: active (waiting) since Mon 2025-06-02 10:00:00 CST

$ systemctl list-timers db-backup.timer
NEXT                        LEFT          LAST  PASSED  UNIT
Mon 2025-06-02 10:30:00 CST 12min left    n/a   n/a     db-backup.timer

# 手动触发备份
$ sudo systemctl start db-backup.service
$ journalctl -u db-backup.service -n 10
```

---

## 9.8 实践练习

### 练习 1：systemctl 服务管理
1. 列出系统中所有正在运行的 service 类型 unit
2. 查看 `sshd.service` 的完整状态
3. 查看 `sshd.service` 的依赖树
4. 临时停止 `sshd.service`，确认后重启它
5. 使用 `systemctl list-timers` 查看所有定时器

### 练习 2：编写自定义 Service
1. 编写一个简单的 bash 脚本 `hello.sh`：每秒输出一行 "Hello from systemd!"，共运行 60 秒
2. 创建一个 `hello.service` 来运行这个脚本
3. 使用 `Type=simple` 配置
4. 启动并查看 `systemctl status` 和 `journalctl -u hello.service` 确认日志

### 练习 3：Restart 策略实践
1. 创建一个 `restart-demo.sh` 脚本：第 5 秒时 `exit 1`
2. 创建对应的 service，使用 `Restart=on-failure` + `RestartSec=3`
3. 启动后观察服务是否自动重启
4. 统计 30 秒内重启了多少次

### 练习 4：journalctl 日志分析
1. 查看当前启动以来的所有 ERR 级别日志
2. 查看最近 30 分钟的 SSH 服务日志
3. 以 JSON 格式导出 nginx（或其他服务）的最近 20 条日志
4. 检查 journal 磁盘占用，清理至 200MB

### 练习 5：systemd Timer 定时任务
1. 编写一个磁盘使用率检查脚本（df -h 输出到日志）
2. 创建对应的 service 和 timer 文件
3. 配置为每 15 分钟执行一次
4. 启用 timer 并验证 `systemctl list-timers`

### 练习 6：Cron 对比练习
1. 在 crontab 中设置一个每分钟执行的任务：`echo "$(date) cron task" >> /tmp/cron-test.log`
2. 用 `tail -f /tmp/cron-test.log` 监控
3. 用 systemd timer 实现同样的功能
4. 对比两者的日志输出方式和调试便利性

---

> **📝 章节小结**  
> 本章全面讲解了 systemd 体系架构——从服务管理（systemctl）、Service 文件编写、日志系统（journalctl），到完整的定时任务方案（cron 与 systemd timer）。掌握这些知识后，你将能够将任何应用可靠地转化为系统服务，建立完善的日志管理与自动化调度体系。
