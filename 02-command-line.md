# 第 2 章：命令行基础与核心命令

> **学习目标**：掌握 Bash 命令行的完整使用技巧，包括文件操作、文本处理、管道重定向等核心技能。
> **适用环境**：Ubuntu 24.04 LTS

---

## 2.1 Bash 提示符解读

当你打开终端时，看到的第一行就是 **Shell 提示符**：

```bash
user@ubuntu-server:~$
```

这个提示符包含以下信息：

| 部分 | 含义 | 对应变量 |
|------|------|----------|
| `user` | 当前用户名 | `$USER` 或 `\u` |
| `@` | 分隔符 | 固定字符 |
| `ubuntu-server` | 主机名 | `$HOSTNAME` 或 `\h` |
| `:` | 分隔符 | 固定字符 |
| `~` | 当前工作目录 | `\w`（`~` 表示 HOME 目录） |
| `$` | 提示符结尾 | `$` 表示普通用户，`#` 表示 root |

### 2.1.1 自定义提示符

提示符由 `$PS1` 变量控制：

```bash
$ echo $PS1
\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$

# 简单自定义
$ export PS1="\u@\h \w \$ "
user@ubuntu-server ~ $

# 带颜色的提示符
$ export PS1="\[\033[01;31m\]\u\[\033[00m\]@\[\033[01;32m\]\h\[\033[00m\]:\w\$ "
```

常用提示符转义序列：

| 序列 | 含义 |
|------|------|
| `\u` | 用户名 |
| `\h` | 主机名（短格式） |
| `\H` | 完整主机名 |
| `\w` | 完整工作目录 |
| `\W` | 当前目录名（仅基名） |
| `\d` | 日期 |
| `\t` | 24 小时制时间 |
| `\T` | 12 小时制时间 |
| `\$` | `$`（普通用户）或 `#`（root） |
| `\n` | 换行 |

### 2.1.2 命令结构

Linux 命令的基本格式：

```
命令 [选项] [参数...]
```

```bash
# 命令     短选项      长选项           参数
ls        -l          --color=auto     /home
tar       -x          --extract        -f archive.tar.gz
grep      -i          --ignore-case    "pattern" file.txt
```

- **命令**：要执行的程序名
- **选项**：以 `-` 或 `--` 开头，修改命令行为
  - 短选项：`-l`，可合并 `-la` 等同于 `-l -a`
  - 长选项：`--list`，语义更明确
- **参数**：命令操作的目标（文件、目录、字符串等）

---

## 2.2 Tab 补全与历史记录

### 2.2.1 Tab 补全

Tab 补全是 Shell 最强大的效率工具之一：

```bash
$ ls /etc/netw<Tab>           # 自动补全为 /etc/network/
$ ls /etc/net<Tab><Tab>       # 双击显示所有匹配项
$ systemctl sta<Tab>           # 补全子命令为 systemctl start
$ git che<Tab>                 # 补全为 git checkout
```

Bash 支持的可编程补全：
- 文件名和目录名
- 命令名（从 `$PATH` 中查找）
- 环境变量：`echo $PA<Tab>` → `echo $PATH`
- 用户名：`ls ~ro<Tab>` → `ls ~root`
- 主机名：`ssh root@192.168.1.<Tab>` → 自动补全已知主机
- 子命令：Git、systemctl、docker 等

### 2.2.2 历史记录

Shell 会记录你执行过的命令，存储在 `~/.bash_history` 中：

```bash
$ history              # 查看完整历史记录
    1  ls
    2  cd /etc
    3  vim hosts
    4  sudo apt update
    5  history

$ history 10           # 查看最近 10 条
$ history -c           # 清除当前会话的历史记录
$ history -w           # 将当前会话历史写入文件
```

**历史扩展（History Expansion）** — 这是一项强大但少有人知的特性：

| 快捷方式 | 说明 | 示例 |
|----------|------|------|
| `!!` | 重复上一条命令 | `sudo !!` |
| `!$` | 上一条命令的最后一个参数 | `ls /etc/apt/ && cd !$` |
| `!*` | 上一条命令的所有参数 | `cp !*` |
| `!N` | 执行历史记录中第 N 条 | `!42` |
| `!str` | 执行最近以 str 开头的命令 | `!sudo` |
| `!?str?` | 执行最近包含 str 的命令 | `!?apt?` |
| `^old^new` | 替换上一条命令中的文本 | `^foo^bar` |
| `!!:p` | 仅打印上一条命令，不执行 | 确认命令正确性 |

```bash
# 实际演示
$ apt list --installed | grep python
（输出很长，报权限错误）

$ sudo !!              # 等同于 sudo apt list --installed | grep python
$ sudo !!

$ ls /var/log/syslog
/var/log/syslog

$ sudo vim !$          # 等同于 sudo vim /var/log/syslog

# 安全预览
$ sudo rm -rf /tmp/old-data/
$ !!:p                 # 仅显示命令，不执行
sudo rm -rf /tmp/old-data/
```

### 2.2.3 Ctrl+R 反向搜索

在终端中按 `Ctrl+R`，输入关键词搜索历史命令：

```bash
(reverse-i-search)`apt': sudo apt update && sudo apt upgrade -y
```

- `Ctrl+R`：进入反向搜索模式，继续按 `Ctrl+R` 跳到更早的匹配
- `Ctrl+S`：正向搜索（可能被终端暂停功能覆盖，需先 `stty -ixon`）
- `Esc` 或 `Ctrl+G`：取消搜索
- `Enter`：执行找到的命令
- `Ctrl+E` 或 `→`：编辑命令而不执行

---

## 2.3 终端快捷键

### 2.3.1 基础操作

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+C` | 终止当前运行的程序（发送 SIGINT 信号） |
| `Ctrl+D` | 发送 EOF（文件结束符），退出 Shell（在空行时） |
| `Ctrl+Z` | 暂停当前程序，放入后台 |
| `Ctrl+L` | 清屏（等同于 `clear` 命令） |

### 2.3.2 光标移动

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+A` | 光标移到行首 |
| `Ctrl+E` | 光标移到行尾 |
| `Ctrl+B` | 光标左移一个字符 |
| `Ctrl+F` | 光标右移一个字符 |
| `Alt+B` | 光标左移一个单词 |
| `Alt+F` | 光标右移一个单词 |

### 2.3.3 文本编辑

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+W` | 删除光标前的一个单词 |
| `Alt+D` | 删除光标后的一个单词 |
| `Ctrl+U` | 删除光标前到行首的所有内容 |
| `Ctrl+K` | 删除光标后到行尾的所有内容 |
| `Ctrl+Y` | 粘贴刚才删除的内容（yank） |
| `Ctrl+_` 或 `Ctrl+/` | 撤销上一次编辑操作 |
| `Alt+.` | 插入上一条命令的最后一个参数 |

