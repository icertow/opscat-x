# 01 · 安装与快速上手

欢迎使用 **OpsCat X**。本章介绍在 Windows、macOS 与 Linux 上获取、校验、安装 OpsCat X，并在 2 分钟内连接你的第一台服务器。

---

## 1. 系统要求

| 平台 | 最低要求 | 推荐安装格式 |
| :--- | :--- | :--- |
| **Windows** | Windows 10 / 11（64 位 `x64`） | `OpsCat-X-<版本>-win-x64.exe`（NSIS 安装程序） |
| **macOS** | macOS 12 Monterey 及以上（Apple Silicon `arm64` / Intel `x64`） | `OpsCat-X-<版本>-mac-<arch>.dmg` |
| **Linux** | Ubuntu 20.04+ / Debian 11+ / Fedora / Arch 等主流发行版（`x64` / `arm64`） | `.AppImage`（支持在线自更新）、`.deb` 或 `.rpm` |

---

## 2. 下载与完整性校验

请始终从官方公开分发页面获取安装包：[GitHub Releases](https://github.com/icertow/opscat-x/releases/latest)。

如需在安装前核验安装包完整性，请下载同版本附带的 `SHA256SUMS.txt` 并执行：

- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash .\OpsCat-X-0.8.0-win-x64.exe -Algorithm SHA256
  ```
- **macOS / Linux**：
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```

---

## 3. 各平台安装步骤

### Windows

1. 双击下载的 `OpsCat-X-<版本>-win-x64.exe`。
2. **关于 SmartScreen 提示**：在过渡期未附加商业代码签名证书的版本中，Windows Defender SmartScreen 可能弹出「Windows 已保护你的电脑」。请核对文件来自官方 Release 且 SHA-256 校验一致后，点击 **更多信息 → 仍要运行**。
3. 按安装向导选择安装路径（默认安装至当前用户目录，支持自定义安装目录），完成后勾选「立即启动 OpsCat X」。

### macOS

1. 打开对应芯片架构的 `.dmg` 文件（Apple Silicon 选 `arm64`，Intel 选 `x64`），将 **OpsCat X** 拖入 `Applications` 文件夹。
2. 如过渡期未公证版本首次打开提示「无法验证开发者」，请前往 **系统设置 → 隐私与安全性** 点击「仍要打开」。

### Linux

- **AppImage（推荐，支持应用内自动更新）**：
  ```bash
  chmod +x OpsCat-X-<版本>-linux-x86_64.AppImage
  ./OpsCat-X-<版本>-linux-x86_64.AppImage
  ```
  > 若系统缺少 `libfuse2`（如部分 Ubuntu 22.04+ 环境），请先运行 `sudo apt install libfuse2`。
- **Debian / Ubuntu (`.deb`)**：
  ```bash
  sudo apt install ./OpsCat-X-<版本>-linux-amd64.deb
  ```
- **Fedora / RHEL / CentOS (`.rpm`)**：
  ```bash
  sudo dnf install ./OpsCat-X-<版本>-linux-x86_64.rpm
  ```

---

## 4. 连接你的第一台服务器

1. 启动 OpsCat X，进入主界面 **Vault（主机库）**。
2. **快速连接（不保存或连接后可选保存）**：点击顶部 **快速连接**，输入 `host`、端口（默认 `22`）、用户名及密码或私钥即可发起连接。
3. **保存为常用主机**：点击 **新建主机**，填写名称、主机地址、端口、分组标签，并选择或新建认证方式（密码 / SSH 私钥 / 复用身份），保存后双击主机卡片即可打开终端。
4. **本地终端**：点击顶部本地终端入口即可直接打开本机默认 Shell（PowerShell / Bash / Zsh），无需配置 SSH。

---

## 5. 首次使用建议配置

- **界面语言与主题**：打开 **设置 → 外观**，切换中文/英文、深色/浅色主题与终端字体。
- **确认本地凭据保护**：打开 **设置 → 系统 → 凭据保护**，确认状态为「可用」（Linux 用户若显示不可用，见 [第 02 章](./02-vault-and-credentials.md)）。
- **开启自动更新**：打开 **设置 → 系统 → 软件更新**，确认「自动更新」保持开启，随时在 **设置 → 应用** 查看新版本与更新说明。
