# 第 8 章：Linux 网络管理

> **目标读者**：系统管理员、DevOps 工程师  
> **环境要求**：Ubuntu 24.04 LTS (Noble Numbat)  
> **预计学习时间**：8-10 小时  

---

## 8.1 网络基础理论

### 8.1.1 TCP/IP 四层模型

```mermaid
graph TB
    subgraph "TCP/IP 四层模型"
        A["应用层<br/>HTTP/FTP/SSH/DNS/DHCP/SMTP"]
        B["传输层<br/>TCP/UDP"]
        C["网络层<br/>IP/ICMP/ARP"]
        D["网络接口层<br/>Ethernet/Wi-Fi"]
    end
    A -->|"数据段 Segment"| B
    B -->|"数据包 Packet"| C
    C -->|"数据帧 Frame"| D
    D -->|"比特流 Bits"| E["物理介质"]
```

### 8.1.2 封装与解封装

```mermaid
graph LR
    subgraph "发送端（封装）"
        A1["应用数据"] -->|"+TCP头"| A2["TCP段"]
        A2 -->|"+IP头"| A3["IP包"]
        A3 -->|"+MAC头+尾"| A4["以太网帧"]
    end
    subgraph "接收端（解封装）"
        B1["以太网帧"] -->|"-MAC头尾"| B2["IP包"]
        B2 -->|"-IP头"| B3["TCP段"]
        B3 -->|"-TCP头"| B4["应用数据"]
    end
    A4 -->|"物理传输"| B1
```

### 8.1.3 常见端口号

| 端口 | 协议 | 服务 | 说明 |
|:---:|------|------|------|
| 20,21 | TCP | FTP | 文件传输（21 控制，20 数据） |
| 22 | TCP | SSH | 安全 Shell |
| 23 | TCP | Telnet | 远程终端（不安全，已淘汰） |
| 25 | TCP | SMTP | 简单邮件传输 |
| 53 | TCP/UDP | DNS | 域名解析 |
| 67,68 | UDP | DHCP | 动态主机配置 |
| 80 | TCP | HTTP | Web 服务 |
| 110 | TCP | POP3 | 邮件接收 |
| 123 | UDP | NTP | 网络时间协议 |
| 143 | TCP | IMAP | 邮件访问 |
| 443 | TCP | HTTPS | 安全 Web |
| 465 | TCP | SMTPS | 安全邮件传输 |
| 993 | TCP | IMAPS | 安全 IMAP |
| 3306 | TCP | MySQL | MySQL 数据库 |
| 5432 | TCP | PostgreSQL | PostgreSQL 数据库 |
| 6379 | TCP | Redis | Redis 缓存 |
| 27017 | TCP | MongoDB | MongoDB 数据库 |

```bash
# 查看常用端口映射
$ cat /etc/services | head -20
# 或查询特定服务
$ grep "^http " /etc/services
http  80/tcp  www www-http    # WorldWideWeb HTTP
http  80/udp  www www-http    # HyperText Transfer Protocol
```

---

## 8.2 TCP 三次握手与四次挥手

### 8.2.1 三次握手（建立连接）

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Server as 服务器

    Note over Client,Server: —— 三次握手 ————
    Client->>Server: SYN=1, seq=x<br/>【SYN_SENT】
    Note right of Client: SYN_SENT
    Server-->>Client: SYN=1, ACK=1, seq=y, ack=x+1<br/>【SYN_RCVD】
    Note left of Server: SYN_RCVD
    Client->>Server: ACK=1, seq=x+1, ack=y+1<br/>【ESTABLISHED】
    Note over Client,Server: 连接已建立（双方 ESTABLISHED）
