# 第 7 章：Shell 脚本编程

> **目标读者**：具备基础 Linux 操作经验，希望深入学习自动化脚本编写的运维人员  
> **环境要求**：Ubuntu 24.04 LTS，Bash 5.2+  
> **预计学习时间**：10-14 小时  

---

## 7.1 Shell 概述

### 7.1.1 什么是 Shell

Shell 是用户与 Linux 内核之间的命令解释器。它接收用户输入的命令，翻译给内核执行，再将结果返回给用户。

### 7.1.2 主流 Shell 类型

| Shell | 路径 | 特点 | 适用场景 |
|-------|------|------|---------|
| **sh** (Bourne) | `/bin/sh` | POSIX 标准，最基础 | 最大兼容性脚本 |
| **bash** (Bourne Again) | `/bin/bash` | sh 增强版，功能丰富 | 日常使用、脚本 |
| **dash** (Debian Almquist) | `/bin/dash` | 轻量、快速，POSIX 兼容 | `/bin/sh` 的 Debian 实现 |
| **zsh** | `/bin/zsh` | 极强可定制、拼写纠正 | 交互式使用 |
| **fish** | `/usr/bin/fish` | 开箱即用、语法高亮 | 交互式使用 |

```bash
# 查看当前使用的 Shell
$ echo $SHELL
/bin/bash

# 查看系统中所有可用的 Shell
$ cat /etc/shells
/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
/usr/bin/rbash
/bin/dash
/usr/bin/dash
/bin/zsh
/usr/bin/zsh

# 切换默认 Shell
$ sudo chsh -s /bin/zsh $USER
```

### 7.1.3 Ubuntu 中 /bin/sh → /bin/dash

```bash
# Ubuntu 中 /bin/sh 链接到 dash（并非 bash）
$ ls -la /bin/sh
lrwxrwxrwx 1 root root 4 Apr  1 12:00 /bin/sh -> dash

# dash 更快，但缺少某些 bash 特性（如 [[, 数组, ${!ref}）
# 编写脚本时，请确保 shebang 指定了正确的解释器
```

---

## 7.2 Shebang 与脚本执行

### 7.2.1 Shebang 写法

```bash
#!/bin/bash                     # 绝对路径（确定但不可移植）
#!/usr/bin/env bash             # 可移植（搜索 PATH 中的 bash）
#!/usr/bin/env -S bash -x       # -S 传递参数给解释器
#!/bin/sh                       # 可移植（但丢失 bash 特性）
```

> **最佳实践**：使用 `#!/usr/bin/env bash` 保证可移植性。

### 7.2.2 脚本执行的四种方式

```bash
# 方式 1：赋予执行权限后直接运行（子 shell 中执行）
$ chmod +x script.sh
$ ./script.sh

# 方式 2：显式指定解释器（子 shell 中执行）
$ bash script.sh

# 方式 3：source（当前 shell 中执行，变量/函数保留）
$ source script.sh         # 等价于 . script.sh

# 方式 4：直接 . 命令（当前 shell 中执行）
$ . script.sh
```

| 特性 | `./script.sh` | `bash script.sh` | `source script.sh` |
|------|:---:|:---:|:---:|
| 需要执行权限 | ✅ | ❌ | ❌ |
| 子 shell 执行 | ✅ | ✅ | ❌（当前 shell） |
| shebang 生效 | ✅ | ❌（bash 覆盖） | ✅ |
| 脚本中的变量保留 | ❌ | ❌ | ✅ |

---

## 7.3 变量

### 7.3.1 变量定义与引用

```bash
# 定义变量（= 两边不能有空格！）
name="Alice"
count=42
is_active=true

# 引用变量
echo $name         # Alice
echo ${name}       # Alice（花括号用于界定变量边界）
echo "${name}_suffix"   # Alice_suffix
echo "$name_suffix"     # 空（因为 bash 认为变量名是 name_suffix）

# 命令替换
now=$(date)        # 推荐：$()
now=`date`         # 旧式：反引号
echo "当前时间: $now"
```

### 7.3.2 引号区别

```bash
name="Alice"
age=25

echo '$name is $age years old'    # 单引号：全部原样输出
# 输出: $name is $age years old

echo "$name is $age years old"    # 双引号：解析变量
# 输出: Alice is 25 years old

echo "Today is $(date)"           # 双引号内命令替换也工作
# 输出: Today is Mon Jun  2 10:30:00 CST 2025
```

### 7.3.3 只读变量与删除变量

```bash
readonly PI=3.14159
PI=3.14          # 报错: bash: PI: readonly variable

# 声明只读（另一种方式）
declare -r GRAVITY=9.8

# 删除变量
message="Hello"
unset message
echo ${message:-"默认值"}    # 输出: 默认值（变量不存在时使用默认值）
```

### 7.3.4 特殊变量

```bash
# 创建测试脚本 special_vars.sh
cat > special_vars.sh << 'SCRIPT'
#!/bin/bash
echo "脚本名: \$0 = $0"
echo "第1个参数: \$1 = ${1:-无}"
echo "第2个参数: \$2 = ${2:-无}"
echo "第10个参数: \${10} = ${10:-无}"
echo "参数个数: \$# = $#"
echo "所有参数(\$*): $*"
echo "所有参数(\$@): $@"
echo "上条命令退出码: \$? = $?"
echo "当前进程PID: \$\$ = $$"
echo "后台最后一个进程PID: \$! = $!"
echo "上一个命令最后参数: \$_ = $_"
SCRIPT

$ chmod +x special_vars.sh
$ ./special_vars.sh arg1 arg2 arg3 arg4 arg5 arg6 arg7 arg8 arg9 arg10 arg11

脚本名: $0 = ./special_vars.sh
第1个参数: $1 = arg1
第2个参数: $2 = arg2
第10个参数: ${10} = arg10
参数个数: $# = 11
所有参数($*): arg1 arg2 arg3 arg4 arg5 arg6 arg7 arg8 arg9 arg10 arg11
所有参数($@): arg1 arg2 arg3 arg4 arg5 arg6 arg7 arg8 arg9 arg10 arg11
上条命令退出码: $? = 0
当前进程PID: $$ = 12345
后台最后一个进程PID: $! = 12350
上一个命令最后参数: $_ = arg11
```

