# 第 1 周：Linux 基础与常用命令

> 本周目标：能在命令行里自如地「找文件、看文件、改文件、查内容、打包」，并熟悉 vim。
> 验收标准：不看笔记完成本周末尾的 8 个练习。

## 1.1 Linux 是什么

- **内核（Kernel）**：管理硬件、进程、内存、文件系统的核心。
- **发行版（Distribution）**：内核 + 工具 + 包管理器 + 桌面/服务组件。
  - RHEL 系：RHEL、Rocky Linux、AlmaLinux、CentOS Stream（包管理 `dnf`，服务 `systemd`，防火墙 `firewalld`）
  - Debian 系：Debian、Ubuntu（包管理 `apt`，Ubuntu 默认防火墙 `ufw`）
- **Shell**：用户和内核之间的翻译官，运维最常用的是 `bash`（`echo $SHELL` 查看当前 shell）。
- **一切皆文件**：硬件设备、进程信息、配置都以文件形式呈现。

查看系统信息常用命令：

```bash
cat /etc/os-release          # 发行版和版本
uname -r                     # 内核版本
hostnamectl                  # 主机名、系统版本、内核、虚拟化等
uptime                       # 运行时间、负载
whoami; id                   # 当前用户和所属组
```

## 1.2 目录结构与 FHS

| 目录 | 作用 |
|---|---|
| `/` | 根目录，一切起点 |
| `/etc` | 系统和服务的配置文件 |
| `/home` | 普通用户家目录（`~` 指向这里，root 的是 `/root`） |
| `/root` | root 用户家目录 |
| `/var` | 经常变化的数据：日志 `/var/log`、缓存、网站数据 `/var/www` |
| `/usr` | 系统软件与程序：`/usr/bin` 用户命令、`/usr/sbin` 管理命令、`/usr/lib` 库 |
| `/bin` `/sbin` | 现在通常是 `/usr/bin`、`/usr/sbin` 的符号链接 |
| `/opt` | 第三方软件安装位置 |
| `/tmp` | 临时文件，重启可能清空 |
| `/dev` | 设备文件：`/dev/sda` 磁盘、`/dev/null` 黑洞、`/dev/zero` |
| `/proc` | 内核和进程的虚拟文件系统：`/proc/cpuinfo`、`/proc/meminfo` |
| `/sys` | 设备和内核参数接口 |
| `/run` | 运行时数据，如 PID 文件、socket |
| `/boot` | 内核和启动文件 |
| `/mnt` `/media` | 手动挂载点 / 自动挂载（U 盘等） |
| `/srv` | 服务数据目录 |

记忆技巧：**配置在 etc，日志在 var，程序在 usr，用户在家目录，临时在 tmp，设备在 dev。**

## 1.3 基本导航与文件操作

### 路径与导航

```bash
pwd                 # 当前路径
ls                  # 列出文件
ls -l               # 长格式：权限、属主、大小、时间
ls -la /etc         # 包含隐藏文件（以 . 开头）
ls -lh              # 人类可读大小（K/M/G）
cd /etc             # 绝对路径
cd /var/log         # 绝对路径
cd ..               # 上一级
cd ~  / cd          # 回到家目录
cd -                # 回到上一次所在目录
```

路径概念：绝对路径从 `/` 开始；相对路径从当前位置开始；`.` 当前目录，`..` 上级目录。

### 创建、复制、移动、删除

```bash
touch file.txt                    # 创建空文件 / 更新时间戳
mkdir -p /data/app/logs           # 递归创建多级目录
cp file.txt file.bak              # 复制文件
cp -r dir1 dir2                   # 递归复制目录
cp -a dir1 dir2                   # 递归并保留权限、时间、链接（备份常用）
mv old.txt new.txt                # 重命名 / 移动
rm file.txt                       # 删除文件（无回收站！）
rm -rf dir1                       # 递归强制删除目录（危险，确认路径再敲）
ln -s /data/app/current link      # 创建软链接（符号链接）
ln file.txt hardlink.txt          # 创建硬链接
```

