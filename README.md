# OpsCat X

> 面向现代运维与研发团队的本地优先、AI 驱动跨平台终端与服务器管理桌面客户端。

[![Latest Release](https://img.shields.io/github/v/release/icertow/opscat-x?style=flat-square&label=Latest%20Release)](https://github.com/icertow/opscat-x/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-2563EB?style=flat-square)](https://github.com/icertow/opscat-x/releases/latest)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-16A34A?style=flat-square)](https://github.com/icertow/opscat-x/releases)

本仓库是 **OpsCat X** 的官方公开分发与文档中心，提供各平台正式安装包、在线更新通道、完整项目说明书、实战使用教程、版本更新记录与用户问题反馈入口。

---

## 核心特性

- **多协议工作区**：统一管理 SSH、本地 Shell、跳板机链路（ProxyJump / 代理路由）、串口（Serial）、RDP 与 VNC 远程桌面，支持多标签、分屏、命令自动补全与代码片段（Snippets）。
- **Vault 主机与本地安全凭据库**：支持分组管理、主机备注、密钥/身份复用，以及 `~/.ssh/config`、CSV、FinalShell 一键导入；敏感密码与私钥采用操作系统原生安全存储（Windows DPAPI / macOS Keychain / Linux Secret Service）字段级加密。
- **双栏 SFTP 与在线编辑**：支持大文件断点续传、批量队列、远端文件直接编辑与本地拖拽上传、文件关联外部打开器。
- **OpsCat AI 与外部 MCP 协同**：支持内置多模型 Provider（OpenAI / Anthropic / Google / 自定义兼容接口）、云端 AI 与外部原生 Agent，具备终端上下文感知、高危命令审查审批守卫与外部 MCP 客户端权限隔离。
- **Node Watch 无安装轻量监控**：无需在远端服务器安装侵入式 Agent，支持 SSH-Lite 实时采集以及接入已有 Nezha / Komari 监控数据源，配合端口转发规则实现一站式运维。
- **多端加密云同步**：支持 WebDAV、S3、GitHub、Google Drive、OneDrive 与托管同步，基于端到端加密保护配置可移植性。
- **全员免费在线更新**：面向所有用户（含未登录用户）开放版本检测、客户端内更新说明预览、断点/增量下载与 SHA-512 完整性校验。

---

## 下载与安装

请前往 [GitHub Releases](https://github.com/icertow/opscat-x/releases/latest) 下载与你操作系统匹配的安装包：

| 平台 | 支持架构与包格式 | 在线自动更新 |
| :--- | :--- | :--- |
| **Windows** | `x64`（NSIS 安装程序 `.exe`） | 支持（应用内下载并重启安装） |
| **macOS** | `Apple Silicon (arm64)`、`Intel (x64)`（`.dmg` / `.zip`） | 签名版支持应用内热更新；未签名过渡版支持应用内检测与跳转下载 |
| **Linux** | `x64` / `arm64`（`.AppImage`、`.deb`、`.rpm`） | `AppImage` 支持应用内自动更新；`.deb`/`.rpm` 支持检测并手动下载升级 |

> 完整性校验：每个正式版本均附带 `SHA256SUMS.txt`，建议在企业环境安装前核对文件哈希值。

---

## 项目说明书（完整文档）

1. [安装与快速上手](./docs/manual/01-install-and-quickstart.md) — Windows / macOS / Linux 安装步骤与连接第一台主机
2. [Vault 主机库与凭据安全](./docs/manual/02-vault-and-credentials.md) — 分组、备注、密钥/身份导入与本地加密保护
3. [终端工作区与多协议连接](./docs/manual/03-terminal-and-workspace.md) — SSH、跳板机、本地终端、串口、RDP/VNC 与命令补全
4. [SFTP 文件传输与远程编辑](./docs/manual/04-sftp-and-transfer.md) — 双栏操作、断点续传、在线编辑与本地拖拽
5. [OpsCat AI 与外部 MCP 指南](./docs/manual/05-opscat-ai-and-mcp.md) — 模型配置、命令安全审批守卫与外部 MCP 配对
6. [Node Watch 监控与端口转发](./docs/manual/06-node-watch-and-tunnels.md) — 无安装轻量监控、Nezha/Komari 接入与端口转发
7. [多端云同步与账号权益说明](./docs/manual/07-cloud-sync-and-account.md) — 加密云同步、冲突处理与免费/会员边界
8. [在线更新与常见问题排查](./docs/manual/08-updates-and-troubleshooting.md) — 更新机制、签名过渡说明、排错与日志收集

## 场景实战教程

- [教程 1：3 分钟搭建跳板机链路与生产主机分组](./docs/tutorials/jump-host-and-team-vault.md)
- [教程 2：使用 OpsCat AI 安全排查线上服务故障](./docs/tutorials/ai-assisted-incident-triage.md)
- [教程 3：多设备加密云同步配置与换机恢复](./docs/tutorials/multi-device-encrypted-sync.md)
- [教程 4：Linux AppImage 自动更新与弱网离线升级](./docs/tutorials/linux-appimage-and-offline-upgrade.md)

---

## 版本更新与问题追踪

- **历史版本更新记录**：见 [CHANGELOG.md](./CHANGELOG.md)
- **当前已知问题与临时规避**：见 [KNOWN_ISSUES.md](./KNOWN_ISSUES.md)
- **提交 Bug 或功能建议**：前往 [GitHub Issues](https://github.com/icertow/opscat-x/issues/new/choose)（也可以在客户端 **设置 → 应用 → 反馈问题** 一键生成带版本与环境信息的反馈单）
- **安全与隐私说明**：见 [SECURITY.md](./SECURITY.md)