```

- **第一次**：客户端发送 SYN，请求建立连接
- **第二次**：服务器回复 SYN+ACK，确认收到并请求反向连接
- **第三次**：客户端发送 ACK，确认双方连接

### 8.2.2 四次挥手（断开连接）

```mermaid
sequenceDiagram
    participant Client as 主动关闭方
    participant Server as 被动关闭方

    Note over Client,Server: —— 四次挥手 ————
    Client->>Server: FIN=1, seq=u<br/>【FIN_WAIT_1】
    Server-->>Client: ACK=1, ack=u+1, seq=v<br/>【CLOSE_WAIT / FIN_WAIT_2】
    Note over Server: 可能还在发送剩余数据...
    Server->>Client: FIN=1, ACK=1, seq=w, ack=u+1<br/>【LAST_ACK】
    Client-->>Server: ACK=1, seq=u+1, ack=w+1<br/>【TIME_WAIT → CLOSED】
    Note over Client: TIME_WAIT (2MSL ~ 60s)
```

- **TIME_WAIT**：主动关闭方等待 2MSL（Maximum Segment Lifetime，约 60 秒），确保最后的 ACK 能到达

---

## 8.3 网络接口管理

### 8.3.1 接口命名规则

```bash
# 现代 systemd 命名规则
# eno1  : 板载设备（o=onboard）
# ens3  : PCI 插槽设备（s=slot）
# enp0s3: 物理位置（p=bus, s=slot）
# eth0  : 传统内核命名（已逐步淘汰）
# wlan0 : 无线接口
# wlp2s0: 无线接口（PCI 位置）

# 查看所有网络接口
$ ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:3a:2b:1c brd ff:ff:ff:ff:ff:ff
    altname enp2s1

# 仅显示接口名和状态
$ ip -brief link show
lo      UNKNOWN      00:00:00:00:00:00  <LOOPBACK,UP,LOWER_UP>
ens33   UP           00:0c:29:3a:2b:1c  <BROADCAST,MULTICAST,UP,LOWER_UP>
```

### 8.3.2 IP 地址管理

```bash
# 查看所有 IP 地址
$ ip -brief addr show
lo      UNKNOWN  127.0.0.1/8 ::1/128
ens33   UP       192.168.1.100/24 fe80::20c:29ff:fe3a:2b1c/64

# 查看详细信息
$ ip addr show ens33
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 00:0c:29:3a:2b:1c brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.100/24 brd 192.168.1.255 scope global dynamic noprefixroute ens33
       valid_lft 86140sec preferred_lft 86140sec
    inet6 fe80::20c:29ff:fe3a:2b1c/64 scope link noprefixroute
       valid_lft forever preferred_lft forever

# 临时添加 IP（重启后消失）
$ sudo ip addr add 192.168.1.200/24 dev ens33

# 删除 IP
$ sudo ip addr del 192.168.1.200/24 dev ens33

# 刷新接口上所有 IP
$ sudo ip addr flush dev ens33

# 启用/禁用接口
$ sudo ip link set ens33 down
$ sudo ip link set ens33 up
```

### 8.3.3 DHCP 获取 IP

```bash
# 通过 DHCP 获取 IP（临时）
$ sudo dhclient ens33

# 释放 DHCP 租约
$ sudo dhclient -r ens33

# 查看 DHCP 租约信息
$ cat /var/lib/dhcp/dhclient.leases
lease {
  interface "ens33";
  fixed-address 192.168.1.100;
  option subnet-mask 255.255.255.0;
  option routers 192.168.1.1;
  option dhcp-lease-time 86400;
  option dhcp-server-identifier 192.168.1.1;
  renew 1 2025/06/02 14:00:00;
  rebind 1 2025/06/02 23:00:00;
  expire 2 2025/06/03 02:00:00;
}
```

---

## 8.4 Netplan 配置（Ubuntu 24.04）

Ubuntu 24.04 使用 Netplan 管理系统网络配置。配置文件位于 `/etc/netplan/`。

```bash
# 查看当前 Netplan 配置
$ ls /etc/netplan/
00-installer-config.yaml

$ cat /etc/netplan/00-installer-config.yaml
```

### 8.4.1 静态 IP 配置示例

```yaml
# /etc/netplan/01-static-ip.yaml
network:
  version: 2
  renderer: networkd         # networkd 或 NetworkManager
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
        - to: 10.0.0.0/8
          via: 192.168.1.254
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
        search:
          - example.com
          - internal.example.com
