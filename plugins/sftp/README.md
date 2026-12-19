# Winc SFTP

**English** | [简体中文](README.zh-CN.md)

Winc SFTP is a declarative deployment plugin for [Winc](https://winc.si) with multiple servers, directory mappings, manual uploads and downloads, filesystem watching, and upload on save. Author cn-hideyoshi, MIT License.

Winc SFTP is not yet listed in the Winc marketplace. Install and update it in Winc from `https://github.com/cn-hideyoshi/winc-sftp.git`.

## Requirements and permissions

- Requires [Winc](https://winc.si) `0.3.798` or later on macOS, Linux, or Windows (`amd64` or `arm64`). Git must be available for Git-based installation and updates. Go is not required.
- The manifest uses Winc manifest format 1 with `"manifestVersion": 1`, `"type": "declarative"`, and `"license": "MIT"`. The plugin ID remains `hideyoshi.sftp`.
- It requests two fixed `process` permissions for bundled `bin/winc-sftp` and `bin/winc-sftp.exe`, each with `["plugin"]` as its arguments. Every call keeps `shell: false`, fixed arguments, and path arguments after `--`.
- Permissions are granted and revoked per executable path. Revoking one entry disables every SFTP action through that path. The Git distribution carries both entries, while each single-platform ZIP keeps only its platform entry.

## Install

1. In Winc, open **Settings → Plugins → Add Plugin → Install from Git URL** and enter `https://github.com/cn-hideyoshi/winc-sftp.git`.
2. Review and confirm permissions, then open a local project and run **SFTP: Deployment Settings**. Add a server, test the connection, choose mappings, and save. Passwords enter the system credential store only when you choose to save them.
3. Run **SFTP: Test Connection** to confirm the server, account, mappings, and host fingerprint.
4. Upload and download from the toolbar or context menus. For upload on save, set `autoUpload` to `always`, choose **Auto Upload**, and confirm locally. Winc cannot report unsaved contents for every open document, so review unsaved files before batch downloads.

## Updates and migration

- For Git installations, open **Settings → Plugins → Installed**, select **Winc SFTP**, and manually choose **Update Plugin**. Confirm the same Git URL if Winc asks for it.
- If you are upgrading from 0.2.1 or earlier, first update Winc to `0.3.798` or later, then manually choose **Update Plugin**. Starting with 0.3.0, the plugin is stored under `plugins/sftp/`, and Winc 0.3.798 or later finds it automatically. **Open Folder** shows the installed directory. Do not copy files manually. If the migration update cannot locate the plugin, use **Add Plugin → Install from Git URL** with the same address and confirm Winc's replacement prompt. Do not remove the plugin first.
- ZIP installations do not use the Git manual-update flow. Install from the same Git URL with **Add Plugin → Install from Git URL** and confirm Winc's prompt to replace `hideyoshi.sftp`.
- After updating, review and confirm permissions if Winc prompts. Compared with `0.2.1`, all 27 commands and both fixed `process` permissions are unchanged. Versions earlier than `0.2.1` used a different permission configuration, so direct upgrades must confirm the current permissions in Winc.
- `.winc/sftp.json` keeps the same path, fields, and transfer options. No migration or reinitialization is needed. Run **SFTP: Test Connection** after updating, and complete any host or project-trust confirmation Winc requests.

## Feedback

Report issues in [GitHub Issues](https://github.com/cn-hideyoshi/winc-sftp/issues) with your operating system, Winc version, and plugin version. Remove passwords, private keys, and temporary settings URLs before posting.
