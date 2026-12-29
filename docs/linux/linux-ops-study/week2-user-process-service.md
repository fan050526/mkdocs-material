# 第 2 周：用户权限、进程、服务与定时任务

> 本周目标：管好用户和权限、看懂并控制进程、会用 systemctl 管理服务、会查日志、会配定时任务。
> 验收标准：能独立部署一个 systemd 管理的服务，并配好日志轮转和定时备份。

## 2.1 用户与组

### 关键文件

| 文件 | 内容 |
|---|---|
| `/etc/passwd` | 用户信息：`用户名:x:UID:GID:描述:家目录:登录shell` |
| `/etc/shadow` | 加密密码、密码过期策略（仅 root 可读） |
| `/etc/group` | 组信息：`组名:x:GID:成员列表` |
| `/etc/sudoers`、`/etc/sudoers.d/` | sudo 权限配置（用 `visudo` 编辑） |

UID 规则：`0` 是 root；`1–999` 系统用户（RHEL 系）；`1000+` 普通用户。`id 用户名` 可查看。

### 用户管理

```bash
useradd -m -s /bin/bash alice      # 创建用户并建家目录、指定 shell
passwd alice                       # 设置密码
useradd -r -s /sbin/nologin appsvc # 创建系统用户，禁止登录（跑服务用）
usermod -aG wheel alice            # 追加组（-a 必须带，否则覆盖）
usermod -L alice                   # 锁定用户；-U 解锁
usermod -s /sbin/nologin alice     # 禁止登录
userdel -r alice                   # 删除用户及家目录
groupadd devops                    # 创建组
gpasswd -a alice devops            # 加入组
id alice; groups alice             # 查看
```

### su 与 sudo

```bash
su - alice             # 切换用户并加载其环境变量（- 很重要）
sudo systemctl restart nginx    # 以 root 身份执行
sudo -l                # 查看当前用户有哪些 sudo 权限
visudo                 # 安全编辑 sudoers
```

在 `/etc/sudoers.d/devops` 中授权示例（用 `visudo -f` 创建）：

```
%devops ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```

> 生产原则：**最小权限**。不要给普通用户 ALL 权限，更不要长期用 root 登录操作。

## 2.2 权限管理

### 权限含义

`ls -l` 第一列例如 `-rwxr-x---`：类型（`-` 文件、`d` 目录、`l` 软链接）+ 属主 u + 属组 g + 其他 o，各 3 位 `r w x`。

| 权限 | 对文件 | 对目录 |
|---|---|---|
| r (4) | 读取内容 | 列出目录内文件 |
| w (2) | 修改内容 | 创建/删除/重命名目录内文件 |
| x (1) | 执行（脚本/程序） | 进入目录（cd） |

常用数字权限：

| 数字 | 含义 | 用途 |
|---|---|---|
| 644 | rw-r--r-- | 普通文件、配置默认 |
| 755 | rwxr-xr-x | 目录、可执行脚本 |
| 600 | rw------- | 私钥、密码文件 |
| 700 | rwx------ | 用户私有目录 |
| 777 | rwxrwxrwx | 不推荐，风险高 |

```bash
chmod 755 script.sh               # 数字方式
chmod u+x,g-w,o-r file            # 符号方式
chmod -R 750 /data/app            # 递归
chown alice:devops /data/app      # 改属主和属组
chown -R alice /home/alice        # 递归改属主
chgrp devops file.txt             # 只改属组
umask                             # 查看默认权限掩码（通常 0022 → 新文件 644，新目录 755）
```

### 特殊权限位

- **SUID (4)**：可执行文件以属主身份运行，如 `/usr/bin/passwd`（`ls -l` 显示 `s`）。
- **SGID (2)**：对目录设置后，新建文件继承目录的属组，适合同组协作目录。
- **Sticky (1)**：目录下文件只有属主能删，如 `/tmp`（`1777`）。

```bash
chmod 2775 /data/share     # SGID 协作目录
ls -ld /tmp                # drwxrwxrwt
```

### ACL（更细粒度授权）

