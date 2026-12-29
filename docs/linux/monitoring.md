---
title: Linux 系统监控
---

# Linux 系统监控

> DevOps & SRE 学习大纲 - 第一阶段：基础技能建设

## 资源监控

### free - 内存使用情况

```bash
free -h
```

- 以人类可读格式显示
- 理解 `available` 与 `free` 的区别
- 关注交换空间（swap）使用情况

### df / du - 磁盘空间使用

```bash
df -h                              # 文件系统使用情况
du -sh /path                       # 统计目录大小
du -h --max-depth=1                # 查看一级目录大小
```

### iostat - I/O 统计

需要安装 `sysstat` 包。

- 查看 CPU 使用率和 I/O 等待时间
- 监控磁盘读写速率

### vmstat - 虚拟内存统计

```bash
vmstat
```

查看系统性能概览，包括进程、内存、I/O、CPU 统计。

### sar - 系统活动报告

```bash
sar -u 1 10      # CPU 使用率
sar -r 1 10      # 内存使用率
```

用于收集和查看历史性能数据。

### iotop - I/O 使用率排序

实时显示进程的 I/O 使用情况。

### lsof - 打开文件列表

```bash
lsof -i :80          # 查看端口占用
lsof +D /path        # 查看目录下打开的文件
```

## 系统日志分析

### 日志目录结构

`/var/log/` 常见日志：

- `messages`：系统通用日志
- `auth.log`：认证相关日志
- `kern.log`：内核日志
- `apache2/`：Web 服务器日志

### tail -f - 实时日志监控

```bash
tail -f /var/log/messages
tail -n 100 file          # 显示最后 100 行
```

### journalctl 高级用法

```bash
journalctl -u nginx.service          # 按服务查看
journalctl --since "2023-01-01"      # 按开始时间过滤
journalctl --until "2023-01-31"      # 按结束时间过滤
journalctl -f                        # 实时跟踪
journalctl -p err                    # 按优先级过滤
```

### 日志轮转机制（logrotate）

- 配置文件：`/etc/logrotate.conf`
- 防止日志文件过大
- 自动压缩和删除旧日志

## 性能分析工具

### dmesg - 内核消息

```bash
dmesg
dmesg | grep -i error
```

用于查看启动信息和硬件检测结果。

### lscpu / lsmem - 硬件信息查看

- `lscpu`：CPU 架构、核心数、频率
- `lsmem`：内存总量和布局

### netstat / ss - 网络连接查看

```bash
netstat -tulnp
ss -tulnp          # 现代替代工具
```

## 性能瓶颈识别方法论

- **CPU 瓶颈**：查看 load average、`%CPU`
- **内存瓶颈**：查看 swap 使用、OOM
- **I/O 瓶颈**：查看 iowait、磁盘使用情况
- **网络瓶颈**：查看带宽、连接数
