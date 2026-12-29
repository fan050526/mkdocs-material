# 综合实验清单、自测题与面试高频问题

## 一、综合实验清单（按顺序做，每完成一个打勾）

建议在一台干净的 Rocky Linux 9 虚拟机上完成全部实验，每个实验前打快照。

### 实验 1：文件与文本处理
- [ ] 在 `/data/logs` 下生成 5 个日志文件，每个 100 行，内容包含时间、IP、状态码。
- [ ] 用一条命令统计所有日志中状态码为 500 的行数。
- [ ] 输出访问量最高的 3 个 IP。
- [ ] 把日志打包为 `/tmp/logs_$(date +%F).tar.gz`。

**验收**：能口头解释 `grep/sed/awk/sort/uniq` 在命令里的作用。

### 实验 2：用户与权限
- [ ] 创建组 `ops`、用户 `alice`（`/bin/bash`）和系统用户 `svcapp`（不可登录）。
- [ ] 建目录 `/data/app`，属主 `svcapp:ops`，权限 `2770`，验证 `alice` 能读写、其他用户不能进入。
- [ ] 给用户 `bob` 单独授予某文件读写权限（ACL），并用 `getfacl` 验证。
- [ ] 配置 `alice` 仅能免密执行 `systemctl status nginx`。

**验收**：`ls -ld /data/app`、`getfacl`、`sudo -l -U alice` 输出符合预期。

### 实验 3：systemd 服务
- [ ] 在 `/opt/webapp` 放置一个 Python 简单 HTTP 服务（监听 8080）。
- [ ] 以 `svcapp` 身份用 systemd 运行，配置开机自启、失败自动重启。
- [ ] 杀掉进程，确认 5 秒内被拉起。
- [ ] 用 `journalctl -u webapp` 看到启动日志。

**验收**：`systemctl status webapp` 为 active，`curl localhost:8080` 有响应，kill 后自动恢复。

### 实验 4：日志轮转与定时任务
- [ ] 为 webapp 配置 logrotate：每天轮转、保留 3 份、压缩。
- [ ] 用 cron 每 5 分钟把系统负载写入 `/var/log/load.log`。
- [ ] 等待 10 分钟后确认日志有两行以上。

**验收**：`logrotate -d` 无报错，`/var/log/load.log` 持续增长。

### 实验 5：磁盘、分区与 fstab
- [ ] 新增 10G 磁盘，分一个分区，格式化 XFS，挂载到 `/data/disk1`。
- [ ] 写入 `/etc/fstab`，`mount -a` 无报错，重启后仍挂载。
- [ ] 写入一个 100M 文件，用 `df` 和 `du` 验证占用。

**验收**：重启后 `df -hT /data/disk1` 自动出现。

### 实验 6：LVM 在线扩容
- [ ] 用新磁盘创建 PV、VG，创建 5G LV，格式化 XFS 挂载到 `/data/disk2`。
- [ ] 在线扩容到 8G，并用 `xfs_growfs` 扩展文件系统。
- [ ] `df -hT /data/disk2` 显示约 8G。

**验收**：扩容过程中挂载点数据不丢失。

### 实验 7：网络与防火墙
- [ ] 查看本机 IP、网关、DNS、监听端口，记录每个监听端口的作用。
- [ ] 配置静态 IP（nmcli），确认重启后生效。
- [ ] 放行 8080/tcp，从宿主机访问 webapp 成功；删除规则后访问失败。
- [ ] 配置 SSH 密钥免密 + 别名，禁用密码登录并用新窗口验证。

**验收**：能画出请求从宿主机到 webapp 经过的路径（网卡 → 防火墙 → 端口 → 进程）。

### 实验 8：故障模拟与排查
逐一制造并修复以下故障，记录排查过程：
- [ ] Nginx 配置文件写错导致启动失败（看 `systemctl status`、`nginx -t`、`journalctl`）。
- [ ] 用 `fallocate -l 5G /data/big` 把磁盘写满，定位并清理（注意 `lsof +L1` 场景）。
- [ ] 服务端口被占用（先启动一个 `python3 -m http.server 80` 再启动 Nginx）。
- [ ] 防火墙没放行导致外网访问不了。
- [ ] DNS 配置错误导致域名解析失败。

