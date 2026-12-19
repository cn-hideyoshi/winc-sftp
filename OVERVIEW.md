# Winc SFTP 概览 / Overview

## 简体中文

Winc SFTP 是支持多服务器、目录映射、手动上传下载和保存时自动上传的 SFTP 部署插件，插件 ID 为 `hideyoshi.sftp`，作者 cn-hideyoshi，MIT 许可证。

- **环境** Winc `0.3.601` 及以上，支持 macOS、Linux、Windows 的 `amd64` 与 `arm64`。社区安装与更新需要 Git，无需另装 Go。支持图形化设置和 JSON 编辑。
- **安装** 在 Winc 社区插件列表搜索 `sftp` 并安装，按提示确认权限。若社区未显示，在添加插件中填写 `https://github.com/cn-hideyoshi/winc-sftp.git`。运行 **SFTP：部署设置**，保存配置后运行 **SFTP：测试连接**。
- **权限** 清单统一使用 `plugin` 子命令入口，只申请固定调用随包 `bin/winc-sftp` 与 `bin/winc-sftp.exe` 的 `process` 权限，参数为 `["plugin"]`，并保持 `shell: false`、固定参数和 `--` 后的路径参数。权限按可执行路径授予和撤销，撤销一条会使该路径下的全部动作不可用，不能按单个 SFTP 动作分别撤销。社区包包含两条权限，各平台 ZIP 只保留当前平台的一条。
- **安全与凭据** 统一入口保留主机指纹核对、下载覆盖、忘记项目、启用自动上传、冲突与删除清理等现有安全确认。密码仅在选择保存时写入系统凭据库，项目配置不保存密码或私钥内容，并使用本机 `known_hosts` 校验主机密钥。
- **更新与反馈** 在 Winc 中检查社区插件更新，升级到 0.2.1 后按 Winc 提示核对并确认更新后的权限。遇到问题可[提交反馈](https://github.com/cn-hideyoshi/winc-sftp/issues)。
- **部署设置** 在项目菜单打开浏览器中的本机设置页，编辑服务器、目录映射、排除规则和传输选项。可在保存前测试连接、浏览远程目录。草稿测试不授予传输权限。
- **功能与边界** 支持当前文件、多选、目录与整个项目的手动传输，保存时自动上传，冲突确认，忽略规则和日志重试。批量下载前请自行检查未保存文件。

## English

Winc SFTP is an SFTP deployment plugin supporting multiple servers, directory mappings, manual uploads and downloads, and upload on save. Plugin ID `hideyoshi.sftp`, author cn-hideyoshi, MIT License.

- **Environment** Winc `0.3.601` or later on macOS, Linux, or Windows (`amd64` or `arm64`). Community installation and updates require Git. Go is not required. Use the settings page or edit JSON directly.
- **Installation** Search Winc's community plugins for `sftp`, install, and confirm permissions when prompted. If it does not appear, enter `https://github.com/cn-hideyoshi/winc-sftp.git` in Add Plugin. Run **SFTP: Deployment Settings**, save your configuration, then run **SFTP: Test Connection**.
- **Permissions** The manifest uses the unified `plugin` subcommand entry and requests only `process` permissions for fixed calls to bundled `bin/winc-sftp` and `bin/winc-sftp.exe`, each with `["plugin"]` as its args. Calls keep `shell: false`, fixed arguments, and path arguments after `--`. Permissions are granted and revoked per executable path, and individual SFTP actions cannot be revoked separately. Revoking an entry disables every action through that path. The community package includes two permission entries, while each platform ZIP keeps only one entry for its platform.
- **Security and credentials** The unified entry preserves existing security confirmations for host fingerprints, download overwrites, forgetting a project, enabling auto upload, conflicts, and delete cleanup. Passwords enter the system credential store only when you choose to save them. Project configuration does not store passwords or private-key contents, and local `known_hosts` verifies host keys.
- **Updates and feedback** Check for community updates in Winc. After upgrading to 0.2.1, review and confirm the updated permissions when Winc prompts you. [Report an issue](https://github.com/cn-hideyoshi/winc-sftp/issues) if you need help.
- **Deployment settings** Open the local browser page from the project menu to edit servers, mappings, exclusions, and transfer options. Test connections and browse remote directories before saving. Testing a draft does not authorize transfers.
- **Features and limits** Manual transfers cover the current file, selections, directories, and the whole project, alongside upload on save, conflict prompts, ignore rules, logs, and retries. Review unsaved files before batch downloads.
