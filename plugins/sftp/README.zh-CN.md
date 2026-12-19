# Winc SFTP

[English](README.md) | **简体中文**

Winc SFTP 是 [Winc](https://winc.si) 的声明式部署插件，支持多服务器、目录映射、手动上传下载、文件监听和保存时自动上传。作者 cn-hideyoshi，MIT 许可证。

Winc SFTP 尚未在 Winc 市场上架。请在 Winc 中通过 Git 仓库 `https://github.com/cn-hideyoshi/winc-sftp.git` 安装和更新。

## 要求与权限

- 需要 [Winc](https://winc.si) `0.3.798` 或更高版本，支持 macOS、Linux、Windows 的 `amd64` 与 `arm64`。通过 Git 安装和更新时，本机需提供可用的 Git，无需另装 Go。
- 清单采用 Winc 清单格式 1，包含 `"manifestVersion": 1`、`"type": "declarative"` 与 `"license": "MIT"`。插件 ID 保持 `hideyoshi.sftp`。
- 清单只申请两条固定 `process` 权限，分别对应随包 `bin/winc-sftp` 与 `bin/winc-sftp.exe`，参数均为 `["plugin"]`。所有调用保持 `shell: false`、固定参数和 `--` 后的路径参数。
- 权限按可执行路径授予和撤销，撤销其中一条会使该路径下的全部 SFTP 动作不可用。Git 发行包包含两条权限，各单平台 ZIP 只保留当前平台对应的一条。

## 安装

1. 在 Winc 中打开 **设置 → 插件 → 添加插件 → 从 Git 地址安装**，填写 `https://github.com/cn-hideyoshi/winc-sftp.git`。
2. 按 Winc 提示核对并确认权限。打开本地项目运行 **SFTP：部署设置**，添加服务器、测试连接、选择目录映射并保存。密码仅在选择保存时写入系统凭据库。
3. 运行 **SFTP：测试连接**，核对服务器、账户、映射和主机指纹。
4. 通过工具栏或右键菜单上传和下载。保存时自动上传需先将 `autoUpload` 设为 `always`，再点击**自动上传**并完成本机确认。Winc 无法提供全部打开文档的未保存状态，批量下载前请自行检查未保存文件。

## 更新与迁移

- Git 安装在 **设置 → 插件 → 已安装** 中选择 Winc SFTP，再手动点击 **更新插件**。如 Winc 询问地址，确认同一 Git 地址。
- 从 0.2.1 或更早版本升级时，先将 Winc 升级到 `0.3.798` 或更高版本，再手动点击 **更新插件**。自 0.3.0 起，插件位于发行仓库的 `plugins/sftp/`，Winc 会自动定位。使用 **打开所在目录** 可查看本机安装目录。不要手工复制文件。若迁移更新未能定位插件，直接用同一 Git 地址执行 **添加插件 → 从 Git 地址安装** 并确认替换。不要先移除插件。
- ZIP 版本不走 Git 手动更新流程。请使用同一 Git 地址执行 **添加插件 → 从 Git 地址安装**，并按 Winc 提示确认替换现有 `hideyoshi.sftp`。
- 更新后按 Winc 提示确认权限。与 0.2.1 相比，27 个命令和两条固定 `process` 权限保持不变。更早版本使用不同的权限配置，直接升级时需确认当前权限。
- `.winc/sftp.json` 的路径、字段和传输选项保持不变，无需迁移或重新初始化。更新后运行 **SFTP：测试连接**，并完成 Winc 要求的信任确认。

## 反馈

遇到问题请在 [GitHub Issues](https://github.com/cn-hideyoshi/winc-sftp/issues) 提交反馈，附上操作系统、Winc 版本和插件版本。请先移除密码、私钥和设置页临时访问地址。