```bash
# 实践：假设你输入了以下内容
$ ls -la /var/log/syslog /etc/hosts /etc/hostname
# 按 Ctrl+A 回到行首，Ctrl+W 删除 ls
# 输入 cat，得到 cat -la /var/log/syslog /etc/hosts /etc/hostname
# 按 Alt+B 几次跳回选项处，按 Alt+D 删除 -la
# 最终得到 cat /var/log/syslog /etc/hosts /etc/hostname
```

---

## 2.4 文件与目录操作

### 2.4.1 ls — 列出目录内容

`ls` 可能是你使用最频繁的命令：

```bash
# 基础用法
$ ls                          # 简单列表
$ ls -l                       # 长格式
$ ls -a                       # 显示隐藏文件（以 . 开头的文件）
$ ls -la                      # 长格式 + 隐藏文件
$ ls -lh                      # 人类可读的文件大小（K, M, G）
$ ls -lt                      # 按修改时间排序，最新的在前
$ ls -ltr                     # 按修改时间逆序，最新的在后
$ ls -R                       # 递归显示子目录内容
$ ls -i                       # 显示 inode 号
$ ls -d */                    # 只列出目录，不列出文件
$ ls -lS                      # 按文件大小排序
$ ls --color=auto             # 彩色输出（Ubuntu 默认别名）
$ ls -l /etc/ | head -20      # 查看 /etc 目录的前 20 行
```

实际输出解读：

```bash
$ ls -lh /etc/hosts
-rw-r--r-- 1 root root 221  6月  2 09:30 /etc/hosts

$ ls -li /etc/hosts
131078 -rw-r--r-- 1 root root 221  6月  2 09:30 /etc/hosts
#│      │  │  │    │    │     │        │        └─ 文件名
#│      │  │  │    │    │     │        └─ 修改时间
#│      │  │  │    │    │     └─ 文件大小（字节）
#│      │  │  │    │    └─ 所属组
#│      │  │  │    └─ 所属用户
#│      │  │  └─ 硬链接数
#│      │  └─ 权限（类型 + rwx）
#│      └─ inode 号
└─ 文件类型（- 普通文件, d 目录, l 软链接, b 块设备, c 字符设备, s 套接字, p 管道）
```

### 2.4.2 cd — 切换目录

```bash
$ cd /etc/apt/                # 绝对路径
$ cd sources.list.d/          # 相对路径
$ cd ..                       # 上级目录
$ cd ../..                    # 上两级目录
$ cd -                        # 返回上次所在的目录
$ cd                          # 返回 HOME 目录
$ cd ~                        # 等同于 cd
$ cd ~/Documents              # HOME 下的 Documents 目录
```

`cd -` 是非常实用的技巧——在两个目录间快速切换：

```bash
$ pwd
/home/user
$ cd /var/log
$ pwd
/var/log
$ cd -
/home/user
$ cd -
/var/log
```

**注意**：`cd` 是 Shell 内置命令，不是外部程序。这意味着它的行为完全由 Shell 决定。

### 2.4.3 pwd — 显示当前目录

```bash
$ pwd
/home/user/Documents

$ pwd -P                      # 显示物理路径（解析所有软链接）
/home/user/actual/path

$ pwd -L                      # 显示逻辑路径（默认行为）
/home/user/Documents
```

### 2.4.4 cp — 复制

```bash
# 基础复制
$ cp file1 file2              # 复制文件
$ cp file1 file2 dir/         # 复制多个文件到目录

# 常用选项
$ cp -r dir1/ dir2/           # 递归复制目录（必须！）
$ cp -p file1 file2           # 保留权限、时间戳等属性
$ cp -i file1 file2           # 覆盖前询问（交互式）
$ cp -u file1 file2           # 仅当源文件比目标新时才复制（增量复制）
$ cp -a dir1/ dir2/           # 归档模式，等同于 -dR --preserve=all
$ cp -v file1 file2           # 显示详细过程
$ cp -n file1 file2           # 不覆盖已存在的目标文件

# 复制通配符
$ cp *.txt backup/            # 复制所有 .txt 文件
$ cp file{1,2,3}.txt backup/  # 复制 file1.txt file2.txt file3.txt
```

### 2.4.5 mv — 移动/重命名

```bash
$ mv oldname newname          # 重命名文件
$ mv file1 file2 dir/         # 移动文件到目录
$ mv -i file1 file2           # 覆盖前询问
$ mv -n file1 file2           # 不覆盖已存在的文件
$ mv -v file1 file2           # 显示详细过程
$ mv -u file1 file2           # 仅当源更新时才移动
```

**注意**：在 Linux 中，重命名和移动是同一个操作——`mv` 本质上是修改文件系统中的目录项指向。在同一文件系统中移动文件是 O(1) 操作，只是修改 dentry 指针，不会实际移动数据块。

### 2.4.6 rm — 删除

```bash
$ rm file                     # 删除文件
$ rm -r dir/                  # 递归删除目录及其内容
$ rm -f file                  # 强制删除，不提示
$ rm -rf dir/                 # 递归强制删除（危险！）
$ rm -i *.txt                 # 删除每个文件前都询问
$ rm -v *.log                 # 显示删除过程
$ rm -- -file                 # 删除以 - 开头的特殊文件名
```

**重要警告**：`rm -rf` 是 Linux 中最危险的操作之一。与 Windows 不同，Linux 没有回收站（除非配置了 trash-cli），删除后几乎无法恢复。执行前务必确认！可以设置别名增加安全性：

```bash
alias rm='rm -i'              # 删除前总是询问
```

### 2.4.7 mkdir — 创建目录

```bash
$ mkdir newdir                # 创建目录
$ mkdir -p a/b/c/d            # 递归创建父目录
$ mkdir -m 755 newdir         # 创建时指定权限
$ mkdir -v newdir             # 显示创建信息

# 批量创建
$ mkdir dir{A,B,C}            # 创建 dirA dirB dirC
$ mkdir -p project/{src,test,docs,bin}  # 创建项目结构
```

### 2.4.8 rmdir — 删除空目录

```bash
$ rmdir emptydir              # 删除空目录
$ rmdir -p a/b/c              # 递归删除空的父目录
# 注意：rmdir 只能删除空目录，非空目录请用 rm -r
```

### 2.4.9 touch — 创建空文件或更新时间戳