**`$*` 与 `$@` 的区别**：

```bash
# $* — 所有参数合并为一个字符串（用 IFS 第一个字符分隔）
# $@ — 每个参数是独立字符串（加引号时 "$@" 保留参数边界）

cat > star_vs_at.sh << 'WRAPPER'
#!/bin/bash
echo "=== \$* (不加引号) ==="
for arg in $*; do echo "  [$arg]"; done

echo "=== \$@ (不加引号) ==="
for arg in $@; do echo "  [$arg]"; done

echo '=== "$*" (加引号) ==='
for arg in "$*"; do echo "  [$arg]"; done

echo '=== "$@" (加引号) ==='
for arg in "$@"; do echo "  [$arg]"; done
WRAPPER

$ chmod +x star_vs_at.sh
$ ./star_vs_at.sh "arg one" "arg two" "arg three"
=== $* (不加引号) ===
  [arg]
  [one]
  [arg]
  [two]
  [arg]
  [three]
=== $@ (不加引号) ===
  [arg]
  [one]
  [arg]
  [two]
  [arg]
  [three]
=== "$*" (加引号) ===
  [arg one arg two arg three]          # ← 一个字符串！
=== "$@" (加引号) ===
  [arg one]
  [arg two]
  [arg three]                           # ← 三个独立字符串！
```

> **结论**：始终用 `"$@"` 传递参数列表。

---

## 7.4 字符串操作

```bash
s="Hello World Linux"

# 获取字符串长度
echo ${#s}                     # 17

# 提取子串
echo ${s:0:5}                  # Hello
echo ${s:6:5}                  # World
echo ${s: -5}                  # Linux（从末尾取 5 个字符，注意空格）

# 删除前缀（# 最短匹配，## 最长匹配）
echo ${s#* }                   # World Linux（删除到第一个空格）
echo ${s##* }                  # Linux（删除到最后一个空格）

# 删除后缀（% 最短匹配，%% 最长匹配）
echo ${s% *}                   # Hello World
echo ${s%% *}                  # Hello

# 替换（/ 首次，// 全部）
echo ${s/World/Earth}          # Hello Earth Linux
echo ${s//l/L}                 # HeLLo WorLd Linux（所有 l 替换为 L）

# 模式匹配
echo ${s/#Hello/Hi}            # Hi World Linux（匹配前缀）
echo ${s/%Linux/Unix}          # Hello World Unix（匹配后缀）

# 默认值
unset var
echo ${var:-"default"}         # default（var 未设置或空时使用）
echo ${var:="value"}           # var 未设置时赋值为 value
echo ${var:?"error: var not set"}  # var 未设置时报错退出
echo ${var:+"alt"}             # var 已设置时使用 alt
```

---

## 7.5 数组

```bash
# 定义数组
fruits=("apple" "banana" "cherry" "date")
numbers=(1 2 3 4 5)
mixed=("hello" 42 true "/path/to/file")

# 访问元素
echo ${fruits[0]}              # apple（索引从 0 开始）
echo ${fruits[1]}              # banana
echo ${fruits[-1]}             # date（最后元素）

# 获取所有元素
echo ${fruits[@]}              # apple banana cherry date
echo ${fruits[*]}              # 同上

# 获取数组长度
echo ${#fruits[@]}             # 4（元素个数）
echo ${#fruits[0]}             # 5（第一个元素的字符长度）

# 追加元素
fruits+=("elderberry")
echo ${fruits[@]}              # apple banana cherry date elderberry

# 切片
echo ${fruits[@]:1:3}          # banana cherry date

# 删除元素
unset fruits[2]
echo ${fruits[@]}              # apple banana date elderberry

# 遍历数组
for fruit in "${fruits[@]}"; do
    echo "水果: $fruit"
done

# 使用索引遍历
for ((i=0; i<${#fruits[@]}; i++)); do
    echo "[$i] = ${fruits[$i]}"
done

# 关联数组（Bash 4+）
declare -A user_info
user_info=(
    [name]="Alice"
    [age]=30
    [role]="admin"
)
echo "用户名: ${user_info[name]}"
echo "年龄:   ${user_info[age]}"

# 遍历关联数组
for key in "${!user_info[@]}"; do
    echo "$key => ${user_info[$key]}"
done
```

---

## 7.6 算术运算

```bash
# 方法 1：$(( )) — 推荐
result=$((10 + 5))
echo $result                                   # 15
echo $((result * 2))                           # 30
echo $((10 ** 3))                              # 1000（幂运算）
echo $((10 / 3))                               # 3（整数除法）
echo $((10 % 3))                               # 1（取模）

# 方法 2：let 命令
let "a = 5 + 3"
let "b = a * 2"
let "c = b++"
echo "a=$a, b=$b, c=$c"                        # a=8, b=17, c=16

# 方法 3：expr（老旧方式）
result=$(expr 10 + 5)
echo $result                                   # 15

# 浮点运算：使用 bc
echo "scale=4; 10 / 3" | bc                    # 3.3333
echo "sqrt(2)" | bc -l                          # 1.4142135623...
echo "s(3.14159/2)" | bc -l                     # .9999999999...（sin 函数）

# bc 在脚本中的应用
radius=5.0
pi=3.14159
area=$(echo "scale=2; $pi * $radius * $radius" | bc)
echo "圆面积: $area"                            # 圆面积: 78.53
```

