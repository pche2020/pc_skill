# 网络选路与 VPN 互斥参考（`network-and-vpn`）

## 1. 五层工具关系速查
- **公网 IPv6**：运营商免费高速路面，由 Tailscale 底层自动用于 P2P 打洞直连，不直接裸露主机端口。
- **Tailscale (`100.64.x.x`)**：跨城加密网络桥梁，本身不控屏；负责承载 SMB、Moonlight/Apollo、RDP 与本地 Web 服务。
- **家庭局域网 (`192.168.x.x`)**：在家优先直连，延迟 `<3ms`，**不占 iOS 唯一 VPN 槽位**。

## 2. 场景选路决策
| 所处网络 | 目标设备 | 推荐地址 | iOS VPN 处理 |
| :--- | :--- | :--- | :--- |
| 在家连家庭 Wi-Fi | iPhone / iPad | 局域网 IP `<LAN_IP>` | 保持日常代理软件开启，无需开 Tailscale |
| 出门 5G / 外地 Wi-Fi | iPhone / iPad | Tailscale IP `<TS_IP>` | 临时切换至 Tailscale，用完切回原代理 |
| 任意位置 | macOS | 在家 `<LAN_IP>` / 在外 `<TS_IP>` | 桌面代理（Rule 模式豁免内网与 Tailscale）可与 Tailscale 并存 |

## 3. 独立降级诊断命令（无 `pc-hpc` 时）
```bash
# 查看当前本机局域网网段
ifconfig | grep "inet 192.168."
# 查看 Tailscale 节点在线与直连状态（避免泄露完整公网 IPv6）
tailscale status
# 测试 SSH 连通性
ssh -o BatchMode=yes -o ConnectTimeout=4 <win-user>@<LAN_IP_OR_TS_IP> "echo OK"
```

## 4. iOS Tailscale 登录转圈排错
- **根因**：iOS 单 VPN 槽位限制，Tailscale 启动 VPN 扩展时会踢断代理软件，导致 OAuth 登录页无法访问。
- **通用解法**：先断开手机代理 → 触发 Tailscale `Sign in`（若 Wi-Fi 无法弹出网页则切 5G）→ 复制 `login.tailscale.com/a/...` 授权链接发到已联网的桌面浏览器完成授权确认 → 手机自动登录成功后即可自由开关。