```bash
$ touch newfile               # 创建空文件
$ touch file{1..100}.txt      # 批量创建 100 个文件

# 更新时间戳
$ touch existingfile          # 将访问时间和修改时间都更新为现在
$ touch -a existingfile       # 仅更新访问时间（atime）
$ touch -m existingfile       # 仅更新修改时间（mtime）
$ touch -t 202501011200 file  # 设置为指定时间（2025年1月1日12:00）
$ touch -r ref.txt target.txt # 将 target 的时间戳设置为与 ref 相同
```

---

## 2.5 文件内容查看

### 2.5.1 cat — 连接并显示文件

```bash
$ cat file1                   # 显示文件内容
$ cat file1 file2             # 连接显示多个文件
$ cat -n file                 # 带行号显示
$ cat -b file                 # 对非空行编号
$ cat -s file                 # 压缩连续空行为一行
$ cat -A file                 # 显示所有隐藏字符（制表符显示为 ^I，行尾显示 $）
$ cat > newfile << 'EOF'      # 快速创建文件（heredoc方式）
```

### 2.5.2 tac — 反向显示

```bash
$ tac file                    # 从最后一行开始显示（tac 就是 cat 反过来）
$ tac -b file                 # 反向但保持内容顺序（少见用法）
```

### 2.5.3 less — 分页查看（推荐）

`less` 是查看文件的首选工具，"less is more"：

```bash
$ less /var/log/syslog        # 分页查看日志
$ less -N file                # 显示行号
$ less +100 file              # 从第 100 行开始
$ less +/ERROR syslog         # 从第一个匹配 ERROR 的位置开始
$ less -S file                # 不折行（长行可以左右滚动）
$ less -R file                # 保留 ANSI 颜色转义序列
$ less -F file                # 文件内容少于一屏时自动退出
```

less 内的导航：

| 按键 | 功能 |
|------|------|
| `Space` / `f` / `PgDn` | 向下翻页 |
| `b` / `PgUp` | 向上翻页 |
| `g` | 跳到文件开头 |
| `G` | 跳到文件末尾 |
| `50g` 或 `50G` | 跳到第 50 行 |
| `/pattern` | 向下搜索 |
| `?pattern` | 向上搜索 |
| `n` / `N` | 下一个/上一个匹配 |
| `-N` | 切换行号显示 |
| `F` | 进入 tail -f 模式（实时跟踪） |
| `v` | 用默认编辑器打开当前文件 |
| `h` | 显示帮助 |
| `q` | 退出 |

### 2.5.4 more — 基础分页器

```bash
$ more file                   # 古老的分页器，功能比 less 少
# 仅能向前翻页，不能向后
# 按 Space 翻页，Enter 滚一行，q 退出
```

### 2.5.5 head / tail — 查看头尾

```bash
# head — 查看文件开头
$ head file                   # 默认显示前 10 行
$ head -n 20 file             # 显示前 20 行
$ head -n -5 file             # 显示除最后 5 行外的所有内容
$ head -c 100 file            # 显示前 100 字节

# tail — 查看文件末尾
$ tail file                   # 默认显示后 10 行
$ tail -n 20 file             # 显示后 20 行
$ tail -n +5 file             # 从第 5 行开始显示到末尾
$ tail -f /var/log/syslog     # 实时跟踪文件增长（最常用！）
$ tail -F /var/log/syslog     # 跟踪文件，即使文件被重新创建（logrotate 后自动恢复）
$ tail -f -n 0 syslog         # 从头开始跟踪（-n 0 不显示历史内容）

# 实用组合
$ tail -f /var/log/syslog | grep --line-buffered "ERROR"
# 实时跟踪并只显示包含 ERROR 的行
```

---

## 2.6 链接（软链接与硬链接）

### 2.6.1 概念

Linux 文件系统中有两种链接类型：

```
                        硬链接（Hard Link）           软链接（Symbolic/Soft Link）
                        同一 inode 的多个文件名      指向文件路径的指针
File → inode ← File2    ┌─ file1 ──┐                file1 → inode ← 数据块
                        │   inode   │                symlink → "/path/to/file1"
                        └─ file2 ──┘                （如果 file1 删除，symlink 断链）
```

### 2.6.2 硬链接

```bash
$ echo "Hello" > original.txt
$ ln original.txt hardlink.txt

$ ls -li original.txt hardlink.txt
131080 -rw-r--r-- 2 user user 6  6月  2 10:00 hardlink.txt
131080 -rw-r--r-- 2 user user 6  6月  2 10:00 original.txt
# 注意：inode 号相同！链接计数为 2

# 验证：修改任一文件，另一个同步变化
$ echo "World" >> hardlink.txt
$ cat original.txt
Hello
World
# 因为它们指向同一个数据块

# 删除原文件，硬链接仍然可用
$ rm original.txt
$ cat hardlink.txt
Hello
World
$ ls -li hardlink.txt
131080 -rw-r--r-- 1 user user 12  6月  2 10:01 hardlink.txt
# 链接计数降为 1
```

**硬链接的限制**：
1. **不能跨文件系统**：因为 inode 号在各个文件系统中是独立管理的
2. **不能链接目录**：防止出现循环引用（除了 `.` 和 `..` 这两个系统创建的硬链接）
3. **不容易看出链接关系**：所有硬链接地位平等

### 2.6.3 软链接（符号链接）

```bash
$ ln -s original.txt softlink.txt

$ ls -li original.txt softlink.txt
131080 -rw-r--r-- 1 user user 12  6月  2 10:02 original.txt
131081 lrwxrwxrwx 1 user user 12  6月  2 10:03 softlink.txt -> original.txt
# 注意：inode 号不同！文件类型是 l（link），显示为 -> original.txt

# 修改链接文件等同于修改目标文件
$ echo "Appended" >> softlink.txt
$ cat original.txt
Hello
World
Appended

# 删除目标文件后，软链接断链
$ rm original.txt
$ cat softlink.txt
cat: softlink.txt: 没有那个文件或目录
$ ls -l softlink.txt
lrwxrwxrwx 1 user user 12  6月  2 10:03 softlink.txt -> original.txt
# 链接本身还在，但目标不存在（红色闪烁或高亮显示）
```

**软链接的特点**：
1. **可以跨文件系统**
2. **可以链接目录**：创建目录的快捷方式
3. **像 Windows 快捷方式**：只是路径指针
4. **有独立的 inode**：存储的是目标路径字符串

### 2.6.4 对比总结