**硬链接 vs 软链接**：
- 软链接像快捷方式，可以跨文件系统、可以指向目录，原文件删了链接就失效。
- 硬链接是同一个 inode 的多个名字，不能跨文件系统、不能指向目录，删掉一个名字数据仍在。

```bash
stat file.txt        # 查看 inode、权限、大小、时间戳
file file.txt        # 判断文件类型
```

### 查看文件内容

```bash
cat file.txt             # 全文输出（小文件）
less file.txt            # 分页查看（大文件推荐）；/ 搜索，q 退出
head -n 20 file.txt      # 前 20 行
tail -n 20 file.txt      # 后 20 行
tail -f /var/log/messages  # 实时跟踪追加内容（看日志必备）
wc -l file.txt           # 统计行数（-c 字节数 -w 单词数）
```

## 1.4 查找与定位

```bash
which nginx               # 命令的可执行文件路径
whereis nginx             # 二进制、man、源码位置
type ll                   # 判断是内置命令、别名还是外部命令
find /var/log -name "*.log"              # 按名字查找
find /data -type f -size +100M           # 找大于 100M 的普通文件
find /tmp -type f -mtime +7 -delete      # 找 7 天前的文件并删除
find /etc -name "*.conf" -exec grep -l "Listen" {} \;  # 找到后执行命令
find /data -maxdepth 2 -type d           # 限制搜索深度，只看目录
```

```bash
locate nginx.conf         # 基于数据库的快速查找（需 updatedb 更新；可能未安装）
```

> `find` 是运维排障核心命令，重点掌握 `-name -type -size -mtime -exec -delete -maxdepth`。

## 1.5 重定向、管道与通配符

```bash
echo "hello" > a.txt          # 覆盖写入
echo "world" >> a.txt         # 追加
command > out.log 2>&1        # 标准输出和标准错误都重定向到文件
command >/dev/null 2>&1       # 丢弃所有输出
ls /notexist 2> error.log     # 只重定向错误输出
command | tee out.log         # 输出到屏幕同时写入文件
```

管道：把前一个命令的输出作为后一个命令的输入。

```bash
ps aux | grep nginx
cat access.log | grep "404" | wc -l
history | tail -20
```

通配符：`*` 任意多个字符，`?` 一个字符，`[abc]` 匹配其中一个，`{1..5}` 或 `{a,b}` 展开。

```bash
ls *.log
rm -f test{1,2,3}.txt
```

## 1.6 vim 必会操作

运维改配置主要靠 vim，至少掌握以下内容：

| 场景 | 按键 |
|---|---|
| 进入编辑 | `i`（光标前插入）`a`（后插）`o`（新行） |
| 回到普通模式 | `Esc` |
| 保存退出 | `:wq` 或 `:x` |
| 不保存退出 | `:q!` |
| 显示行号 | `:set nu` |
| 搜索 | `/关键字`，`n` 下一个，`N` 上一个 |
| 跳转行 | `:行号`，`gg` 首行，`G` 末行 |
| 复制/粘贴 | `yy` 复制行，`dd` 剪切/删除行，`p` 粘贴 |
| 撤销/重做 | `u` / `Ctrl+r` |
| 替换 | `:%s/旧/新/g`，`:%s/旧/新/gc` 逐个确认 |
| 删除字符 | `x` |

> 遇到 vim 卡住时先按 `Esc`，再输入 `:q!` 退出。

## 1.7 文本处理三剑客：grep / sed / awk

### grep —— 过滤行

```bash
grep "error" app.log              # 找包含 error 的行
grep -i "error" app.log           # 忽略大小写
grep -n "error" app.log           # 显示行号
grep -v "debug" app.log           # 反向：不包含的行
grep -c "error" app.log           # 统计匹配行数
grep -r "listen 80" /etc/nginx    # 递归搜索目录
grep -E "error|fail|warn" app.log # 扩展正则（等价 egrep）
grep -A 3 -B 3 "Exception" app.log  # 显示匹配行后/前 3 行
```

