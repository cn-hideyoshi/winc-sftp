# 更新日志 / Changelog

## 简体中文

### 0.3.0 · 声明式清单与 Git 发行迁移

- 清单升级为 Winc 清单格式 1，新增 `"manifestVersion": 1`、`"type": "declarative"` 与 `"license": "MIT"`。最低 Winc 版本为 `0.3.798`，插件 ID 保持 `hideyoshi.sftp`。
- Git 发行目录调整为 `plugins/sftp/`。默认说明改为英文 `README.md`，新增简体中文 `README.zh-CN.md`，并补充公开发行仓库根说明。
- 与 `0.2.1` 相比，27 个命令和两条固定 `process` 权限保持不变。`.winc/sftp.json` 保持兼容。更早版本权限配置不同，直接升级时需按 Winc 提示确认当前权限。

### 0.2.1 · 统一插件入口

- **统一入口** 所有命令及动态服务器发现统一使用 `plugin` 子命令，原有功能、`shell: false`、固定参数和 `--` 后的路径参数保持不变。
- **权限粒度** 清单改为两条 `process` 权限，分别对应随包 `bin/winc-sftp` 与 `bin/winc-sftp.exe`，参数均为 `["plugin"]`。权限按可执行路径授予和撤销，撤销一条会使该路径下的全部动作不可用，不能按单个 SFTP 动作分别撤销。社区包包含两条权限，各平台 ZIP 只保留当前平台的一条。
- **升级与安全** 升级后按 Winc 提示重新核对并确认权限。保留主机指纹核对、下载覆盖、忘记项目、启用自动上传、冲突与删除清理等现有安全确认，已有项目配置可继续使用。

### 0.2.0 · 图形化部署设置

- 新增「部署设置」命令，支持在本机浏览器中编辑服务器、映射和传输选项，保存前可测试连接和选择远程目录。保留 JSON 编辑入口。

### 0.1.0 · 首个社区版本

- **发布** Winc SFTP 首个社区版本，插件 ID `hideyoshi.sftp`，作者 cn-hideyoshi，MIT 许可证。
- **功能** 支持多服务器、目录映射、手动上传下载、保存时自动上传、文件监听、冲突确认、忽略规则、日志与失败重试。
- **平台与发行** 支持 macOS、Linux、Windows 的 `amd64` 与 `arm64`，提供中英文界面。社区安装与更新需要 Git。
- **权限与边界** 清单只申请固定调用随包程序的 `process` 权限。密码仅在选择保存时写入系统凭据库。首版使用 `.winc/sftp.json`，不含图形化配置界面或独立远程文件浏览器。

## English

### 0.3.0 · Declarative Manifest and Git Distribution Migration

- Upgraded to Winc manifest format 1 with `"manifestVersion": 1`, `"type": "declarative"`, and `"license": "MIT"`. Minimum Winc version is now `0.3.798`, and the plugin ID remains `hideyoshi.sftp`.
- Moved the Git distribution to `plugins/sftp/`. Changed the default guide to English `README.md`, added Simplified Chinese `README.zh-CN.md`, and added a public distribution repository guide.
- Compared with `0.2.1`, all 27 commands and both fixed `process` permissions are unchanged. `.winc/sftp.json` remains compatible. Earlier versions used a different permission configuration, so direct upgrades must confirm the current permissions in Winc.

### 0.2.1 · Unified Plugin Entry

- **Unified entry** All commands and dynamic server discovery now use the `plugin` subcommand. Existing functionality, `shell: false`, fixed arguments, and path arguments after `--` remain unchanged.
- **Permission scope and revocation** The manifest now declares two `process` permissions, one for bundled `bin/winc-sftp` and one for `bin/winc-sftp.exe`, each with `["plugin"]` as its args. Permissions are granted and revoked per executable path, and individual SFTP actions cannot be revoked separately. Revoking an entry disables all actions through that path. The community package includes two permission entries, while each platform ZIP keeps only one entry for its platform.
- **Upgrade and security** After upgrading, review and confirm the updated permissions when Winc prompts you. Existing security confirmations for host fingerprints, download overwrites, forgetting a project, enabling auto upload, conflicts, and delete cleanup remain in place. Existing project configurations continue to work.

### 0.2.0 · Deployment Settings

- Added Deployment Settings for editing servers, mappings, and transfer options in a local browser page. You can test connections and choose remote directories before saving, or continue editing JSON in Winc.

### 0.1.0 · Initial community release

- **Release** Initial community release of Winc SFTP, plugin ID `hideyoshi.sftp`, author cn-hideyoshi, MIT License.
- **Features** Supports multiple servers, directory mappings, manual uploads and downloads, upload on save, filesystem watching, conflict prompts, ignore rules, logs, and retries.
- **Platforms and distribution** Supports macOS, Linux, and Windows on `amd64` and `arm64`, with Simplified Chinese and English UI. Community installation and updates require Git, and updates use Git only.
- **Permissions and scope** The manifest requests only `process` permissions for fixed bundled commands. Passwords enter the system credential store only when you choose to save them. Version 0.1.0 uses `.winc/sftp.json` and has no graphical configuration interface or standalone remote file browser.