| 特性 | 硬链接 | 软链接 |
|------|--------|--------|
| inode | 与目标相同 | 独立 inode |
| 跨文件系统 | ✗ | ✓ |
| 链接目录 | ✗ | ✓ |
| 目标删除后 | 数据仍存在 | 断链（悬空链接） |
| 磁盘占用 | 仅目录项（几字节） | 存储路径字符串的 inode |
| 识别方式 | `ls -l` 查看链接计数 | `ls -l` 显示 `->` |
| 查找 | `find / -samefile file` | `find / -type l` |
| 权限 | 与目标相同（同一 inode） | 显示为 `lrwxrwxrwx`（777）但实际使用目标权限 |

---

## 2.7 文件查找

### 2.7.1 find — 终极查找工具

`find` 是 Linux 中最强大的文件查找工具：

```bash
# 基础语法
$ find [路径] [条件] [动作]

# === 按名称查找 ===
$ find /home -name "*.txt"                   # 精确名称匹配（区分大小写）
$ find /home -iname "*.TXT"                  # 不区分大小写
$ find . -name "file?.txt"                   # 通配符 ? 匹配单个字符
$ find . -name "file[0-9].txt"               # 字符类匹配

# === 按类型查找 ===
$ find . -type f                             # 普通文件
$ find . -type d                             # 目录
$ find . -type l                             # 软链接
$ find . -type b                             # 块设备
$ find . -type c                             # 字符设备
$ find . -type s                             # 套接字
$ find . -type p                             # 命名管道

# === 按大小查找 ===
$ find . -size +100M                         # 大于 100MB
$ find . -size -10k                          # 小于 10KB
$ find . -size +1G -size -5G                 # 1GB 到 5GB 之间
$ find . -empty                              # 空文件或空目录

# === 按时间查找 ===
$ find . -mtime -7                           # 最近 7 天内修改的文件
$ find . -mtime +30                          # 30 天前修改的文件
$ find . -mtime 7                            # 恰好 7 天前修改的
$ find . -mmin -60                           # 60 分钟内修改的
$ find . -atime -1                           # 最近 1 天内访问的
$ find . -ctime -7                           # 最近 7 天内状态改变的
$ find . -newer reference.txt                # 比 reference.txt 新的文件
$ find . -newermt "2025-01-01"               # 比指定日期新的文件

# === 按权限查找 ===
$ find . -perm 644                           # 权限恰好为 644
$ find . -perm -644                          # 权限至少包含 644
$ find . -perm /222                          # 任何用户有写权限
$ find . -user user                          # 属于 user 用户的文件
$ find . -group staff                        # 属于 staff 组的文件
$ find . -nouser                             # 无主文件

# === 组合条件 ===
$ find . -name "*.log" -size +10M            # AND（默认）
$ find . -name "*.txt" -o -name "*.md"       # OR
$ find . -name "*.log" ! -name "*.gz"        # NOT
$ find . \( -name "*.c" -o -name "*.h" \) -size +100k  # 分组条件

# === 执行动作 ===
$ find . -name "*.log" -delete               # 删除找到的文件
$ find . -name "*.bak" -exec rm {} \;        # 对每个文件执行 rm
$ find . -name "*.txt" -exec cp {} /backup/ \;  # 复制到备份目录
$ find . -name "*.txt" -exec grep "pattern" {} +  # 批量执行（+ 比 \; 高效）
$ find . -type f -exec chmod 644 {} +        # 批量修改权限
$ find . -name "*.log" -ok rm {} \;          # 执行前确认

# === 实用示例 ===
# 删除 30 天前的日志文件
$ find /var/log -name "*.log" -mtime +30 -delete

# 查找大文件并排序
$ find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null | sort -k5 -h

# 查找并压缩
$ find . -name "*.txt" -mtime +7 -exec gzip {} \;

# 查找所有空目录并删除
$ find . -type d -empty -delete

# 查找所有符号链接断链
$ find . -type l ! -exec test -e {} \; -print
```

### 2.7.2 locate — 基于数据库的快速查找

```bash
$ locate filename              # 快速查找（搜索 mlocate 数据库）
$ locate -i filename           # 不区分大小写
$ locate -c "*.txt"            # 仅显示匹配数量
$ locate -l 20 "*.log"         # 限制结果为 20 条
$ locate -e "*.txt"            # 只显示实际存在的文件

$ sudo updatedb                # 手动更新数据库
```

`locate` vs `find`：
- `locate` 查询 `/var/lib/mlocate/mlocate.db` 数据库，速度极快
- `locate` 不实时反映文件变化（每天通过 cron 自动更新）
- `find` 实时遍历文件系统，较慢但结果准确

### 2.7.3 which / whereis

```bash
$ which python3                # 查找可执行文件在 PATH 中的位置
/usr/bin/python3

$ which -a python3             # 显示所有匹配（不限于第一个）
/usr/bin/python3
/usr/local/bin/python3

$ whereis ls                   # 查找二进制、源码、手册
ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz

$ whereis -b ls                # 只查找二进制
ls: /usr/bin/ls
```

---

## 2.8 文本处理

### 2.8.1 grep — 文本搜索

`grep`（Global Regular Expression Print）是文本搜索的核心工具：

```bash
# === 基础用法 ===
$ grep "pattern" file                      # 在文件中搜索
$ grep "pattern" file1 file2               # 搜索多个文件
$ grep "pattern" *.txt                     # 通配符搜索
$ grep -i "pattern" file                   # 忽略大小写
$ grep -v "pattern" file                   # 反向匹配（不包含 pattern 的行）
$ grep -n "pattern" file                   # 显示行号
$ grep -c "pattern" file                   # 显示匹配行数
$ grep -l "pattern" *.txt                  # 显示匹配的文件名（不显示匹配行）
$ grep -L "pattern" *.txt                  # 显示不匹配的文件名
$ grep -w "word" file                      # 匹配完整单词
$ grep -x "exact line" file                # 匹配整行
$ grep -r "pattern" /path/                 # 递归搜索目录
$ grep -R "pattern" /path/                 # 递归搜索并跟踪符号链接

# === 正则表达式 ===
$ grep "a.c" file                          # . 匹配任意单字符
$ grep "^start" file                       # ^ 匹配行首
$ grep "end$" file                         # $ 匹配行尾
$ grep "a[bc]d" file                       # [bc] 匹配 b 或 c
$ grep "a[b-c]d" file                     # 字符范围
$ grep "a[^b]c" file                       # [^b] 不匹配 b
$ grep "ab*c" file                         # b* 匹配 0 个或多个 b
$ grep "ab.c" file                         # b. 匹配 b + 任意字符
$ grep "ab.*c" file                        # .* 匹配任意内容
$ grep "ab\+c" file                        # b\+ 匹配 1 个或多个 b（基本正则）
$ grep -E "ab+c" file                      # -E 启用扩展正则（ERE）
$ grep -E "ab?c" file                      # b? 匹配 0 或 1 个 b
$ grep -E "ab|c" file                      # | 或运算
$ grep -E "(ab)+c" file                    # 分组

# === 上下文控制 ===
$ grep -A 3 "pattern" file                # 显示匹配行及其后 3 行（After）
$ grep -B 3 "pattern" file                # 显示匹配行及其前 3 行（Before）
$ grep -C 3 "pattern" file                # 显示匹配行及其前后各 3 行（Context）

# === 输出控制 ===
$ grep -o "pattern" file                   # 只输出匹配的部分
$ grep --color=always "pattern" file       # 高亮匹配内容
$ grep -m 5 "pattern" file                 # 最多匹配 5 次后停止

# === 实用组合 ===
# 搜索时排除某些目录
$ grep -r "pattern" . --exclude-dir={node_modules,.git,__pycache__}
# 排除特定文件类型
$ grep -r "pattern" . --exclude="*.{min.js,map}"
# 只搜索特定文件
$ grep -r "pattern" . --include="*.{c,h}"
```

