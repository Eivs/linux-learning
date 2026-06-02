# 第 11 章：Linux 系统安全

## 目录

1. [安全基本原则](#1-安全基本原则)
2. [系统更新策略](#2-系统更新策略)
3. [用户安全](#3-用户安全)
4. [文件权限安全](#4-文件权限安全)
5. [AppArmor 强制访问控制](#5-apparmor-强制访问控制)
6. [防火墙配置](#6-防火墙配置)
7. [fail2ban 入侵防御](#7-fail2ban-入侵防御)
8. [日志审计](#8-日志审计)
9. [文件完整性检查](#9-文件完整性检查)
10. [文件加密](#10-文件加密)
11. [Lynis 安全审计](#11-lynis-安全审计)
12. [实践练习](#12-实践练习)

---

## 1. 安全基本原则

### 1.1 最小权限原则（Principle of Least Privilege）

> 每个用户、进程、服务只应被授予完成其任务所必需的**最小**权限，不多不少。

在实际操作中意味着：

- **不用 root 做日常操作**：使用普通用户 + `sudo` 提权
- **服务运行在专用用户下**：如 `www-data` 运行 Nginx，而不是 root
- **文件权限尽量收紧**：默认 640（文件）/ 750（目录），而非 777

```bash
# 检查当前用户
whoami

# 查看 sudo 权限
sudo -l

# 示例：创建一个只能运行特定命令的 sudo 规则
# /etc/sudoers.d/backup-operator
# backup_user ALL=(root) NOPASSWD: /usr/bin/rsync
```

### 1.2 纵深防御（Defense in Depth）

> 不要依赖单层防护。多层防护即使某一层被突破，后续层次仍可阻挡攻击。

```mermaid
graph TD
    A[互联网流量] --> B[网络防火墙 ufw/iptables]
    B --> C[fail2ban 入侵检测]
    C --> D[SSH 密钥认证]
    D --> E[AppArmor 应用隔离]
    E --> F[文件权限 DAC]
    F --> G[日志审计 + 告警]
    G --> H[应用服务]
    
    style B fill:#f9f,stroke:#333
    style C fill:#f9f,stroke:#333
    style D fill:#f9f,stroke:#333
    style E fill:#f9f,stroke:#333
    style F fill:#f9f,stroke:#333
    style G fill:#f9f,stroke:#333
```

## 2. 系统更新策略

### 2.1 手动更新

```bash
# 更新软件包列表
sudo apt update

# 列出可升级的包
apt list --upgradable

# 升级所有包
sudo apt upgrade -y

# 完整升级（可移除旧包）
sudo apt full-upgrade -y

# 清理不再需要的依赖
sudo apt autoremove --purge -y
sudo apt autoclean
```

### 2.2 无人值守自动安全更新

Ubuntu 提供了 `unattended-upgrades` 软件包，可自动安装安全更新。

```bash
# 安装
sudo apt install unattended-upgrades -y

# 启用自动更新
sudo dpkg-reconfigure -plow unattended-upgrades
# 在交互界面中选择 "Yes"
```

**核心配置文件** `/etc/apt/apt.conf.d/50unattended-upgrades`：

```bash
# 查看并编辑配置
sudo vim /etc/apt/apt.conf.d/50unattended-upgrades
```

关键配置段：

```
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}";
    "${distro_id}:${distro_codename}-security";
    "${distro_id}ESMApps:${distro_codename}-apps-security";
    "${distro_id}ESM:${distro_codename}-infra-security";
};

// 邮件通知
Unattended-Upgrade::Mail "admin@example.com";

// 自动重启（仅当需要时）
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:00";

// 移除不再使用的依赖
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";
```

**定时器配置文件** `/etc/apt/apt.conf.d/20auto-upgrades`：

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
APT::Periodic::Unattended-Upgrade "1";
```

```bash
# 查看自动更新日志
sudo cat /var/log/unattended-upgrades/unattended-upgrades.log

# 模拟运行（查看会做什么但不实际执行）
sudo unattended-upgrade --dry-run --debug
```

### 2.3 Ubuntu Pro 免费安全补丁

Ubuntu Pro 为个人用户提供最多 5 台机器免费 ESM（Extended Security Maintenance）。

```bash
# 安装 Ubuntu Pro 客户端
sudo apt install ubuntu-advantage-tools -y

# 查看 Pro 状态
pro status

# 免费注册（需 Ubuntu One 账户）
sudo pro attach

# 启用 ESM 服务
sudo pro enable esm-infra
sudo pro enable esm-apps
```

## 3. 用户安全

### 3.1 强密码策略（pam_pwquality）

```bash
# 安装密码质量模块
sudo apt install libpam-pwquality -y
```

编辑 `/etc/security/pwquality.conf`：

```ini
# 最小密码长度
minlen = 12
# 最少数字字符数
dcredit = -1
# 最少大写字符数
ucredit = -1
# 最少小写字符数
lcredit = -1
# 最少特殊字符数
ocredit = -1
# 拒绝包含用户名的密码
reject_username = 1
# 最多连续相同字符
maxrepeat = 3
# 新密码与旧密码不同字符数
difok = 5
# 字典检查
dictcheck = 1
```

启用 PAM 模块（编辑 `/etc/pam.d/common-password`）：

```
password requisite pam_pwquality.so retry=3
```

```bash
# 测试：尝试为用户设置弱密码
sudo passwd testuser
# 会看到密码质量提示
```

### 3.2 账户锁定策略（faillock）

```bash
# 编辑 /etc/security/faillock.conf
sudo vim /etc/security/faillock.conf
```

关键配置：

```ini
# 最大连续失败次数
deny = 5
# 锁定时间（秒，设为 -1 则永久锁定直到管理员手动解锁）
unlock_time = 600
# 失败计数器重置时间
fail_interval = 900
```

在 `/etc/pam.d/common-auth` 中启用：

```
auth required pam_faillock.so preauth silent audit deny=5 unlock_time=600
auth [default=die] pam_faillock.so authfail audit deny=5 unlock_time=600
auth sufficient pam_faillock.so authsucc audit deny=5 unlock_time=600
```

```bash
# 查看用户失败登录记录
sudo faillock --user username

# 手动解锁用户
sudo faillock --user username --reset
```

### 3.3 SSH 加固

SSH 是 Linux 服务器最常被攻击的入口，建议按以下方式加固。

编辑 `/etc/ssh/sshd_config`：

```bash
# 备份原配置
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

sudo vim /etc/ssh/sshd_config
```

推荐安全配置：

```ini
# === 禁止 root 直接登录 ===
PermitRootLogin no

# === 只允许特定用户登录 ===
AllowUsers alice bob

# === 禁用密码认证，只使用密钥 ===
PasswordAuthentication no
PubkeyAuthentication yes

# === 更改默认端口（可选，安全通过隐蔽性） ===
Port 2222

# === 禁用空密码 ===
PermitEmptyPasswords no

# === 限制认证尝试次数 ===
MaxAuthTries 3

# === 客户端保活（防止僵死连接） ===
ClientAliveInterval 300
ClientAliveCountMax 2

# === 禁用 X11 转发（除非需要） ===
X11Forwarding no

# === 协议版本 ===
Protocol 2

# === 登录宽限期 ===
LoginGraceTime 30

# === 严格模式 ===
StrictModes yes
```

```bash
# 检查配置文件语法
sudo sshd -t

# 重启 SSH 服务
sudo systemctl restart sshd

# 验证 SSH 配置
sudo sshd -T | grep -E "permitrootlogin|passwordauth|port"
```

### 3.4 sudo 审计

```bash
# 查看最近的 sudo 使用记录
sudo cat /var/log/auth.log | grep sudo | tail -30

# 查看 sudo 会话日志（如果启用了 sudo-io）
sudo grep "COMMAND" /var/log/auth.log | tail -20

# 查看特定用户的操作
sudo grep "username" /var/log/auth.log | grep COMMAND

# 常见 sudo 审计命令
sudo journalctl -u sudo 2>/dev/null || sudo cat /var/log/syslog | grep sudo
```

## 4. 文件权限安全

### 4.1 查找无主文件

```bash
# 查找没有所有者的文件（可能属于已删除用户）
sudo find / -nouser -o -nogroup 2>/dev/null

# 查看详细信息
sudo find / -nouser -o -nogroup -exec ls -l {} \; 2>/dev/null
```

### 4.2 全局可写文件审计

```bash
# 查找全局可写文件（权限 777、666 等）
sudo find / -type f -perm -2 -ls 2>/dev/null

# 查找全局可写目录
sudo find / -type d -perm -2 -ls 2>/dev/null

# 只查关键目录
sudo find /etc /var /home -type f -perm -o+w -ls 2>/dev/null
```

### 4.3 SUID/SGID 文件审计

SUID 文件以文件所有者权限运行（通常是 root），是常见提权攻击面。

```bash
# 查找所有 SUID 文件
sudo find / -perm -4000 -type f -ls 2>/dev/null

# 查找所有 SGID 文件
sudo find / -perm -2000 -type f -ls 2>/dev/null

# 查找同时有 SUID 和 SGID 的文件
sudo find / -perm -6000 -type f -ls 2>/dev/null

# 对比变化：创建基线
sudo find / -perm -4000 -type f 2>/dev/null > /tmp/suid-baseline.txt
# 定期检查是否有新的 SUID 文件出现
sudo find / -perm -4000 -type f 2>/dev/null > /tmp/suid-current.txt
diff /tmp/suid-baseline.txt /tmp/suid-current.txt
```

### 4.4 文件系统挂载安全

编辑 `/etc/fstab` 添加安全挂载选项：

```
# 为 /tmp 添加 noexec（禁止执行）、nosuid（禁止 SUID）、nodev
tmpfs /tmp tmpfs defaults,noexec,nosuid,nodev 0 0

# 为 /home 添加 nosuid
/dev/sda3 /home ext4 defaults,nosuid,nodev 1 2
```

## 5. AppArmor 强制访问控制

### 5.1 AppArmor vs SELinux

| 特性 | AppArmor | SELinux |
|------|----------|---------|
| 难度 | 简单，基于路径 | 复杂，基于标签 |
| 配置 | `/etc/apparmor.d/` 文本文件 | 策略二进制 + 标签 |
| 粒度 | 进程 → 路径权限 | 类型强制（TE）+ MLS/MCS |
| Ubuntu | **默认启用** | 不推荐（可能冲突） |
| 适用场景 | 中小规模，快速部署 | 大规模企业，极高安全要求 |

**建议**：Ubuntu 系统使用 AppArmor，不要与 SELinux 同时启用。

### 5.2 查看 AppArmor 状态

```bash
# 查看状态
sudo aa-status

# 查看加载的配置文件
sudo aa-status | grep "profiles are loaded"

# 列出处于 enforce 模式的配置
sudo aa-status | grep "processes are in enforce mode"

# 列出处于 complain 模式的配置
sudo aa-status | grep "complain mode"
```

### 5.3 配置文件结构

AppArmor 配置文件位于 `/etc/apparmor.d/`。

以 `/etc/apparmor.d/usr.bin.nginx` 为例：

```
#include <tunables/global>

/usr/sbin/nginx {
  #include <abstractions/base>
  #include <abstractions/nameservice>

  capability net_bind_service,
  capability setgid,
  capability setuid,

  /etc/nginx/** r,
  /var/log/nginx/* w,
  /var/www/** r,
  /run/nginx.pid w,
  /run/nginx/* w,
}
```

### 5.4 模式切换命令

```bash
# 将配置文件设为强制模式（Enforce）
sudo aa-enforce /etc/apparmor.d/usr.bin.nginx

# 将配置文件设为学习/抱怨模式（Complain）
sudo aa-complain /etc/apparmor.d/usr.bin.nginx

# 完全禁用某个配置
sudo aa-disable /etc/apparmor.d/usr.bin.nginx

# 重新加载所有配置
sudo systemctl reload apparmor

# 生成配置文件的工具
sudo apt install apparmor-utils -y
sudo aa-genprof /usr/sbin/nginx   # 基于行为生成配置
sudo aa-logprof                    # 基于审计日志更新配置
```

## 6. 防火墙配置

### 6.1 iptables 基础

iptables 使用**表（tables）**和**链（chains）**来组织规则。

```mermaid
graph LR
    subgraph 数据包流向
        A[网卡入口] --> B[PREROUTING<br/>raw/mangle/nat]
        B --> C{路由判断}
        C -->|本机流量| D[INPUT<br/>mangle/filter]
        C -->|转发流量| E[FORWARD<br/>mangle/filter]
        E --> F[POSTROUTING<br/>mangle/nat]
        D --> G[本地进程]
        G --> H[OUTPUT<br/>raw/mangle/nat/filter]
        H --> F
        F --> I[网卡出口]
    end

    style B fill:#e1f5fe
    style D fill:#c8e6c9
    style E fill:#fff9c4
    style F fill:#f3e5f5
    style H fill:#ffccbc
```

**四表五链**：

| 表 | 功能 | 包含的链 |
|----|------|---------|
| raw | 连接跟踪豁免 | PREROUTING, OUTPUT |
| mangle | 修改数据包头 | PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING |
| nat | 网络地址转换 | PREROUTING, INPUT, OUTPUT, POSTROUTING |
| filter | 包过滤（默认表） | INPUT, FORWARD, OUTPUT |

### 6.2 iptables 基础命令

```bash
# 查看所有规则
sudo iptables -L -v -n

# 查看 NAT 表规则
sudo iptables -t nat -L -v -n

# 清空所有规则
sudo iptables -F
sudo iptables -t nat -F

# 设置默认策略
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# 允许回环接口
sudo iptables -A INPUT -i lo -j ACCEPT

# 允许已建立/相关连接
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许 SSH（22 端口）
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 允许 HTTP/HTTPS
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT

# 允许特定 IP 访问 SSH
sudo iptables -A INPUT -p tcp -s 192.168.1.0/24 --dport 22 -j ACCEPT

# 拒绝来自特定 IP 的流量
sudo iptables -A INPUT -s 10.0.0.5 -j DROP

# 保存规则（安装 iptables-persistent）
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

### 6.3 ufw（Ubuntu 防火墙）

ufw 是 iptables 的友好前端，适合日常使用。

```bash
# 安装 ufw
sudo apt install ufw -y

# 查看状态
sudo ufw status verbose

# 默认策略
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Web 服务器规则集
sudo ufw allow 22/tcp           # SSH
sudo ufw allow 80/tcp           # HTTP
sudo ufw allow 443/tcp          # HTTPS

# SSH 白名单限制
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp

# 限制 SSH 连接速率（防暴力破解）
sudo ufw limit 22/tcp

# 删除规则
sudo ufw status numbered
sudo ufw delete 3

# 启用/禁用
sudo ufw enable
sudo ufw disable

# 查看规则编号
sudo ufw status numbered

# 日志
sudo ufw logging on
sudo ufw logging medium    # low/medium/high/full
sudo tail -f /var/log/ufw.log
```

**实战：Web 服务器 ufw 规则集**

```bash
# 重置为默认
sudo ufw reset

# 默认拒绝入站，允许出站
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 只开放必要端口
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'

# 限制 SSH（防止暴力破解）
sudo ufw limit 22/tcp

# 如果使用监控面板，按需开放
# sudo ufw allow from 10.0.0.0/8 to any port 9090 proto tcp

# 启用
sudo ufw enable
sudo ufw status verbose
```

## 7. fail2ban 入侵防御

### 7.1 安装与基础配置

```bash
# 安装
sudo apt install fail2ban -y

# 创建本地配置文件（优先于默认配置）
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

### 7.2 配置 jail.local

编辑 `/etc/fail2ban/jail.local`：

```ini
[DEFAULT]
# 封禁时间（秒）：3600 = 1 小时，-1 = 永久
bantime = 3600

# 查找时间窗口（秒）：在此时间内累积失败次数
findtime = 600

# 最大失败次数
maxretry = 5

# 忽略的 IP（自己的可信网络）
ignoreip = 127.0.0.1/8 192.168.1.0/24

# 封禁动作
banaction = ufw
# 或者 banaction = iptables-multiport

# 邮件通知
destemail = admin@example.com
sender = fail2ban@example.com
action = %(action_mwl)s

[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3

[nginx-http-auth]
enabled = true
filter = nginx-http-auth
port = http,https
logpath = /var/log/nginx/error.log

[nginx-botsearch]
enabled = true
filter = nginx-botsearch
port = http,https
logpath = /var/log/nginx/access.log
maxretry = 2
```

### 7.3 自定义 filter

创建 `/etc/fail2ban/filter.d/my-app.conf`：

```ini
[Definition]
failregex = ^<HOST> .* "POST /login HTTP/.*" 401
            ^<HOST> .* authentication failure.*$
ignoreregex =
```

在 `jail.local` 中启用：

```ini
[my-app]
enabled = true
filter = my-app
port = 80,443
logpath = /var/log/myapp/access.log
maxretry = 5
```

### 7.4 fail2ban 管理命令

```bash
# 启动/重启
sudo systemctl restart fail2ban

# 查看状态
sudo fail2ban-client status

# 查看特定 jail 状态
sudo fail2ban-client status sshd

# 手动封禁 IP
sudo fail2ban-client set sshd banip 1.2.3.4

# 手动解封 IP
sudo fail2ban-client set sshd unbanip 1.2.3.4

# 查看日志
sudo tail -f /var/log/fail2ban.log

# 查看被封禁 IP 的 iptables 规则
sudo iptables -L f2b-sshd -n
```

## 8. 日志审计

### 8.1 rsyslog 基础

```bash
# 查看 rsyslog 状态
sudo systemctl status rsyslog

# 主要日志文件位置
/var/log/syslog       # 通用系统日志
/var/log/auth.log     # 认证日志（登录、sudo 等）
/var/log/kern.log     # 内核日志
/var/log/dmesg        # 启动时的内核消息
/var/log/dpkg.log     # 软件包管理日志

# 实时查看认证日志
sudo tail -f /var/log/auth.log

# 搜索特定用户的登录记录
sudo grep "session opened" /var/log/auth.log
```

rsyslog 配置文件 `/etc/rsyslog.conf` 和 `/etc/rsyslog.d/`：

```bash
# 示例：将特定设施的日志写入单独文件
# 在 /etc/rsyslog.d/50-custom.conf 中添加：
# local0.*    /var/log/myapp.log
```

### 8.2 auditd 审计守护进程

```bash
# 安装
sudo apt install auditd -y

# 启动并启用
sudo systemctl enable --now auditd

# 查看审计规则
sudo auditctl -l

# 添加临时规则（重启后失效）
sudo auditctl -w /etc/passwd -p rwa -k passwd_changes
sudo auditctl -w /etc/shadow -p rwa -k shadow_changes

# 添加永久规则（写入 /etc/audit/rules.d/audit.rules）
sudo vim /etc/audit/rules.d/audit.rules
```

添加永久审计规则示例：

```
# 监控敏感文件
-w /etc/passwd -p rwa -k identity
-w /etc/shadow -p rwa -k identity
-w /etc/sudoers -p rwa -k sudoers
-w /etc/ssh/sshd_config -p rwa -k sshd_config

# 监控系统调用
-a always,exit -F arch=b64 -S execve -k exec
```

```bash
# 重新加载规则
sudo augenrules --load

# 查询审计日志
sudo ausearch -k identity                    # 按 key 查询
sudo ausearch -m USER_LOGIN                  # 按消息类型
sudo ausearch -ts today                      # 今天的事件
sudo ausearch -f /etc/passwd                 # 按文件
sudo ausearch -ui 1000                       # 按用户 ID

# 生成审计报告
sudo aureport --login                        # 登录报告
sudo aureport --file                         # 文件访问报告
sudo aureport --summary                      # 摘要报告
```

### 8.3 logwatch 日志汇总

```bash
# 安装
sudo apt install logwatch -y

# 手动生成报告
sudo logwatch --detail High --range Today

# 发送邮件报告
sudo logwatch --detail High --mailto admin@example.com --range Today

# 配置 /etc/cron.daily/00logwatch 可以每日自动发送

# 自定义配置 /etc/logwatch/conf/logwatch.conf
# Detail = High
# MailTo = admin@example.com
# Range = yesterday
```

## 9. 文件完整性检查（AIDE）

```bash
# 安装 AIDE
sudo apt install aide -y

# 初始化数据库（首次使用）
sudo aideinit
# 这会创建 /var/lib/aide/aide.db.new

# 将新数据库设为基准数据库
sudo cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# 执行完整性检查
sudo aide --check
# 或使用包装脚本
sudo aide.wrapper --check

# 更新数据库（在系统合法变更后）
sudo aide --update
sudo cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```

配置文件 `/etc/aide/aide.conf` 包含监控规则，可自定义要监控的目录和属性。

## 10. 文件加密

### 10.1 GPG 加密

```bash
# 安装
sudo apt install gnupg -y

# 生成密钥对
gpg --full-generate-key
# 选择 RSA and RSA, 4096 bits, 设置过期时间, 输入姓名和邮箱

# 列出密钥
gpg --list-keys
gpg --list-secret-keys

# 导出公钥
gpg --export -a "Your Name" > public.key

# 加密文件
gpg -e -r "recipient@example.com" secret.txt
# 生成 secret.txt.gpg

# 解密文件
gpg -d secret.txt.gpg > secret.txt

# 对称加密（用密码而非公钥）
gpg -c secret.txt
# 输入密码，生成 secret.txt.gpg

# 解密对称加密
gpg -d secret.txt.gpg
```

### 10.2 OpenSSL 基础

```bash
# 对称加密
openssl enc -aes-256-cbc -salt -in plain.txt -out encrypted.enc
# 解密
openssl enc -d -aes-256-cbc -in encrypted.enc -out decrypted.txt

# 生成随机密码
openssl rand -base64 32

# 文件哈希（校验完整性）
openssl dgst -sha256 file.txt
sha256sum file.txt

# 生成自签名证书（测试用）
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# 检查证书信息
openssl x509 -in cert.pem -text -noout

# 检查 SSL/TLS 连接
openssl s_client -connect example.com:443 -servername example.com
```

## 11. Lynis 安全审计

```bash
# 安装
sudo apt install lynis -y

# 或从官方仓库获取最新版
# sudo curl -fsSL https://packages.cisofy.com/keys/cisofy-software-public.key | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/cisofy.gpg
# echo "deb https://packages.cisofy.com/community/lynis/deb/ stable main" | sudo tee /etc/apt/sources.list.d/cisofy-lynis.list
# sudo apt update && sudo apt install lynis

# 运行完整系统审计
sudo lynis audit system

# 只检查特定类别
sudo lynis audit system --tests-from-group malware,authentication,networking

# 查看审计报告
sudo cat /var/log/lynis-report.dat

# 查看建议（Warnings 和 Suggestions）
sudo lynis show details

# 检查 Lynis 建议后逐步修复
# 报告末尾的 Suggestions 部分会给出具体建议编号，可逐一对照修复
```

## 12. 实践练习

### 练习 1：SSH 加固实操

1. 备份 SSH 配置：`sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`
2. 修改 sshd_config：
   - 禁用 root 登录
   - 禁用密码认证
   - 限制 AllowUsers
3. 检查语法：`sudo sshd -t`
4. 重启服务：`sudo systemctl restart sshd`
5. 新建终端验证连接

### 练习 2：ufw 防火墙配置

1. 启用 ufw 并将默认策略设为 deny incoming
2. 只允许 SSH（端口 22）和 HTTP/HTTPS
3. 对 SSH 使用 limit 规则
4. 验证：`sudo ufw status verbose`

### 练习 3：fail2ban 实战

1. 安装 fail2ban 并创建 `/etc/fail2ban/jail.local`
2. 配置 SSH jail：bantime=600, maxretry=3
3. 重启 fail2ban：`sudo systemctl restart fail2ban`
4. 故意用错误密码 SSH 登录 3 次以上
5. 检查：`sudo fail2ban-client status sshd`，确认 IP 被 ban

### 练习 4：文件权限审计

1. 查找系统中所有 SUID 文件：`sudo find / -perm -4000 -type f 2>/dev/null`
2. 查找全局可写文件：`sudo find /tmp /var -type f -perm -o+w 2>/dev/null`
3. 查找无主文件：`sudo find / -nouser -o -nogroup 2>/dev/null`
4. 分析输出，判断哪些是不正常的

### 练习 5：Lynis 安全审计

1. 安装并运行：`sudo lynis audit system`
2. 阅读报告中的 Warnings 和 Suggestions
3. 选择 3 条建议进行修复
4. 再次运行 Lynis 验证修复效果

### 练习 6：AIDE 完整性检查

1. 安装并初始化 AIDE 数据库
2. 在 `/etc` 下创建/修改一个测试文件
3. 运行 `sudo aide --check` 观察变化
4. 理解 AIDE 如何检测文件变更

---

**安全不是一次性配置，而是一个持续的过程。** 建议每周查看安全日志、每月运行 Lynis 审计、持续关注安全公告并应用更新。
