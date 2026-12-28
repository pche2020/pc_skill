# pc_skill

Open-source cross-agent skills (`pc-skill-*`) and context-routing rules designed for multi-device developer & creator workflows (macOS + Windows HPC/GPU + iOS/iPadOS).

## Naming & Repository Architecture
- **Public skills (`pc-skill-*`)** live in this public repository (`pc_skill`), 100% sanitized and **standalone usable** without any private binary.
- **Private personal tools (`pc-tool-*`)** live in a separate private repository (`pc_tools`) and act strictly as optional local accelerators with versioned JSON interfaces; every public skill degrades gracefully to standard system tools (`tailscale`, `ssh`, `diskutil`, `restic`) when an optional companion CLI is absent.
- **Standalone open-source product repos** remain independent:
  - [`chrome-per-profile-proxy-toolkit`](https://github.com/pche2020/chrome-per-profile-proxy-toolkit) — Per-profile Chrome proxy isolation toolkit
  - [`antigravity-active-learning`](https://github.com/pche2020/antigravity-active-learning) — Active-learning skill for Antigravity
  - [`linger-local-deploy`](https://github.com/pche2020/linger-local-deploy) — Local AI deployment guide
  - [`mac-windows-remote-toolkit`](https://github.com/pche2020/mac-windows-remote-toolkit) — Mac ↔ Windows LAN/Tailscale remote toolkit

## Contents
| Path | Type | Purpose |
| :--- | :--- | :--- |
| `skills/pc-skill-five-device/` | Skill (`pc-skill-*`) | Lightweight router for 5-device networking, streaming/RDP, SMB NAS & Restic backup, Wake-on-LAN / safe shutdown, and local AI remote access |
| `rules/pc-context-router.md` | Rule Template | Cross-agent new-chat first-turn context prediction ("assess on turn 1, speak only when valuable", strict TTL expiry) |

## Quick Install
Copy any skill folder under `skills/` into your agent's skill directory:
```bash
# Shared Agents directory (Antigravity / Codex / Claude Code)
cp -R skills/pc-skill-five-device ~/.agents/skills/
```

## Security Principles
- Zero hardcoded credentials, private IPs, emails, or personal hostnames.
- Public skills never require private companion binaries to complete core tasks.
- High-risk power/destructive actions require explicit human confirmation and real-time pre-checks.
