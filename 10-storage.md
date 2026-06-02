# 第 10 章：Linux 存储管理

> **目标读者**：系统管理员、存储工程师  
> **环境要求**：Ubuntu 24.04 LTS (Noble Numbat)  
> **预计学习时间**：8-10 小时  

---

## 10.1 存储设备识别

### 10.1.1 磁盘命名规则

| 命名模式 | 接口类型 | 示例 |
|----------|---------|------|
| `/dev/sdX` | SATA / SAS / SCSI / USB | `/dev/sda`, `/dev/sdb` |
| `/dev/nvmeXn1` | NVMe (PCIe) | `/dev/nvme0n1`, `/dev/nvme1n1` |
| `/dev/vdX` | virtio (KVM 虚拟化) | `/dev/vda`, `/dev/vdb` |
| `/dev/xvdX` | Xen 虚拟化 | `/dev/xvda` |
| `/dev/hdX` | 老旧 IDE 硬盘 | `/dev/hda` (已淘汰) |
| `/dev/loopX` | 回环设备（镜像文件） | `/dev/loop0` |

NVMe 命名格式详解：
```
/dev/nvme0n1p2
      │  │ │ └── 分区号
      │  │ └──── namespace 编号（通常为 1）
      │  └────── 控制器编号
      └───────── NVMe 前缀
```

### 10.1.2 查看存储设备

```bash
# lsblk — 树状显示块设备（最推荐）
$ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0   200G  0 disk
├─sda1        8:1    0     1G  0 part /boot/efi
├─sda2        8:2    0     2G  0 part /boot
└─sda3        8:3    0   197G  0 part
  └─ubuntu--vg-ubuntu--lv
            253:0    0    50G  0 lvm  /

$ lsblk -f     # 包含文件系统信息
NAME        FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sda
├─sda1      vfat   FAT32       1234-5678                               511M    49%  /boot/efi
├─sda2      ext4   1.0          a1b2c3d4-...                           1.2G    40%  /boot
└─sda3      LVM2_m LVM2         e5f6g7h8-...
  └─ubuntu--vg-ubuntu--lv
            ext4   1.0          i9j0k1l2-...                          14.8G    70%  /

# blkid — 显示块设备属性
$ sudo blkid
/dev/sda1: UUID="1234-5678" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="abcd..."
/dev/sda2: UUID="a1b2c3d4-..." BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="ef01..."
/dev/sda3: UUID="e5f6g7h8-..." BLOCK_SIZE="4096" TYPE="LVM2_member" PARTUUID="2345..."

# fdisk — 查看分区表
$ sudo fdisk -l /dev/sda
Disk /dev/sda: 200 GiB, 214748364800 bytes, 419430400 sectors
Disk model: Virtual disk
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: ...

Device       Start       End   Sectors  Size Type
/dev/sda1     2048   2099199   2097152    1G EFI System
/dev/sda2  2099200   6293503   4194304    2G Linux filesystem
/dev/sda3  6293504 419430366 413136863  197G Linux LVM

# 通过 /dev/disk/by-*/ 符号链接访问
$ ls -la /dev/disk/by-uuid/
lrwxrwxrwx 1 root root 10 Jun  2 10:00 1234-5678 -> ../../sda1
lrwxrwxrwx 1 root root 10 Jun  2 10:00 a1b2c3d4-... -> ../../sda2

$ ls -la /dev/disk/by-path/
lrwxrwxrwx 1 root root  9 Jun  2 10:00 pci-0000:03:00.0-scsi-0:0:0:0 -> ../../sda
lrwxrwxrwx 1 root root 10 Jun  2 10:00 pci-0000:03:00.0-scsi-0:0:0:0-part1 -> ../../sda1

$ ls -la /dev/disk/by-id/
lrwxrwxrwx 1 root root  9 Jun  2 10:00 wwn-0x50014ee21166c94d -> ../../sda
```

---

## 10.2 分区表

### 10.2.1 MBR vs GPT

