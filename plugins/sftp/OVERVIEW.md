# Winc SFTP 概览 / Overview

## 简体中文

Winc SFTP 是支持多服务器、目录映射、手动上传下载、文件监听和保存时自动上传的声明式部署插件，插件 ID `hideyoshi.sftp`，作者 cn-hideyoshi，MIT 许可证。当前版本尚未在 Winc 市场上架。

- **环境** 需要 Winc `0.3.798` 及以上，支持 macOS、Linux、Windows 的 `amd64` 与 `arm64`。通过 Git 安装和更新需要本机 Git，无需 Go。清单格式为 1，包含 `"manifestVersion": 1`、`"type": "declarative"` 与 `"license": "MIT"`。
- **安装** 在 **设置 → 插件 → 添加插件 → 从 Git 地址安装** 中填写 `https://github.com/cn-hideyoshi/winc-sftp.git`。确认权限后运行 **SFTP：部署设置** 保存配置，再运行 **SFTP：测试连接**。
- **权限与兼容性** 清单只申请两条固定 `process` 权限，分别调用随包 `bin/winc-sftp` 与 `bin/winc-sftp.exe`，参数为 `["plugin"]`，保持 `shell: false`、固定参数和 `--` 后的路径参数。权限按可执行路径授予和撤销。与 0.2.1 相比，27 个命令和两条权限保持不变。更早版本的权限配置不同，直接升级时需按提示确认。
- **安全与凭据** 保留主机指纹、下载覆盖、忘记项目、启用自动上传、冲突和删除清理确认。密码仅在选择保存时写入系统凭据库，项目配置不保存密码或私钥内容，主机密钥通过本机 `known_hosts` 校验。
- **更新与旧用户迁移** Git 安装需在 **设置 → 插件 → 已安装** 中选择 Winc SFTP，再点击 **更新插件**。旧用户先将 Winc 升级到 `0.3.798` 及以上，再手动更新。0.3.0 起插件位于发行仓库的 `plugins/sftp/`，Winc 会自动定位。需要查看本机目录时可用 **打开所在目录**，无需手工复制。若迁移失败，直接用同一 Git 地址安装并确认替换，不要先移除插件。ZIP 安装需改用同一 Git 地址并确认替换。`.winc/sftp.json` 无需迁移或重新初始化。遇到问题可[提交反馈](https://github.com/cn-hideyoshi/winc-sftp/issues)。
- **功能与边界** 支持当前文件、多选、目录与整个项目手动传输、保存时自动上传、忽略规则、日志和失败重试。设置页仅管理启动时选择的项目，草稿测试不授予传输权限。Winc 无法提供全部打开文档的未保存状态，批量下载前请自行检查。

## English

Winc SFTP is a declarative deployment plugin supporting multiple servers, directory mappings, manual uploads and downloads, filesystem watching, and upload on save. Plugin ID `hideyoshi.sftp`, author cn-hideyoshi, MIT License. This release is not yet listed in the Winc marketplace.

- **Environment** Requires Winc `0.3.798` or later on macOS, Linux, or Windows (`amd64` or `arm64`). Git must be available for Git-based installation and updates. Go is not required. The manifest uses format 1 with `"manifestVersion": 1`, `"type": "declarative"`, and `"license": "MIT"`.
- **Installation** Enter `https://github.com/cn-hideyoshi/winc-sftp.git` in **Settings → Plugins → Add Plugin → Install from Git URL**. Confirm permissions, run **SFTP: Deployment Settings**, save your configuration, then run **SFTP: Test Connection**.
- **Permissions and compatibility** The manifest requests two fixed `process` permissions for bundled `bin/winc-sftp` and `bin/winc-sftp.exe`, each with `["plugin"]`, `shell: false`, fixed arguments, and path arguments after `--`. Permissions are granted and revoked per executable path. Compared with 0.2.1, all 27 commands and both permissions are unchanged. Earlier versions used a different permission configuration, so direct upgrades must confirm the current permissions when prompted.
- **Security and credentials** Host fingerprint, download overwrite, project forget, auto-upload, conflict, and delete-cleanup confirmations remain in place. Passwords enter the system credential store only when you choose to save them. Project configuration does not store passwords or private-key contents, and local `known_hosts` verifies host keys.
- **Updates and existing users** Git installations update from **Settings → Plugins → Installed** by manually choosing **Update Plugin**. Existing users must first update Winc to `0.3.798` or later. Starting with 0.3.0, the plugin lives at `plugins/sftp/` in the Git distribution, which Winc locates automatically. **Open Folder** shows the installed directory. If migration fails, install from the same Git URL and confirm replacement instead of removing the plugin first. ZIP installations must switch to the same Git URL and confirm replacement. `.winc/sftp.json` needs no migration or reinitialization. [Report an issue](https://github.com/cn-hideyoshi/winc-sftp/issues) if you need help.
- **Features and limits** Manual transfers cover the current file, selections, directories, and the whole project, with upload on save, ignore rules, logs, and failed-transfer retries. The settings page manages only the project selected at startup, and testing a draft does not authorize transfers. Winc cannot report unsaved contents for every open document, so review unsaved files before batch downloads.