```bash
setfacl -m u:bob:rw /data/report.txt    # 给 bob 单独加读写权限
getfacl /data/report.txt                # 查看 ACL
setfacl -x u:bob /data/report.txt       # 移除
```

## 2.3 进程管理

### 查看进程

```bash
ps aux                   # 所有进程（a 所有用户 u 用户视角 x 含无终端进程）
ps -ef                   # 全格式，含父子进程 PPID
ps -ef | grep nginx      # 常配合 grep
pgrep -a nginx           # 按名字找 PID
top                      # 实时：按 P 按 CPU 排，M 按内存排，q 退出
htop                     # 更友好（需安装）
pstree -p                # 进程树
```

### 前后台与信号

```bash
sleep 300 &              # 后台运行
jobs                     # 查看当前 shell 的作业
fg %1                    # 调回前台
bg %1                    # 后台继续
Ctrl+z                   # 挂起当前前台进程
nohup ./app.sh > app.log 2>&1 &   # 退出终端也不停（临时方案）
```

```bash
kill PID                 # 发送 SIGTERM(15)，优雅退出（默认）
kill -9 PID              # SIGKILL，强杀，可能丢数据，最后手段
kill -HUP PID            # SIGHUP，很多服务用它重载配置
pkill -u alice           # 按用户杀；pkill -f "python app.py" 按完整命令行
killall nginx            # 按进程名
```

常用信号：`1 SIGHUP` 重载、`2 SIGINT`（Ctrl+C）、`9 SIGKILL` 强杀、`15 SIGTERM` 终止。

```bash
nice -n 10 command       # 以较低优先级启动（-20 最高，19 最低）
renice -n 5 -p PID       # 调整已运行进程优先级
lsof -p PID              # 该进程打开的文件
lsof -i :80              # 谁占用了 80 端口
strace -p PID            # 跟踪系统调用（排障神器，先学会用 Ctrl+C 退出）
```

## 2.4 systemd 服务管理

systemd 是主流发行版的初始化系统，负责启动和管理服务。

```bash
systemctl start nginx          # 启动
systemctl stop nginx           # 停止
systemctl restart nginx        # 重启
systemctl reload nginx         # 重载配置（不中断连接，若支持）
systemctl enable nginx         # 开机自启
systemctl enable --now nginx   # 设置自启并立即启动
systemctl disable nginx        # 取消自启
systemctl status nginx         # 查看状态（是否 active、最近日志、PID）
systemctl is-active nginx      # 脚本里判断用
systemctl list-units --type=service --state=running   # 运行中的服务
systemctl daemon-reload        # 修改 unit 文件后重新加载
systemctl cat nginx            # 查看 unit 文件内容
```

### 自己写一个 unit 文件

把应用放到 `/opt/myapp/`，创建 `/etc/systemd/system/myapp.service`：

```ini
[Unit]
Description=My Python Web App
After=network.target

[Service]
Type=simple
User=appsvc
Group=appsvc
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal
# 安全加固示例
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

生效流程：

```bash
systemctl daemon-reload
systemctl enable --now myapp
systemctl status myapp
```

### 日志：journalctl

```bash
journalctl -u myapp              # 查看某服务日志
journalctl -u myapp -f           # 实时跟踪
journalctl -u myapp --since "10 min ago"
journalctl -u myapp --since today --no-pager
journalctl -p err -b             # 本次启动以来的 error 级别日志
journalctl -xe                   # 最近日志 + 错误详情（排障常用）
journalctl --disk-usage          # 日志占用空间
```

传统日志文件：`/var/log/messages`（系统综合，RHEL 系）、`/var/log/secure`（登录认证，RHEL 系）、`/var/log/syslog` 和 `/var/log/auth.log`（Debian/Ubuntu）、`/var/log/nginx/access.log`。

### 日志轮转 logrotate

避免日志把磁盘写满。配置示例 `/etc/logrotate.d/myapp`：

```
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

```bash
logrotate -d /etc/logrotate.d/myapp     # 测试（dry-run，不实际执行）
logrotate -f /etc/logrotate.d/myapp     # 强制执行
```