| 特性 | MBR (Master Boot Record) | GPT (GUID Partition Table) |
|------|---------|---------|
| 最大磁盘容量 | 2 TB | 9.4 ZB (2^64 × 512) |
| 最大分区数 | 4 个主分区（或 3 主 + 扩展） | 128（默认，可扩展） |
| 引导方式 | BIOS / Legacy | UEFI |
| 冗余 | 无（损坏即丢失） | 磁盘末尾有备份表 |
| CRC 校验 | ❌ | ✅ |
| 分区标识 | 1 字节类型码 | 128 位 UUID |
| 适用场景 | 老旧系统、>2TB 不支持 | 现代系统（推荐） |

### 10.2.2 fdisk 操作 MBR 分区

```bash
# 启动 fdisk（交互式）
$ sudo fdisk /dev/sdb

Welcome to fdisk (util-linux 2.39.3).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Command (m for help): m    # 查看帮助

Command (m for help): n    # 新建分区
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-41943039, default 2048): <回车>
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-41943039, default 41943039): +10G

Created a new partition 1 of type 'Linux' and of size 10 GiB.

Command (m for help): w    # 写入分区表
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

### 10.2.3 gdisk 操作 GPT 分区

```bash
$ sudo gdisk /dev/sdc

GPT fdisk (gdisk) version 1.0.10

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): n
Partition number (1-128, default 1):
First sector (34-41943006, default = 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P}: +20G
Hex code or GUID (L to show codes, Enter = 8300):
Current type is 'Linux filesystem'

Command (? for help): w
Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING PARTITIONS!!
Do you want to proceed? (Y/N): Y
OK; writing new GUID partition table (GPT) to /dev/sdc.
The operation has completed successfully.
```

### 10.2.4 parted 脚本化分区

```bash
# 命令行模式（非交互，适合脚本）
$ sudo parted /dev/sdd mklabel gpt
$ sudo parted /dev/sdd mkpart primary ext4 0% 10G
$ sudo parted /dev/sdd mkpart primary ext4 10G 100%

# 查看分区
$ sudo parted /dev/sdd print
Model: ATA VBOX HARDDISK (scsi)
Disk /dev/sdd: 21.5GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system  Name     Flags
 1      1049kB  10.0GB  10.0GB               primary
 2      10.0GB  21.5GB  11.5GB               primary
```

---

## 10.3 文件系统

### 10.3.1 文件系统对比

| 特性 | ext4 | XFS | Btrfs | ZFS |
|------|------|-----|-------|-----|
| 最大卷大小 | 1 EB | 8 EB | 16 EB | 256 ZB |
| 最大文件大小 | 16 TB | 8 EB | 16 EB | 16 EB |
| 日志 | ✅ 元数据 | ✅ 元数据 | ✅ CoW（写时复制） | ✅ CoW（写时复制） |
| 快照 | ❌ | ❌ | ✅ | ✅ |
| 压缩 | ❌ | ❌ | ✅ (zlib/lzo/zstd) | ✅ (gzip/lz4/zstd) |
| 数据校验 | ❌ | ❌ | ✅ (CRC32) | ✅ (SHA-256) |
| RAID 支持 | ❌ | ❌ | ✅ (内置) | ✅ (RAID-Z) |
| 碎片整理 | ✅ (在线) | ✅ (在线) | ✅ (在线) | ❌ |
| Ubuntu 默认 | ✅ (24.04) | ❌ | ❌ | ❌ (需安装) |
| 成熟度 | 极成熟 | 极成熟 | 成熟（某些功能仍不推荐生产） | 成熟 |

### 10.3.2 创建文件系统

```bash
# 创建 ext4 文件系统
$ sudo mkfs.ext4 -L "DATA" /dev/sdb1
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 2621440 4k blocks and 655360 inodes
Filesystem UUID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632
Allocating group tables: done
Writing inode tables: done
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done

# 创建 XFS 文件系统
$ sudo mkfs.xfs -L "DATA" /dev/sdb1

# 创建交换空间
$ sudo mkswap /dev/sdb2
Setting up swapspace version 1, size = 2 GiB (2147479552 bytes)
no label, UUID=b2c3d4e5-f6a7-8901-bcde-f12345678901

# 启用交换空间
$ sudo swapon /dev/sdb2

# 查看所有交换空间
$ swapon --show
NAME      TYPE SIZE USED PRIO
/dev/dm-2 partition 2G 512M -2
/dev/sdb2 partition 2G   0B -3
```

---

## 10.4 挂载管理

### 10.4.1 mount 命令

```bash
# 基本挂载
$ sudo mount /dev/sdb1 /mnt/data