```

### 8.4.2 多接口配置

```yaml
# /etc/netplan/02-dual-nic.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
    ens34:
      dhcp4: no
      addresses:
        - 10.0.0.100/24
      routes:
        - to: 10.10.0.0/16
          via: 10.0.0.1
```

### 8.4.3 Netplan 命令

```bash
# 检查配置语法（dry-run）
$ sudo netplan try
Do you want to keep these settings?

If yes, press ENTER within 120 seconds to apply the new config.
This means the current config will be reverted in 2 minutes.

# 应用配置
$ sudo netplan apply

# 生成后端配置（不应用）
$ sudo netplan generate

# 查看当前配置
$ netplan get

# 查看所有配置的接口
$ netplan status
```

> **注意**：`netplan try` 如果不按 ENTER 确认，120 秒后自动回滚，防止网络配置错误导致失联。

---

## 8.5 路由管理

```bash
# 查看路由表
$ ip route show
default via 192.168.1.1 dev ens33 proto dhcp src 192.168.1.100 metric 100
192.168.1.0/24 dev ens33 proto kernel scope link src 192.168.1.100 metric 100

# 查看路由表（数字格式，不解析域名）
$ ip route show table all

# 添加路由
$ sudo ip route add 10.0.0.0/8 via 192.168.1.254 dev ens33

# 添加默认网关
$ sudo ip route add default via 192.168.1.1

# 删除路由
$ sudo ip route del 10.0.0.0/8
$ sudo ip route del default

# 创建策略路由（多路由表）
$ sudo bash -c 'echo "200 custom" >> /etc/iproute2/rt_tables'
$ sudo ip route add 192.168.1.0/24 dev ens33 table custom
$ sudo ip route add default via 192.168.1.1 table custom
$ sudo ip rule add from 192.168.1.200 table custom

# 查看路由策略
$ ip rule show
0:      from all lookup local
32765:  from 192.168.1.200 lookup custom
32766:  from all lookup main
32767:  from all lookup default
```

---

## 8.6 DNS 配置

### 8.6.1 systemd-resolved

Ubuntu 24.04 中 DNS 由 `systemd-resolved` 管理，`/etc/resolv.conf` 是指向 stub resolver 的符号链接。

```bash
# 查看 DNS 解析状态
$ resolvectl status
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub
Current DNS Server: 8.8.8.8
       DNS Servers: 8.8.8.8 1.1.1.1

Link 2 (ens33)
    Current Scopes: DNS
         Protocols: +DefaultRoute +LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 192.168.1.1
       DNS Servers: 192.168.1.1 8.8.8.8

# 查看 DNS 缓存统计
$ resolvectl statistics

# 刷新 DNS 缓存
$ sudo resolvectl flush-caches

# 查询 DNS 记录
$ resolvectl query example.com
example.com: 93.184.216.34                      -- link: ens33

$ resolvectl query -t MX gmail.com
gmail.com IN MX 5 gmail-smtp-in.l.google.com       -- link: ens33
gmail.com IN MX 20 alt1.gmail-smtp-in.l.google.com  -- link: ens33
```

### 8.6.2 /etc/hosts

```bash
$ cat /etc/hosts
127.0.0.1       localhost
127.0.1.1       myserver.example.com myserver
192.168.1.100   app.internal
192.168.1.101   db.internal
```

### 8.6.3 /etc/nsswitch.conf

此文件控制名称解析的顺序：

```bash
$ grep hosts /etc/nsswitch.conf
hosts:  files mdns4_minimal [NOTFOUND=return] dns
# 解析顺序：/etc/hosts → mDNS → DNS
```

---

## 8.7 nmcli 与 nmtui

```bash
# nmcli — NetworkManager 命令行工具

# 查看所有网络连接
$ nmcli connection show
NAME    UUID                                  TYPE      DEVICE
Wired   3a2b1c-...                            ethernet  ens33

# 查看设备状态
$ nmcli device status
DEVICE  TYPE      STATE      CONNECTION
ens33   ethernet  connected  Wired
lo      loopback  unmanaged  --