**验收**：每个故障写出一条「现象 → 命令 → 根因 → 修复」记录。

### 实验 9：Shell 脚本自动化
- [ ] 完成 `inspect.sh`（系统巡检）、`clean_logs.sh`、`backup.sh`、`check_service.sh`、`disk_alert.sh`。
- [ ] 全部通过 `shellcheck`（或能解释每条警告）。
- [ ] 接入 cron 并观察日志输出。
- [ ] 脚本重复执行不产生副作用（幂等）。

**验收**：展示脚本和 cron 执行日志。

### 实验 10：综合项目
- [ ] 整理一份 `deploy.md` 文档：从零到部署好 webapp（用户、目录、服务、防火墙、日志轮转、定时备份、健康检查）。
- [ ] 写一个 `setup.sh` 或 Ansible playbook 自动完成上述部署（Ansible 是下周/下一阶段内容，先用 Shell 实现）。
- [ ] 推送到个人 Git 仓库，作为简历项目之一。

---

## 二、自测题（先自己答，再看答案）

### 选择题 / 填空题

1. 把文件 `/etc/nginx/nginx.conf` 打包压缩，应使用什么命令？
2. `chmod 750` 对目录意味着什么？
3. 普通用户执行 `sudo` 时，系统实际读取哪个文件判断权限？
4. 查看某 systemd 服务最近 100 行日志的命令是？
5. `ss -tulnp` 中 `l`、`u`、`t`、`n`、`p` 各代表什么？
6. 修改 `/etc/fstab` 后，最稳妥的验证命令是什么？
7. 扩展 XFS 文件系统扩容后，用哪个命令扩展文件系统本身？
8. SIGKILL 的信号编号是多少？为什么应慎用？
9. `cron` 表达式 `*/5 * * * *` 的含义？
10. 删除的文件占着磁盘空间不释放，用什么命令排查？
11. `set -euo pipefail` 三个选项分别是什么意思？
12. 软链接和硬链接的区别？（至少说两点）

### 简答 / 操作题

13. 写一条命令：找出 `/var/log` 下 7 天前修改的 `.log` 文件并删除。
14. 写一条 awk 命令：输出 `/etc/passwd` 中 UID ≥ 1000 的用户名和登录 shell。
15. 写一个 systemd unit 的关键字段（Unit/Service/Install 各至少 2 个）。
16. 一个网站打不开，请写出你的排查步骤（至少 6 步，带命令）。
17. 磁盘显示 100%，但 `du` 统计不出大文件，可能是什么原因？如何解决？
18. 脚本在终端能正常执行，放到 cron 里却没效果，列出至少 3 个可能原因。
19. 简述一次线上变更前应该做哪些准备。
20. 解释 `load average` 三个数字的含义，什么情况下说明有问题？

### 答案

