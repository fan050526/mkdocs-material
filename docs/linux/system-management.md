---
title: Linux 操作系统管理
---

# Linux 操作系统管理

> DevOps & SRE 学习大纲 - 第一阶段：基础技能建设

## 进程管理

### 进程概念

- **PID**：进程 ID
- **PPID**：父进程 ID
- 进程状态：
  - `R`：运行
  - `S`：睡眠
  - `Z`：僵尸
  - `T`：停止
- 进程优先级与 nice 值

### ps - 进程查看

```bash
ps aux                         # BSD 风格，显示所有进程
ps -ef                         # System V 风格，显示进程树
ps -o pid,ppid,cmd             # 自定义输出格式
```

### top / htop - 实时进程监控

`top` 界面常用操作：

- `k`：终止进程
- `r`：调整优先级
- `q`：退出

`htop` 提供更友好的界面和操作方式。

### pstree - 进程树查看

```bash
pstree
```

用于显示进程之间的父子关系。

### kill / killall - 进程终止

常用信号：

- `TERM`（15）：友好终止
- `KILL`（9）：强制终止
- `HUP`（1）：重启

```bash
kill -TERM 1234
kill 1234
killall process_name
```

### jobs / bg / fg - 后台任务管理

```bash
jobs        # 查看后台任务
bg %1       # 将任务 1 放到后台
fg %1       # 将任务 1 调到前台
```

### nohup - 进程保护

```bash
nohup command &
```

防止 SSH 断开后进程被终止。

### screen / tmux - 会话管理

- `screen` 基础：创建、分离、重连会话
- `tmux` 基础：窗口和面板管理

## 系统服务管理

### systemctl - systemd 服务管理

服务启停：

```bash
systemctl start service
systemctl stop service
systemctl restart service
systemctl reload service      # 重载配置
```

服务状态：

```bash
systemctl status service      # 查看详细状态
systemctl is-active service   # 是否正在运行
systemctl is-enabled service  # 是否开机启动
```

开机自启：

```bash
systemctl enable service
systemctl disable service
systemctl list-unit-files     # 查看所有服务状态
```

### 服务配置文件理解

- 配置位置：`/lib/systemd/system/` 或 `/etc/systemd/system/`
- 基本结构：`[Unit]`、`[Service]`、`[Install]` 段

### journalctl - 系统日志查看

```bash
journalctl -u service             # 查看特定服务日志
journalctl -f                     # 实时跟踪日志
journalctl --since "1 hour ago"   # 按时间过滤
```

## 用户和组管理

### useradd / usermod / userdel - 用户管理

```bash
useradd -m -s /bin/bash username   # 创建用户
usermod -G group username          # 添加到组
userdel -r username                # 删除用户及家目录
```

### passwd - 密码管理

```bash
passwd username
```

- 设置用户密码
- 配置密码策略

### su / sudo - 用户切换和权限提升

```bash
su - username      # 完全切换用户环境
sudo command       # 临时提权执行
```

### 系统文件理解

- `/etc/passwd`：用户账户信息
- `/etc/shadow`：密码哈希存储
- `/etc/group`：组信息

### sudo 配置

- 编辑 `/etc/sudoers` 文件（使用 `visudo`）
- 权限语法：

```text
user ALL=(ALL) ALL
```

- 无密码执行：

```text
user ALL=(ALL) NOPASSWD: ALL
```
