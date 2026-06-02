# 🐧 Linux 系统学习指南

> 基于 Debian 系 Linux（Ubuntu 24.04 LTS），从入门到进阶的系统化学习路径。

---

## 📋 目录

| 篇章 | 标题 | 难度 | 预计学时 |
|------|------|------|----------|
| 01 | [Linux 入门与安装](./01-introduction.md) | ⭐ | 2h |
| 02 | [命令行基础](./02-command-line.md) | ⭐ | 4h |
| 03 | [文件系统](./03-filesystem.md) | ⭐⭐ | 4h |
| 04 | [用户与权限管理](./04-user-permission.md) | ⭐⭐ | 3h |
| 05 | [进程管理](./05-process.md) | ⭐⭐ | 3h |
| 06 | [软件包管理](./06-package-management.md) | ⭐⭐ | 2h |
| 07 | [Shell 脚本编程](./07-shell-scripting.md) | ⭐⭐⭐ | 6h |
| 08 | [网络](./08-networking.md) | ⭐⭐⭐ | 5h |
| 09 | [系统服务与 systemd](./09-system-services.md) | ⭐⭐⭐ | 4h |
| 10 | [存储管理](./10-storage.md) | ⭐⭐⭐ | 4h |
| 11 | [安全基础](./11-security.md) | ⭐⭐⭐ | 4h |
| 12 | [性能监控与调优](./12-performance.md) | ⭐⭐⭐⭐ | 4h |
| 13 | [容器与虚拟化](./13-container.md) | ⭐⭐⭐⭐ | 5h |
| 14 | [高级主题](./14-advanced.md) | ⭐⭐⭐⭐ | 5h |
| 15 | [故障排查实战](./15-troubleshooting.md) | ⭐⭐⭐⭐ | 4h |

> **总预计学时**：约 60h（含练习时间）

---

## 🗺️ 学习路线图

```mermaid
graph TD
    A["🚀 01 Linux 入门与安装"] --> B["⌨️ 02 命令行基础"]
    B --> C["📁 03 文件系统"]
    B --> D["👤 04 用户与权限"]
    C --> E["⚙️ 05 进程管理"]
    D --> E
    E --> F["📦 06 软件包管理"]
    F --> G["📜 07 Shell 脚本编程"]
    G --> H["🌐 08 网络"]
    H --> I["🔧 09 系统服务与 systemd"]
    I --> J["💾 10 存储管理"]
    H --> K["🛡️ 11 安全基础"]
    I --> K
    J --> L["📊 12 性能监控与调优"]
    K --> L
    L --> M["🐳 13 容器与虚拟化"]
    M --> N["🚀 14 高级主题"]
    N --> O["🔍 15 故障排查实战"]

    style A fill:#4CAF50,color:#fff
    style O fill:#FF5722,color:#fff
```

### 学习路径说明

```
阶段一（基础）：01 → 02 → 03 → 04
    建立 Linux 基本认知，掌握命令行操作和文件系统概念

阶段二（进阶）：05 → 06 → 07 → 08
    理解进程、软件包管理，开始编写脚本，掌握网络配置

阶段三（系统管理）：09 → 10 → 11
    深入系统服务、存储和安全，具备服务器管理能力

阶段四（高级）：12 → 13 → 14 → 15
    性能调优、容器化、内核等高级主题，独立排查故障
```

---

## 🎯 学习目标

完成本指南后，你将能够：

- ✅ 熟练使用 Linux 命令行进行日常操作
- ✅ 理解 Linux 文件系统、进程、权限模型
- ✅ 独立编写 Shell 脚本自动化任务
- ✅ 配置和管理 Linux 网络与服务
- ✅ 进行系统性能分析和调优
- ✅ 部署和管理 Docker 容器
- ✅ 独立排查常见系统故障
- ✅ 具备 RHCSA/RHCE 认证的基础知识

---

## 🔧 实验环境建议

| 方案 | 说明 | 推荐度 |
|------|------|--------|
| **VirtualBox/VMware + Ubuntu 24.04** | 虚拟机方式，快照回滚方便 | ⭐⭐⭐⭐⭐ |
| **WSL2 (Windows)** | Windows 用户首选，轻量级 | ⭐⭐⭐⭐ |
| **Multipass** | Ubuntu 官方虚拟化工具 | ⭐⭐⭐⭐ |
| **云服务器** | 真实网络环境，推荐进阶学习 | ⭐⭐⭐ |
| **实体机安装** | 双系统或纯 Linux 环境 | ⭐⭐⭐ |

**推荐配置**：2 核 CPU / 4GB RAM / 20GB 磁盘

---

## 📖 学习方法建议

1. **边学边练**：每个命令都亲手敲一遍
2. **善用 man page**：`man <命令>` 是最好的老师
3. **做笔记**：记录常用命令和踩坑经验
4. **破坏与修复**：在虚拟机中大胆尝试，搞坏了快照回滚即可
5. **循序渐进**：不要跳章，后面的内容依赖前面的基础

---

## 📚 参考资源

| 资源 | 说明 |
|------|------|
| `man` / `info` 手册 | 系统自带，最权威的参考 |
| [The Linux Command Line](https://linuxcommand.org/) | 免费电子书，命令行入门经典 |
| [Ubuntu Server Guide](https://ubuntu.com/server/docs) | Ubuntu 官方服务器文档 |
| [Arch Wiki](https://wiki.archlinux.org/) | 虽为 Arch 编写，但大量通用 Linux 知识 |
| [DigitalOcean Tutorials](https://www.digitalocean.com/community/tutorials) | 高质量的 Linux 教程 |

---

## 📝 约定

- **提示符**：`$` 表示普通用户，`#` 表示 root 用户
- **命令示例**：可直接复制到 Ubuntu 24.04 终端运行
- **替换标记**：`<xxx>` 需替换为实际值，如 `<username>` → `john`

---

**开始学习吧！** 🚀 从 [第一篇：Linux 入门与安装](./01-introduction.md) 开始你的 Linux 之旅。
