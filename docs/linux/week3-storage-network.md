# 第 3 周：磁盘、网络与故障排查

> 本周目标：会给新磁盘分区挂载和扩容、能配置和排查网络、会用防火墙和 SSH 加固会话、建立排障思路。
> 验收标准：完成磁盘扩容实验和 5 个常见故障场景定位。

## 3.1 磁盘与文件系统

### 查看磁盘

```bash
lsblk                  # 块设备树（磁盘、分区、挂载点）
lsblk -f               # 带文件系统类型、UUID
df -hT                 # 文件系统使用情况（-T 显示类型）
df -i                  # inode 使用情况（空间没满但 inode 满了也会写不进）
du -sh /var/log/*      # 目录大小汇总，按大小排序：
du -sh /var/log/* | sort -hr | head
blkid                  # 设备 UUID 和文件系统类型
fdisk -l               # 磁盘分区表
```

### 分区（实验用，生产操作务必确认设备名）

```bash
fdisk /dev/sdb         # 交互式分区：n 新建 p 主分区 w 保存 q 退出
partprobe /dev/sdb     # 让内核重新读取分区表
```

> 实验时加一块新磁盘 `/dev/sdb`。**千万不要对系统盘乱分区。**

### 格式化与挂载

```bash
mkfs.xfs /dev/sdb1                  # 格式化为 XFS（RHEL 默认）
mkfs.ext4 /dev/sdb1                 # 或 ext4（Ubuntu 默认）
mkdir -p /data
mount /dev/sdb1 /data               # 挂载
mount -o remount,rw /data           # 重新挂载为读写
umount /data                        # 卸载（先确保没有进程占用）
```

永久挂载写 `/etc/fstab`（先 `blkid` 查 UUID）：

```
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  /data  xfs  defaults  0 0
```

验证：`mount -a` 不报错，再 `df -h` 确认。**fstab 写错可能导致系统启动失败，改完一定先 `mount -a` 测试。**

常用 mount 选项：`defaults`、`noatime`（减少写入）、`ro`（只读）、`nofail`（设备不存在时也允许开机）。

### LVM 逻辑卷（运维重点）

LVM 让磁盘可以灵活扩容：物理卷 PV → 卷组 VG → 逻辑卷 LV。

```bash
# 用 /dev/sdc 创建 PV、VG、LV
pvcreate /dev/sdc
vgcreate vg_data /dev/sdc
lvcreate -L 5G -n lv_data vg_data
mkfs.xfs /dev/vg_data/lv_data
mkdir -p /data2 && mount /dev/vg_data/lv_data /data2

# 在线扩容 +2G
lvextend -L +2G /dev/vg_data/lv_data
xfs_growfs /data2                   # XFS 用 xfs_growfs
# 如果是 ext4：resize2fs /dev/vg_data/lv_data

# 查看
pvs; vgs; lvs
df -hT /data2
```

VG 没空间时的扩容思路：加新磁盘 → `pvcreate` → `vgextend vg_data /dev/sdd` → `lvextend -l +100%FREE` → 扩文件系统。

### Swap

