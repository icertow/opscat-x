# 02 · Vault 主机库与凭据安全

**Vault（主机库）** 是 OpsCat X 的资产管理中心，集中管理你的服务器列表、目录分组、SSH 密钥、复用身份与主机备注。

---

## 1. 主机与分组管理

- **目录树与分组默认配置**：支持按环境（如 `生产 / 预发 / 测试`）或业务线建立多级分组，并为分组设置默认端口、默认用户名、默认跳板机、默认监控源与分组备注（支持 Markdown 笔记）。
- **最近连接**：在 **设置 → 主机库** 可开启「显示最近连接的主机」，在顶部快速回到高频服务器。
- **主机详情与备注**：每台主机支持独立配置协议（SSH / Telnet / Serial / RDP / VNC）、连接路由（直连或本机网络代理）、终端配色方案以及运维备注文档。

---

## 2. 密钥管理（Keychain）与复用身份（Identities）

- **SSH 私钥管理**：支持导入或生成 RSA、Ed25519、ECDSA 及 FIDO/SK 硬件安全密钥，支持带密码短语（Passphrase）的私钥与 OpenSSH 用户证书。
- **系统 SSH Agent 复用**：可直接调用操作系统现有的 `ssh-agent`（Windows OpenSSH Agent / Pageant / macOS Keychain Agent / Linux `SSH_AUTH_SOCK`），无需把私钥重新导入客户端。
- **复用身份（Identities）**：将「用户名 + 密码/私钥」封装为统一身份，多台服务器绑定同一身份后，轮换密码或密钥时只需更新一处即可全局生效。

---

## 3. 从已有工具批量导入

在 Vault 工具栏选择 **导入**，支持三种常见来源：

1. **OpenSSH Config (`~/.ssh/config`)**：自动解析 `Host`、`HostName`、`Port`、`User`、`IdentityFile` 与 `ProxyJump` 配置，并可作为受管来源持续同步更新。
2. **CSV 文件**：按标准列模板批量导入主机列表、分组与端口。
3. **FinalShell 导入**：直接导入 FinalShell 导出的连接配置，降低迁移成本。

---

## 4. 本地安全凭据保护机制

OpsCat X 采用 **字段级本地加密** 保护所有敏感凭据（主机密码、私钥、密码短语、代理密码、身份密码、云同步凭据）：

| 操作系统 | 底层安全存储 | 说明 |
| :--- | :--- | :--- |
| **Windows** | DPAPI（`safeStorage`） | 与当前 Windows 用户账号和本机绑定 |
| **macOS** | macOS Keychain | 首次读写时可能提示授权钥匙串访问 |
| **Linux** | `gnome-keyring` / `libsecret` | 需要已解锁的 Secret Service 密钥环 |

> **Fail-Closed 安全保护**：当系统安全存储不可用时（常见于未运行 `gnome-keyring` 的 Linux 环境），OpsCat X **不会将新增密码以明文落盘**。密码仅保留在当前会话内存中，重启后需重新输入，同时 **设置 → 系统 → 凭据保护** 会显示警告提示。

---

## 5. 应用锁（App Lock）

在 **设置 → 系统 → 应用锁** 中可开启密码锁定与无操作自动锁屏（Windows 支持 Windows Hello、macOS 支持 Touch ID 系统身份验证解锁）。

> 注意：锁定界面仅保护桌面 UI 访问，不会自动停止已配对的外部 MCP 服务；如需完全暂停外部 MCP，请在 **设置 → AI** 关闭外部 MCP 服务。