# 查看所有挂载
$ mount | grep sdb
/dev/sdb1 on /mnt/data type ext4 (rw,relatime)

# 指定挂载选项
$ sudo mount -t ext4 -o rw,noatime,nodiratime,noexec,nosuid /dev/sdb1 /mnt/data

# 常用挂载选项
# ro        : 只读
# rw        : 读写
# noexec    : 禁止执行该文件系统上的可执行文件
# nosuid    : 忽略 SUID/SGID 位
# noatime   : 不更新文件访问时间（提升性能）
# relatime  : 仅在访问时间早于修改时间时更新（折中方案）
# defaults  : rw, suid, dev, exec, auto, nouser, async

# 绑定挂载（将目录挂载到另一个位置）
$ sudo mount --bind /var/www /opt/backup-www

# 查看挂载点信息
$ mount | grep /mnt/data

# 使用 UUID 挂载（更可靠）
$ sudo mount UUID="a1b2c3d4-..." /mnt/data
```

### 10.4.2 umount 命令

```bash
# 卸载文件系统
$ sudo umount /mnt/data

# 如果提示忙，查找占用进程
$ sudo lsof /mnt/data
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash     1234 user  cwd    DIR   8,17     4096    2 /mnt/data

$ sudo fuser -v /mnt/data
                     USER        PID ACCESS COMMAND
/mnt/data:           user       1234 ..c.. bash

# 强制结束占用进程后卸载
$ sudo fuser -km /mnt/data
$ sudo umount /mnt/data

# 懒卸载（立即断开，等文件系统不忙时清理）
$ sudo umount -l /mnt/data
```

### 10.4.3 findmnt 树状查看

```bash
$ findmnt
TARGET                               SOURCE     FSTYPE   OPTIONS
/                                    /dev/ubuntu-vg/ubuntu-lv
│                                                         ext4     rw,relatime
├─/sys                               sysfs      sysfs    rw,nosuid,nodev,noexec
├─/proc                              proc       proc     rw,nosuid,nodev,noexec
├─/dev                               udev       devtmpfs rw,nosuid,relatime
├─/run                               tmpfs      tmpfs    rw,nosuid,nodev
├─/boot                              /dev/sda2  ext4     rw,relatime
├─/boot/efi                          /dev/sda1  vfat     rw,relatime
└─/var/log                           tmpfs      tmpfs    rw,nosuid,nodev,noexec

# 按文件系统类型过滤
$ findmnt -t ext4

# 按设备过滤
$ findmnt --source /dev/sda1
```

### 10.4.4 /etc/fstab 详解

```bash
$ cat /etc/fstab
# <file system> <mount point>  <type> <options>             <dump> <pass>
UUID=1234-5678  /boot/efi      vfat   defaults              0      1
UUID=a1b2c3d4-.. /             ext4   defaults              0      1
UUID=e5f6g7h8-.. /boot          ext4   defaults              0      2
/dev/ubuntu-vg/swap none         swap   sw                    0      0
UUID=i9j0k1l2-.. /data          ext4   defaults,noatime      0      2
//192.168.1.100/share /mnt/nas  cifs   credentials=/etc/cifs-creds,_netdev 0 0
```

**各字段含义**：

| 字段 | 说明 |
|------|------|
| file system | 设备（推荐 UUID=... 或 LABEL=...，避免 /dev/sdX 漂移） |
| mount point | 挂载点目录 |
| type | 文件系统类型（ext4/xfs/vfat/nfs/cifs 等） |
| options | 挂载选项（多个用逗号分隔） |
| dump | 是否 dump 备份（0 = 不，1 = 是） |
| pass | fsck 检查顺序（0 = 跳过，1 = 根文件系统，2 = 其他） |

**重要选项**：
- `noauto` — 系统启动时不自动挂载（手动 mount 时挂载）
- `nofail` — 设备不存在也不报错，继续启动
- `_netdev` — 网络设备，等网络就绪后再挂载
- `nouser` / `user` — 是否允许普通用户挂载

```bash
# 测试 fstab 配置（立即挂载所有）
$ sudo mount -a
```

---

## 10.5 LVM 逻辑卷管理

### 10.5.1 LVM 架构

```mermaid
graph TB
    subgraph "LVM 架构"
        direction TB
        A["物理磁盘 /dev/sda"] --> B1["分区 /dev/sda1 (LVM)"]
        C["物理磁盘 /dev/sdb"] --> B2["分区 /dev/sdb1 (LVM)"]
        B1 --> D1["PV<br/>/dev/sda1"]
        B2 --> D2["PV<br/>/dev/sdb1"]
        D1 --> E["VG (卷组)<br/>vggroup"]
        D2 --> E
        E --> F1["LV (逻辑卷)<br/>lv-root 50G"]
        E --> F2["LV (逻辑卷)<br/>lv-data 100G"]
        E --> F3["LV (逻辑卷)<br/>lv-swap 8G"]
        F1 --> G1["ext4 文件系统"]
        F2 --> G2["XFS 文件系统"]
        F3 --> G3["swap"]
        G1 --> H1["挂载 /"]
        G2 --> H2["挂载 /data"]
    end

    style E fill:#f96,stroke:#333,stroke-width:2px
    style F1 fill:#9cf,stroke:#333
    style F2 fill:#9cf,stroke:#333
    style F3 fill:#9cf,stroke:#333
