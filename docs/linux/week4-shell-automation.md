# 第 4 周：Shell 脚本与运维自动化

> 本周目标：能写出健壮、可维护的运维脚本，并把它接入定时任务；掌握性能观测的基本方法。
> 验收标准：独立完成 4 个实战脚本并能解释每一行。

## 4.1 Shell 脚本基础

### 脚本格式与执行

```bash
#!/usr/bin/env bash
# 脚本说明：第一个脚本
echo "Hello, $(whoami)! 现在是 $(date '+%F %T')"
```

```bash
chmod +x hello.sh        # 加执行权限
./hello.sh               # 执行
bash hello.sh            # 或用解释器执行
bash -n hello.sh         # 语法检查（不执行）
bash -x hello.sh         # 调试：打印每条执行的命令
shellcheck hello.sh      # 静态检查（强烈推荐安装）
```

### 变量与引号

```bash
name="nginx"             # 等号两边不能有空格
echo "$name"             # 双引号：变量会展开
echo '$name'             # 单引号：原样输出
echo "${name}_backup"    # 明确变量边界
count=$((1 + 2))         # 算术运算
cmd_out=$(date +%F)      # 命令替换
readonly ROOT="/data"    # 只读变量
unset name
```

环境变量与位置参数：

```bash
echo "$0 $1 $2"          # 脚本名、第 1、2 个参数
echo "$@"                # 所有参数
echo "$#"                # 参数个数
echo "$$"                # 当前脚本 PID
echo "$?"                # 上一条命令退出码（0 成功，非 0 失败）
```

### 条件判断

```bash
# 文件判断
[ -f /etc/passwd ] && echo "普通文件存在"
[ -d /data ] || echo "目录不存在"
[ -e /tmp/x ]; [ -s file ]   # -e 存在；-s 存在且非空；-r/-w/-x 可读/写/执行

# 字符串
[ "$a" = "$b" ]; [ -z "$a" ]; [ -n "$a" ]    # 等于 / 为空 / 非空

# 数值
[ "$n" -gt 10 ]; [ "$n" -eq 0 ]              # -gt -lt -eq -ne -ge -le

# 推荐用 [[ ]] 做条件（bash 扩展，更安全，支持正则和 && ||）
if [[ -f "$file" && "$size" -gt 100 ]]; then
    echo "big file"
elif [[ -d "$file" ]]; then
    echo "dir"
else
    echo "other"
fi
```

### 循环与 case

```bash
for host in web1 web2 db1; do
    echo "checking $host"
done

for i in {1..5}; do echo "$i"; done

for f in /var/log/*.log; do
    echo "$f: $(wc -l < "$f") lines"
done

while read -r line; do
    echo "line: $line"
done < hosts.txt

count=0
while [[ $count -lt 3 ]]; do
    echo "$count"; ((count++))
done

case "$1" in
    start)   echo "starting" ;;
    stop)    echo "stopping" ;;
    restart) echo "restarting" ;;
    *)       echo "Usage: $0 {start|stop|restart}"; exit 1 ;;
esac
```

### 函数

```bash
log() {
    echo "[$(date '+%F %T')] $*"
}

check_service() {
    local svc="$1"
    if systemctl is-active --quiet "$svc"; then
        log "$svc is running"
        return 0
    else
        log "$svc is DOWN"
        return 1
    fi
}

check_service nginx || echo "need attention"
```

### 健壮脚本习惯

```bash
#!/usr/bin/env bash
set -euo pipefail        # 出错即退出、未定义变量报错、管道任一失败即失败
IFS=$'\n\t'              # 更安全的单词分隔符

LOG_FILE="/var/log/myscript.log"
log() { echo "[$(date '+%F %T')] $*" | tee -a "$LOG_FILE"; }

cleanup() {
    local rc=$?
    # 清理临时文件等
    rm -rf "${TMP_DIR:-}"
    exit $rc
}
trap cleanup EXIT

TMP_DIR=$(mktemp -d)
```

要点：
- 所有变量加引号 `"$var"`，防止空格和通配符问题。
- 命令用绝对路径，或在脚本开头 `export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`。
- 写操作（rm、mv、覆盖文件）前先校验变量非空、路径存在。
- 加锁防止定时任务重入（可用 `flock`）。
- 输出统一写日志，便于 cron 排查。
- 复杂逻辑用 Python 更合适，不要硬写超长 Shell。