### 2.8.2 wc — 统计

```bash
$ wc file                                  # 行数、单词数、字节数
    42   256  2048 file

$ wc -l file                               # 只统计行数
$ wc -w file                               # 只统计单词数
$ wc -c file                               # 只统计字节数
$ wc -m file                               # 统计字符数（多字节编码时不同于 -c）
$ wc -L file                               # 最长行的长度

# 实用组合
$ find . -name "*.c" | wc -l               # 统计 C 源文件数量
$ ps aux | wc -l                           # 统计进程数
$ grep -r "TODO" . | wc -l                 # 统计 TODO 注释数量
```

### 2.8.3 sort — 排序

```bash
$ sort file                                # 默认按字母排序
$ sort -n file                             # 按数值排序
$ sort -r file                             # 逆序排序
$ sort -u file                             # 去重排序（等同于 sort | uniq）
$ sort -k 2 file                           # 按第 2 列排序
$ sort -k 2,2n -k 3,3r file                # 按第 2 列数值升序，第 3 列逆序
$ sort -t "," file                         # 指定分隔符（CSV 文件）
$ sort -h file                             # 人类可读的数值排序（2K < 1M < 1G）
$ sort -V file                             # 版本号排序
$ sort -M file                             # 按月份排序
$ sort -o output.txt file                  # 输出到文件

# 实用示例
$ du -sh * | sort -h                       # 按大小排序文件/目录
$ ps aux | sort -k 3 -r -n | head -10      # 按 CPU 使用率排序的进程
```

### 2.8.4 uniq — 去重

```bash
# uni q 只处理相邻的重复行，通常先 sort
$ sort file | uniq                         # 去重
$ sort file | uniq -c                      # 去重并统计出现次数
$ sort file | uniq -d                      # 只显示重复的行
$ sort file | uniq -u                      # 只显示唯一的行
$ sort file | uniq -i                      # 忽略大小写
$ sort file | uniq -f 1                    # 跳过第 1 个字段进行比较
$ sort file | uniq -s 5                    # 跳过前 5 个字符比较

# 实用示例
$ cat /var/log/syslog | awk '{print $5}' | sort | uniq -c | sort -rn | head
# 统计日志中前 10 个最常见的程序（第 5 字段）
```

### 2.8.5 cut — 列提取

```bash
$ cut -d ":" -f 1 /etc/passwd              # 以 : 为分隔，取第 1 字段
$ cut -d ":" -f 1,3,6 /etc/passwd          # 取多字段（用户名、UID、家目录）
$ cut -d ":" -f 1-3 /etc/passwd            # 取字段范围
$ cut -c 1-5 file                          # 取每行的第 1-5 个字符
$ cut -c 1,3,5 file                        # 取第 1、3、5 个字符
$ cut --complement -d ":" -f 1 /etc/passwd # 取除第 1 字段外的所有内容
```

### 2.8.6 tr — 字符转换/删除

```bash
$ echo "hello" | tr 'a-z' 'A-Z'            # 大小写转换
HELLO

$ echo "hello world" | tr ' ' '_'          # 替换字符
hello_world

$ tr -d '\r' < dosfile.txt > unixfile.txt  # 删除回车符
$ tr -s ' ' < file                         # 压缩连续空格为一个
$ tr -d '0-9' < file                       # 删除所有数字
$ tr -c 'a-zA-Z\n' ' ' < file              # 将非字母字符替换为空格
```

### 2.8.7 diff — 比较文件差异

```bash
$ diff file1 file2                         # 显示差异
$ diff -u file1 file2                      # unified diff 格式（最常用）
$ diff -r dir1/ dir2/                      # 递归比较目录
$ diff -q file1 file2                      # 仅报告文件是否不同
$ diff -y file1 file2                      # 并排显示差异
$ diff -y --suppress-common-lines f1 f2    # 并排显示，隐藏相同行

# 生成补丁
$ diff -u original.txt modified.txt > patch.diff
$ patch original.txt < patch.diff          # 应用补丁
```

### 2.8.8 comm — 比较有序文件

```bash
# comm 需要文件已排序
$ sort file1 > f1 && sort file2 > f2
$ comm f1 f2
        line_only_in_f2
line_only_in_f1
                line_in_both

$ comm -1 f1 f2                             # 隐藏仅在 f1 的行
$ comm -2 f1 f2                             # 隐藏仅在 f2 的行
$ comm -3 f1 f2                             # 隐藏共同的行
$ comm -12 f1 f2                            # 只显示共同行
$ comm -23 f1 f2                            # 只显示仅在 f1 的行
```

---

## 2.9 sed — 流编辑器

`sed`（Stream Editor）是强大的非交互式文本编辑器：

### 2.9.1 基础替换

```bash
# s/old/new/ — 替换每行第一个匹配
$ sed 's/Linux/UNIX/' file

# s/old/new/g — 全局替换
$ sed 's/Linux/UNIX/g' file

# s/old/new/2 — 替换每行第 2 个匹配
$ sed 's/Linux/UNIX/2' file

# s/old/new/gi — 全局且忽略大小写
$ sed 's/linux/UNIX/gi' file

# 使用不同分隔符（当内容包含 / 时有用）
$ sed 's|/usr/local|/opt|g' file
$ sed 's#http://#https://#g' file

# 引用匹配内容
$ sed 's/[a-z]*/(&)/g' file      # & 引用整个匹配
$ sed 's/\(word\)/"\1"/g' file   # \1 引用第一个分组

# 行范围替换
$ sed '2,5s/old/new/g' file      # 只在第 2-5 行替换
$ sed '/start/,/end/s/old/new/g' # 只在匹配范围的行替换
```