---

## 7.7 条件测试

### 7.7.1 test, [ ], [[ ]] 对比

```bash
# test 命令（最原始）
$ test -f /etc/passwd && echo "文件存在"

# [ ] POSIX 标准（test 的别名，需要空格分隔）
$ [ -f /etc/passwd ] && echo "文件存在"

# [[ ]] Bash 关键字（功能更强，推荐在 bash 脚本中使用）
$ [[ -f /etc/passwd && -r /etc/passwd ]] && echo "文件存在且可读"
```

| 特性 | `[ ]` (test) | `[[ ]]` (Bash) |
|------|:---:|:---:|
| 字符串比较 | `=` / `!=` | `=` / `==` / `!=` / `=~`(正则) |
| 模式匹配 | ❌ | ✅ `[[ $var == *.txt ]]` |
| 正则匹配 | ❌ | ✅ `[[ $var =~ ^[0-9]+$ ]]` |
| && / \|\| | 需在方括号外 `[ A ] && [ B ]` | 可在方括号内 `[[ A && B ]]` |
| 单词拆分 | 会拆分未引号变量 | 不会拆分 |
| 可移植性 | ✅ POSIX（dash/sh） | ❌ 仅 Bash/Zsh |

### 7.7.2 if 语句

```bash
#!/bin/bash

read -p "请输入一个数字: " num

if [[ $num -gt 100 ]]; then
    echo "大于 100"
elif [[ $num -eq 100 ]]; then
    echo "等于 100"
elif [[ $num -ge 50 ]]; then
    echo "在 50 到 99 之间"
else
    echo "小于 50"
fi

# 一行写法（注意分号）
if [ "$1" = "start" ]; then echo "启动中..."; fi
```

### 7.7.3 case 语句

```bash
#!/bin/bash

read -p "请选择操作 (start|stop|restart|status): " action

case "$action" in
    start|START)
        echo "启动服务..."
        sudo systemctl start nginx
        ;;
    stop|STOP)
        echo "停止服务..."
        sudo systemctl stop nginx
        ;;
    restart)
        echo "重启服务..."
        sudo systemctl restart nginx
        ;;
    status)
        echo "服务状态:"
        systemctl status nginx --no-pager
        ;;
    *)
        echo "错误: 未知操作 '$action'"
        echo "用法: $0 {start|stop|restart|status}"
        exit 1
        ;;
esac

# 模式匹配
filename="photo.jpg"
case "$filename" in
    *.jpg|*.jpeg) echo "JPEG 图像文件" ;;
    *.png)        echo "PNG 图像文件" ;;
    *.tar.gz)     echo "Gzip 压缩的 Tar 归档" ;;
    *.tar.bz2)    echo "Bzip2 压缩的 Tar 归档" ;;
    *)            echo "未知文件类型" ;;
esac
```

---

## 7.8 循环

### 7.8.1 for 循环

```bash
# 遍历列表
for fruit in apple banana cherry date; do
    echo "水果: $fruit"
done

# 遍历命令输出（注意 IFS 的影响）
for user in $(cut -d: -f1 /etc/passwd); do
    echo "用户: $user"
done

# 遍历文件
for file in /var/log/*.log; do
    echo "日志文件: $file"
    wc -l "$file"
done

# C 风格 for 循环
for ((i=1; i<=5; i++)); do
    echo "迭代 #$i"
done

# for ((...)) 算 1 到 100 的和
sum=0
for ((i=1; i<=100; i++)); do
    ((sum += i))
done
echo "1-100 的和 = $sum"    # 5050
```

### 7.8.2 while 循环

```bash
# 计数器
count=1
while [[ $count -le 5 ]]; do
    echo "计数: $count"
    ((count++))
done

# 逐行读取文件
while IFS= read -r line; do
    echo "行: $line"
done < /etc/hosts

# 无限循环 + 退出条件
while true; do
    read -p "输入 'quit' 退出: " input
    if [[ "$input" == "quit" ]]; then
        break
    fi
    echo "你输入了: $input"
done
```

### 7.8.3 until 循环

```bash
# until 与 while 相反：条件为假时执行
count=1
until [[ $count -gt 5 ]]; do
    echo "计数: $count"
    ((count++))
done
```

### 7.8.4 break, continue, shift

```bash
# break [n]：退出 n 层循环
for i in {1..5}; do
    for j in {1..5}; do
        if [[ $((i * j)) -gt 10 ]]; then
            echo "break: i=$i, j=$j, i*j=$((i*j))"
            break 2    # 退出两层循环
        fi
    done
done

# continue [n]：跳过本次循环的后续代码，继续下一次
for i in {1..10}; do
    if (( i % 2 == 0 )); then
        continue    # 跳过偶数
    fi
    echo "奇数: $i"
done

# shift：移动位置参数
process_args() {
    while [[ $# -gt 0 ]]; do
        case "$1" in
            -f|--file)  echo "文件: $2"; shift 2 ;;
            -v|--verbose) echo "详细模式开启"; shift ;;
            *) echo "未知参数: $1"; shift ;;
        esac
    done
}
process_args -f data.txt -v --other
```

---

## 7.9 函数