## 4.2 实战脚本

### 脚本 1：系统巡检

```bash
#!/usr/bin/env bash
# inspect.sh - 输出主机基础巡检信息
set -euo pipefail

echo "===== 系统信息 $(date '+%F %T') ====="
echo "主机名: $(hostname)  内核: $(uname -r)"
echo "负载: $(uptime | awk -F'load average:' '{print $2}')"
echo
echo "--- 内存 ---"
free -h
echo
echo "--- 磁盘 ---"
df -hT -x tmpfs -x devtmpfs
echo
echo "--- 占用空间 Top5 目录 (/var) ---"
du -sh /var/* 2>/dev/null | sort -hr | head -5
echo
echo "--- 监听端口 ---"
ss -tulnp
echo
echo "--- 失败的服务 ---"
systemctl --failed --no-legend || true
```

### 脚本 2：日志清理

```bash
#!/usr/bin/env bash
# clean_logs.sh - 清理指定目录 N 天前的 *.log，保留最近 N 份
set -euo pipefail

LOG_DIR="${1:-/var/log/myapp}"
DAYS="${2:-7}"

[[ -d "$LOG_DIR" ]] || { echo "目录不存在: $LOG_DIR" >&2; exit 1; }

echo "[$(date '+%F %T')] 清理 $LOG_DIR 中 ${DAYS} 天前的日志"
find "$LOG_DIR" -type f -name "*.log" -mtime +"$DAYS" -print -delete
echo "剩余文件数: $(find "$LOG_DIR" -type f | wc -l)"
```

### 脚本 3：配置 + 数据备份（tar + rsync）

```bash
#!/usr/bin/env bash
# backup.sh - 打包备份并同步到远端目录
set -euo pipefail

BACKUP_ROOT="/backup"
DATE=$(date +%F)
WORK_DIR=$(mktemp -d)
trap 'rm -rf "$WORK_DIR"' EXIT

mkdir -p "$BACKUP_ROOT/$DATE"

# 1. 本地打包（-p 保留权限，排除临时和缓存）
tar -czpf "$BACKUP_ROOT/$DATE/etc.tar.gz" -C / etc/nginx etc/myapp 2>/dev/null || true
tar -czpf "$BACKUP_ROOT/$DATE/data.tar.gz" -C /data app --exclude='*.tmp' 2>/dev/null || true

# 2. 追加校验文件
find "$BACKUP_ROOT/$DATE" -type f -exec md5sum {} \; > "$BACKUP_ROOT/$DATE/md5sum.txt"

# 3. 清理 7 天前的备份
find "$BACKUP_ROOT" -maxdepth 1 -type d -name "20*" -mtime +7 -exec rm -rf {} \;

# 4. 同步到远端（按需取消注释）
# rsync -avz --delete -e ssh "$BACKUP_ROOT/" backup@10.0.0.20:/backup/web1/
echo "[$(date '+%F %T')] backup done: $BACKUP_ROOT/$DATE"
```

### 脚本 4：服务健康检查 + 自动拉起

```bash
#!/usr/bin/env bash
# check_service.sh - 检查服务端口，不通则重启并记录
set -uo pipefail

SERVICE="nginx"
PORT=80
LOG="/var/log/check_service.log"

log() { echo "[$(date '+%F %T')] $*" >> "$LOG"; }

if ss -lnt | awk '{print $4}' | grep -qE ":${PORT}$"; then
    exit 0
fi

log "端口 $PORT 未监听，尝试重启 $SERVICE"
if systemctl restart "$SERVICE"; then
    sleep 2
    if ss -lnt | awk '{print $4}' | grep -qE ":${PORT}$"; then
        log "重启成功"
    else
        log "重启后端口仍不可用，请人工介入"
        exit 1
    fi
else
    log "重启命令失败"
    exit 1
fi
```

### 脚本 5：批量检查主机（读文件 + 循环）

```bash
#!/usr/bin/env bash
# ping_hosts.sh - 从文件读取主机列表并并发检测
set -euo pipefail

HOSTS_FILE="${1:-hosts.txt}"
check() {
    local h="$1"
    if ping -c 1 -W 1 "$h" >/dev/null 2>&1; then
        echo "UP   $h"
    else
        echo "DOWN $h"
    fi
}
export -f check

while read -r host; do
    [[ -z "$host" || "$host" == \#* ]] && continue
    check "$host" &
done < "$HOSTS_FILE"
wait
```