### 2.9.2 删除操作

```bash
$ sed '3d' file                        # 删除第 3 行
$ sed '3,5d' file                      # 删除第 3-5 行
$ sed '/pattern/d' file                # 删除匹配的行
$ sed '/^$/d' file                     # 删除空行
$ sed '/^#/d' file                     # 删除注释行
$ sed '/start/,/end/d' file            # 删除匹配范围
$ sed '$d' file                        # 删除最后一行
```

### 2.9.3 打印操作

```bash
$ sed -n '3p' file                     # 只打印第 3 行
$ sed -n '3,5p' file                   # 打印第 3-5 行
$ sed -n '/pattern/p' file             # 打印匹配的行
$ sed -n '/start/,/end/p' file         # 打印匹配范围
$ sed -n '1~2p' file                   # 打印奇数行
$ sed -n '2~2p' file                   # 打印偶数行
$ sed 's/pattern/&/p' file             # 打印被替换的行（替换 + 打印）
```

### 2.9.4 插入与追加

```bash
$ sed '1i\This is inserted before line 1' file        # 第 1 行前插入
$ sed '$a\This is appended after last line' file       # 最后一行后追加
$ sed '/pattern/i\Insert before matching line' file    # 匹配行前插入
$ sed '/pattern/a\Append after matching line' file     # 匹配行后追加
$ sed '3c\Replace line 3 entirely' file                # 替换整行
```

### 2.9.5 实战示例

```bash
# 删除 HTML 标签
$ sed 's/<[^>]*>//g' file.html

# 去除行首行尾空白
$ sed 's/^[ \t]*//;s/[ \t]*$//' file

# 在每行后添加空行（双倍行距）
$ sed 'G' file

# 给配置文件去注释、去空行
$ sed '/^#/d;/^$/d' /etc/ssh/sshd_config

# 提取 JSON 中的字段（简单场景）
$ echo '{"name": "Alice", "age": 30}' | sed 's/.*"name": "\([^"]*\)".*/\1/'
Alice

# 修改配置文件
$ sed -i 's/^#Port 22/Port 2222/' /etc/ssh/sshd_config  # -i 直接修改文件
$ sed -i.bak 's/old/new/g' file                          # -i.bak 修改前备份
```

---

## 2.10 awk — 文本处理语言

`awk` 是一个完整的文本处理编程语言，以其三位作者命名（Aho, Weinberger, Kernighan）：

### 2.10.1 字段提取

```bash
# 默认以空白字符为分隔符
$ echo "Alice 25 Engineer" | awk '{print $1, $3}'
Alice Engineer

# 指定分隔符
$ awk -F: '{print $1, $3}' /etc/passwd    # -F: 以冒号为分隔符
$ awk -F: '{print "User:", $1, "UID:", $3}' /etc/passwd

# 特殊字段
$ awk '{print $1, $NF}' file               # $NF 是最后一个字段
$ awk '{print $(NF-1)}' file               # 倒数第二个字段
$ awk '{print NF}' file                    # NF 是字段总数
$ awk '{print NR, $0}' file                # NR 是当前行号，$0 是整行
```

### 2.10.2 条件过滤

```bash
# 行号过滤
$ awk 'NR >= 5 && NR <= 10' file           # 第 5-10 行

# 字段值过滤
$ awk '$3 > 1000' /etc/passwd              # UID > 1000
$ awk 'tolower($1) == "root"' /etc/passwd  # 用户名是 root
$ awk '$7 ~ /bash$/' /etc/passwd           # 第 7 字段以 bash 结尾
$ awk '$7 !~ /nologin$/' /etc/passwd       # 第 7 字段不以 nologin 结尾

# 组合条件
$ awk '$3 >= 1000 && $3 < 2000' /etc/passwd
$ awk '$1 == "root" || $3 == 0' /etc/passwd
```

### 2.10.3 BEGIN 和 END 块

```bash
# BEGIN 在处理输入前执行，END 在处理后执行
$ awk 'BEGIN {print "=== Users ==="}
       {print NR, $1}
       END {print "Total:", NR, "users"}' /etc/passwd

=== Users ===
1 root
2 daemon
...
Total: 42 users

# 统计求和
$ ls -l | awk '{sum += $5} END {print "Total size:", sum, "bytes"}'

# 格式化输出
$ awk -F: 'BEGIN {printf "%-20s %-10s %-30s\n", "Username", "UID", "Home"}
           {printf "%-20s %-10s %-30s\n", $1, $3, $6}' /etc/passwd
```

### 2.10.4 变量和计算

```bash
# 内置变量
# NR  — 当前行号（Number of Records）
# NF  — 当前行的字段数（Number of Fields）
# FS  — 输入字段分隔符（Field Separator）
# OFS — 输出字段分隔符（Output Field Separator）
# RS  — 输入记录分隔符（Record Separator，默认换行）
# ORS — 输出记录分隔符

# 自定义变量
$ awk '{total += $1; count++} END {print total/count}' file  # 计算平均值

# 最大值/最小值
$ awk 'NR==1 {max=$1} $1>max {max=$1} END {print max}' file
```

---

## 2.11 管道与重定向

### 2.11.1 标准流

Linux 中每个进程都有三个标准流：

| 流 | 文件描述符 | 默认目标 | 缩写 |
|----|-----------|---------|------|
| 标准输入 | 0 | 键盘 | stdin |
| 标准输出 | 1 | 屏幕 | stdout |
| 标准错误 | 2 | 屏幕 | stderr |

### 2.11.2 输出重定向

```bash
# >  覆盖写入（重定向 stdout）
$ echo "Hello" > file.txt
$ ls -l > listing.txt

# >> 追加写入
$ echo "Another line" >> file.txt

# 2> 重定向 stderr
$ find / -name "*.conf" 2> errors.log

# &> 或 >&  重定向 stdout 和 stderr
$ make &> build.log
$ make > build.log 2>&1            # 等效写法

# 分别重定向 stdout 和 stderr
$ ./script.sh > output.log 2> error.log

# 丢弃输出
$ command > /dev/null 2>&1          # 完全静默
```

### 2.11.3 输入重定向

```bash
# <  从文件读取输入
$ wc -l < file.txt
$ mysql -u root < backup.sql

# <<  (Here Document) 多行输入
$ cat << 'EOF'
Line 1
Line 2
EOF

# <<< (Here String) 单行输入
$ grep "pattern" <<< "This is a test string"
$ tr 'a-z' 'A-Z' <<< "hello"
HELLO
```

### 2.11.4 管道 |

管道将一个命令的 stdout 连接到另一个命令的 stdin：