```bash
#!/bin/bash

# 函数定义
greet() {
    echo "Hello, $1! You are $2 years old."
}

# 另一种定义方式（function 关键字可选）
function add() {
    local result=$(( $1 + $2 ))   # local 声明局部变量
    return $result                # return 只能返回 0-255 的数字！
}

# 更实用的返回值方式（通过 echo）
multiply() {
    local a=$1
    local b=$2
    echo $((a * b))
}

# 调用函数
greet "Alice" 25                       # Hello, Alice! You are 25 years old.

add 5 3
echo "结果: $?"                         # 结果: 8

result=$(multiply 7 8)
echo "7 × 8 = $result"                 # 7 × 8 = 56

# 全局 vs 局部变量
global_var="I am global"

test_scope() {
    local local_var="I am local"
    global_var="Modified in function"   # 修改全局变量
    echo "内部: local_var=$local_var"
    echo "内部: global_var=$global_var"
}

test_scope
echo "外部: local_var=${local_var:-未定义}"   # 未定义
echo "外部: global_var=$global_var"            # Modified in function
```

---

## 7.10 read 交互输入

```bash
# 基本输入
read -p "请输入用户名: " username
echo "你好, $username!"

# 隐藏输入（密码）
read -s -p "请输入密码: " password
echo  # 换行
echo "密码已接收（长度: ${#password}）"

# 超时输入
if read -t 10 -p "10 秒内输入（超时默认 yes）[Y/n]: " answer; then
    echo "你输入了: $answer"
else
    echo "超时，使用默认值 yes"
    answer="yes"
fi

# 限制字符数
read -n 1 -p "按任意键继续..." key
echo
echo "你按了: $key"
```

---

## 7.11 输出颜色

```bash
#!/bin/bash

# ANSI 颜色代码
# 格式: \033[<样式>;<前景色>;<背景色>m

# 基本颜色定义
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
MAGENTA='\033[0;35m'
CYAN='\033[0;36m'
WHITE='\033[1;37m'
NC='\033[0m'        # No Color（重置）

# 样式
BOLD='\033[1m'
DIM='\033[2m'
UNDERLINE='\033[4m'
BLINK='\033[5m'
REVERSE='\033[7m'

echo -e "${GREEN}[  OK  ]${NC} 服务启动成功"
echo -e "${RED}[FAILED]${NC} 服务启动失败"
echo -e "${YELLOW}[WARN]${NC} 磁盘使用率超过 80%"
echo -e "${BLUE}[ INFO]${NC} 正在执行备份..."
echo -e "${BOLD}${RED}错误:${NC} 文件不存在"

# 实用日志函数
log_info()  { echo -e "${CYAN}[$(date '+%H:%M:%S')] [INFO]${NC} $*"; }
log_ok()    { echo -e "${GREEN}[$(date '+%H:%M:%S')] [ OK ]${NC} $*"; }
log_warn()  { echo -e "${YELLOW}[$(date '+%H:%M:%S')] [WARN]${NC} $*"; }
log_error() { echo -e "${RED}[$(date '+%H:%M:%S')] [ERR ]${NC} $*" >&2; }

log_info "开始备份"
log_ok "备份完成"
log_warn "磁盘空间 85%"
log_error "连接超时"
```

---

## 7.12 文件测试运算符

```bash
#!/bin/bash

FILE="/etc/passwd"
DIR="/var/log"

# 基础存在性测试
[[ -e $FILE ]]  && echo "$FILE 存在"         # -e: 存在（任何类型）
[[ -f $FILE ]]  && echo "$FILE 是普通文件"    # -f: 普通文件
[[ -d $DIR ]]   && echo "$DIR 是目录"        # -d: 目录
[[ -L $FILE ]]  && echo "$FILE 是符号链接"     # -L: 符号链接
[[ -b /dev/sda ]] && echo "/dev/sda 是块设备" # -b: 块设备

# 权限测试
[[ -r $FILE ]] && echo "可读"
[[ -w $FILE ]] && echo "可写"
[[ -x $FILE ]] && echo "可执行"
[[ -u $FILE ]] && echo "有 SUID 位"
[[ -g $FILE ]] && echo "有 SGID 位"

# 内容测试
[[ -s $FILE ]] && echo "文件非空"            # -s: 文件大小 > 0
[[ -z "$var" ]] && echo "变量为空"           # -z: 字符串为空

# 时间比较
[[ file1 -nt file2 ]] && echo "file1 比 file2 新"
[[ file1 -ot file2 ]] && echo "file1 比 file2 旧"
[[ file1 -ef file2 ]] && echo "file1 和 file2 是同一文件（硬链接）"

# 字符串测试
str1="hello"
str2="world"
[[ $str1 = $str2 ]]   && echo "相等"
[[ $str1 != $str2 ]]  && echo "不相等"
[[ $str1 < $str2 ]]   && echo "str1 字母序更小"
[[ -n $str1 ]]        && echo "str1 非空"
```

---

## 7.13 调试技巧

### 7.13.1 Bash 调试选项

```bash
#!/bin/bash

# 开启所有调试选项（严格模式）
set -e          # 任何命令返回非零退出时立即退出
set -u          # 使用未定义变量时报错
set -o pipefail # 管道中任何命令失败则整条管道失败
set -x          # 执行前打印每条命令（最常用的调试方式）

# 一行开启
set -euxo pipefail

# 仅调试部分代码
# ... 正常代码 ...

set -x          # 开始跟踪
echo "这部分会被输出调试信息"
result=$(ls -la /tmp)
echo "result = $result"
set +x          # 停止跟踪

echo "这部分不会再打印调试信息"
```

### 7.13.2 调试输出示例

