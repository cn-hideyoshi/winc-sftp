# Winc SFTP

**简体中文** | [English](#english)

Winc SFTP 是支持多服务器、目录映射、手动上传下载和保存时自动上传的 SFTP 部署插件。作者 cn-hideyoshi，MIT 许可证。

## 简体中文

### 要求与权限

- 需要 [Winc](https://winc.si) `0.3.601` 及以上版本，支持 macOS、Linux、Windows 的 `amd64` 与 `arm64`。
- 社区安装与更新需要本机安装 Git，无需另装 Go。图形化部署设置和 JSON 编辑共用 `.winc/sftp.json`。
- 清单统一使用 `plugin` 子命令入口，只申请两条 `process` 权限，分别对应随包 `bin/winc-sftp` 与 `bin/winc-sftp.exe`，参数为 `["plugin"]`。所有调用保持 `shell: false`、固定参数和 `--` 后的路径参数，不申请通用 shell 权限。
- 权限按可执行路径授予和撤销。撤销其中一条后，该路径下的全部 SFTP 动作均不可用，无法按单个 SFTP 动作分别撤销。社区包包含两条权限，各平台 ZIP 只保留与当前平台匹配的一条。
- 统一入口保留主机指纹核对、下载覆盖、忘记项目、启用自动上传、冲突与删除清理等现有安全确认。

### 安装与使用

1. 在 Winc 社区插件列表搜索 `sftp` 并安装 **Winc SFTP**。若社区未显示，可在 Winc 的添加插件中填写 `https://github.com/cn-hideyoshi/winc-sftp.git`。
2. 按 Winc 提示核对并确认展示的权限，打开本地项目并运行 **SFTP：部署设置**。在浏览器中添加服务器、测试连接、选择目录映射并保存。设置页只在本机临时运行。也可在 Winc 中初始化或编辑 JSON 配置。
3. 运行 **SFTP：测试连接**，核对服务器、账户、映射和主机指纹。密码仅在选择保存时写入系统凭据库。
4. 使用工具栏或右键菜单上传和下载。保存时自动上传需先将 `autoUpload` 设为 `always`，再点击工具栏的**自动上传**并完成本机确认。

### 更新与反馈

在 Winc 中检查社区插件更新。升级到 0.2.1 后，按 Winc 提示重新核对并确认更新后的权限。若之前使用 ZIP 安装，可从社区列表安装同名插件并按提示替换或更新权限。已有的项目配置可继续使用。

遇到问题请在[社区仓库提交反馈](https://github.com/cn-hideyoshi/winc-sftp/issues)，附上系统和插件版本。请先移除密码、私钥和设置页的临时访问地址。

## English

Winc SFTP is an SFTP deployment plugin supporting multiple servers, directory mappings, manual uploads and downloads, and upload on save. Author cn-hideyoshi, MIT License.

### Requirements and Permissions

- Requires [Winc](https://winc.si) `0.3.601` or later on macOS, Linux, or Windows (`amd64` or `arm64`).
- Community installation and updates require Git. Go is not required. The settings page and JSON editor both use `.winc/sftp.json`.
- The manifest uses the unified `plugin` subcommand entry and requests only two `process` permissions, one for bundled `bin/winc-sftp` and one for `bin/winc-sftp.exe`, each with `["plugin"]` as its args. Every call keeps `shell: false`, fixed arguments, and path arguments after `--`, with no general shell permission.
- Permissions are granted and revoked per executable path. Revoking one entry disables every SFTP action through that path, so individual SFTP actions cannot be revoked separately. The community package includes two permission entries, while each platform ZIP keeps only one entry for its platform.
- The unified entry preserves existing security confirmations for host fingerprints, download overwrites, forgetting a project, enabling auto upload, conflicts, and delete cleanup.

### Install and Use

1. Search Winc's community plugins for `sftp` and install **Winc SFTP**. If it does not appear, open Add Plugin in Winc and enter `https://github.com/cn-hideyoshi/winc-sftp.git`.
2. Review the permissions shown by Winc and confirm when prompted. Open a local project and run **SFTP: Deployment Settings**. Add a server, test the connection, choose directory mappings, and save. The browser page uses a temporary local service. You can also initialize or edit the JSON file in Winc.
3. Run **SFTP: Test Connection** to confirm the server, account, mappings, and host fingerprint. Passwords enter the system credential store only when you choose to save them.
4. Upload and download from the toolbar or context menus. For upload on save, set `autoUpload` to `always`, click **Auto Upload** on the toolbar, and confirm locally.

### Updates and Feedback

Check for community plugin updates in Winc. After upgrading to 0.2.1, review and confirm the updated permissions when Winc prompts you. If you previously installed a ZIP, install Winc SFTP from the community list and follow the replacement or permission prompts. Existing project configurations continue to work.

[Report an issue](https://github.com/cn-hideyoshi/winc-sftp/issues) with your OS and plugin version. Remove passwords, private keys, and temporary settings URLs before posting.
