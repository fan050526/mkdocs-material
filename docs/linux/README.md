---
title: Linux 入门学习
---

> 目标：从零建立运维必需的 Linux 基础 —— 能装系统、会排障、懂权限与进程、会配网络和磁盘、能写自动化脚本。
> 建议投入：每天 1.5–2.5 小时，共 4 周。**所有内容都要在虚拟机里亲手敲一遍。**

## 目录

| 文件 | 内容 | 建议时间 |
|---|---|---|
| [week1-linux-basics.md](week1-linux-basics.md) | 系统与文件系统、常用命令、vim、文本处理三剑客 | 第 1 周 |
| [week2-user-process-service.md](week2-user-process-service.md) | 用户权限、进程、systemd、软件包、日志、定时任务 | 第 2 周 |
| [week3-storage-network.md](week3-storage-network.md) | 磁盘与 LVM、网络配置与排障、防火墙、SSH、故障排查 | 第 3 周 |
| [week4-shell-automation.md](week4-shell-automation.md) | Shell 脚本、实战脚本、性能观测与排查方法论 | 第 4 周 |
| [labs-and-quiz.md](labs-and-quiz.md) | 综合实验清单、自测题（含答案）、面试高频问题 | 全程 |

## 一、实验环境准备

**推荐方案**：VMware Workstation / VirtualBox / 云服务器任选其一。

| 方案 | 说明 |
|---|---|
| 本地虚拟机（推荐） | 装 **Rocky Linux 9**（或 AlmaLinux 9），企业级运维主流；也可以同时装一个 Ubuntu 22.04/24.04 对比 |
| 云服务器 | 阿里云/腾讯云轻量服务器，学生优惠即可；注意不要在生产机器上乱做实验 |
| WSL2 | 只能练命令，练不了 systemd、磁盘、网络，不推荐作为主力 |

配置建议：2C2G 起，磁盘 20–40G，加一块 5–10G 的空闲磁盘（后面练分区/LVM 用）。
**装好系统后立刻打一个快照**，实验搞坏了随时回滚。

## 二、四周路线总览

| 周次 | 主题 | 学完应该能做到 |
|---|---|---|
| 第 1 周 | Linux 基础与命令 | 熟练切换目录、查看/查找文件、编辑文件、过滤日志、打包压缩 |
| 第 2 周 | 用户权限与系统服务 | 管理用户和权限、看懂进程、用 systemctl 管理服务、查日志、配 cron |
| 第 3 周 | 磁盘、网络与排障 | 挂载新磁盘、扩容 LVM、配置 IP 和防火墙、SSH 免密、定位常见故障 |
| 第 4 周 | Shell 脚本与自动化 | 写出可用的备份/巡检/清理脚本，会看 CPU/内存/磁盘/网络指标 |

## 三、学习方法（很重要）

1. **先敲再记**：每个命令至少手敲 3 遍，不要复制粘贴了事。
2. **带着问题查 man**：`man 命令`、`命令 --help`，逐步习惯英文文档。
3. **每周写一份笔记**：用 Markdown 记「学了什么 / 踩了什么坑 / 怎么解决的」。
4. **每周末做本文件末尾的自测题 + 实验**，做不出来的回到对应章节重看。
5. 遇到报错先自己查：看报错信息 → 查日志 → 查 man / 搜索 → 实在不会再看答案。

## 四、常用速查

- 查命令用法：`man ls`、`ls --help`、`tldr ls`（需安装 tldr）
- 命令解释：https://explainshell.com/
- 脚本检查：`shellcheck script.sh`
- 练习命令行游戏：OverTheWire Bandit（https://overthewire.org/wargames/bandit/）
- 官方文档：Red Hat Documentation、Ubuntu Server Guide
- 经典参考：《鸟哥的 Linux 私房菜》（基础篇部分内容较老，命令仍适用）

## 五、约定说明

- 命令示例以 **Rocky Linux 9**（RHEL 系）为主，Ubuntu/Debian 差异会在方括号里注明。
- `#` 开头表示 root 执行，`$` 开头表示普通用户执行。
- 需要 root 权限的命令可以用 `sudo 命令`。
