# 第 13 章：容器技术入门（Docker + LXC/LXD）

## 目录

1. [容器 vs 虚拟机](#1-容器-vs-虚拟机)
2. [容器核心技术](#2-容器核心技术)
3. [Docker 安装](#3-docker-安装)
4. [Docker 核心概念](#4-docker-核心概念)
5. [Docker 基本操作](#5-docker-基本操作)
6. [Dockerfile 编写](#6-dockerfile-编写)
7. [Docker Compose](#7-docker-compose)
8. [数据管理](#8-数据管理)
9. [网络模式](#9-网络模式)
10. [镜像仓库](#10-镜像仓库)
11. [容器安全基础](#11-容器安全基础)
12. [LXC/LXD 系统容器](#12-lxclxd-系统容器)
13. [实践练习](#13-实践练习)

---

## 1. 容器 vs 虚拟机

```mermaid
graph TB
    subgraph "虚拟机架构"
        V1[App A] --- V2[App B]
        V1 --- G1[Guest OS A]
        V2 --- G2[Guest OS B]
        G1 --- H1[Hypervisor]
        G2 --- H1
        H1 --- I1[Host OS]
        I1 --- J1[Hardware]
    end

    subgraph "容器架构"
        C1[App A] --- C2[App B]
        C1 --- D1[Container Engine - Docker]
        C2 --- D1
        D1 --- E1[Host OS]
        E1 --- F1[Hardware]
    end

    style G1 fill:#ffcdd2
    style G2 fill:#ffcdd2
    style H1 fill:#fff9c4
    style D1 fill:#c8e6c9
```

| 维度 | 容器 | 虚拟机 |
|------|------|--------|
| **启动速度** | 秒级 | 分钟级 |
| **资源开销** | 共享内核，MB 级 | 独立 OS，GB 级 |
| **隔离性** | 进程级（共享内核） | 完全隔离（独立内核） |
| **可运行数量** | 一台机器可运行数百个 | 一台机器通常十几个 |
| **镜像大小** | MB 级 | GB 级 |
| **持久化** | 需要 Volume/Bind Mount | 自带虚拟磁盘 |
| **跨平台** | 同内核即可 | 完全跨平台 |
| **安全性** | 较弱（共享内核，容器逃逸风险） | 强（Hypervisor 隔离） |

**选择建议**：绝大多数应用部署场景用**容器**；需要完整操作系统环境、运行不同内核模块、或对安全隔离有极高要求时用**虚拟机**。

## 2. 容器核心技术

### 2.1 Linux Namespace（命名空间）— 隔离

Namespace 让每个容器看到自己独立的系统资源视图。Linux 内核目前支持 **8 种** Namespace：

| Namespace | 标志 | 隔离内容 |
|-----------|------|---------|
| **PID** | CLONE_NEWPID | 进程 ID（容器内 PID 1 不等于宿主机 PID 1） |
| **NET** | CLONE_NEWNET | 网络栈（独立网卡、IP、路由表、iptables） |
| **IPC** | CLONE_NEWIPC | 进程间通信（信号量、消息队列、共享内存） |
| **MNT** | CLONE_NEWNS | 文件系统挂载点 |
| **UTS** | CLONE_NEWUTS | 主机名和域名（uname -n） |
| **USER** | CLONE_NEWUSER | 用户和组 ID 映射（容器内 root ≠ 宿主机 root） |
| **Cgroup** | CLONE_NEWCGROUP | cgroup 根目录视图 |
| **Time** | CLONE_NEWTIME | 系统时间（Linux 5.6+） |

```bash
# 查看进程所属的 namespace
ls -la /proc/$$/ns/

# 列出系统中所有 namespace
ls -la /proc/*/ns/ | grep -E "pid|net|mnt"
```

### 2.2 cgroup v2（控制组）— 资源限制

cgroup 限制容器能使用的 CPU、内存、磁盘 I/O 等资源。

```bash
# 查看 cgroup v2 是否在用
mount | grep cgroup2
# 输出 cgroup2 on /sys/fs/cgroup type cgroup2

# 查看 cgroup 文件系统结构
ls /sys/fs/cgroup/

# 查看内存 cgroup 控制器
ls /sys/fs/cgroup/system.slice/
```

### 2.3 UnionFS（联合文件系统）— 镜像分层

Docker 镜像由多层只读层叠加组成，顶层是可写层（容器层）。当你修改文件时，使用**写时复制（Copy-on-Write）**。

```mermaid
graph TD
    subgraph "Docker 镜像分层"
        A[可写容器层<br/>Container Layer<br/>R/W] --> B[镜像层 3<br/>apt install nginx<br/>R/O]
        B --> C[镜像层 2<br/>COPY app /app<br/>R/O]
        C --> D[镜像层 1<br/>FROM ubuntu:24.04<br/>R/O]
    end

    style A fill:#c8e6c9
    style B fill:#e3f2fd
    style C fill:#e3f2fd
    style D fill:#e3f2fd
```

## 3. Docker 安装（Ubuntu 24.04）

```bash
# 1. 卸载旧版本（如果有）
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
    sudo apt remove $pkg -y
done

# 2. 安装依赖
sudo apt update
sudo apt install ca-certificates curl -y

# 3. 添加 Docker 官方 GPG 密钥
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 4. 添加 Docker 仓库
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. 安装 Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

# 6. 验证安装
sudo docker --version
sudo docker compose version

# 7. 将当前用户加入 docker 组（避免每次 sudo）
sudo usermod -aG docker $USER
# 重新登录后生效，或执行 newgrp docker
newgrp docker

# 8. 测试
docker run hello-world
```

## 4. Docker 核心概念

```mermaid
graph LR
    A[Dockerfile] -->|docker build| B[Image 镜像]
    B -->|docker run| C[Container 容器]
    B -->|docker push| D[Registry 仓库]
    D -->|docker pull| B
    C -->|docker commit| B

    style A fill:#fff9c4
    style B fill:#e1f5fe
    style C fill:#c8e6c9
    style D fill:#f3e5f5
```

| 概念 | 类比 | 说明 |
|------|------|------|
| **Image（镜像）** | 类（Class） | 只读模板，定义了容器运行所需的一切 |
| **Container（容器）** | 实例（Instance） | 镜像的运行态，有可写层 |
| **Registry（仓库）** | GitHub | 存储和分发镜像的地方 |
| **Dockerfile** | Makefile | 构建镜像的指令文件 |
| **Volume** | 外接 U 盘 | 持久化存储，与容器生命周期分离 |
| **Network** | 虚拟路由器 | 容器间通信的网络 |

## 5. Docker 基本操作

### 5.1 镜像管理

```bash
# 拉取镜像
docker pull nginx:latest          # 从 Docker Hub 拉取
docker pull ubuntu:24.04

# 列出本地镜像
docker images
docker image ls

# 查看镜像详情
docker inspect nginx:latest

# 查看镜像层历史
docker history nginx:latest

# 删除镜像
docker rmi nginx:latest
docker image prune -a             # 删除所有未使用的镜像

# 搜索镜像
docker search nginx
```

### 5.2 容器生命周期

```bash
# 运行容器
docker run -d --name my-nginx -p 8080:80 nginx:latest

# 列出容器
docker ps                          # 运行中的
docker ps -a                       # 全部（含已停止的）

# 停止/启动/重启
docker stop my-nginx
docker start my-nginx
docker restart my-nginx

# 删除容器
docker rm my-nginx
docker rm -f my-nginx              # 强制删除运行中的
docker container prune             # 删除所有已停止的容器
```

### 5.3 docker run 参数详解

```bash
docker run \
  -d \                        # --detach: 后台运行
  --name web \                # 容器名称
  -p 8080:80 \                # --publish: 端口映射 宿主机:容器
  -p 443:443 \
  -v /data:/usr/share/nginx/html \  # --volume: 挂载卷 宿主机:容器
  -v app-data:/var/lib/mysql \      # named volume
  -e MYSQL_ROOT_PASSWORD=secret \   # --env: 环境变量
  -e TZ=Asia/Shanghai \
  --restart always \           # 重启策略: no/on-failure/always/unless-stopped
  --memory 512m \              # 内存限制
  --cpus 1.5 \                 # CPU 限制
  --user 1000:1000 \           # 以指定用户运行
  --read-only \                # 只读文件系统
  --rm \                       # 退出后自动删除容器
  nginx:latest
```

### 5.4 容器交互

```bash
# 进入运行中的容器
docker exec -it my-nginx bash
docker exec -it my-nginx sh    # Alpine 没有 bash

# 查看日志
docker logs my-nginx
docker logs -f my-nginx        # -f: 持续跟踪
docker logs --tail 50 my-nginx # 最后 50 行

# 查看容器内进程
docker top my-nginx

# 查看资源使用
docker stats
docker stats my-nginx

# 复制文件
docker cp my-nginx:/etc/nginx/nginx.conf ./nginx.conf
docker cp ./index.html my-nginx:/usr/share/nginx/html/

# 查看容器详情
docker inspect my-nginx
docker inspect -f '{{.NetworkSettings.IPAddress}}' my-nginx

# 查看容器变更
docker diff my-nginx
```

## 6. Dockerfile 编写

### 6.1 核心指令

| 指令 | 作用 | 示例 |
|------|------|------|
| **FROM** | 指定基础镜像 | `FROM ubuntu:24.04` |
| **RUN** | 构建时执行命令 | `RUN apt update && apt install -y nginx` |
| **COPY** | 复制本地文件到镜像 | `COPY ./app /app` |
| **ADD** | 复制 + 自动解压 tar/URL | `ADD archive.tar.gz /app` |
| **WORKDIR** | 设置工作目录 | `WORKDIR /app` |
| **ENV** | 设置环境变量 | `ENV NODE_ENV=production` |
| **EXPOSE** | 声明容器监听端口 | `EXPOSE 80` |
| **CMD** | 容器默认启动命令 | `CMD ["nginx", "-g", "daemon off;"]` |
| **ENTRYPOINT** | 容器入口点 | `ENTRYPOINT ["/docker-entrypoint.sh"]` |
| **USER** | 切换运行用户 | `USER node` |
| **VOLUME** | 声明卷挂载点 | `VOLUME /data` |
| **ARG** | 构建参数 | `ARG VERSION=1.0` |
| **HEALTHCHECK** | 健康检查 | `HEALTHCHECK CMD curl -f http://localhost/` |

### 6.2 CMD vs ENTRYPOINT

```dockerfile
# ENTRYPOINT 定义容器入口（不可被 docker run 后的命令覆盖）
# CMD 定义默认参数（可以被覆盖）

# 场景 1：CMD 作为默认命令
CMD ["nginx", "-g", "daemon off;"]
# docker run my-image → 执行 nginx -g daemon off;
# docker run my-image bash → 执行 bash（覆盖了 CMD）

# 场景 2：ENTRYPOINT + CMD 组合
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
# docker run my-image → 执行 nginx -g "daemon off;"
# docker run my-image -t → 执行 nginx -t（CMD 参数被替换）

# 场景 3：脚本入口
ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["nginx", "-g", "daemon off;"]
# 脚本收到 CMD 作为参数：/docker-entrypoint.sh nginx -g daemon off;
```

### 6.3 多阶段构建

```dockerfile
# ============ 阶段 1: 构建 ============
FROM golang:1.22 AS builder
WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o app .

# ============ 阶段 2: 运行 ============
FROM alpine:3.20
RUN apk add --no-cache ca-certificates tzdata
ENV TZ=Asia/Shanghai
COPY --from=builder /build/app /usr/local/bin/app
USER 1000:1000
EXPOSE 8080
CMD ["/usr/local/bin/app"]
```

**多阶段构建的优势**：最终镜像只包含运行时需要的文件，不含编译工具链和源码，**镜像体积可缩小 80%–90%**。

### 6.4 优化技巧

1. **合并 RUN 指令减少层数**：
   ```dockerfile
   # 不好
   RUN apt update
   RUN apt install -y nginx
   RUN apt clean

   # 好
   RUN apt update && apt install -y nginx && apt clean && rm -rf /var/lib/apt/lists/*
   ```

2. **利用层缓存**：将不常变的放在前面
   ```dockerfile
   # 先复制依赖文件，再复制源码
   COPY package.json package-lock.json ./
   RUN npm ci --production
   COPY . .
   ```

3. **选择合适的基础镜像**：
   - `alpine`：最小（~5MB），适合 Go/Rust/静态编译语言
   - `slim`：精简 Debian（~80MB），适合 Python/Node.js
   - `ubuntu`：完整 Ubuntu（~77MB），适合需要系统依赖的场景

4. **使用 .dockerignore**：
   ```
   node_modules
   .git
   .env
   *.md
   Dockerfile
   dist
   ```

### 6.5 实战：Nginx 静态网站容器化

```bash
# 创建项目目录
mkdir -p ~/docker-nginx-demo && cd ~/docker-nginx-demo

# 创建网页内容
echo '<!DOCTYPE html><html lang="zh-CN"><head><meta charset="UTF-8"><title>Docker Demo</title></head><body><h1>Hello from Docker!</h1><p>这个页面运行在 Nginx 容器中</p></body></html>' > index.html

# 创建 Dockerfile
cat > Dockerfile << 'EOF'
FROM nginx:1.27-alpine
LABEL maintainer="student@example.com"
ENV TZ=Asia/Shanghai
COPY index.html /usr/share/nginx/html/
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -q -O - http://localhost/ || exit 1
CMD ["nginx", "-g", "daemon off;"]
EOF

# 构建
docker build -t my-static-site:v1 .

# 运行
docker run -d --name web -p 8080:80 my-static-site:v1

# 验证
curl http://localhost:8080
```

## 7. Docker Compose

### 7.1 安装

Docker Compose 已内置于 `docker compose`（V2 插件）。如果之前安装的 Docker Desktop 或通过 apt 安装，默认已包含：

```bash
docker compose version
```

### 7.2 docker-compose.yml 基础语法

```yaml
version: "3.9"       # Compose 文件格式版本（可选，新版本可省略）

services:             # 服务定义
  web:                # 服务名称
    image: nginx:alpine
    container_name: my-web
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    environment:
      - TZ=Asia/Shanghai
    restart: unless-stopped
    depends_on:
      - api

  api:
    build: ./api      # 使用 Dockerfile 构建
    expose:
      - "3000"
    environment:
      - DB_HOST=db
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:              # 卷定义
  pgdata:

networks:             # 网络定义
  default:
    name: my-app-net
```

### 7.3 实战：WordPress + MySQL 一键部署

```bash
mkdir -p ~/wordpress-demo && cd ~/wordpress-demo

cat > docker-compose.yml << 'EOF'
services:
  db:
    image: mysql:8.0
    container_name: wp-db
    volumes:
      - db_data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    restart: always
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  wordpress:
    image: wordpress:latest
    container_name: wp-app
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      db:
        condition: service_healthy
    restart: always

volumes:
  db_data:
EOF

# 启动
docker compose up -d

# 查看状态
docker compose ps
docker compose logs -f

# 停止
docker compose down

# 停止并删除数据卷
docker compose down -v
```

### 7.4 Docker Compose 常用命令

```bash
docker compose up -d          # 启动所有服务（后台）
docker compose up -d --build  # 重新构建并启动
docker compose down           # 停止并删除容器/网络
docker compose down -v        # 同时删除数据卷
docker compose ps             # 查看服务状态
docker compose logs -f web    # 跟踪指定服务日志
docker compose exec web bash  # 进入服务容器
docker compose restart web    # 重启指定服务
docker compose stop web       # 停止指定服务
docker compose start web      # 启动已停止的服务
docker compose pull           # 拉取最新镜像
docker compose config         # 验证并查看配置
```

## 8. 数据管理

| 方式 | 数据位置 | 适用场景 | 持久性 |
|------|---------|---------|--------|
| **Bind Mount** | 宿主机指定路径 | 开发环境、配置文件 | 手动管理 |
| **Named Volume** | Docker 管理路径 `/var/lib/docker/volumes/` | 生产数据、数据库 | Docker 管理 |
| **tmpfs** | 内存中 | 临时数据、敏感信息 | 容器停止即丢失 |

```bash
# Bind Mount（宿主机绝对路径 → 容器路径）
docker run -v /home/user/app:/app nginx

# Named Volume
docker volume create app_data
docker run -v app_data:/data nginx

# tmpfs（仅 Linux）
docker run --tmpfs /tmp:rw,size=128M nginx

# 查看所有 volume
docker volume ls

# 查看 volume 详情
docker volume inspect app_data
```

## 9. 网络模式

| 模式 | 说明 | 使用场景 |
|------|------|---------|
| **bridge**（默认） | 独立网络命名空间，通过 docker0 桥接 | 单机容器通信 |
| **host** | 共享宿主机网络命名空间 | 高性能网络，端口不冲突即可 |
| **none** | 无网络 | 不需要网络的批处理任务 |
| **overlay** | 跨多台 Docker 主机的网络 | Swarm 集群 |
| **macvlan** | 容器有独立 MAC 地址，直接暴露在物理网络 | 需要静态 IP 的传统应用 |

```bash
# 创建自定义 bridge 网络
docker network create --driver bridge my-net

# 在指定网络中运行容器
docker run -d --name app --network my-net nginx

# 连接已有容器到网络
docker network connect my-net existing-container

# 列出网络
docker network ls

# 查看网络详情
docker network inspect my-net
```

## 10. 镜像仓库

### 10.1 Docker Hub

```bash
# 登录
docker login

# 打标签（格式: 用户名/仓库名:版本）
docker tag my-app:v1 username/my-app:v1
docker tag my-app:v1 username/my-app:latest

# 推送
docker push username/my-app:v1
docker push username/my-app:latest

# 拉取
docker pull username/my-app:latest
```

### 10.2 私有 Registry

```bash
# 运行本地 Registry
docker run -d --name registry -p 5000:5000 \
  -v registry_data:/var/lib/registry \
  registry:2

# 推送
docker tag my-app:v1 localhost:5000/my-app:v1
docker push localhost:5000/my-app:v1

# 拉取
docker pull localhost:5000/my-app:v1
```

## 11. 容器安全基础

```bash
# 1. 以非 root 用户运行
docker run --user 1000:1000 my-app

# 在 Dockerfile 中:
# RUN useradd -m -u 1000 appuser
# USER appuser

# 2. 只读文件系统
docker run --read-only --tmpfs /tmp my-app

# 3. 资源限制（防止 DoS）
docker run --memory 512m --cpus 1.5 my-app

# 4. 禁用特权模式（默认就是，不要加 --privileged）
# 5. 减少 capabilities
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE my-app

# 6. 不使用 latest 标签，固定版本
docker run nginx:1.27.0-alpine  # 好
docker run nginx:latest         # 不推荐

# 7. 扫描镜像漏洞
docker scout quickview nginx:latest
docker scout cves nginx:latest
```

## 12. LXC/LXD 系统容器

### 12.1 系统容器 vs 应用容器

| 特性 | LXC/LXD（系统容器） | Docker（应用容器） |
|------|-------------------|-------------------|
| **本质** | 轻量级虚拟机体验 | 应用打包部署 |
| **Init 系统** | 有（systemd） | 通常无（直接运行应用） |
| **运行方式** | 类似 VPS/虚拟机 | 单进程为主 |
| **持久化** | 默认持久化（系统盘） | 需显式挂载 Volume |
| **适用场景** | 长期运行的多进程环境、开发沙箱 | CI/CD、微服务、一次性任务 |

### 12.2 LXD 安装与基本操作

```bash
# 安装 LXD
sudo snap install lxd

# 初始化（交互式，可选择默认）
sudo lxd init

# 或跳过初始化用默认配置
sudo lxd init --auto

# 启动容器
lxc launch ubuntu:24.04 my-container

# 列出容器
lxc list

# 进入容器
lxc exec my-container -- bash

# 在容器内运行命令
lxc exec my-container -- apt update
lxc exec my-container -- apt install nginx -y

# 停止/启动/重启
lxc stop my-container
lxc start my-container
lxc restart my-container

# 复制文件
lxc file push ./index.html my-container/var/www/html/
lxc file pull my-container/etc/nginx/nginx.conf ./nginx.conf

# 查看容器信息
lxc info my-container

# 创建快照
lxc snapshot my-container snap1
lxc restore my-container snap1

# 删除容器
lxc delete my-container
```

### 12.3 何时用 LXD 而非 Docker

- 需要一个**完整的 Linux 环境**（有 init system、cron、多进程）
- 做**内核模块开发**或需要加载内核模块
- **开发/测试环境**的持久化沙箱
- 需要**容器内运行 Docker**（Docker-in-Docker 不推荐，LXD 是更好的选择）
- 需要**迁移传统应用**到容器化但不想重构为微服务

## 13. 实践练习

### 练习 1：Docker 基础实操

1. 拉取 `nginx:alpine` 镜像
2. 运行一个名为 `web1` 的容器，端口映射 `8081:80`
3. 用 `curl localhost:8081` 验证
4. 进入容器：`docker exec -it web1 sh`，修改 `/usr/share/nginx/html/index.html`
5. 退出后再次 `curl`，观察变化

### 练习 2：手写 Dockerfile

1. 创建一个目录，包含 `index.html` 和 `Dockerfile`
2. Dockerfile 基于 `nginx:alpine`，复制自定义 HTML
3. 构建镜像并运行
4. 尝试多阶段构建：用 `node:22-alpine` 构建一个静态网站，再用 nginx 提供

### 练习 3：Docker Compose 部署

1. 使用 WordPress + MySQL 的 `docker-compose.yml`
2. `docker compose up -d` 启动
3. 浏览器访问 `http://localhost:8080`，完成 WordPress 安装
4. 练习 `docker compose down -v` 清理

### 练习 4：数据持久化

1. 创建一个 named volume
2. 运行 MySQL 容器并将数据目录挂载到该 volume
3. 停止、删除容器
4. 重新运行新容器挂载同一 volume，验证数据还在

### 练习 5：LXD 体验

1. 安装 LXD 并初始化
2. 启动 Ubuntu 容器
3. 在容器内安装并运行 nginx
4. 从宿主机访问容器内的 nginx
5. 比较与 Docker 的体验差异

---

**容器化是现代软件交付的标准方式。** 掌握 Docker 后再探索 Kubernetes（K8s）进行大规模容器编排。
