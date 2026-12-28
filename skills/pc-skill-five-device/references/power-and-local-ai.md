# 远程开关机、算力调度与本地 AI 参考（`power-and-local-ai`）

## 1. 唤醒与冷启动
- **局域网睡眠唤醒（WoL）**：向子网广播地址发送目标物理网卡 MAC 的 UDP 9/7 魔术包，轮询 SSH 22 端口确认上线。
- **外地冷启动（智能插座 + BIOS `Restore after AC Power Loss = Power On`）**：主机正常软关机且插座功率降至 1–2W 后手动关闭插座（≥30 秒）；外地需要算力时打开插座，约 40 秒自动冷启动并加入 Tailscale。

## 2. 安全软关机硬门禁（无 `pc-hpc` 独立降级检查）
执行任何关机前**必须人工确认**，并在确认后实时逐项核验（任一探针活跃、超时或未知均禁止关机）：
```bash
# 1. 本机无活跃 restic 备份进程
pgrep -fl restic || echo "NO_RESTIC"
# 2. Windows 端检查 SMB 打开文件、TiWorker 更新与 GPU 进程
ssh <win-user>@<LAN_IP_OR_TS_IP> 'powershell -NoProfile -Command "Write-Output (\"SMB_OPENS=\" + @(Get-SmbOpenFile).Count); Write-Output (\"TIWORKER=\" + @(Get-Process TiWorker -ErrorAction SilentlyContinue).Count)"'
# 3. 检查本地 AI 队列（例如 ComfyUI /queue）确认无运行或排队任务
# 4. 安全卸载本机 SMB 挂载点（失败则中止关机）
diskutil unmount "/Volumes/<SHARE_NAME>"
```
- **严禁自动切断智能插座电源**：必须等软关机完成且功率稳定回落至待机功耗（1–2W）后再由人工操作断电。

## 3. 本地 AI 与自建服务安全边界
- **本地 AI（ComfyUI / 本地 LLM 等）**：监听端口必须配合主机防火墙仅放行局域网与 Tailscale 网段，严禁对公网开放。
- **未来自建相册（如 Immich）**：必须实施“原图文件 + 数据库（PostgreSQL）”联合备份并定期演练恢复。
- **未来自建影音（如 Jellyfin）**：媒体库目录默认以只读方式挂载，严禁公网端口映射，仅限 Tailscale 设备按最小权限访问。