```

| 概念 | 全称 | Linux 设备路径 | 说明 |
|------|------|---------------|------|
| **PV** | Physical Volume | `/dev/sda1`, `/dev/sdb` | 物理卷，底层存储单元 |
| **VG** | Volume Group | `/dev/vgname/` | 卷组，PV 的组合池 |
| **LV** | Logical Volume | `/dev/vgname/lvname` | 逻辑卷，从 VG 分配 |

### 10.5.2 LVM 完整实战流程

**场景**：添加一块新磁盘，使用 LVM 管理，创建逻辑卷并格式化挂载。

```bash
# === 步骤 1: 查看新磁盘 ===
$ sudo lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0  200G  0 disk
sdb      8:16   0  100G  0 disk    # ← 新磁盘

# === 步骤 2: 分区（GPT） ===
$ sudo parted /dev/sdb mklabel gpt
$ sudo parted /dev/sdb mkpart primary 0% 100%
$ sudo parted /dev/sdb set 1 lvm on   # 标记为 LVM 分区
$ lsblk /dev/sdb
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdb      8:16   0  100G  0 disk
└─sdb1   8:17   0  100G  0 part

# === 步骤 3: 创建 PV ===
$ sudo pvcreate /dev/sdb1
  Physical volume "/dev/sdb1" successfully created.

$ sudo pvdisplay /dev/sdb1
  "/dev/sdb1" is a new physical volume of "100.00 GiB"
  --- NEW Physical volume ---
  PV Name               /dev/sdb1
  VG Name
  PV Size               100.00 GiB
  Allocatable           NO
  PE Size               0

$ sudo pvs
  PV         VG        Fmt  Attr PSize   PFree
  /dev/sda3  ubuntu-vg lvm2 a--  197.00g 147.00g
  /dev/sdb1            lvm2 ---  100.00g 100.00g

# === 步骤 4: 创建 VG ===
$ sudo vgcreate data_vg /dev/sdb1
  Volume group "data_vg" successfully created

$ sudo vgdisplay data_vg
  --- Volume group ---
  VG Name               data_vg
  System ID
  Format                lvm2
  VG Size               100.00 GiB
  PE Size               4.00 MiB
  Total PE              25599
  Alloc PE / Size       0 / 0
  Free  PE / Size       25599 / 100.00 GiB

$ sudo vgs
  VG        #PV #LV #SN Attr   VSize   VFree
  data_vg     1   0   0 wz--n- 100.00g 100.00g
  ubuntu-vg   1   1   0 wz--n- 197.00g 147.00g

# === 步骤 5: 创建 LV ===
# -L 指定大小, -n 指定名称
$ sudo lvcreate -L 30G -n lv_data data_vg
  Logical volume "lv_data" created.

$ sudo lvdisplay /dev/data_vg/lv_data
  --- Logical volume ---
  LV Path                /dev/data_vg/lv_data
  LV Name                lv_data
  VG Name                data_vg
  LV Size                30.00 GiB
  Current LE             7680
  Segments               1
  Read ahead sectors     auto
  - currently set to     256