```bash
# 创建测试脚本 debug_demo.sh
#!/bin/bash
set -x
name="Alice"
greeting="Hello, $name"
echo "$greeting"
set +x
echo "Done"

# 运行结果：
# $ ./debug_demo.sh
# + name=Alice
# + greeting='Hello, Alice'
# + echo 'Hello, Alice'
# Hello, Alice
# + set +x
# Done
```

### 7.13.3 shellcheck 静态检查

```bash
# 安装 shellcheck
$ sudo apt install shellcheck

# 检查脚本
$ shellcheck my_script.sh

In my_script.sh line 5:
    echo $var
         ^-- SC2086: Double quote to prevent globbing and word splitting.

In my_script.sh line 10:
    if [ $a == $b ]; then
         ^-- SC2086: Double quote to prevent globbing and word splitting.
                ^-- SC2086: Double quote to prevent globbing and word splitting.

# 忽略特定规则（在代码中加注释）
# shellcheck disable=SC2086
echo $var
```

---

## 7.14 trap 信号捕获

```bash
#!/bin/bash

# 定义清理函数
cleanup() {
    echo ""
    echo "[CLEANUP] 清理临时文件..."
    rm -rf /tmp/myscript-$$
    echo "[CLEANUP] 完成"
}

# 注册 trap（捕获以下信号时执行 cleanup）
# SIGINT(2)  : Ctrl+C
# SIGTERM(15): kill 默认信号
# EXIT       : 脚本正常退出时
trap cleanup SIGINT SIGTERM EXIT

# 创建临时目录
TMPDIR=$(mktemp -d /tmp/myscript-XXXXXX)
echo "临时目录: $TMPDIR"

# 模拟长时间运行的工作
echo "开始工作（按 Ctrl+C 中断）..."
for i in {1..30}; do
    echo -n "."
    sleep 1
done
echo ""
echo "工作完成"

# 正常退出时 EXIT trap 也会触发 cleanup
```

---

## 7.15 完整实战脚本

### 实战 1：系统信息收集脚本

```bash
#!/usr/bin/env bash
#==========================================================================
# 文件名: sysinfo.sh
# 功能:   收集系统基础信息并生成报告
# 用法:   ./sysinfo.sh [--html]
#==========================================================================

set -euo pipefail

readonly SCRIPT_NAME="$(basename "$0")"
readonly OUTPUT_FILE="${1:-/tmp/sysinfo-$(date +%Y%m%d-%H%M%S).txt}"

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
NC='\033[0m'

# 打印节标题 -----------------------------------------------------------
section() {
    echo ""
    echo "========================================"
    echo "  $1"
    echo "========================================"
}

# 收集信息并输出 -------------------------------------------------------
collect_system_info() {
    section "系统基本信息"
    echo "主机名          : $(hostname)"
    echo "内核版本        : $(uname -r)"
    echo "发行版信息      : $(lsb_release -d 2>/dev/null | cut -f2)"
    echo "运行时间        : $(uptime -p | sed 's/^up //')"
    echo "当前用户        : $(whoami)"
    echo "当前时间        : $(date '+%Y-%m-%d %H:%M:%S')"

    section "CPU 信息"
    echo "CPU 型号        : $(lscpu | grep 'Model name' | cut -d':' -f2 | xargs)"
    echo "CPU 核心数      : $(nproc)"
    echo "CPU 架构        : $(uname -m)"
    echo "CPU 负载 (1/5/15): $(cut -d' ' -f1-3 /proc/loadavg)"
    echo ""
    echo "CPU 使用率:"
    top -bn1 | grep "Cpu(s)" || true

    section "内存信息"
    free -h

    section "磁盘信息"
    df -hT --exclude-type=tmpfs --exclude-type=devtmpfs

    section "网络信息"
    echo "网络接口:"
    ip -brief addr show | grep -v "^lo"
    echo ""
    echo "默认网关:"
    ip route | grep "^default"
    echo ""
    echo "DNS 服务器:"
    grep 'nameserver' /etc/resolv.conf || resolvectl dns 2>/dev/null | head -3

    section "系统用户"
    echo "登录用户:"
    who
    echo ""
    echo "拥有 shell 的用户:"
    grep -E '(/bin/bash|/bin/zsh)$' /etc/passwd | cut -d: -f1 | tr '\n' ' '
    echo ""

    section "最近登录"
    last -n 5 2>/dev/null || true

    section "重大错误日志 (journalctl)"
    journalctl -p err -n 10 --no-pager 2>/dev/null || echo "  无 journalctl 访问"
}

# 主函数 ---------------------------------------------------------------
main() {
    echo -e "${CYAN}===================================${NC}"
    echo -e "${CYAN}   系统信息收集工具${NC}"
    echo -e "${CYAN}===================================${NC}"

    collect_system_info | tee "$OUTPUT_FILE"
    echo ""
    echo -e "${GREEN}报告已保存到: $OUTPUT_FILE${NC}"
}

main "$@"
```

### 实战 2：日志轮转备份脚本