1. `tar -czvf nginx.tar.gz /etc/nginx/nginx.conf`（或先 cd 到目录再 `tar -czvf nginx.tar.gz nginx.conf`）。
2. 属主可读可写可进入，属组可读可进入，其他用户无任何权限。
3. `/etc/sudoers`（及 `/etc/sudoers.d/` 下的文件）。
4. `journalctl -u 服务名 -n 100`（加 `--no-pager` 便于查看）。
5. `l` 监听、`u` UDP、`t` TCP、`n` 数字显示端口（不解析服务名）、`p` 显示进程。
6. `mount -a`（无报错），再 `findmnt --verify` 或 `df -h` 确认，重启前也可确认。生产上可先 `systemctl daemon-reload` 验证 fstab。
7. `xfs_growfs 挂载点`（ext4 是 `resize2fs 设备`）。
8. 9；SIGKILL 无法被进程捕获/忽略，会立即终止，可能造成数据丢失、文件损坏、服务状态不一致，应优先尝试 SIGTERM(15)。
9. 每 5 分钟执行一次（分字段为 `*/5`，其余任意）。
10. `lsof +L1`（或 `lsof | grep deleted`）。
11. `-e` 任一命令失败立即退出；`-u` 使用未定义变量时报错退出；`pipefail` 管道中任一命令失败则整个管道返回非 0。
12. 软链接是独立文件、存目标路径、可跨文件系统/指向目录、目标删除则失效；硬链接与源文件共享同一 inode、不能跨文件系统/指向目录、删除任一名字数据仍在。
13. `find /var/log -type f -name "*.log" -mtime +7 -delete`（或 `-exec rm -f {} +`）。
14. `awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $7}' /etc/passwd`（简化版 `$3 >= 1000` 也可接受）。
15. Unit：`Description`、`After`、`Wants`；Service：`ExecStart`、`User`、`Restart`、`WorkingDirectory`、`Environment`；Install：`WantedBy`。
16. 参考：① 确认影响范围和最近变更；② `ping`/`curl -v` 测试网络与 HTTP；③ `dig` 检查 DNS；④ `ss -tulnp` 看端口是否监听；⑤ `systemctl status 服务` + `journalctl -u 服务` 看进程和日志；⑥ 检查防火墙/SELinux；⑦ `curl 127.0.0.1:端口` 区分本机与外部问题；⑧ 查上游依赖（数据库等）和系统资源（`df/free/dmesg`）。
17. 文件被删除但进程仍持有句柄。用 `lsof +L1` 找到进程，重启该进程或清空/截断对应文件（`truncate -s 0 /proc/PID/fd/N` 视场景），之后排查为何文件句柄未释放。
18. 环境变量/PATH 不同、工作目录不同、脚本无执行权限、脚本里用相对路径、命令输出未重定向看不到报错、cron 服务未运行、`%` 未转义、用户身份不同导致权限不足。
19. 明确变更内容和回滚方案；备份配置和数据并确认可恢复；在测试环境验证；选择业务低峰期；通知相关方；变更后验证核心功能；保留操作记录。
20. 过去 1、5、15 分钟的平均可运行进程数（含不可中断 IO 等待进程）。持续高于 CPU 核数通常说明 CPU 或 IO 瓶颈；短时高可能只是瞬时任务，需结合 `top`/`vmstat`/`iostat` 判断是 CPU、IO 还是大量不可中断进程导致。

---

## 三、面试高频问题（Linux 部分）

1. 说说 Linux 启动流程（BIOS/UEFI → GRUB → 内核 initramfs → systemd → 服务）。
2. 一个进程占满 CPU，你怎么排查？
3. 磁盘空间满了怎么办？inode 满了怎么处理？
4. 服务器负载很高但 CPU 不高，可能是什么原因？
5. 软硬链接的区别？inode 是什么？
6. 如何查看端口被哪个进程占用？如何查看一个进程打开了哪些文件？
7. `kill` 和 `kill -9` 的区别？服务停不掉怎么办？
8. systemd 的 unit 文件放在哪？如何自定义服务？`enable` 和 `start` 区别？
9. `chmod 4755` 和 `2775`、`1777` 分别代表什么？
10. **free 显示内存快满了，是不是内存不足？**（看 available，Linux 会缓存 buff/cache）
11. 如何防止日志或临时文件把磁盘写满？
12. 如何配置开机挂载？fstab 写错了怎么恢复？
13. LVM 的优势是什么？扩容步骤？
14. SSH 免密登录原理？如何加固 SSH？
15. 常用排障命令有哪些？（`top/vmstat/iostat/free/df/du/ss/lsof/dmesg/journalctl/strace/curl`）
16. 如何查看某个文件/目录的大小并找出大文件？
17. SELinux 是什么？临时关闭和永久关闭的命令？
18. 写一个备份脚本要注意什么？（路径、日志、锁、错误处理、保留策略、校验）
19. cron 和 systemd timer 的区别？
20. 谈谈你对运维工作自动化的理解。

---

## 四、学完之后的下一步

Linux 基础打牢后，按主学习路线的下一阶段继续：
1. **Ansible**：把综合项目实验 10 的 Shell 脚本改写成 Ansible playbook。
2. **Docker**：把 webapp 容器化。
3. **Nginx / MySQL / Redis**：部署和基础调优。
4. **监控**：给实验环境接入 Prometheus + Grafana。
5. 随后进入 Kubernetes。
