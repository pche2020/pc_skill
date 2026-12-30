---
name: pc-skill-five-device
description: 五端协同（macOS + Windows HPC/GPU + 双手机/iPad）轻量化路由技能：负责五节点无感自动路由（CLOUD/MAC/HPC/LAB/HUMAN 与 S0-S3 隐私定级）、网络选路（双公网方案B/LAN/Tailscale/单VPN互斥）、远程控屏（Apollo+VoidLink/Moonlight/RDP）、NAS挂载与Restic加密备份、16GB显存原子调度、30秒验片、五层防泄密质检与Mac应急恢复包。支持无私有CLI独立降级运行；本机安装兼容版 pc-hpc 时自动启用结构化加速。
---

# 五端协同轻量化路由技能（`pc-skill-five-device` · V2.0）

## 一、独立运行与可选加速检测
本技能**不依赖任何私有工具即可独立完成全部核心任务**。执行前可先检测可选伴生 CLI `pc-hpc`：
```bash
pc-hpc --version 2>/dev/null || echo "STANDALONE_MODE"
```
- 若返回 JSON 且 `interface_version` 主版本为 `1`（`1.x`，推荐 `1.1.0+`）：优先使用 `pc-hpc` 获取脱敏结构化状态与第一阶段工具（`status`、`route`、`check-take`、`privacy-qc`、`bundle-recovery`、`check-shutdown-safe`、`read-card`）。
- 若未安装或主版本不兼容：**立即无缝降级**至下方各参考手册中的标准系统命令（`tailscale` / `ssh` / `mount` / `diskutil` / `restic` / `ffmpeg`）。

## 二、按需路由（仅读取当前任务对应分册，节省 Token）
| 用户意图 | 按需读取分册 | 默认执行级别 |
| :--- | :--- | :--- |
| 判定用云端 Agent 还是 Mac 还是 4070 Ti、隐私定级 `S0-S3`、显存原子预留、30s 验片、五层防泄密、Mac 1h 应急恢复包、Windows 三账户隔离 | `references/five-node-routing-and-qc.md` | Tier 0 自动路由 / Tier 1 打包 |
| 选 LAN 还是 Tailscale、双公网方案 B、IPv6/IPv4 直连、iOS 单 VPN 冲突、登录转圈 | `references/network-and-vpn.md` | Tier 0 只读诊断 |
| 手机/iPad/Mac 远程控屏、VoidLink/Moonlight、专属满屏卡与中文输入、虚拟黑屏/DPI、RDP `0x204`/`0xf07` | `references/streaming-and-rdp.md` | Tier 0 诊断 / Tier 2 改配置 |
| 挂载/卸载 SMB NAS、大文件零代理直连、Restic 加密备份与解密抽检 | `references/storage-and-backup.md` | Tier 1 明确意图执行 |
| 局域网 WoL 唤醒、智能插座冷启动、GPU 显存队列、安全软关机、远程用本地 AI / 自建相册影院 | `references/power-and-local-ai.md` | Tier 0 诊断 / Tier 2 强确认关机 |

## 三、新对话首轮判断原则（克制不刷屏）
1. 仅在新对话第 1 轮做环境判断，第 2 轮起静默（仅保留必要风险提示）。
2. 读取本地状态卡时必须核验有效期（环境线索超过 30 分钟、今日待办跨日、缺失或损坏一律忽略，不参与猜测）。
3. 模糊开场给 2–3 个有依据的候选任务并标首选；明确任务只在发现高价值下一步、遗漏风险或明显提效工具时顺手补 1 句。**猜想绝不替代用户当次授权。**

## 四、不可妥协的安全红线
- **方案 B 零公网暴露**：永久保持路由器 IPv6 防火墙开启与 UPnP/DMZ 关闭；RDP (`3389`)、SMB (`445`)、SSH (`22`) 与本地 AI 端口严禁裸露公网，仅放行家庭局域网与 Tailscale 加密网段。
- **三权分立与零明文凭证（U-03）**：金融管理、生产任务（`hpc-worker`）与开源实验（`hpc-lab`）严格隔离；日志、缓存、笔记与恢复包中严禁出现 API Key、密码、Token、订阅链接或完整公网 IPv4/IPv6。
- **零未授权费用与防误断电（U-04）**：未经确认绝不开启持续计费云资源；软关机必须交互式人工确认并二次实时全探针复核，严禁自动切断智能插座电源。