```bash
#!/usr/bin/env bash
#==========================================================================
# 文件名: log-rotate-backup.sh
# 功能:   打包压缩日志文件，按日期命名，自动清理旧备份
# 用法:   ./log-rotate-backup.sh
# 建议 crontab: 0 2 * * * /opt/scripts/log-rotate-backup.sh
#==========================================================================

set -euo pipefail

#---- 配置区域 ----------------------------------------------------------
BACKUP_SRC="/var/log/myapp"           # 要备份的日志目录
BACKUP_DST="/backup/logs"             # 备份目标目录
RETENTION_DAYS=30                     # 保留天数
EXCLUDE_PATTERNS=("*.gz" "*.tmp")     # 排除的文件模式

readonly LOG_FILE="/var/log/backup-$(date +%Y%m%d).log"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"; }

#---- 主逻辑 ------------------------------------------------------------
main() {
    log "========== 日志备份任务开始 =========="

    # 检查源目录
    if [[ ! -d "$BACKUP_SRC" ]]; then
        log "错误: 源目录 $BACKUP_SRC 不存在"
        exit 1
    fi

    # 创建备份目标目录
    mkdir -p "$BACKUP_DST"

    # 构建排除参数
    local exclude_args=()
    for pattern in "${EXCLUDE_PATTERNS[@]}"; do
        exclude_args+=(--exclude="$pattern")
    done

    # 构建备份文件名
    local timestamp=$(date +%Y%m%d-%H%M%S)
    local hostname_short=$(hostname -s)
    local backup_file="${BACKUP_DST}/logs-${hostname_short}-${timestamp}.tar.gz"

    # 执行备份
    log "正在备份 $BACKUP_SRC → $backup_file"
    if tar -czf "$backup_file" "${exclude_args[@]}" -C "$(dirname "$BACKUP_SRC")" \
           "$(basename "$BACKUP_SRC")"; then
        local size=$(du -h "$backup_file" | cut -f1)
        log "备份成功: $backup_file ($size)"
    else
        log "错误: 备份失败"
        exit 1
    fi

    # 清理旧备份
    log "清理 $RETENTION_DAYS 天前的旧备份..."
    local deleted=0
    while IFS= read -r old_file; do
        log "  删除: $old_file"
        rm -f "$old_file"
        ((deleted++))
    done < <(find "$BACKUP_DST" -name "logs-*.tar.gz" -mtime +"$RETENTION_DAYS" 2>/dev/null)

    log "清理了 $deleted 个旧备份文件"

    # 显示当前备份状态
    log "当前备份文件:"
    ls -lh "$BACKUP_DST"/*.tar.gz 2>/dev/null | tail -5 | while read -r line; do
        log "  $line"
    done

    log "========== 日志备份任务结束 =========="
}

main "$@"
```

### 实战 3：批量用户创建脚本

```bash
#!/usr/bin/env bash
#==========================================================================
# 文件名: batch-create-users.sh
# 功能:   从 CSV 文件批量创建用户，设置 sudo 权限，生成随机密码
# CSV 格式: username,fullname,groups,sudo(yes/no)
# 用法:   sudo ./batch-create-users.sh users.csv
#==========================================================================

set -euo pipefail

readonly CSV_FILE="${1:-}"
readonly LOG_FILE="/var/log/user-creation-$(date +%Y%m%d-%H%M%S).log"
readonly PASSWORD_FILE="/root/new-users-passwords-$(date +%Y%m%d).txt"

#---- 颜色 -----
GREEN='\033[0;32m'; RED='\033[0;31m'; YELLOW='\033[1;33m'; NC='\033[0m'

#---- 检查权限 ----------------------------------------------------------
if [[ $EUID -ne 0 ]]; then
    echo -e "${RED}错误: 必须以 root 身份运行此脚本${NC}"
    exit 1
fi

if [[ -z "$CSV_FILE" ]]; then
    echo "用法: $0 <users.csv>"
    exit 1
fi

if [[ ! -f "$CSV_FILE" ]]; then
    echo -e "${RED}错误: 文件 $CSV_FILE 不存在${NC}"
    exit 1
fi

#---- 工具函数 ----------------------------------------------------------
log() { echo "[$(date '+%H:%M:%S')] $*" | tee -a "$LOG_FILE"; }

generate_password() {
    # 生成 16 位随机密码
    openssl rand -base64 12 2>/dev/null || \
        LC_ALL=C tr -dc 'A-Za-z0-9!@#$%^&*' < /dev/urandom | head -c 16
}

#---- 主逻辑 ------------------------------------------------------------
main() {
    log "========== 批量用户创建开始 =========="
    log "CSV 文件: $CSV_FILE"
    log "密码文件: $PASSWORD_FILE"

    # 初始化密码文件
    echo "# 新用户密码 - $(date)" > "$PASSWORD_FILE"
    chmod 600 "$PASSWORD_FILE"

    local total=0
    local success=0
    local failed=0

    # 跳过标题行，逐行处理
    { read -r header;   # 跳过标题行
      while IFS=',' read -r username fullname groups sudo_flag; do

        # 清理空白
        username=$(echo "$username" | xargs)
        fullname=$(echo "$fullname" | xargs)
        groups=$(echo "$groups" | xargs)
        sudo_flag=$(echo "$sudo_flag" | xargs | tr '[:upper:]' '[:lower:]')

        ((total++))
        log ""
        log "--- 处理用户: $username ---"

        # 检查用户是否已存在
        if id "$username" &>/dev/null; then
            log "${YELLOW}  跳过: 用户 $username 已存在${NC}"
            ((failed++))
            continue
        fi

        # 生成密码
        local password
        password=$(generate_password)

        # 创建用户
        if useradd -m -c "$fullname" -s /bin/bash "$username" 2>>"$LOG_FILE"; then
            # 设置密码
            echo "$username:$password" | chpasswd

            # 强制首次登录修改密码
            chage -d 0 "$username"

            log "${GREEN}  用户 $username 创建成功${NC}"
            echo "$username:$password" >> "$PASSWORD_FILE"
            ((success++))
        else
            log "${RED}  创建用户 $username 失败${NC}"
            ((failed++))
            continue
        fi

        # 添加附加组
        if [[ -n "$groups" && "$groups" != "none" ]]; then
            IFS=';' read -ra group_array <<< "$groups"
            for grp in "${group_array[@]}"; do
                grp=$(echo "$grp" | xargs)
                if grep -q "^${grp}:" /etc/group; then
                    usermod -aG "$grp" "$username"
                    log "  添加组: $grp"
                else
                    log "  ${YELLOW}警告: 组 $grp 不存在，跳过${NC}"
                fi
            done
        fi

        # 设置 sudo 权限
        if [[ "$sudo_flag" == "yes" ]]; then
            usermod -aG sudo "$username"
            log "  已授予 sudo 权限"
        fi

      done; } < "$CSV_FILE"

    # 汇总报告
    log ""
    log "=========================================="
    log "  批量创建完成"
    log "    总计: $total"
    log "    成功: $success"
    log "    失败: $failed"
    log "  密码文件: $PASSWORD_FILE"
    log "=========================================="
}

main "$@"
```