# 查看连接详情
$ nmcli connection show Wired

# 修改 IP 地址
$ sudo nmcli connection modify Wired ipv4.addresses 192.168.1.100/24
$ sudo nmcli connection modify Wired ipv4.gateway 192.168.1.1
$ sudo nmcli connection modify Wired ipv4.dns "8.8.8.8 1.1.1.1"
$ sudo nmcli connection modify Wired ipv4.method manual

# 重启连接使配置生效
$ sudo nmcli connection down Wired && sudo nmcli connection up Wired

# nmtui — 文本图形界面
$ sudo nmtui
# 出现 TUI 菜单：Edit a connection / Activate a connection / Set system hostname
```

---

## 8.8 网络诊断工具

### 8.8.1 ping

```bash
# 基本 ping
$ ping -c 4 google.com
PING google.com (142.250.185.78) 56(84) bytes of data.
64 bytes from nrt12s29-in-f14.1e100.net (142.250.185.78): icmp_seq=1 ttl=118 time=3.12 ms
64 bytes from nrt12s29-in-f14.1e100.net (142.250.185.78): icmp_seq=2 ttl=118 time=3.08 ms
--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 3.080/3.100/3.120/0.020 ms

# 指定间隔和包大小
$ ping -c 4 -i 0.2 -s 1024 192.168.1.1

# 洪水 ping（压力测试，需 root）
$ sudo ping -f -c 10000 192.168.1.1
```

### 8.8.2 traceroute / mtr

```bash
# traceroute — 追踪路由路径
$ traceroute google.com
traceroute to google.com (142.250.185.78), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  0.512 ms  0.478 ms  0.465 ms
 2  10.0.0.1 (10.0.0.1)  1.234 ms  1.210 ms  1.198 ms
 3  203.0.113.1 (203.0.113.1)  3.456 ms  3.432 ms  3.418 ms
 ...

# mtr — 实时路由追踪（结合 ping + traceroute）
$ mtr google.com
# 动态刷新显示每跳的丢包率、延迟等
$ mtr -r -c 10 google.com   # 报告模式，发送 10 个包
```

### 8.8.3 ss（Socket Statistics，替代 netstat）

```bash
# 查看所有 TCP 监听端口
$ ss -tlnp
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0       128     0.0.0.0:22          0.0.0.0:*          (sshd)
LISTEN  0       511     0.0.0.0:80          0.0.0.0:*          (nginx)
LISTEN  0       128     127.0.0.1:3306      0.0.0.0:*          (mysqld)

# 查看所有 UDP 端口
$ ss -ulnp

# 查看 Unix socket
$ ss -xlp

# 查看 TCP 连接状态统计
$ ss -s
Total: 128
TCP:   15 (estab 5, closed 3, orphaned 0, timewait 2)

# 查看所有已建立的连接
$ ss -tn state established

# 查看特定端口的连接
$ ss -tlnp 'sport = :80'
$ ss -tlnp 'dport = :443'
```

### 8.8.4 lsof 网络诊断

```bash
# 查看某个端口被哪个进程占用
$ sudo lsof -i :22
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
sshd    1024 root    3u  IPv4  21568      0t0  TCP *:ssh (LISTEN)
sshd    1024 root    4u  IPv6  21570      0t0  TCP *:ssh (LISTEN)

# 查看 TCP 端口
$ sudo lsof -i tcp:80

# 查看某个进程的网络连接
$ sudo lsof -i -a -p 1024

# 查看所有网络连接
$ sudo lsof -i
```

### 8.8.5 curl

```bash
# GET 请求
$ curl https://httpbin.org/get

# POST 请求（发送 JSON 数据）
$ curl -X POST https://httpbin.org/post \
       -H "Content-Type: application/json" \
       -d '{"name":"Alice","age":30}'

# 查看响应头
$ curl -I https://www.example.com
HTTP/2 200
content-type: text/html
content-length: 1256
server: nginx

# 详细输出（含 TLS 握手信息）
$ curl -v https://www.example.com

