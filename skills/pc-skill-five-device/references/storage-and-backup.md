# NAS 挂载与 Restic 加密备份参考（`storage-and-backup`）

## 1. SMB 挂载与安全卸载（无 `pc-hpc` 独立降级命令）
```bash
# macOS 挂载（在家用 <LAN_IP>，在外用 <TS_IP>）
open "smb://<LAN_IP_OR_TS_IP>/<SHARE_NAME>"

# 检查挂载状态
mount | grep "/Volumes/<SHARE_NAME>"

# 安全卸载（断网或关闭远程主机前必须先执行；禁止默认 force）
diskutil unmount "/Volumes/<SHARE_NAME>"
```
- **iPhone / iPad**：系统「文件」App → 右上角 `...` → 连接服务器 → `smb://<LAN_IP_OR_TS_IP>/<SHARE_NAME>`。
- **流量核验**：桌面代理必须保持规则模式并放行局域网与 Tailscale 网段，确保大文件直连零代理流量消耗。

## 2. Restic 异机加密备份与无损抽检
```bash
# 使用 0600 权限密码文件（切勿将密码写入脚本、日志或公开笔记）
export RESTIC_PASSWORD_FILE="<path-to-0600-restic-pass>"

# 查看历史快照
restic -r "/Volumes/<SHARE_NAME>/<BACKUP_REPO>" snapshots

# 增量加密备份（先确保已挂载）
restic -r "/Volumes/<SHARE_NAME>/<BACKUP_REPO>" backup "<source-dir>"

# 随机单文件隔离恢复抽检（绝不覆盖现用原件）
restic -r "/Volumes/<SHARE_NAME>/<BACKUP_REPO>" restore latest --target "/tmp/restic-verify-check" --include "<sample-pattern>"
```

## 3. 安全红线
- 备份密码文件必须离线抄录保管，丢失密码将无法解密任何快照。
- 禁止在 Restic 运行期间或 SMB 写入未完成时休眠/断电远程主机。