### 实战 4：服务健康检查脚本

```bash
#!/usr/bin/env bash
#==========================================================================
# 文件名: health-check.sh
# 功能:   检查服务健康状态（URL 可达性、进程存活、磁盘空间）
# 告警阈值: 磁盘 85%, URL 超时 5s
# 用法:   ./health-check.sh
#==========================================================================

set -euo pipefail

#---- 配置 --------------------------------------------------------------
readonly ALERT_EMAIL="admin@example.com"
readonly DISK_THRESHOLD=85
readonly URL_TIMEOUT=5
readonly LOG_FILE="/var/log/health-check.log"

# 要检查的 URL 列表
declare -A URLS=(
    ["https://example.com"]="200"
    ["https://api.example.com/health"]="200"
    ["http://localhost:8080/ping"]="200"
)

# 必须要运行的进程
readonly REQUIRED_PROCESSES=("sshd" "nginx" "mysqld")

GREEN='\033[0;32m'; RED='\033[0;31m'; YELLOW='\033[1;33m'; NC='\033[0m'

healthy=true

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"; }

#---- 检查函数 ----------------------------------------------------------
check_urls() {
    log ">>> URL 可达性检查"
    for url in "${!URLS[@]}"; do
        local expected_code="${URLS[$url]}"
        local actual_code
        actual_code=$(curl -s -o /dev/null -w "%{http_code}" \
                             --max-time "$URL_TIMEOUT" "$url" 2>/dev/null || echo "000")

        if [[ "$actual_code" == "$expected_code" ]]; then
            log "  ${GREEN}[OK]${NC} $url → $actual_code"
        else
            log "  ${RED}[FAIL]${NC} $url → 期望 $expected_code, 实际 $actual_code"
            healthy=false
        fi
    done
}

check_processes() {
    log ">>> 进程存活检查"
    for proc in "${REQUIRED_PROCESSES[@]}"; do
        if pgrep -x "$proc" > /dev/null; then
            local pid_count
            pid_count=$(pgrep -c "$proc")
            log "  ${GREEN}[OK]${NC} $proc (${pid_count} 个进程)"
        else
            log "  ${RED}[FAIL]${NC} $proc 未运行"
            healthy=false
        fi
    done
}

check_disk() {
    log ">>> 磁盘空间检查"
    df -h --exclude-type=tmpfs --exclude-type=devtmpfs | tail -n +2 | while read -r line; do
        local usage_percent
        usage_percent=$(echo "$line" | awk '{print $5}' | sed 's/%//')
        local mount_point
        mount_point=$(echo "$line" | awk '{print $6}')

        if [[ $usage_percent -ge $DISK_THRESHOLD ]]; then
            log "  ${RED}[WARN]${NC} $mount_point 使用率 ${usage_percent}% >= ${DISK_THRESHOLD}%"
            healthy=false
        else
            log "  ${GREEN}[OK]${NC} $mount_point ${usage_percent}%"
        fi
    done
}

check_memory() {
    log ">>> 内存使用检查"
    local mem_used
    mem_used=$(free | grep Mem | awk '{printf "%.0f", $3/$2 * 100}')
    log "  内存使用率: ${mem_used}%"
    if [[ $mem_used -ge 90 ]]; then
        log "  ${RED}[WARN]${NC} 内存使用率过高"
        healthy=false
    fi
}

check_load() {
    log ">>> 系统负载检查"
    local load
    load=$(cut -d' ' -f1 /proc/loadavg)
    local cores
    cores=$(nproc)
    log "  1 分钟负载: $load (CPU 核心数: $cores)"
    if (( $(echo "$load > $cores * 1.5" | bc -l 2>/dev/null || echo 0) )); then
        log "  ${YELLOW}[WARN]${NC} 负载偏高"
    fi
}

send_alert() {
    log ">>> 发送告警"
    if command -v mail &>/dev/null; then
        echo "[$(date)] 服务健康检查异常，请立即查看 $LOG_FILE" | \
            mail -s "[告警] 服务健康检查失败" "$ALERT_EMAIL"
        log "  告警邮件已发送至 $ALERT_EMAIL"
    else
        log "  ${YELLOW}[WARN]${NC} mail 命令不可用，无法发送告警"
    fi
}

#---- 主逻辑 ------------------------------------------------------------
main() {
    log "========== 健康检查开始 =========="

    check_urls
    check_processes
    check_disk
    check_memory
    check_load

    log "========== 健康检查完成 =========="

    if [[ "$healthy" == "false" ]]; then
        log "${RED}结果: 存在异常！${NC}"
        send_alert
        exit 1
    else
        log "${GREEN}结果: 一切正常${NC}"
        exit 0
    fi
}

main "$@"
```

### 实战 5：目录同步脚本（rsync + 锁文件 + 排除列表）