# 下载文件（显示进度条）
$ curl -O https://releases.ubuntu.com/noble/ubuntu-24.04-desktop-amd64.iso

# 下载并重命名
$ curl -o output.txt https://example.com/data.json

# 跟随重定向
$ curl -L https://bit.ly/shortened-url

# 指定超时
$ curl --connect-timeout 5 --max-time 30 https://api.example.com
```

### 8.8.6 wget

```bash
# 基本下载
$ wget https://example.com/file.tar.gz

# 断点续传
$ wget -c https://example.com/large-file.iso

# 递归下载整个网站
$ wget -r -np -k https://docs.example.com/

# 限制下载速度
$ wget --limit-rate=1M https://example.com/file.iso

# 后台下载并记录日志
$ wget -b -o download.log https://example.com/file.iso

# 重命名输出
$ wget -O custom-name.tar.gz https://example.com/file.tar.gz
```

### 8.8.7 DNS 查询工具

```bash
# dig — 最强大的 DNS 查询工具
$ dig google.com
; <<>> DiG 9.18.24 <<>> google.com
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
google.com.            300     IN      A       172.217.175.78

# 短输出（仅 IP）
$ dig +short google.com

# 反向查询
$ dig -x 8.8.8.8
;; ANSWER SECTION:
8.8.8.8.in-addr.arpa. 3600 IN    PTR     dns.google.

# DNS 追踪（模拟递归解析过程）
$ dig +trace example.com

# 不显示统计信息
$ dig +nostats google.com

# 指定 DNS 服务器
$ dig @1.1.1.1 example.com

# host — 简单查询
$ host google.com
google.com has address 142.250.185.78
google.com has IPv6 address 2404:6800:4004:81f::200e
google.com mail is handled by 10 smtp.google.com.

# nslookup — 交互式/非交互式
$ nslookup google.com
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   google.com
Address: 142.250.185.78

# nslookup 交互模式
$ nslookup
> set type=MX
> gmail.com
> exit
```

### 8.8.8 tcpdump 抓包分析

```bash
# 捕获 ens33 接口的所有流量
$ sudo tcpdump -i ens33

# 捕获指定接口，不解析域名（更快）
$ sudo tcpdump -i ens33 -n

# 捕获并保存到文件
$ sudo tcpdump -i ens33 -w capture.pcap

# 读取保存的文件
$ sudo tcpdump -r capture.pcap

# 过滤特定端口
$ sudo tcpdump -i ens33 port 80

# 过滤特定主机
$ sudo tcpdump -i ens33 host 192.168.1.100

# 组合过滤
$ sudo tcpdump -i ens33 -n 'host 192.168.1.100 and port 443'

# 过滤 HTTP GET 请求
$ sudo tcpdump -i ens33 -A -s 0 'tcp port 80 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)'

# 只捕获前 100 个包
$ sudo tcpdump -i ens33 -c 100

# 不截断包（-s 0 表示完整包）
$ sudo tcpdump -i ens33 -s 0 -w full.pcap
```

### 8.8.9 nc（netcat）网络瑞士军刀

```bash
# TCP 端口扫描
$ nc -zv 192.168.1.100 22
Connection to 192.168.1.100 22 port [tcp/ssh] succeeded!

$ nc -zv 192.168.1.100 20-30
nc: connect to 192.168.1.100 port 20 (tcp) failed: Connection refused
Connection to 192.168.1.100 22 port [tcp/ssh] succeeded!
Connection to 192.168.1.100 23 port [tcp/telnet] failed: Connection refused

# 创建简易 TCP 服务器
$ nc -l 8888

# 创建简易 TCP 客户端连接
$ echo "Hello" | nc localhost 8888

# 传输文件（接收端）
$ nc -l 9999 > received_file.txt

# 传输文件（发送端）
$ nc 192.168.1.100 9999 < file_to_send.txt
```

---

## 8.9 SSH 安全管理

### 8.9.1 安装与基础配置

```bash
# 安装 OpenSSH 服务器
$ sudo apt install openssh-server

