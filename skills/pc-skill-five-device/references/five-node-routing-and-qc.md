# 五节点无感自动路由、显存原子调度与第一阶段质检参考（`five-node-routing-and-qc`）

> V2.0 架构共识（2026-12-30 升级）：**一句话交代目标，系统自动选路，绝不让人脑每次纠结用云端还是本地显卡。**

## 1. 五执行节点 + 两保护态职责边界
| 节点 | 载体 | 默认负责 | 严禁越界 |
| :--- | :--- | :--- | :--- |
| **`CLOUD`** | 云端顶级 Agent + 获准顶配 API | 写稿、审美、分镜与动效代码、创意首图/封面、语义剪辑决策 | 未经本地前置定级接触 `S2/S3` 敏感原件 |
| **`MAC`** | 随身 `MacBook Pro (M1 Max)` | 交互指挥、现场 30s 验片、外地弱网大素材本地出代理/快剪、家机故障 1h 应急接管 | 外地弱网傻传 20GB 等两小时 |
| **`HPC`** | 家里 Windows `4070 Ti SUPER` + 2TB NAS | `IndexTTS`、批量抠底超分、流式渲染与 `NVENC` 压片、素材索引、24h 持久队列 | 承担匿名公网实时商业回源；与金融专窗混跑实验代码 |
| **`LAB`** | 三级隔离实验环境（L1 离线 `.wsb` / L2 `hpc-lab` / L3 免费隔离或 `BLOCK`） | 陌生 GitHub 开源项目与未知工具试用 | 访问金融用户目录、生产 NAS 或多国代理端口 |
| **`HUMAN`** | 本人 + 移动终端 | 采集、远控、试听审片、资金后台、最终发布与费用授权 | 任何 Agent 越权代点发布、付款或社媒互动 |

- **`WAIT`**：资源/显存/网络不足或监控缓存过期，安全排队等待，严禁擅自换号、换云或扣费。
- **`BLOCK`**：违反隐私、授权或高危提权红线，立即拦截。

## 2. 本地前置隐私四级定级（先定级，再决定数据能否出云）
实际敏感等级 = `max(目录默认级, 文件名模式, 内容扫描, 符号链接解析目标, 合同限制)`：
- **`S3 核心机密`**（`.env`、私钥、密码、恢复码、Stripe/网银）→ 仅限 `HUMAN`，严禁发往 `CLOUD` 及本地 `Ollama`。
- **`S2 敏感私有`**（私人相册、加密备份、客户原片/合同、原始人声底片）→ 原件锁可信 `MAC/HPC`，写代码仅上云脱敏占位符。
- **`S1 内部创作`**（选题池、自媒体脚本与常规工程）→ 获准 `CLOUD` + `MAC/HPC` 协同。
- **`S0 公开资料`**（官方文档、公开页面）→ 按效率自由选路；注意外部未审计开源代码独立叠加 `Untrusted → LAB`。

## 3. 16GB 显存原子预留与传输预算门槛
- **显存准入公式**：`整卡空闲专用显存 - 已预留未占用显存 ≥ 任务增量峰值 P95 + P0远控预留 (1536MiB) + 2GiB安全垫 (2048MiB)`，重型推理并发锁 `1`；探针失败默认 `WAIT`。
- **六级抢占**：`P0`（VoidLink 远控/救机）> `P1`（当日商单交片）> `P2`（IndexTTS/Whisper/ComfyUI）> `P3`（普通压片/Jellyfin）> `P4`（Immich/素材夜间索引，仅空闲）> `P5`（闲置 Ollama）。
- **传输预算**：素材在随身 `MAC` 且预计上传 `> 10 分钟`、或超过总交期预算 `25%`、或处于 `relay` 中继弱网 → 自动切由 `MAC (M1 Max)` 本地先出代理推进。

## 4. `pc-hpc` v1.1 第一阶段核心命令（无 `pc-hpc` 时可降级用标准 `ffmpeg/ffprobe/tar`）
```bash
# 1. 无感五节点前置路由与 S0-S3 定级
pc-hpc route --task "<任务描述>" --path "<文件或目录>" --vram-mb 5000 --json

# 2. 开拍现场 30 秒离线自动验片（查静音/削波/黑帧/冻结/VFR/9:16安全框）
pc-hpc check-take "<视频路径>" --json

# 3. 外发成片/截图五层离线防泄密闸门（Vision 离线 OCR + 脱敏时间码，绝不打印明文密钥）
pc-hpc privacy-qc "<视频或图片>" --sensitive-ranges "0:10-0:25" --json

# 4. 生成 Mac 1 小时应急恢复包并在独立 /tmp/recovery-drill-* 执行隔离校验（自动剔除 S3 机密）
pc-hpc bundle-recovery "<项目目录>" --drill --json
```
- **Windows 端原子显存租赁（`gpu_scheduler.py` V2.0）**：`lease-acquire --owner <agent> --priority P2 --vram-mb 6000` / `lease-renew` / `lease-release` / `lease-status`。
- **Windows 三账户隔离部署**：管理员运行 `Setup-Phase1-Isolation-And-GPU.ps1 -Apply -Verify`（`admin` 金融管理 / `hpc-worker` 生产 / `hpc-lab` 实验隔离 + L1 离线 `.wsb`，支持 `-Rollback`）。