```bash
#!/usr/bin/env bash
#==========================================================================
# 文件名: dir-sync.sh
# 功能:   使用 rsync 同步目录，支持排除列表和锁文件防止并发
# 用法:   ./dir-sync.sh
#==========================================================================

set -euo pipefail

#---- 配置 --------------------------------------------------------------
readonly SOURCE_DIR="/data/source"
readonly DEST_DIR="/backup/sync-target"
readonly LOCK_FILE="/tmp/dir-sync.lock"
readonly EXCLUDE_FILE="/etc/dir-sync-exclude.txt"
readonly LOG_FILE="/var/log/dir-sync.log"
readonly RSYNC_OPTS="-avz --delete --progress"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"; }

#---- 锁文件管理 --------------------------------------------------------
acquire_lock() {
    exec 200>"$LOCK_FILE"
    if ! flock -n 200; then
        log "错误: 脚本已在运行中（锁文件 $LOCK_FILE）"
        exit 1
    fi
    # Clean exit 时自动释放锁
    trap 'flock -u 200; rm -f "$LOCK_FILE"' EXIT
}

#---- 预检查 ------------------------------------------------------------
preflight_check() {
    if [[ ! -d "$SOURCE_DIR" ]]; then
        log "错误: 源目录 $SOURCE_DIR 不存在"
        exit 1
    fi

    if ! command -v rsync &>/dev/null; then
        log "错误: rsync 未安装"
        exit 1
    fi

    # 创建目标目录
    mkdir -p "$DEST_DIR"

    # 创建默认排除文件
    if [[ ! -f "$EXCLUDE_FILE" ]]; then
        cat > "$EXCLUDE_FILE" << 'EXCLUDE_EOF'
# 排除这些文件/目录
*.tmp
*.swp
.cache/
.git/
node_modules/
__pycache__/
*.pyc
.DS_Store
*.lock
tmp/
logs/
EXCLUDE_EOF
        log "已创建默认排除文件: $EXCLUDE_FILE"
    fi
}

#---- 同步 --------------------------------------------------------------
do_sync() {
    log "========== 同步开始 =========="
    log "源: $SOURCE_DIR"
    log "目标: $DEST_DIR"

    local rsync_exclude_args=()
    if [[ -f "$EXCLUDE_FILE" ]]; then
        rsync_exclude_args=(--exclude-from="$EXCLUDE_FILE")
    fi

    local start_time
    start_time=$(date +%s)

    # 执行 rsync
    if rsync $RSYNC_OPTS "${rsync_exclude_args[@]}" \
             "$SOURCE_DIR/" "$DEST_DIR/" >> "$LOG_FILE" 2>&1; then
        local end_time=$(date +%s)
        local duration=$((end_time - start_time))
        log "同步成功（耗时 ${duration} 秒）"
    else
        log "错误: 同步失败，返回码 $?"
        exit 1
    fi

    # 显示同步结果
    log "目标目录大小: $(du -sh "$DEST_DIR" | cut -f1)"
    log "========== 同步结束 =========="
}

#---- 主逻辑 ------------------------------------------------------------
main() {
    acquire_lock
    preflight_check
    do_sync
}

main "$@"
```

---

## 7.16 实践练习

### 练习 1：基础脚本
编写一个脚本 `greet.sh`，接收一个名字参数，输出"你好, <名字>! 今天是 <当前日期>"。如果没有提供参数，提示用法并退出。

### 练习 2：变量操作
编写脚本处理以下字符串 `"Hello Bash Scripting World"`：
- 输出字符串长度
- 提取 "Bash Scripting" 子串
- 将 "World" 替换为 "Linux"
- 将第一个单词转为大写

### 练习 3：数组练习
定义一个包含 10 个不同 Linux 发行版名的数组，完成：
- 输出数组长度
- 遍历输出所有发行版
- 按字母排序后输出
- 删除第 3 个和第 7 个元素后再输出

### 练习 4：条件与循环
编写一个猜数字游戏：
- 生成 1-100 之间的随机数
- 提示用户输入猜测
- 告诉用户猜大了还是猜小了
- 统计猜测次数
- 猜中后输出祝贺信息和尝试次数

### 练习 5：函数
创建一个计算器脚本 `calc.sh`：
- 定义 `add`, `subtract`, `multiply`, `divide` 四个函数
- 通过命令行参数 `./calc.sh add 10 5` 调用
- 使用 `case` 判断操作类型
- 除法时检查除数为零

### 练习 6：日志分析
编写一个日志分析脚本：
- 读取 `/var/log/syslog`（或任意日志文件）
- 统计每种日志级别（INFO, WARN, ERROR）出现的次数
- 提取最近 10 条 ERROR 日志
- 输出最活跃的时间段（按小时统计）

### 练习 7：监控脚本
编写一个简单的进程监控脚本：
- 检查 `nginx` 是否运行
- 如果未运行，尝试启动它
- 如果启动失败，记录日志并发送邮件告警
- 每 60 秒检查一次（用 `sleep`）

### 练习 8：备份脚本
创建一个完整的数据库备份脚本：
- 接受数据库名作为参数
- 使用 `mysqldump` 导出（假设安装 MySQL）
- 用 `gzip` 压缩，文件名包含日期时间
- 检查备份文件完整性（大小 > 0）
- 删除 7 天前的旧备份
- 添加锁文件防止并发执行

---

> **📝 章节小结**  
> 本章从 Shell 基础概念讲起，逐步深入到变量、字符串、数组、条件测试、循环、函数等核心编程构造，并提供了 5 个完整的生产级实战脚本。掌握 Shell 脚本编程是 Linux 运维自动化的基石，建议将 8 个实践练习逐一完成，特别是第 6-8 题的综合脚本。