> 上面的并发写法简单粗暴；更规范可以用 `xargs -P` 或 `wait -n` 控制并发数。先掌握顺序版本，再优化。

### 配合 cron 和日志

```cron
*/5 * * * * /opt/scripts/check_service.sh
0 2 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
0 3 * * 0 /opt/scripts/clean_logs.sh /var/log/myapp 7 >> /var/log/clean.log 2>&1
```

防止重入：

```bash
exec 9>/var/lock/backup.lock
flock -n 9 || { echo "已有备份任务在运行"; exit 1; }
```

（或者 cron 里写 `flock -n /var/lock/backup.lock /opt/scripts/backup.sh`）

## 4.3 性能观测与排查方法

### 四类资源指标

| 资源 | 关键指标 | 命令 |
|---|---|---|
| CPU | 使用率、负载、iowait、上下文切换 | `top`、`uptime`、`vmstat 1`、`mpstat -P ALL 1` |
| 内存 | available、swap 使用、OOM | `free -h`、`vmstat 1`（si/so） |
| 磁盘 | 使用率、inode、IO util / await | `df -h`、`df -i`、`iostat -xz 1`、`iotop` |
| 网络 | 带宽、重传、连接数、丢包 | `ss -s`、`ip -s link`、`sar -n DEV 1`、`mtr` |

### USE 方法（入门够用）

对每个资源问三个问题：
- **U 使用率**：是否接近满载？（CPU %、磁盘 %util、带宽）
- **S 饱和度**：有没有排队等待？（load、vmstat 的 r 列、iowait）
- **E 错误**：有没有报错？（`dmesg -T`、网卡 drops、磁盘错误）

### 实用排查命令

```bash
top -o %MEM                 # 按内存排序
pidstat -p PID 1            # 单进程 CPU/IO 明细（sysstat）
strace -c -p PID            # 统计系统调用（短时间采样）
lsof -p PID | wc -l         # 进程打开文件数
ls /proc/PID/fd | wc -l     # 同上
cat /proc/PID/status | grep -E 'VmRSS|Threads'
dmesg -T | grep -iE 'oom|error|fail|timeout'
```

## 4.4 本周练习

1. 把第 2、3 周的手工操作写成脚本：创建用户和目录、配置权限、部署并启动一个 systemd 服务，做到可重复执行（幂等）。
2. 写一个 `disk_alert.sh`：检查 `/` 和 `/data` 使用率，超过 80% 输出告警并以非 0 退出码结束，接入 cron 每 10 分钟执行。
3. 写一个 `backup.sh` 备份 `/etc/nginx` 和 `/data/app`，保留 7 天，带日志、锁、错误处理，并用 `shellcheck` 检查零 warning。
4. 写一个日志分析脚本：输入 Nginx access.log，输出访问量 Top 10 IP、状态码分布、404 最多的 URL 前 10 名。
5. 用 `vmstat`、`iostat`、`top` 采集一份空闲状态和一次压力状态（如 `yes > /dev/null &` 制造 CPU 压力）的数据，写一份对比说明。
6. 综合项目：在一台主机上部署 Nginx 服务，配 systemd、日志轮转、定时备份、健康检查脚本和防火墙，并写一份 README 部署文档。

## 4.5 常见坑

- `[[ $var == x ]]` 中变量不加引号在 `[[ ]]` 里通常没问题，但 `[ ]` 里一定要加引号。
- `set -e` 下 `grep` 没匹配到会返回 1 导致脚本退出，需要 `|| true` 或放进 `if`。
- 管道后接 `while read` 在子 shell 里执行，循环内修改变量外部看不到；用 `< <(cmd)` 或 `while ... done < file`。
- 脚本在交互环境能跑、cron 里跑失败，90% 是 PATH、环境变量、工作目录、权限问题。
- 别用 `for f in $(ls)` 遍历文件，用 `for f in *.log` 或 `find ... -print0 | while IFS= read -r -d '' f`。
- 日期运算用 `date -d "7 days ago" +%F`（RHEL 和 Ubuntu 都支持 GNU date）。
- 删除/覆盖类脚本，先用 `echo` 打印将要执行的操作，确认无误再真正执行。
