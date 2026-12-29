---
title: Linux 基础操作
---

# Linux 基础操作

> DevOps & SRE 学习大纲 - 第一阶段：基础技能建设

## 文件系统操作

### ls - 文件列表查看

常用参数：

- `-la`：详细列表 + 显示隐藏文件
- `-lh`：人类可读的文件大小
- `-lt`：按修改时间排序

实践：熟练使用各种参数组合。

### cd - 目录切换

- 理解绝对路径与相对路径
- 快捷操作：
  - `cd -`：返回上一个目录
  - `cd ~`：进入家目录

### mkdir / rmdir - 目录创建和删除

```bash
mkdir -p /path/to/dir   # 递归创建目录
rmdir /path/to/dir      # 只能删除空目录
```

### cp / mv / rm - 文件复制、移动、删除

```bash
cp -r source/ target/   # 递归复制目录
mv old.txt new.txt      # 移动或重命名
rm -rf /path/to/dir     # 强制递归删除
```

> **警告**：`rm -rf` 是危险操作，执行前务必确认路径。

### find - 文件查找

```bash
find /path -name "*.txt"    # 按名称查找
find /path -size +100M      # 按大小查找
find /path -mtime -7        # 按修改时间查找
find /path -perm 755        # 按权限查找
```

### locate - 快速文件定位

- 基于数据库查询
- 需要先执行 `updatedb` 更新数据库

### grep - 文本搜索

```bash
grep "pattern" file              # 基础搜索
grep -r "pattern" /path          # 递归搜索
grep -E "pattern" file           # 使用正则表达式
```

## 文件权限管理

### 权限模型理解

- `rwx`（读、写、执行）分别对应数字 `4`、`2`、`1`
- 权限分为用户（user）、组（group）、其他（other）三级
- 目录权限有特殊含义

### chmod - 权限修改

```bash
chmod 755 file                  # 数字模式：rwxr-xr-x
chmod u+x,g-w,o=r file          # 符号模式
chmod -R 644 /path              # 递归修改
```

### chown / chgrp - 所有者和组修改

```bash
chown user:group file
chgrp group file
```

### 特殊权限

- **sticky bit（1000）**：只有所有者可以删除文件
- **setuid（4000）**：以文件所有者的身份执行
- **setgid（2000）**：以文件所属组的身份执行

### umask - 默认权限设置

- 理解 umask 的计算方式
- 设置默认权限：

```bash
umask 022
```

## 文件压缩归档

### tar - 归档工具

```bash
tar czf archive.tar.gz /path      # 创建归档
tar xzf archive.tar.gz            # 解压归档
tar tzf archive.tar.gz            # 查看归档内容
```

参数含义：

- `c`：创建
- `x`：解压
- `t`：列出内容
- `z`：使用 gzip
- `f`：指定文件

### gzip / gunzip - 压缩解压

```bash
gzip file           # 压缩并删除原文件
gunzip file.gz      # 解压并删除压缩文件
```

### zip / unzip - 跨平台压缩

```bash
zip -r archive.zip /path
unzip archive.zip -d /target
```
