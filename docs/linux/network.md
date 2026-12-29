---
title: Linux 网络管理
---

# Linux 网络管理

> DevOps & SRE 学习大纲 - 第一阶段：基础技能建设

## 网络配置

### ip 命令族（现代网络管理）

网络接口配置：

```bash
ip addr show                                  # 显示所有接口
ip addr add 192.168.1.100/24 dev eth0         # 添加 IP
ip link set eth0 up                           # 启用接口
ip link set eth0 down                         # 禁用接口
```

路由表管理：

```bash
ip route show                                         # 显示路由表
ip route add default via 192.168.1.1                  # 默认路由
ip route add 10.0.0.0/8 via 192.168.1.1               # 静态路由
```

网络设备管理：

```bash
ip link show                          # 显示网络设备
ip link set dev eth0 mtu 1500         # 设置 MTU
```

### 网络配置文件

不同发行版的配置位置：

- **Ubuntu**：`/etc/netplan/`（YAML 格式）
- **CentOS**：`/etc/sysconfig/network-scripts/`
- **Debian**：`/etc/network/interfaces`

### DNS 配置

- `/etc/resolv.conf`：DNS 服务器配置
- `/etc/hosts`：本地域名解析
- `systemd-resolved`：现代 DNS 管理

## 防火墙管理

### iptables 基础概念

理解“四表五链”：

- 表：`filter`、`nat`、`mangle`、`raw`
- 链：`INPUT`、`OUTPUT`、`FORWARD`、`PREROUTING`、`POSTROUTING`

常用规则：

```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT
iptables -P INPUT DROP                            # 默认拒绝策略
```

NAT 和端口转发：

```bash
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

### firewall-cmd（CentOS / RHEL）

基于 zones 的防火墙管理：

```bash
firewall-cmd --list-all
firewall-cmd --add-service=http --permanent
```

### ufw（Ubuntu）

简化防火墙管理：

```bash
ufw enable
ufw disable
ufw allow 22/tcp
ufw deny from 192.168.1.100
```

## 网络故障排查

### ping - 连通性测试

```bash
ping -c 4 google.com      # 限制 ping 次数
ping -i 0.2 host          # 调整 ping 间隔
ping6 host                # IPv6 ping
```

### traceroute / tracepath - 路径追踪

显示数据包到达目标经过的路径，用于识别网络瓶颈点。

```bash
traceroute example.com
tracepath example.com
```

### nslookup / dig - DNS 查询

```bash
nslookup domain.com
dig @8.8.8.8 domain.com      # 指定 DNS 服务器
dig +trace domain.com        # 查看完整解析过程
```

### telnet / nc - 端口连通性测试

```bash
telnet host 80        # 测试 TCP 连接
nc -zv host 80        # 端口扫描
```

### tcpdump - 网络抓包基础

```bash
tcpdump -i eth0 port 80
tcpdump -n host 192.168.1.100
```

学习过滤器语法，用于精准抓包。

### Wireshark - 图形化抓包分析

- 协议分析
- 故障定位
- 抓包文件分析
