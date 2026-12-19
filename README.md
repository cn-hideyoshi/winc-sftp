# Winc SFTP

**English** | [简体中文](#简体中文)

Winc SFTP is a declarative Winc plugin for multiple servers, directory mappings, manual transfers, file watching, and upload on save.

Winc SFTP is **not yet listed in the Winc marketplace**. This repository is the public Git distribution. The installable plugin is under [`plugins/sftp/`](plugins/sftp/).

- [English README](plugins/sftp/README.md) · [简体中文说明](plugins/sftp/README.zh-CN.md)
- [Overview](plugins/sftp/OVERVIEW.md) · [Changelog](plugins/sftp/CHANGELOG.md)
- [MIT License](plugins/sftp/LICENSE) · [Third-Party Notices](plugins/sftp/THIRD_PARTY_NOTICES.txt)

## Install and update

- Requires Winc `0.3.798` or later and Git for Git-based installation and updates.
- Install with **Settings → Plugins → Add Plugin → Install from Git URL** using `https://github.com/cn-hideyoshi/winc-sftp.git`.
- Git installations update manually with **Settings → Plugins → Installed → Winc SFTP → Update Plugin**.
- For an upgrade from 0.2.1 or earlier, update Winc first and manually choose **Update Plugin**. Winc locates the plugin in `plugins/sftp/`, and **Open Folder** shows the installed directory. If migration fails, repeat **Add Plugin → Install from Git URL** with the same address and confirm replacement. Do not remove the plugin first.
- ZIP installations do not use the Git manual-update flow. Install from the same Git URL and confirm Winc's replacement prompt.
- Compared with 0.2.1, the 27 commands and two fixed `process` permissions remain unchanged, while earlier versions used different permissions. Review any permission prompt. Existing `.winc/sftp.json` files need no migration or reinitialization.

## 简体中文

Winc SFTP 是支持多服务器、目录映射、手动传输、文件监听和保存时自动上传的 Winc 声明式插件。

Winc SFTP **尚未在 Winc 市场上架**。本仓库是 Winc SFTP 的公开发行仓库，可安装的插件位于 [`plugins/sftp/`](plugins/sftp/)。

- [English README](plugins/sftp/README.md) · [简体中文说明](plugins/sftp/README.zh-CN.md)
- [概览](plugins/sftp/OVERVIEW.md) · [更新日志](plugins/sftp/CHANGELOG.md)
- [MIT 许可证](plugins/sftp/LICENSE) · [第三方通知](plugins/sftp/THIRD_PARTY_NOTICES.txt)

### 安装与更新

- 需要 Winc `0.3.798` 及以上。通过 Git 安装和更新还需要本机 Git。
- 在 **设置 → 插件 → 添加插件 → 从 Git 地址安装** 中填写 `https://github.com/cn-hideyoshi/winc-sftp.git`。
- Git 安装在 **设置 → 插件 → 已安装 → Winc SFTP → 更新插件** 中手动更新。
- 从 0.2.1 或更早版本升级时，先升级 Winc，再手动点击 **更新插件**。插件位于 `plugins/sftp/`，Winc 会自动定位，**打开所在目录** 可查看本机安装目录。若迁移失败，请直接用同一地址执行 **添加插件 → 从 Git 地址安装** 并确认替换，不要先移除插件。
- ZIP 安装不走 Git 手动更新流程，请改用同一 Git 地址安装并确认替换。
- 与 0.2.1 相比，27 个命令和两条固定 `process` 权限保持不变，更早版本的权限配置不同，升级时需按提示确认。现有 `.winc/sftp.json` 无需迁移或重新初始化。