### sed —— 按行编辑/替换

```bash
sed -n '1,10p' file              # 打印 1–10 行
sed -n '/error/p' file           # 打印包含 error 的行
sed 's/old/new/' file            # 每行第一个 old 换成 new（只输出，不改文件）
sed 's/old/new/g' file           # 每行所有匹配都替换
sed -i 's/old/new/g' file        # 直接修改文件（-i）
sed -i.bak 's/old/new/g' file    # 修改前备份为 file.bak
sed '/^#/d' conf                 # 删除以 # 开头的行（仅输出）
sed -i '/^$/d' file              # 删除空行
```

### awk —— 按列处理

```bash
awk '{print $1, $3}' file                 # 打印第 1、3 列
awk -F: '{print $1, $7}' /etc/passwd      # 指定分隔符为 :
awk -F: '$3 >= 1000 {print $1}' /etc/passwd  # 条件过滤
awk '{sum+=$1} END {print sum}' nums      # 求和
awk 'NR==1' file                          # 打印第一行
awk '/error/ {print $0}' app.log          # 类似 grep
```

### 其他常用

```bash
sort file | uniq -c | sort -nr            # 统计频次并从高到低排序
cut -d: -f1 /etc/passwd                   # 按分隔符取字段
tr 'a-z' 'A-Z' < file                     # 字符转换
diff -u a.conf b.conf                     # 比较差异
```

## 1.8 打包与压缩

```bash
tar -czvf backup.tar.gz /data/app        # 打包并 gzip 压缩（c 创建 z gzip v 显示 f 文件）
tar -xzvf backup.tar.gz -C /opt          # 解压到 /opt
tar -tzvf backup.tar.gz                  # 查看内容不解压
zip -r site.zip site/                    # zip 压缩
unzip site.zip -d /tmp                   # unzip 解压
gzip file.log                            # 生成 file.log.gz，原文件被替换
```

> 记忆：**tar 的 z 对应 gzip，j 对应 bzip2，J 对应 xz；-C 指定解压目录。**

## 1.9 帮助与历史

```bash
man ls                 # 手册（空格翻页，/ 搜索，q 退出）
ls --help              # 快速帮助
history                # 命令历史
!1023                  # 执行历史编号 1023 的命令
!!                     # 执行上一条命令
Ctrl+r                 # 反向搜索历史命令
alias ll='ls -alF'     # 临时别名；永久写到 ~/.bashrc 后 source ~/.bashrc
```

## 1.10 本周练习（必须动手）

1. 查看当前系统版本、内核版本、主机名和运行时间。
2. 在 `/data/practice` 下创建三级目录结构，并用一条命令确认目录存在。
3. 在 `/etc/passwd` 中找出所有 shell 为 `/bin/bash` 的用户，只输出用户名。
4. 在 `/var/log` 下找出最近 1 天修改过且大于 10KB 的 `.log` 文件。
5. 用 sed 把一份测试配置文件里的 `8080` 全部替换成 `9090`，并保留备份。
6. 统计一个日志文件中访问量最高的 5 个 IP（提示：awk + sort + uniq）。
7. 把 `/etc` 下所有 `.conf` 文件打包成 `/tmp/conf.tar.gz` 并列出包内文件。
8. 用 vim 创建一个脚本文件，写入 5 行内容，保存后重新打开确认。

## 1.11 常见坑

- `rm -rf` 前先 `ls` 确认路径，不要在 `/` 或家目录随手执行。
- 重定向 `>` 会直接清空原文件；改配置前先 `cp file file.bak`。
- `grep` 默认区分大小写；日志里错误关键词要同时试 `error/ERROR/fail/Failed/Exception`。
- Linux 区分大小写，文件名 `App.log` 和 `app.log` 是两个文件。
- 权限不够时先看报错是 `Permission denied`（权限）还是 `No such file or directory`（路径）。