```bash
swapon --show; free -h
# 创建 2G swap 文件
dd if=/dev/zero of=/swapfile bs=1M count=2048
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

## 3.2 网络基础与配置

### 必备概念

- IP/掩码：如 `192.168.1.10/24`，/24 表示前 24 位是网络号。
- 网关：默认路由，出本网段必须经过它。
- DNS：域名 → IP；`/etc/resolv.conf` 里的 nameserver。
- 端口：0–65535；常用 22 SSH、80 HTTP、443 HTTPS、3306 MySQL、6379 Redis。
- TCP/UDP：TCP 可靠（三次握手/四次挥手），UDP 快但不可靠。

### 排查命令

```bash
ip addr          # 查看网卡和 IP（简写 ip a）
ip route         # 查看路由，default via ... 是网关
ip link          # 网卡状态 UP/DOWN
ss -tulnp        # 监听中的端口和对应进程（取代 netstat）
ss -tanp         # 所有 TCP 连接
ping -c 4 8.8.8.8          # 测连通性（ICMP 可能被禁）
ping -c 4 www.baidu.com    # 同时测 DNS
dig www.baidu.com          # DNS 解析详情
nslookup www.baidu.com
cat /etc/hosts             # 本地域名解析（优先于 DNS）
cat /etc/resolv.conf       # DNS 配置
curl -I https://www.baidu.com    # 测 HTTP，只看响应头
curl -v http://127.0.0.1:8080    # 详细过程，排障好用
mtr 目标IP                 # 路由追踪 + 丢包（比 traceroute 好用，需安装）
traceroute 目标IP
tcpdump -i any -nn port 80 -c 20   # 抓包（先掌握看端口 20 个包）
```

### 配置网络

RHEL/Rocky（NetworkManager，nmcli）：

```bash
nmcli device status
nmcli connection show
nmcli connection modify "ens33" ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns "8.8.8.8 114.114.114.114" ipv4.method manual
nmcli connection up "ens33"
```

Ubuntu 22.04+ 用 netplan（`/etc/netplan/*.yaml`）：改完执行 `sudo netplan apply`。
临时加 IP（重启失效）：`ip addr add 192.168.1.11/24 dev ens33`。

> 改远程机器网络前，先确认网关和网段，最好留一个控制台/串口，避免把自己断在外面。

## 3.3 防火墙与 SELinux

### firewalld（RHEL/Rocky）

```bash
firewall-cmd --state
firewall-cmd --list-all                 # 当前区域规则
firewall-cmd --get-active-zones
firewall-cmd --permanent --add-service=http       # 放行 HTTP
firewall-cmd --permanent --add-port=8080/tcp      # 放行端口
firewall-cmd --permanent --remove-port=8080/tcp
firewall-cmd --reload                   # 永久规则需 reload 才生效
firewall-cmd --list-ports
```

### ufw（Ubuntu）

```bash
ufw status
ufw allow 22/tcp
ufw allow 'Nginx Full'
ufw delete allow 8080/tcp
ufw enable      # 远程操作前务必先放行 SSH 22，否则会断开！
```

### SELinux（RHEL 系）

```bash
getenforce                 # Enforcing / Permissive / Disabled
setenforce 0               # 临时切到 Permissive（重启失效，仅排障时用）
sestatus                   # 详细状态
ls -Z /var/www             # 查看安全上下文
ausearch -m avc -ts recent # 查看 SELinux 拒绝日志
restorecon -Rv /var/www    # 恢复默认上下文
```

永久配置在 `/etc/selinux/config`。**生产建议保持 Enforcing，排障时可临时 Permissive 验证是不是 SELinux 的问题，不要一上来就关。**

经验：服务配置文件没错、端口也通、防火墙也放行了，但还是起不来/访问不了 → 看看 SELinux 日志。

## 3.4 SSH 远程管理与文件传输

```bash
ssh root@192.168.1.10
ssh -p 2222 user@host          # 指定端口
ssh-keygen -t ed25519 -C "dev@work"     # 生成密钥对（~/.ssh/id_ed25519 私钥，.pub 公钥）
ssh-copy-id user@host          # 把公钥拷到对方 ~/.ssh/authorized_keys
ssh user@host                  # 之后免密登录
```

`~/.ssh/config` 简化连接：

```
Host web1
    HostName 192.168.1.10
    User alice
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

之后 `ssh web1` 即可。

文件传输：

```bash
scp file.txt user@host:/tmp/            # 复制文件到远端
scp -r dir user@host:/tmp/              # 复制目录
rsync -avz --progress /data/ user@host:/backup/data/   # 增量同步（常用）
rsync -avz --delete /data/ /backup/data/               # 使目标与源完全一致（危险，会删目标多余文件）
rsync -avz -e "ssh -p 2222" /data/ user@host:/backup/
```

> 注意路径结尾斜杠：`/data/` 表示同步目录内内容；`/data` 表示同步目录本身。

sshd 加固（`/etc/ssh/sshd_config`，改完 `sshd -t` 测试再 `systemctl reload sshd`）：

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
Port 22
MaxAuthTries 3
```

> **先确保自己能免密登录、开一个备用会话，再关闭密码登录**，否则会把自己锁在外面。

## 3.5 性能与资源排查基础

```bash
uptime                       # 负载：1/5/15 分钟；经验值约不超过 CPU 核数
top                          # 看 CPU（us/sy/wa）、内存、负载
free -h                      # 内存（重点看 available）
vmstat 1 5                   # 每秒采样 5 次：r 运行队列、si/so swap、wa IO 等待
iostat -xz 1 5               # 磁盘 IO（需 sysstat 包，%util、await）
iotop                        # 哪些进程在读写磁盘（需安装）
df -h / df -i                # 磁盘空间 / inode
du -sh /* 2>/dev/null | sort -hr | head   # 找大目录
lsof +L1                     # 已删除但仍被进程占用的文件（空间不释放）
dmesg -T | tail -50          # 内核日志：OOM、磁盘/网卡错误
```

**磁盘满排查顺序**：`df -h` 看哪个分区满 → `du -sh 该目录/*` 逐层定位大文件 → `lsof +L1` 查已删除但未释放的文件（重启进程或清空句柄）。

## 3.6 故障排查方法论

1. **确认现象和范围**：哪台机器、什么时间开始、影响什么（单机/全部）、最近有没有变更（发版、改配置、磁盘/证书）。
2. **收集信息**：`systemctl status 服务`、`journalctl -u 服务 -n 100`、应用日志 `tail -f`、`df -h`、`free -h`、`dmesg -T`。
3. **分层定位**：硬件/内核 → 系统资源 → 网络（链路/DNS/端口/防火墙）→ 服务进程 → 应用配置/代码 → 依赖（数据库/中间件）。
4. **验证假设**：一次只改一个变量，改前备份，改后验证并记录。
5. **复盘**：写清根因、修复过程、如何避免再次发生。

### 常见故障速查

| 现象 | 优先检查 |
|---|---|
| 网站打不开 | `ss -tulnp` 看端口是否监听 → `curl -v` 本机 → 防火墙/SELinux → DNS/域名 → 上游服务 |
| 服务启动失败 | `systemctl status` + `journalctl -u xxx` → 配置语法测试（如 `nginx -t`）→ 端口冲突 → 权限/目录不存在 |
| 磁盘满了 | `df -h` → `df -i` → `du` 逐层找 → `lsof +L1` |
| CPU 高 | `top` 按 P 排序 → 找具体进程 → 看是否死循环/流量突增 → `strace -p` |
| 内存不够/OOM | `free -h`、`dmesg -T | grep -i oom` → 看进程内存占用和限制 |
| 连不上远程 | 网络是否通（ping）→ 端口是否监听（`ss -tulnp`）→ 防火墙 → 安全组（云上）→ SSH 服务状态 |
| 域名解析失败 | `cat /etc/resolv.conf`、`dig`、`/etc/hosts`、`ping IP` 是否通 |

## 3.7 本周练习

1. 给虚拟机加一块 10G 磁盘：分成一个分区，格式化为 XFS，挂载到 `/data`，写入 `/etc/fstab` 并 `mount -a` 验证，重启确认自动挂载。
2. 用 LVM 在另一块磁盘上创建 5G 逻辑卷挂载到 `/data2`，在线扩容到 8G，并用 `df -hT` 验证。
3. 检查本机监听的所有端口和对应进程，解释每个端口是做什么的。
4. 用 firewalld/ufw 放行 8080 端口，启动 `python3 -m http.server 8080`，从宿主机访问验证；再删除规则验证访问失败。
5. 配置 SSH 密钥免密登录，写一个 `~/.ssh/config` 别名，并关闭密码登录（先保留一个已登录会话）。
6. 模拟故障：删掉一个服务配置文件让 Nginx 启动失败，通过日志定位并修复；再模拟磁盘被大文件写满，定位并清理。

## 3.8 常见坑

- 分区/格式化前用 `lsblk` 确认设备名，云服务器上 `/dev/sda` 是系统盘。
- 卸载报 `target is busy`：用 `lsof +D /data` 或 `fuser -mv /data` 找占用进程。
- 云服务器访问不了还要检查**安全组**，不只是本机防火墙。
- 改 sshd 配置后先 `sshd -t` 检查语法，再新开窗口测试登录，成功后再关旧窗口。
- `rsync --delete` 方向写反会把目标删空，先在测试目录演练。
