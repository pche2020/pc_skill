# 远程控屏与防窥串流参考（`streaming-and-rdp`）

## 1. 客户端分工
- **Apollo + Moonlight / VoidLink**：60fps 硬件编码串流、支持虚拟防窥屏（连接时自动熄灭物理显示器，断开自动恢复）与自动 DPI 缩放，适合手机/iPad 日常操控与高清审片。
- **Windows App (RDP)**：标准远程桌面协议，适合大屏文字办公、精准剪贴板同步或作为串流备用通道。

## 2. 关键配置与检查（无 `pc-hpc` 独立降级命令）
```bash
# 检查 Windows ApolloService 状态与 RDP 3389 监听
ssh <win-user>@<LAN_IP_OR_TS_IP> 'powershell -NoProfile -Command "(Get-Service ApolloService).Status; (Get-Service TermService).Status"'
# 查看虚拟屏 DPI 脚本日志（如有）
ssh <win-user>@<LAN_IP_OR_TS_IP> 'powershell -NoProfile -Command "Get-Content C:\ProgramData\WindowsHPC-Suite\vda_dpi.log -Tail 5"'
```

## 3. 高频报错速查
- **iOS Windows App `0x204`**：TCP 3389 不可达。依次核对：① 手机若填 `<TS_IP>` 是否已登录并开启 Tailscale；② 若在家填 `<LAN_IP>`，是否在 iOS `设置 → Windows App` 打开「本地网络」权限；③ 是否误填了被防火墙拦截的公网 IPv6。
- **Windows App `0xf07`**：本地账户 42 天密码过期锁。在 Windows 管理员终端执行 `net accounts /maxpwage:unlimited` 并重置/取消该用户密码过期标志。
- **虚拟屏字体过小**：确认虚拟屏匹配脚本识别了 `SudoMaker` (`SMK*` / `IndirectWired`) 设备并在用户交互会话运行。
- **安全边界**：`Apollo` 必须关闭 `upnp = disabled`，管理后台限制为 `origin_web_ui_allowed = pc`。
