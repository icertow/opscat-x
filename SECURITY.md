# 安全策略与隐私说明（Security Policy）

OpsCat X 是一款**本地优先（Local-First）**的桌面运维客户端。我们把用户凭据、终端会话与安装包完整性视为最高优先级。

---

## 1. 本地凭据保护

- 主机密码、代理密码、SSH 私钥与密码短语、身份密码、云同步 Token 等敏感字段均采用**字段级加密**，依托操作系统原生安全存储（Windows DPAPI / macOS Keychain / Linux `gnome-keyring` / `libsecret`）保护。
- 若系统安全存储不可用（例如 Linux 未解锁密钥环），OpsCat X 会采取 **Fail-Closed（安全降级）**策略：应用仍可正常使用，但不会将新增明文凭据落盘，仅在当前会话内存中保留并在 **设置 → 系统** 明确提示。

## 2. 安装包与在线更新完整性

- 请仅从官方公开分发仓库 [github.com/icertow/opscat-x/releases](https://github.com/icertow/opscat-x/releases) 下载安装包。
- 在线更新全程通过 HTTPS 传输，并强制校对发布清单（`latest*.yml`）中的 **SHA-512** 校验和。
- 正式签名版本同时启用操作系统级代码签名验证（Windows Authenticode / macOS Notarization）；过渡期未签名版本仍强制保留 HTTPS 与 SHA-512 校验，并在每个 Release 附带 `SHA256SUMS.txt` 供离线核验。
- 应用打包启用 Electron ASAR 完整性校验（`enableEmbeddedAsarIntegrityValidation`）与仅从 ASAR 加载限制（`onlyLoadAppFromAsar`），防止本地静默篡改更新策略。

## 3. AI 与外部 MCP 隐私边界

- 仅当用户主动触发 OpsCat AI 对话或工具调用时，所选上下文才会发送至用户自行配置的 AI Provider 或 Cloud AI 服务。
- 涉及终端命令执行、主机操作等高危动作默认受审批守卫拦截，需用户明确确认后才可执行。
- 外部 MCP 客户端必须经过显式配对并受限于授权范围，不会默认授予全量访问权限。

## 4. 漏洞披露与上报方式

如发现安全漏洞（凭据泄露、命令审批绕过、更新篡改、权限越界等），**请勿在公开 Issue 中直接贴出可利用细节**，请通过以下方式私下联系：

1. 在本仓库点击 **Security → Advisories → Report a vulnerability**（GitHub Private Vulnerability Reporting）提交加密报告。
2. 报告请尽量包含：受影响的 OpsCat X 版本、复现步骤、潜在影响范围与建议修复思路。

我们会在确认问题后优先安排修复，并在对应版本的发布说明 **🔒 安全更新** 中致谢（如报告者愿意公开署名）。