$ sudo lvs
  LV        VG        Attr       LSize  Pool Origin Data%  Meta%  Move Log
  lv_data   data_vg   -wi-a----- 30.00g
  ubuntu-lv ubuntu-vg -wi-ao---- 50.00g

# === 步骤 6: 格式化并挂载 ===
$ sudo mkfs.ext4 -L "DATA" /dev/data_vg/lv_data
$ sudo mkdir -p /data
$ sudo mount /dev/data_vg/lv_data /data

# === 步骤 7: 添加到 fstab 实现开机自动挂载 ===
$ sudo blkid /dev/data_vg/lv_data
/dev/data_vg/lv_data: UUID="a1b2c3d4-..." TYPE="ext4"

$ echo 'UUID=a1b2c3d4-... /data ext4 defaults,noatime 0 2' | sudo tee -a /etc/fstab
$ sudo mount -a   # 测试 fstab 配置
$ df -h /data
Filesystem                  Size  Used Avail Use% Mounted on
/dev/mapper/data_vg-lv_data  30G   24K   29G   1% /data
```

### 10.5.3 LVM 在线扩容

LVM 最大优势是可以在线扩容（无需卸载、中断服务）。

```bash
# 场景: lv_data 从 30G 扩展到 50G

# === 步骤 1: 扩展 LV ===
$ sudo lvextend -L +20G /dev/data_vg/lv_data
  Size of logical volume data_vg/lv_data changed from 30.00 GiB (7680 extents) to 50.00 GiB (12800 extents).
  Logical volume data_vg/lv_data successfully resized.

# 或使用百分比
$ sudo lvextend -l +100%FREE /dev/data_vg/lv_data   # 使用 VG 中所有可用空间

# === 步骤 2: 扩展文件系统 ===
# 对 ext4:
$ sudo resize2fs /dev/data_vg/lv_data
resize2fs 1.47.0 (5-Feb-2023)
Filesystem at /dev/data_vg/lv_data is mounted on /data; on-line resizing required
old_desc_blocks = 4, new_desc_blocks = 7
The filesystem on /dev/data_vg/lv_data is now 13107200 (4k) blocks long.

# 对 XFS（必须在挂载状态下执行）:
$ sudo xfs_growfs /data

# === 一步到位（lvextend -r 自动扩展文件系统） ===
$ sudo lvextend -r -L +20G /dev/data_vg/lv_data

# === 验证 ===
$ df -h /data
Filesystem                  Size  Used Avail Use% Mounted on
/dev/mapper/data_vg-lv_data  50G   24K   48G   1% /data
```

### 10.5.4 缩减逻辑卷（⚠️ 需谨慎！）

```bash
# 缩减 ext4 逻辑卷（必须先卸载）
$ sudo umount /data

# 1. 先检查文件系统
$ sudo e2fsck -f /dev/data_vg/lv_data

# 2. 缩减文件系统到 20G
$ sudo resize2fs /dev/data_vg/lv_data 20G

# 3. 缩减 LV
$ sudo lvreduce -L 20G /dev/data_vg/lv_data
  WARNING: Reducing active logical volume to 20.00 GiB.
  THIS MAY DESTROY YOUR DATA (filesystem etc.)
Do you really want to reduce data_vg/lv_data? [y/n]: y
  Size of logical volume data_vg/lv_data changed from 50.00 GiB to 20.00 GiB.

# 4. 重新挂载
$ sudo mount /data
```

> **警告**：XFS 不支持缩减！缩减前务必备份数据。

### 10.5.5 扩展 VG（添加新磁盘）

```bash
# 1. 准备新磁盘 /dev/sdc → 分区
$ sudo parted /dev/sdc mklabel gpt
$ sudo parted /dev/sdc mkpart primary 0% 100%
$ sudo parted /dev/sdc set 1 lvm on

# 2. 创建 PV
$ sudo pvcreate /dev/sdc1

# 3. 扩展 VG
$ sudo vgextend data_vg /dev/sdc1
  Volume group "data_vg" successfully extended

$ sudo vgs data_vg
  VG       #PV #LV #SN Attr   VSize   VFree
  data_vg    2   1   0 wz--n- 200.00g 150.00g    # 总容量增加了

# 4. 现在可以扩展 LV 了
$ sudo lvextend -r -L 80G /dev/data_vg/lv_data
```

### 10.5.6 LVM 快照

```bash
# 创建快照（在修改数据前保护数据）
$ sudo lvcreate -L 5G -s -n lv_data_snap /dev/data_vg/lv_data
  Logical volume "lv_data_snap" created.