```bash
# 基础管道
$ ls -l | grep ".txt"
$ ps aux | grep nginx
$ cat /etc/passwd | sort | less

# 多级管道
$ cat access.log | grep "404" | cut -d' ' -f1 | sort | uniq -c | sort -rn | head -10
# 这个命令做了以下事情：
# 1. 读取日志文件
# 2. 过滤出 404 错误的行
# 3. 提取 IP 地址（第 1 字段）
# 4. 排序（为 uniq 准备）
# 5. 去重并统计
# 6. 按次数逆序排列
# 7. 显示前 10 条

# 注意：上面的管道可用 awk 简化，但这里展示的是管道的组合能力
```

### 2.11.5 tee — 分流输出

`tee` 将输出同时发送到文件和 stdout：

```bash
$ ./script.sh | tee output.log              # 同时输出到屏幕和文件
$ ./script.sh | tee -a output.log           # 追加模式
$ ./script.sh 2>&1 | tee output.log         # 同时捕获 stdout 和 stderr
$ make 2>&1 | tee build.log                 # 编译时看输出并保存

# 分发给多个命令
$ echo "test" | tee >(md5sum) >(sha256sum) >/dev/null
```

### 2.11.6 /dev/null — 数据黑洞

```bash
# /dev/null 是特殊的字符设备，写入的数据会消失，读取时立即返回 EOF
$ command > /dev/null 2>&1          # 静默执行
$ grep pattern file 2>/dev/null     # 只看到匹配结果，忽略错误
$ cat /dev/null > largefile.log     # 清空文件内容
```

---

## 2.12 echo 与 printf

### 2.12.1 echo

```bash
$ echo "Hello World"
$ echo -n "No newline"             # 不输出换行符
$ echo -e "Line1\nLine2\tTabbed"   # 解释转义字符
$ echo "The value is: $HOME"       # 展开变量
$ echo '$HOME'                     # 单引号阻止展开
The value is: $HOME

# 转义序列（-e 模式下）
# \n  换行
# \t  制表符
# \b  退格
# \r  回车
# \\  反斜线
# \a  响铃
```

### 2.12.2 printf — 格式化输出

```bash
$ printf "Name: %-20s Age: %3d\n" "Alice" 30
Name: Alice                Age:  30

$ printf "Hex: %x  Octal: %o  Float: %.2f\n" 255 255 3.14159
Hex: ff  Octal: 377  Float: 3.14

# 格式化 /etc/passwd 为表格
$ awk -F: '{printf "%-20s %5s %s\n", $1, $3, $7}' /etc/passwd | head -5
root                      0 /usr/bin/bash
daemon                    1 /usr/sbin/nologin
bin                       2 /usr/sbin/nologin
sys                       3 /usr/sbin/nologin
sync                      4 /usr/bin/sync
```

---

## 2.13 alias 别名

### 2.13.1 创建和管理别名

```bash
$ alias                          # 查看所有别名
$ alias ll='ls -alF'             # 创建别名
$ alias grep='grep --color=auto'
$ alias ..='cd ..'
$ alias ...='cd ../..'
$ alias psg='ps aux | grep'

# Ubuntu 默认带有的别名
alias ls='ls --color=auto'
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'

$ unalias ll                     # 删除别名
$ unalias -a                     # 删除所有别名
$ \ls                            # 临时跳过别名，使用原始命令
```

### 2.13.2 永久别名

将别名写入 `~/.bashrc`（或 `~/.bash_aliases`）以持久化：

```bash
# 编辑 ~/.bashrc 或 ~/.bash_aliases
alias update='sudo apt update && sudo apt upgrade -y'
alias ports='ss -tulanp'
alias myip='curl ifconfig.me'
alias df='df -h'
alias free='free -h'

# 重新加载配置
$ source ~/.bashrc
```

---

## 2.14 环境变量

### 2.14.1 查看环境变量

```bash
$ printenv                       # 显示所有环境变量
$ env                            # 等同于 printenv
$ echo $PATH                     # 查看特定变量
$ echo ${PATH}                   # 推荐的大括号写法

# 重要环境变量
$ echo "HOME: $HOME"             # 用户主目录
$ echo "USER: $USER"             # 当前用户名
$ echo "SHELL: $SHELL"           # 当前 Shell
$ echo "PATH: $PATH"             # 可执行文件搜索路径
$ echo "PWD: $PWD"               # 当前工作目录
$ echo "OLDPWD: $OLDPWD"         # 上一个工作目录
$ echo "LANG: $LANG"             # 语言和区域设置
$ echo "EDITOR: $EDITOR"         # 默认编辑器
```

### 2.14.2 PATH 理解

```bash
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/snap/bin

# PATH 中的目录按顺序搜索，先找到先执行
$ which python3
/usr/bin/python3                 # 如果在 /usr/local/bin 也有，这个先找到

# 临时添加路径
$ export PATH="$PATH:/opt/custom/bin"

# 永久添加（写入 ~/.bashrc）
$ echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

### 2.14.3 export 与变量作用域

```bash
# 子 Shell 继承环境变量，但不继承普通 Shell 变量
$ MYVAR="hello"                  # 普通 Shell 变量
$ bash -c 'echo $MYVAR'          # 子 Shell 看不到

$ export MYVAR="hello"           # 导出为环境变量
$ bash -c 'echo $MYVAR'          # 子 Shell 可以看到
hello

$ export -n MYVAR                # 取消导出，变回普通变量
```

---

## 2.15 命令组合运算符

```bash
# ;  顺序执行（无论前面的命令是否成功）
$ command1; command2; command3
# 等价于：
$ command1
$ command2
$ command3

# &&  逻辑与（前一命令成功后才执行下一命令）
$ sudo apt update && sudo apt upgrade -y
$ cd /nonexistent && echo "Success"  # echo 不会执行
$ make && make install               # 编译成功才安装

# ||  逻辑或（前一命令失败后才执行下一命令）
$ cd /nonexistent || echo "Failed"
$ grep pattern file || echo "Not found"
$ make || { echo "Build failed"; exit 1; }

# 组合使用
$ command1 && command2 || command3
# 如果 command1 成功则执行 command2，否则执行 command3

$ cd /backup && tar -czf backup.tar.gz /data || echo "Backup failed"

# () 子 Shell 分组
$ (cd /tmp; ls -la)              # 不影响当前 Shell 的工作目录