# 检查 SSH 服务状态
$ systemctl status ssh

# SSH 配置文件
$ sudo cat /etc/ssh/sshd_config | grep -v "^#" | grep -v "^$"
Include /etc/ssh/sshd_config.d/*.conf
Port 22
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes
UsePAM yes
X11Forwarding yes
PrintMotd no
AcceptEnv LANG LC_*
Subsystem sftp /usr/lib/openssh/sftp-server

# 安全加固建议
$ sudo tee -a /etc/ssh/sshd_config.d/hardening.conf << 'EOF'
# 修改默认端口（可选）
Port 2222

# 禁止 root 直接登录
PermitRootLogin no

# 仅允许密钥登录
PasswordAuthentication no
PubkeyAuthentication yes

# 限制用户
AllowUsers alice bob

# 限制连接数
MaxAuthTries 3
MaxSessions 2

# 客户端心跳
ClientAliveInterval 300
ClientAliveCountMax 3
EOF

$ sudo systemctl restart ssh
```

### 8.9.2 SSH 密钥管理

```bash
# 生成 ED25519 密钥（推荐，更安全更快）
$ ssh-keygen -t ed25519 -C "alice@example.com"
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/alice/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Your identification has been saved in /home/alice/.ssh/id_ed25519
Your public key has been saved in /home/alice/.ssh/id_ed25519.pub

# 生成 RSA 密钥（4096 位，兼容旧系统）
$ ssh-keygen -t rsa -b 4096 -C "alice@example.com"

# 复制公钥到远程服务器
$ ssh-copy-id alice@192.168.1.100
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s)
alice@192.168.1.100's password:
Number of key(s) added: 1
Now try logging into the machine: "ssh 'alice@192.168.1.100'"

# 免密登录原理（~/.ssh/authorized_keys）
# 1. 客户端向服务器发起 SSH 连接
# 2. 服务器发送随机挑战串
# 3. 客户端用私钥签名挑战串
# 4. 服务器用 authorized_keys 中对应的公钥验证签名
# 5. 验证通过，建立连接
```

### 8.9.3 ~/.ssh/config 配置

```bash
$ cat ~/.ssh/config
Host prod-web-1
    HostName 192.168.1.100
    User alice
    Port 2222
    IdentityFile ~/.ssh/prod_ed25519

Host prod-web-2
    HostName 192.168.1.101
    User bob
    IdentityFile ~/.ssh/prod_ed25519

Host *.internal
    User admin
    IdentityFile ~/.ssh/internal_rsa
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null

Host bastion
    HostName jump.example.com
    User jumpuser
    IdentityFile ~/.ssh/bastion_key

Host *-through-bastion
    ProxyJump bastion
```

### 8.9.4 SSH 隧道

```bash
# —— 本地端口转发 ——
# 将本地 8080 端口流量通过 SSH 转发到远程内网 80 端口
# 访问 localhost:8080 即访问远程内网的 web 服务
$ ssh -L 8080:internal-web:80 user@gateway.example.com

# —— 远程端口转发 ——
# 将远程服务器 3000 端口的流量转发到本地 80 端口
# 让远程服务器能访问你本地的服务
$ ssh -R 3000:localhost:80 user@remote-server.com

# —— 动态端口转发（SOCKS 代理） ——
# 在本地 1080 端口启动 SOCKS5 代理
$ ssh -D 1080 -N -f user@proxy-server.com

# 配置浏览器使用 SOCKS5 代理: localhost:1080
# 或命令行使用：
$ curl --socks5 localhost:1080 https://example.com
```

### 8.9.5 scp 与 rsync

```bash
# scp — 安全复制
$ scp file.txt user@host:/remote/path/
$ scp -r dir/ user@host:/remote/path/     # 递归复制目录
$ scp -P 2222 file.txt user@host:/path/    # 指定端口
$ scp user@host:/remote/file.txt ./local/  # 从远程拉取

# rsync — 高效同步（增量传输）
$ rsync -avz /local/dir/ user@host:/remote/dir/
$ rsync -avz --progress huge_file.tar.gz user@host:/remote/    # 显示进度
$ rsync -avz --delete /local/dir/ user@host:/remote/dir/       # 删除目标多余文件
$ rsync -avz -e "ssh -p 2222" /local/ user@host:/remote/       # 指定 SSH 端口
$ rsync -avz --exclude="*.log" /local/ user@host:/remote/      # 排除文件
```

### 8.9.6 ssh-agent 密钥缓存

```bash
# 启动 ssh-agent
$ eval $(ssh-agent)
Agent pid 12345

# 添加私钥到 agent
$ ssh-add ~/.ssh/id_ed25519
Enter passphrase for /home/alice/.ssh/id_ed25519:
Identity added: /home/alice/.ssh/id_ed25519 (alice@example.com)

# 列出已加载的密钥
$ ssh-add -l
256 SHA256:... alice@example.com (ED25519)

# 删除所有密钥
$ ssh-add -D

# 锁定/解锁 agent
$ ssh-add -x     # 锁定
$ ssh-add -X     # 解锁
```

---

## 8.10 防火墙管理

### 8.10.1 UFW（Uncomplicated Firewall）

```bash
# 安装与状态
$ sudo apt install ufw
$ sudo ufw status verbose
Status: inactive

# 默认策略
$ sudo ufw default deny incoming      # 默认拒绝入站
$ sudo ufw default allow outgoing     # 默认允许出站

# 启用/禁用
$ sudo ufw enable
Firewall is active and enabled on system startup
$ sudo ufw disable

# 允许/拒绝 服务/端口
$ sudo ufw allow ssh                  # 允许 SSH（服务名）
$ sudo ufw allow 80/tcp               # 允许 HTTP
$ sudo ufw allow 443/tcp              # 允许 HTTPS
$ sudo ufw allow 3000:4000/tcp        # 允许端口范围
$ sudo ufw deny 25                    # 拒绝 SMTP
$ sudo ufw reject 8080                # 拒绝并告知对方（而非静默丢弃）

# 按 IP 限定
$ sudo ufw allow from 192.168.1.0/24                 # 允许整个子网
$ sudo ufw allow from 192.168.1.100 to any port 22    # 允许特定 IP 访问 SSH
$ sudo ufw deny from 10.0.0.100                       # 拒绝特定 IP

# 速率限制（防暴力破解）
$ sudo ufw limit ssh                  # 同一 IP 30 秒内最多 6 次连接

# 查看规则（编号方式）
$ sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     LIMIT IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443/tcp                    ALLOW IN    Anywhere
[ 4] 22/tcp (v6)                LIMIT IN    Anywhere (v6)

# 按编号删除/插入规则
$ sudo ufw delete 3
$ sudo ufw insert 1 allow from 192.168.1.0/24 to any port 22

# 日志
$ sudo ufw logging on
$ sudo ufw logging off
$ sudo tail /var/log/ufw.log
```

### 8.10.2 iptables 架构

```mermaid
graph TB
    subgraph "iptables 五链四表"
        direction TB
        subgraph "filter 表（默认）"
            F1["INPUT 链<br/>入站流量"]
            F2["FORWARD 链<br/>转发流量"]
            F3["OUTPUT 链<br/>出站流量"]
        end
        subgraph "nat 表"
            N1["PREROUTING<br/>DNAT"]
            N2["POSTROUTING<br/>SNAT/MASQUERADE"]
        end
    end
    外部网络 --> F1
    F1 --> 本地进程
    本地进程 --> F3
    F3 --> 外部网络
    外部网络 --> F2
    F2 --> 其他主机
```

### 8.10.3 iptables 基本规则

```bash
# 查看规则
$ sudo iptables -L -n -v --line-numbers
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
num   pkts bytes target     prot opt in     out     source               destination
1      156  9360 ACCEPT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:22

# 添加规则
$ sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT        # 追加
$ sudo iptables -I INPUT 1 -p tcp --dport 443 -j ACCEPT     # 插入到第 1 位

# 删除规则
$ sudo iptables -D INPUT 3                                   # 按编号删除
$ sudo iptables -D INPUT -p tcp --dport 80 -j ACCEPT         # 按内容删除

# 有状态防火墙
$ sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
$ sudo iptables -A INPUT -m state --state NEW -p tcp --dport 22 -j ACCEPT

# NAT（源地址转换，让内网机器上网）
$ sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o ens33 -j MASQUERADE

# 端口转发
$ sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.100:80

# 保存规则
$ sudo apt install iptables-persistent
$ sudo netfilter-persistent save
$ sudo netfilter-persistent reload

# 或者手动保存
$ sudo iptables-save > /etc/iptables/rules.v4
$ sudo ip6tables-save > /etc/iptables/rules.v6
```

### 8.10.4 nftables 简介

nftables 是 iptables 的继任者，提供更简洁的语法和更好的性能。

```bash
# 创建基础防火墙（nft 命令）
$ sudo nft add table inet filter
$ sudo nft add chain inet filter input { type filter hook input priority 0\; policy drop\; }
$ sudo nft add rule inet filter input ct state established,related accept
$ sudo nft add rule inet filter input iif lo accept
$ sudo nft add rule inet filter input tcp dport 22 accept
$ sudo nft add rule inet filter input tcp dport {80, 443} accept

# 查看规则集
$ sudo nft list ruleset

# 保存规则集
$ sudo nft list ruleset > /etc/nftables.conf

# 从文件加载
$ sudo nft -f /etc/nftables.conf
```

---

## 8.11 实践练习

### 练习 1：网络诊断实战
1. 使用 `ip addr show` 查看当前网络接口和 IP 地址
2. 使用 `ip route show` 查看路由表，识别默认网关
3. 使用 `ss -tlnp` 列出所有监听的 TCP 端口
4. 使用 `ping -c 4 8.8.8.8` 测试外部连通性
5. 使用 `dig +short google.com` 查询 DNS

### 练习 2：Netplan 静态 IP
1. 创建 `/etc/netplan/99-lab.yaml` 配置文件
2. 配置静态 IP `192.168.100.100/24`，网关 `192.168.100.1`
3. 使用 `sudo netplan try` 测试配置
4. 按 ENTER 确认或等待超时自动回滚

### 练习 3：SSH 密钥与客户端配置
1. 生成 ED25519 密钥对
2. 在 `~/.ssh/config` 中为常用服务器配置别名
3. 使用 `ssh-copy-id` 复制公钥到远程服务器
4. 测试免密登录

### 练习 4：SSH 隧道
1. 在本地使用 `ssh -L 8080:localhost:80 user@server` 建立本地转发
2. 浏览器访问 `http://localhost:8080` 验证
3. 建立 SOCKS5 动态转发 `ssh -D 1080 -N -f user@server`
4. 配置 curl 使用 SOCKS5 代理 `curl --socks5 localhost:1080 https://httpbin.org/ip`

### 练习 5：UFW 防火墙
1. 启用 UFW，设置默认拒绝入站
2. 允许 SSH、HTTP、HTTPS
3. 对 SSH 端口施加速率限制
4. 使用 `ufw status numbered` 查看并删除一条规则
5. 启用日志并查看 `/var/log/ufw.log`

### 练习 6：tcpdump 抓包分析
1. 使用 `tcpdump -i any -n port 80 -c 20` 抓取 20 个 HTTP 包
2. 保存到 `.pcap` 文件
3. 在不同终端中 `curl http://example.com` 生成流量
4. 读取 pcap 文件，尝试识别 TCP 三次握手过程

---

> **📝 章节小结**  
> 本章全面覆盖了 Linux 网络管理的核心内容：从 TCP/IP 基础理论、网络接口与路由配置、DNS 解析、网络诊断工具链（ping/traceroute/ss/lsof/curl/tcpdump/nc），到 SSH 安全连接与隧道技术，以及完整的防火墙方案（UFW/iptables/nftables）。这些技能构成了网络故障排查和系统安全加固的基础。
