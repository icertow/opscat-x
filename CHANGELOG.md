# 更新日志（Changelog）

本文件记录 **OpsCat X** 所有公开发布版本的变更内容，格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 与 [语义化版本 2.0.0（SemVer）](https://semver.org/lang/zh-CN/)。

- **✨ 新增功能（Added）**：面向用户的新能力与新选项
- **⚡ 优化改进（Improved）**：现有体验、性能与稳定性提升
- **🐛 问题修复（Fixed）**：已修复的缺陷，尽量附带公开 Issue 编号或修复追踪号
- **🔒 安全更新（Security）**：凭据加密、权限收紧、校验加固与依赖安全修复
- **⚠️ 已知问题（Known Issues）**：当前版本仍存在的限制与临时规避方式（全量状态同步见 [KNOWN_ISSUES.md](./KNOWN_ISSUES.md)）

---

## [Unreleased]

### ✨ 新增功能（Added）
- `[更新]` 面向所有用户（含未登录用户）开放客户端在线检查、下载、安装与客户端内更新说明预览。
- `[更新]` 接入官方公开分发仓库 `icertow/opscat-x`，支持 Windows NSIS 与 Linux AppImage 应用内在线升级。
- `[文档]` 新增完整项目说明书（8 章）、4 篇场景实战教程、标准化版本更新模板与已知问题追踪表。

### 🔒 安全更新（Security）
- `[更新]` 引入构建期只读签名校验双态策略（受 Electron ASAR 完整性保护，无法被运行时环境变量降级）：未签名过渡版强制保留 HTTPS 与 SHA-512 完整性校验，正式签名证书到位后零代码自动切换为 Authenticode + SHA-512 双重校验。
- `[发布]` 发版产物新增 `SHA256SUMS.txt` 完整性校验清单。

### ⚠️ 已知问题（Known Issues）
- `P2 · Windows`：当前过渡版 Windows 安装包尚未附加商业代码签名证书，首次运行可能触发 Windows Defender SmartScreen 提示，选择「更多信息 → 仍要运行」即可；在线更新下载阶段仍受 SHA-512 哈希校验保护。
- `P2 · macOS`：当前过渡版 macOS 未启用 Apple 公证，应用内检测到新版本后请点击下载最新 `.dmg` 手动覆盖安装。

---

## 版本演进策略

- `0.8.x`：公开发布与日常运维稳定性打磨阶段。
- `0.9.x`：功能扩展与跨平台体验统一阶段。
- `1.0.0`：正式稳定大版本；如涉及数据结构迁移，必附明确迁移与回滚说明。