# {} 当前 Shell 分组
$ { echo "Start"; date; make; echo "End"; } > build.log
```

---

## 2.16 实践练习

### 练习 1：历史记录技巧

按以下步骤练习历史记录：

1. 执行 10 个不同的命令（`ls`, `pwd`, `cd /etc`, `cat /etc/hostname` 等）
2. 使用 `history` 查看记录
3. 使用 `!N`（N 为编号）重复执行其中第 5 条命令
4. 执行 `ls /etc/hosts /etc/hostname /etc/fstab`，然后用 `cat !!$` 查看最后一个参数
5. 使用 `Ctrl+R` 搜索刚才执行过的命令
6. 使用 `^old^new^` 修正一条打错的命令

---

### 练习 2：文件操作综合

```bash
# 创建以下目录结构
$ mkdir -p ~/linux-practice/{docs,src,backup,logs}

# 在 docs/ 下创建 5 个 .txt 文件
$ touch ~/linux-practice/docs/file{1..5}.txt

# 给 file1.txt 写入内容
$ echo "Hello Linux" > ~/linux-practice/docs/file1.txt

# 在 src/ 下创建脚本
$ echo '#!/bin/bash' > ~/linux-practice/src/hello.sh
$ echo 'echo "Hello from script"' >> ~/linux-practice/src/hello.sh

# 给所有 .txt 文件创建备份（注意保留时间戳）
$ cp -p ~/linux-practice/docs/*.txt ~/linux-practice/backup/

# 验证备份文件的时间戳和原文件是否相同
$ ls -l ~/linux-practice/docs/*.txt ~/linux-practice/backup/*.txt
```

**问题**：
- `mkdir -p` 的 `-p` 参数有什么用？
- `cp -p` 保留了哪些属性？
- 如果不小心在已存在的文件上执行 `cp`，会发生什么？如何安全复制？

---

### 练习 3：软链接 vs 硬链接

```bash
$ cd ~/linux-practice
$ echo "Original content" > original.txt

# 创建硬链接和软链接
$ ln original.txt hard.txt
$ ln -s original.txt soft.txt

# 观察 inode 号
$ ls -li original.txt hard.txt soft.txt

# 修改原文件，观察链接的变化
$ echo "More content" >> original.txt
$ cat hard.txt
$ cat soft.txt

# 删除原文件，再次观察
$ rm original.txt
$ cat hard.txt        # 还能读取吗？
$ cat soft.txt        # 还能读取吗？
$ ls -l soft.txt      # 软链接显示什么？
```

**记录并解释观察到的现象。**

---

### 练习 4：find 综合查找

在 `/etc` 目录下完成以下查找：

```bash
# 1. 查找所有以 .conf 结尾的文件
$ find /etc -name "*.conf" -type f 2>/dev/null

# 2. 查找最近 7 天内修改过的配置文件
$ find /etc -name "*.conf" -mtime -7 2>/dev/null

# 3. 查找大于 100KB 的文件
$ find /etc -type f -size +100k 2>/dev/null

# 4. 查找属于 root 用户的空文件
$ find /etc -type f -empty -user root 2>/dev/null

# 5. 查找所有目录（不递归）
$ find /etc -maxdepth 1 -type d 2>/dev/null
```

**问题**：为什么在 `/etc` 下执行 find 经常需要 `2>/dev/null`？

---

### 练习 5：grep 实战

创建一个采样日志文件并练习 grep：

```bash
# 创建测试日志
cat > ~/linux-practice/logs/sample.log << 'EOF'
2025-06-02 10:00:01 INFO  Server started on port 8080
2025-06-02 10:00:05 DEBUG Loading configuration from /etc/app.conf
2025-06-02 10:00:10 ERROR Failed to connect to database: timeout
2025-06-02 10:00:15 WARN  Retry attempt 1/3
2025-06-02 10:00:20 ERROR Failed to connect to database: timeout
2025-06-02 10:00:25 INFO  Database connection established
2025-06-02 10:00:30 DEBUG Cache initialized with 1024 entries
2025-06-02 10:01:00 ERROR Disk space low on /dev/sda1: 5% remaining
2025-06-02 10:01:05 WARN  Memory usage at 85%
2025-06-02 10:01:10 INFO  Health check passed
EOF
```

完成以下任务：
```bash
# 1. 显示所有 ERROR 行
# 2. 显示 ERROR 行及其上下文（前后各 1 行）
# 3. 统计每种日志级别的数量
# 4. 查找所有包含 "database" 的行（忽略大小写）
# 5. 显示不包含 DEBUG 的所有行
# 6. 使用 -o 提取所有 IP 地址或端口号
# 7. 递归搜索 /var/log 中包含 "error" 的文件名
```

---

### 练习 6：管道组合

有一个 CSV 格式的销售记录文件 `sales.csv`：

```bash
cat > ~/linux-practice/docs/sales.csv << 'EOF'
date,product,quantity,price,region
2025-01-15,Widget,10,9.99,East
2025-01-16,Gadget,5,19.99,West
2025-02-01,Widget,15,9.99,North
2025-02-05,Gadget,8,18.50,East
2025-02-10,Doodad,20,4.99,West
2025-03-01,Widget,12,9.99,South
2025-03-15,Gadget,3,19.99,North
2025-03-20,Doodad,25,4.50,East
EOF
```

完成以下分析：
```bash
# 1. 按产品统计销售总量
# 2. 按区域统计销售总额 (quantity × price)
# 3. 找出销售额最高的区域
# 4. 统计每个产品在不同区域的销售分布
```

---

### 练习 7：sed 实战

```bash
# 准备工作
$ cp /etc/ssh/sshd_config ~/linux-practice/docs/sshd_config.bak

# 在副本上练习：
# 1. 删除所有注释行和空行，只显示有效配置
# 2. 将 Port 22 改为 Port 2222
# 3. 在文件第一行前添加注释 "# Custom SSH Configuration"
# 4. 将所有 PermitRootLogin 相关的行改为 "PermitRootLogin no"
# 5. 显示第 10-20 行
```

---

### 练习 8：awk 日志分析

使用练习 5 中创建的 `sample.log`：

```bash
# 1. 统计每种日志级别的出现次数
$ awk '{count[$3]++} END {for (level in count) print level, count[level]}' \
    ~/linux-practice/logs/sample.log

# 2. 只显示 ERROR 行，并按时间排序
# 3. 计算日志文件中所有数字的平均值（端口号、百分比等）
# 4. 为输出添加表头 "时间                级别   消息内容"
# 5. 统计每个小时（用时间的前两位）各有多少条日志
```

---

> **本章小结**：本章涵盖了 Linux 命令行最核心的操作——Shell 交互技巧、文件管理、文本处理三剑客（grep/sed/awk）、管道与重定向。这些技能是日常使用 Linux 的基础，建议多加练习形成肌肉记忆。下一章将深入文件系统。
