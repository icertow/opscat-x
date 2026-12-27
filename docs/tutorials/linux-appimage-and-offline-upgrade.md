# 教程 4：Linux AppImage 自动更新与弱网离线升级

本教程面向 Linux 用户，说明如何正确配置 **AppImage 自动更新**，以及在无外网或直连 GitHub 较慢的环境里如何完成无损手动升级。

---

## 1. 为什么在 Linux 上优先推荐 AppImage？

OpsCat X 为 Linux 同时提供 `.AppImage`、`.deb` 和 `.rpm` 三种格式：

- **`.AppImage`**：内置完整运行环境，通过设置固定存放路径后，**支持应用内直接检测、下载并自动替换更新**，且不依赖系统 root 权限。
- **`.deb` / `.rpm`**：与系统应用菜单集成度好，但受包管理器权限限制，检测到新版本后需要手动下载新包并通过 `apt` / `dnf` 升级。

---

## 2. 配置 AppImage 并开启自动更新

1. 建议在用户目录下建立固定目录存放 AppImage（不要放在 `/tmp` 或频繁清理的下载目录）：
   ```bash
   mkdir -p ~/Applications
   mv ~/Downloads/OpsCat-X-*-linux-x86_64.AppImage ~/Applications/OpsCat-X.AppImage
   chmod +x ~/Applications/OpsCat-X.AppImage
   ```
2. 如系统是 Ubuntu 22.04+ 且运行提示 `dlopen(): error loading libfuse.so.2`，先安装 FUSE2：
   ```bash
   sudo apt update && sudo apt install -y libfuse2
   ```
3. 运行 `~/Applications/OpsCat-X.AppImage`，进入 **设置 → 系统 → 软件更新** 确认「自动更新」已开启。
4. 之后每次有新版本发布，打开 **设置 → 应用** 即可查看更新说明并一键下载、重启完成升级。

---

## 3. 弱网或隔离环境下的手动离线升级

如果目标工作站访问 GitHub Releases 较慢或处于隔离内网：

1. 在有网机器打开 [GitHub Releases](https://github.com/icertow/opscat-x/releases/latest)，下载对应架构的新版安装包以及同版本的 `SHA256SUMS.txt`。
2. 拷贝到目标 Linux 机器后，先做 SHA-256 完整性校验：
   ```bash
   sha256sum -c SHA256SUMS.txt --ignore-missing
   ```
3. 退出正在运行的旧版 OpsCat X，然后覆盖升级：
   - **AppImage**：用新版文件替换 `~/Applications/OpsCat-X.AppImage` 并保持可执行权限（`chmod +x`）。
   - **Debian / Ubuntu**：`sudo apt install ./OpsCat-X-<新版本>-linux-amd64.deb`
   - **Fedora / RHEL**：`sudo dnf upgrade ./OpsCat-X-<新版本>-linux-x86_64.rpm`
4. 重新启动 OpsCat X，进入 **设置 → 应用** 核对版本号已更新；你的主机库、密钥与设置保存在 `~/.config/OpsCat X/`，升级过程完全保留。