# 查看快照
$ sudo lvs
  LV            VG       Attr       LSize  Pool Origin  Data%
  lv_data       data_vg  owi-aos--- 30.00g
  lv_data_snap  data_vg  swi-a-s---  5.00g      lv_data 0.01

# 恢复快照（快照不能挂载，需合并恢复）
$ sudo umount /data
$ sudo lvconvert --merge /dev/data_vg/lv_data_snap
  Merging of volume data_vg/lv_data_snap started.
  data_vg/lv_data: Merged: 100.00%
$ sudo mount /data
```

### 10.5.7 清理 LVM

```bash
# 卸载 + 删除 LV + 删除 VG + 删除 PV
$ sudo umount /data
$ sudo lvremove /dev/data_vg/lv_data
Do you really want to remove active logical volume data_vg/lv_data? [y/n]: y
$ sudo vgremove data_vg
$ sudo pvremove /dev/sdb1 /dev/sdc1
```

---

## 10.6 RAID 磁盘阵列

### 10.6.1 RAID 级别对比

| 级别 | 最少磁盘 | 可用容量 | 冗余能力 | 读性能 | 写性能 | 典型场景 |
|:---:|:---:|------|------|------|------|------|
| RAID 0 | 2 | N × 单盘 | 0（无冗余） | ⬆ N倍 | ⬆ N倍 | 临时/缓存/测试 |
| RAID 1 | 2 | 单盘容量 | N-1 盘 | ⬆ N倍 | 无提升 | 系统盘/关键数据 |
| RAID 5 | 3 | (N-1) × 单盘 | 1 盘 | ⬆ 高 | ⬇ 低(校验开销) | 读多写少的文件存储 |
| RAID 6 | 4 | (N-2) × 单盘 | 2 盘 | ⬆ 高 | ⬇ 更低 | 大容量、高安全需求 |
| RAID 10 | 4 | N/2 × 单盘 | 每组可坏 1 盘 | ⬆ 高 | ⬆ 中 | 数据库/高性能 |

### 10.6.2 mdadm 创建 RAID 1

```bash
# 环境：/dev/sdb, /dev/sdc 两块空磁盘

# 1. 安装 mdadm
$ sudo apt install mdadm

# 2. 创建 RAID 1
$ sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
mdadm: array /dev/md0 started.

# 3. 查看 RAID 状态
$ cat /proc/mdstat
Personalities : [raid1] [linear] [multipath] [raid0] [raid6] [raid5] [raid4] [raid10]
md0 : active raid1 sdc[1] sdb[0]
      104857600 blocks super 1.2 [2/2] [UU]
      [======>..............]  resync = 33.5% (35143680/104857600)

$ sudo mdadm --detail /dev/md0
/dev/md0:
           Version : 1.2
     Creation Time : Mon Jun  2 10:00:00 2025
        Raid Level : raid1
        Array Size : 104857600 (100.00 GiB 107.37 GB)
     Used Dev Size : 104857600 (100.00 GiB 107.37 GB)
      Raid Devices : 2
     Total Devices : 2

    Number   Major   Minor   RaidDevice State
       0       8       16        0      active sync   /dev/sdb
       1       8       32        1      active sync   /dev/sdc

# 4. 格式化和挂载
$ sudo mkfs.ext4 -L "RAID1" /dev/md0
$ sudo mkdir -p /mnt/raid1
$ sudo mount /dev/md0 /mnt/raid1

# 5. 保存 RAID 配置（确保重启后重新组装）
$ sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
ARRAY /dev/md0 metadata=1.2 name=server:0 UUID=abcd1234:...

$ sudo update-initramfs -u

# 6. 添加到 fstab
$ echo 'UUID=<uuid> /mnt/raid1 ext4 defaults,noatime 0 2' | sudo tee -a /etc/fstab
```

### 10.6.3 RAID 管理

```bash
# 模拟故障（测试用）
$ sudo mdadm /dev/md0 --fail /dev/sdb
mdadm: set /dev/sdb faulty in /dev/md0

# 查看降级状态
$ sudo mdadm --detail /dev/md0 | grep State
      State : clean, degraded