## 2.5 软件包管理

### RHEL / Rocky（dnf）

```bash
dnf install -y nginx               # 安装
dnf remove nginx                   # 卸载
dnf update -y                      # 更新全部
dnf search nginx                   # 搜索
dnf info nginx                     # 包信息
dnf list installed | grep nginx    # 已安装
dnf provides */nginx.conf          # 哪个包提供某个文件
dnf history                        # 操作历史（可 undo）
dnf repolist                       # 查看仓库
rpm -qa | grep nginx               # rpm 直接查询
rpm -ql nginx                      # 包安装了哪些文件
rpm -qf /usr/sbin/nginx            # 文件属于哪个包
```

### Debian / Ubuntu（apt）

```bash
apt update                         # 更新软件索引（改源后必须先执行）
apt install -y nginx
apt remove nginx                   # 卸载；purge 连配置一起删
apt upgrade -y
apt search nginx
apt list --installed | grep nginx
dpkg -l | grep nginx               # 已安装包
dpkg -L nginx                      # 包内文件列表
dpkg -S /usr/sbin/nginx            # 文件属于哪个包
```

> 装包前先 `dnf update` / `apt update`；生产环境更新前看变更说明并备份，不要盲目全量升级。

## 2.6 定时任务 cron

```bash
crontab -e              # 编辑当前用户的定时任务
crontab -l              # 查看
crontab -r              # 删除所有任务（慎用）
# 系统级任务：/etc/crontab、/etc/cron.d/、/etc/cron.daily 等
```

格式：`分 时 日 月 周 命令`（周 0–7，0 和 7 都是周日）

```cron
# 每天凌晨 2:30 执行备份
30 2 * * * /root/scripts/backup.sh >> /var/log/backup.log 2>&1
# 每 5 分钟检查一次服务
*/5 * * * * /root/scripts/check_nginx.sh
# 每周一 3:00 清理 7 天前的日志
0 3 * * 1 find /var/log/myapp -name "*.log.*" -mtime +7 -delete
# 每月 1 号 4:00
0 4 1 * * /root/scripts/monthly.sh
```

注意：
- cron 环境变量很少，命令和脚本里尽量用**绝对路径**，脚本开头 `source /etc/profile` 或自行设置 PATH。
- 一定要把输出重定向到日志文件，否则出错了你看不到。
- 修改系统时间/时区用 `timedatectl`。

> 进阶：systemd timer 比 cron 更好管理（`systemctl list-timers`）。知道有这回事即可，后续再深入。

## 2.7 本周练习

1. 创建用户 `dev` 和组 `ops`，把 `dev` 加入 `ops`，配置 `/data/ops` 目录让 `ops` 组可读写，其他用户只读。
2. 创建一个系统用户 `webapp`，用 systemd 以 `webapp` 身份运行一个 Nginx 或简单 Python HTTP 服务。
3. 让该服务在进程被杀死后自动重启（`Restart=on-failure`），验证效果。
4. 配置 logrotate，把服务日志每天轮转保留 3 天。
5. 用 `crontab` 每 2 分钟把 `date` 追加到一个日志文件，确认执行成功。
6. 找出当前占用 CPU 最高的 3 个进程、占用 80 端口的进程，并用 `kill -HUP` 重载一个服务。
7. 在 Rocky 上用 dnf、在 Ubuntu 上用 apt 各安装并卸载一个包，记录命令差异。

## 2.8 常见坑

- `userdel` 不加 `-r` 会留下家目录；删人前先确认是否有进程在跑（`ps -u 用户名`）。
- 修改 `/etc/sudoers` 一定要用 `visudo`，写错会锁死 sudo。
- `systemctl enable` 只是设置开机自启，不会现在启动；要 `--now` 或再 `start`。
- 改了 unit 文件不 `daemon-reload` 不生效。
- cron 里 `%` 有特殊含义，命令中含日期格式 `date +%F` 需要转义为 `\%`，或把逻辑写进脚本。
- 服务起不来先看 `systemctl status` 和 `journalctl -u 服务名 -n 100`。