# 移除故障盘
$ sudo mdadm /dev/md0 --remove /dev/sdb

# 添加新盘重建
$ sudo mdadm /dev/md0 --add /dev/sdd

# 停止 RAID
$ sudo umount /mnt/raid1
$ sudo mdadm --stop /dev/md0

# 重新组装
$ sudo mdadm --assemble --scan
```

---

## 10.7 磁盘配额

```bash
# 1. 安装配额工具
$ sudo apt install quota

# 2. 在 /etc/fstab 中启用配额
# 在挂载选项中加入 usrquota,grpquota
# UUID=... /data ext4 defaults,usrquota,grpquota 0 2

$ sudo mount -o remount /data

# 3. 创建配额文件
$ sudo quotacheck -cug /data
$ ls /data/
aquota.group  aquota.user  lost+found

# 4. 启用配额
$ sudo quotaon /data

# 5. 编辑用户配额
$ sudo edquota -u alice
# 打开编辑器：
Disk quotas for user alice (uid 1000):
  Filesystem   blocks   soft   hard   inodes   soft   hard
  /dev/mapper/data_vg-lv_data
                  100      0      0       10      0      0

# blocks : 当前块使用量
# soft   : 软限制（可超出，宽限期后强制）
# hard   : 硬限制（绝对不允许超出）
# inodes : 文件数使用量

# 设置限额: 1GB 软限制, 1.2GB 硬限制, 10000 文件
$ sudo setquota -u alice 1048576 1258291 10000 12000 /data

# 6. 查看配额报告
$ sudo repquota /data
*** Report for user quotas on device /dev/mapper/data_vg-lv_data
Block grace time: 7days; Inode grace time: 7days
                        Block limits                File limits
User            used    soft    hard  grace    used  soft  hard  grace
root      --       0       0       0              3     0     0
alice     --    1048 1048576 1258291             12 10000 12000

# 关闭配额
$ sudo quotaoff /data
```

---

## 10.8 dd 磁盘工具

```bash
# 备份 MBR（主引导记录，512 字节）
$ sudo dd if=/dev/sda of=/backup/sda-mbr.img bs=512 count=1

# 备份 GPT（包含分区表头 + 分区条目，通常是 34 扇区）
$ sudo dd if=/dev/sda of=/backup/sda-gpt-header.img bs=512 count=34

# 恢复 MBR
$ sudo dd if=/backup/sda-mbr.img of=/dev/sda bs=512 count=1

# 创建磁盘镜像
$ sudo dd if=/dev/sdb of=/backup/sdb-full.img bs=4M status=progress
107374182400 bytes (107 GB, 100 GiB) copied, 1200 s, 89.5 MB/s

# 磁盘克隆（从 sdb 到 sdc，目标盘所有数据会被覆盖！）
$ sudo dd if=/dev/sdb of=/dev/sdc bs=4M status=progress

# 创建空文件（用于交换文件/回环设备）
$ dd if=/dev/zero of=/swapfile bs=1M count=4096
4096+0 records in
4096+0 records out
4294967296 bytes (4.3 GB) copied, 2.5 s, 1.7 GB/s

# 创建交换文件
$ sudo mkswap /swapfile
$ sudo chmod 600 /swapfile
$ sudo swapon /swapfile

# 安全擦除磁盘（写入随机数据 3 遍）
$ sudo dd if=/dev/urandom of=/dev/sdb bs=4M status=progress

# 销毁数据（写入全零）
$ sudo dd if=/dev/zero of=/dev/sdb bs=4M status=progress
```

---

## 10.9 磁盘性能监控

### 10.9.1 iostat

```bash
# 安装 sysstat
$ sudo apt install sysstat

# 基本输出
$ iostat -x 2 3     # 每 2 秒刷新，共 3 次，-x 扩展输出
Linux 6.8.0-31-generic (server)  06/02/2025  _x86_64_  (4 CPU)

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           2.50    0.00    1.20    0.80    0.00   95.50

Device   r/s     w/s     rkB/s   wkB/s   await  svctm  %util
sda      5.00   10.00   120.00  240.00   2.50   1.20   1.80
sdb      0.00    0.00     0.00    0.00   0.00   0.00   0.00

# 关键指标解读：
# r/s, w/s    : 每秒读写次数（IOPS）
# rkB/s, wkB/s: 每秒读写量（KB）
# await       : I/O 平均等待时间（ms），>10ms 需关注
# svctm       : I/O 平均服务时间（ms）
# %util       : 设备利用率百分比，接近 100% 即瓶颈
```

### 10.9.2 iotop

```bash
# 安装 iotop
$ sudo apt install iotop

# 实时查看 I/O 使用最多的进程（类似 top）
$ sudo iotop
Total DISK READ:         2.50 M/s | Total DISK WRITE:        1.20 M/s
  TID  PRIO  USER     DISK READ  DISK WRITE  SWAPIN      IO    COMMAND
 1234 be/4  mysql       1.80 M/s    0.00 B/s  0.00 %  99.99 % mysqld
 5678 be/4  root        0.00 B/s  800.00 K/s  0.00 %  95.00 % [kworker/u8:2]

# 仅显示正在执行 I/O 的进程
$ sudo iotop -o

# 批量模式（非交互）
$ sudo iotop -b -n 3
```

### 10.9.3 其他监控工具

```bash
# 查看磁盘使用概览
$ df -h
$ df -i          # 查看 inode 使用情况

# 查看目录/文件占用
$ du -sh /var
$ du -sh /* 2>/dev/null | sort -rh | head -10    # 找出占用最大的目录

# 查看进程的 I/O 统计
$ cat /proc/1234/io
rchar: 123456789
wchar: 98765432
read_bytes: 65536
write_bytes: 131072

# 查看磁盘调度器
$ cat /sys/block/sda/queue/scheduler
mq-deadline [none] kyber bfq
```

---

## 10.10 实践练习

### 练习 1：存储设备识别
1. 使用 `lsblk -f` 列出所有块设备及其文件系统
2. 使用 `sudo blkid` 查看分区 UUID
3. 使用 `sudo fdisk -l` 查看分区表类型（MBR/GPT）
4. 浏览 `/dev/disk/by-*` 目录，理解符号链接命名

### 练习 2：分区操作
1. 使用 `gdisk` 在一张空磁盘上创建 GPT 分区表
2. 创建两个分区：100M 的 EFI 系统分区（类型 ef00）和剩余空间的 Linux 文件系统分区（类型 8300）
3. 使用 `parted print` 确认分区结果

### 练习 3：文件系统创建与挂载
1. 在新分区上创建 ext4 文件系统，设置标签为 "MYDATA"
2. 创建挂载点 `/mnt/mydata`
3. 挂载并验证（`df -h /mnt/mydata`）
4. 编辑 `/etc/fstab` 添加条目，使用 UUID 标识
5. 执行 `sudo umount /mnt/mydata && sudo mount -a` 测试 fstab

### 练习 4：LVM 完整操作
1. 使用两块新磁盘创建完整的 LVM：
   - 创建 PV → 创建 VG → 创建 3GB LV
2. 格式化并挂载到 `/mnt/lvmdata`
3. 在线扩展 LV 增加 1GB（使用 `lvextend -r`）
4. 创建 LV 快照
5. 查看 `lvs/vgs/pvs` 确认所有状态

### 练习 5：RAID 1 搭建
1. 使用两块空磁盘通过 `mdadm` 创建 RAID 1
2. 监控 `cat /proc/mdstat` 观察同步进度
3. 保存 RAID 配置到 `/etc/mdadm/mdadm.conf`
4. 模拟磁盘故障：`mdadm --fail` 一块磁盘
5. 观察降级状态，然后移除故障盘

### 练习 6：性能监控
1. 使用 `iostat -x 1 10` 监控系统 I/O 10 秒
2. 使用 `iotop -o` 找出 I/O 最活跃的进程
3. 使用 `dd` 创建 1GB 测试文件并观察 `iostat` 输出变化
4. 计算磁盘 IOPS 和吞吐量

---

> **📝 章节小结**  
> 本章深入讲解了 Linux 存储管理的完整知识体系：从底层设备识别与分区操作（MBR/GPT），到文件系统创建与挂载管理，再到 LVM 逻辑卷管理（提供在线扩容/快照等高级功能），以及 RAID 磁盘阵列、磁盘配额、dd 底层工具和性能监控。学完本章后，你应该能自信地规划和管理任何规模的 Linux 存储架构。
